# Porting Guide: Add "Link with TV code" Remote Control to Another Android App

Companion to `lounge-link-with-tv-code-report.md` (protocol details and flow). This document answers two questions:

1. **How is it written in SmartTube?** A layer-by-layer walkthrough of the code and why it is shaped that way.
2. **How do I build the same thing in a different app?** The pieces to copy, the pieces to replace, and a complete reference implementation.

**Sources:** `SmartTube` @ `03d294a` and `MediaServiceCore` @ `9d00edb` (the commit SmartTube pins). Statements marked *(code)* come straight from the source. Statements marked *(inferred)* are my interpretation. The reference implementation in Part C is **new code I wrote from the protocol as SmartTube uses it. It has not been compiled or run against YouTube.** Test it on a real phone before relying on it.

---

# Part A — How SmartTube implements it

## A.1 The design in one picture

SmartTube separates "what YouTube's protocol looks like" from "what the app does with it". The only thing that crosses that boundary is a small interface.

```
                 APP (SmartTube)                             |            LIBRARY (MediaServiceCore)
                                                             |
 Settings UI ──▶ RemoteControlSettingsPresenter              |
                    │ enable flag                            |
                    ▼                                        |
              RemoteControlData (prefs)                      |
                    │                                        |
 Pairing UI ──▶ AddDevicePresenter ── getPairingCodeObserve ─┼──▶ RemoteControlService (interface)
                                                             |         ▲
 Player ◀──▶ RemoteController ── getCommandObserve ──────────┼─────────┤
   (a PlayerEventListener)    ── postStartPlayingObserve ────┼─────────┤
                              ── postStateChangeObserve ─────┼─────────┤
                              ── postVolumeChangeObserve ────┼─────────┘
                                                             |    YouTubeRemoteControlService (adapter, Rx)
 Android: RemoteControlService (foreground) + Receiver       |         │
                                                             |         ▼
                                                             |    LoungeService  ← all protocol logic
                                                             |      ├ BindManager     (Retrofit: screen id)
                                                             |      ├ InfoManager     (Retrofit: token, pairing code)
                                                             |      ├ CommandManager  (Retrofit: bind / post)
                                                             |      ├ BindParams      (URL constants)
                                                             |      └ CommandParams   (outbound field builder)
```

Two consequences matter for porting:

- The **protocol layer has no Android UI or player code** in it. Only `LoungeService` needs `GlobalPreferences` (for the device name) and `MediaServiceData` (to persist ids). You can lift it almost as-is, or rewrite it (Part C).
- The **app layer knows nothing about HTTP.** It sees a stream of `Command` objects and a handful of `post…` methods. That is the seam you re-implement against your own player.

## A.2 The seam: `RemoteControlService` and `Command`

`mediaserviceinterfaces/.../RemoteControlService.java` at the pinned commit:

```java
public interface RemoteControlService {
    String getPairingCode();
    Observable<String>  getPairingCodeObserve();
    Observable<Command> getCommandObserve();                     // long-lived stream
    Observable<Void> postStartPlayingObserve(String videoId, long positionMs, long durationMs, boolean isPlaying);
    Observable<Void> postStateChangeObserve (long positionMs, long durationMs, boolean isPlaying);
    Observable<Void> postVolumeChangeObserve(int volume);
    Observable<Void> resetDataObserve();
}
```

`Command` is a flat value object: an integer `getType()` (`TYPE_OPEN_VIDEO`, `TYPE_PLAY`, `TYPE_SEEK`, … `TYPE_SUBTITLES`) plus accessors such as `getVideoId()`, `getPlaylistId()`, `getPlaylistIndex()`, `getCurrentTimeMs()`, `getVolume()`, `getDelta()`, `getKey()`, `isVoiceStarted()`, `getDeviceName()`, `getSubLanguageCode()`.

`YouTubeCommand.from(CommandItem)` is the translator from raw Lounge JSON to this flat object. It also converts seconds to milliseconds (`ServiceHelper.toMillis`) and string indexes to ints.

**Why this matters:** in your app you can skip the Rx wrappers and the `Command` abstraction if you want. But keeping a protocol-agnostic command type makes the player code testable without a network.

## A.3 The protocol layer, file by file

All under `youtubeapi/.../lounge/`.

| File | Responsibility | Key detail |
|---|---|---|
| `BindParams` | URL constants | Base bind URL with `device=LOUNGE_SCREEN&theme=cl&capabilities=dsp,mic,dpa&mdxVersion=2&VER=8&v=2&t=1&app=lb-v4&AID=42&zx=xxxxxxxxxxxx`; `RID=1337` for POST/bind, `RID=rpc&CI=0` for the stream |
| `BindManager` | `generate_screen_id` | Regex converter: the response is a bare string |
| `InfoManager` | `get_lounge_token_batch`, `get_pairing_code` | JsonPath converter: `$.screens[*]`, `$.code` |
| `CommandManager` | `bc/bind` POSTs | `@FieldMap` for outbound commands; `@WithJsonPathSkip` drops the length line of the response |
| `CommandParams` | Builds outbound `req0_*` form maps | Static counter `sOfsCounter` for the `ofs` field |
| `LoungeService` | Orchestration, state, loop | See A.4 |
| `models/commands/*` | JsonPath-annotated POJOs for incoming commands | `CommandItem` reads `$[0]` index, `$[1][0]` name, `$[1][1]` params |

**Retrofit + custom converters.** The library declares each endpoint as a Retrofit interface and uses annotation-driven converters (`@WithRegExp`, `@WithJsonPath`, `@WithJsonPathSkip`) so models are plain classes with `@JsonPath("$.screenId")` fields. This is convenient but is **library-specific plumbing you do not need**. Any JSON parser plus plain OkHttp does the same job (Part C does exactly that).

**Headers on API calls.** `RetrofitOkHttpHelper` adds `User-Agent` (a Fire TV / Cobalt string, `DefaultHeaders.USER_AGENT_FIRE_TV`), `Referer: https://www.youtube.com/tv`, `Accept-Encoding`, an optional `X-Goog-Visitor-Id`, and, if the user is signed in, their auth headers (unless the call is marked skip-auth). The pairing calls in `LoungeService` do **not** use skip-auth, so a signed-in SmartTube sends account credentials with them *(code; I did not trace whether the bind calls are affected differently)*.
The long-poll stream is a **separate, bare `OkHttpClient`** built in `LoungeService.startListeningInt` and carries none of those headers. For a port, you probably want only the TV user agent and referer, and no account credentials.

## A.4 `LoungeService`: the state machine

This one class (≈340 lines) is the heart. Its fields tell you what state a receiver must keep:

```java
String mScreenName;     // "<device name> (<app label>)", shown on the phone
String mLoungeToken;    // short-lived; null means "must refetch / restart"
String mDeviceId;       // persisted random UUID
long   mTokenInitTimeMs;// for the 30-minute refresh
String mScreenId;       // persisted
String mSessionId;      // "SID", from the first bind response
String mGSessionId;     // "gsessionid", from the first bind response
String mCtt, mPlaylistIndex, mPlaylistId;   // echoed back in nowPlaying
```

### The main loop (`startListening`)

```java
while (true) {
    try {
        initConstants();                 // name, token (refresh if stale), deviceId
        startListeningInt(callback);     // bind + stream; returns when the stream ends
        Thread.sleep(3_000);             // don't hammer the server
    } catch (SocketTimeoutException e)   { /* hung connection → loop */ }
      catch (InterruptedIOException e)   { break; }   // thread cancelled
      catch (InterruptedException e)     { break; }
      catch (NullPointerException e)     { break; }
      catch (Exception e)                { /* log and keep going */ }
}
```

Design points worth copying:

- **The loop never exits on its own.** Disconnection is treated as normal; only cancellation stops it.
- **`mLoungeToken == null` is the universal "restart" signal.** It is set to null (a) after a pairing code is fetched, (b) when a bind returns nothing, (c) on reset. The stream-reading loop checks it on every line and breaks out so the outer loop rebinds with a fresh token.
- **Token refresh is lazy**: `initConstants()` refetches if the token is null or older than 30 minutes.

### `initConstants()` — what it fetches, in order

1. Screen name from `Helpers.getUserDeviceName(ctx)` and the app label.
2. Token: `getTokenInfo()` → reuse stored `screenId`, or `generate_screen_id` and persist it; then `get_lounge_token_batch`.
3. `deviceId` from `MediaServiceData` (random UUID, generated on first read and persisted).

### `startListeningInt()` — one session

1. `POST bc/bind` with `count=0` → `CommandList`; pull `SID` (`"c"`) and `gsessionid` (`"S"`). Empty result → null the token and return.
2. Build the stream URL and open it with a 60 s read timeout.
3. Read lines. Append to a buffer. When a line is exactly `]` **and** the buffer doesn't end with a `noop` frame, parse the buffer (dropping the first line) into a `CommandList` and call `processCommands`.
4. `processCommands` calls `updateData(item)` (remember `ctt`, `listId`, `currentIndex`) and then the callback for each command.

### Outbound posts

`postStartPlaying` sends `nowPlaying` **then** `onStateChange`. `postStateChange` sends only `onStateChange`, and only when `durationMs > 0 && positionMs <= durationMs`. `postVolumeChange` ignores `-1`. All go through `postCommand`, which refuses to send (and logs) if `SID`/`gsessionid` are not yet known.

## A.5 The Rx adapter

`YouTubeRemoteControlService` wraps `LoungeService` in RxJava:

```java
public Observable<Command> getCommandObserve() {
    return RxHelper.createLong(emitter -> {          // long-running, blocking producer on a bg scheduler
        mLoungeService.startListening(info -> emitter.onNext(YouTubeCommand.from(info)));
        emitter.onComplete();
    });
}
public Observable<Void> postVolumeChangeObserve(int v) {
    return RxHelper.fromRunnable(() -> mLoungeService.postVolumeChange(v));
}
```

Everything blocking runs off the main thread. The consumer (`RemoteController`) subscribes once and keeps the `Disposable`; disposing it interrupts the thread, which is what stops the `while(true)` loop. In a coroutines app, the equivalent is a `Flow` built with `callbackFlow`/`channelFlow` on `Dispatchers.IO`, cancelled by cancelling the collector (Part C does this).

## A.6 The app layer

### A.6.1 `RemoteController` — the bridge to the player

`RemoteController extends BasePlayerController implements OnDataChange`. `PlaybackPresenter`'s constructor creates one and registers it as a player event listener:

```java
mEventListeners.add(new RemoteController(context));   // PlaybackPresenter.<init>
```

So the receiver is **created as a side effect of creating the playback presenter**, and `RemoteControlService.onStartCommand` forces that by calling `PlaybackPresenter.instance(...)`. That is how a background service gets the listener alive without any UI being open.

Lifecycle hooks it uses (all `PlayerEventListener` callbacks):

| Hook | What `RemoteController` does |
|---|---|
| constructor / `onInit` / `onViewResumed` / `onDataChange` | `tryListening()`: subscribe if device link is enabled, else dispose |
| `onNewVideo` | Tags the `Video` with `isRemote = mConnected` |
| `onVideoLoaded` | Applies a pending seek from `setPlaylist.currentTime`; then `postStartPlaying`; remembers the last video |
| `onPlay` / `onPause` | `postPlay(true/false)` → `onStateChange` |
| `onPlayEnd` | Depending on repeat mode, post "paused" or restart |
| `onEngineReleased` | `postPlay(false)` |
| `onFinish` | `mConnected = false` (user acted locally; hide remote playlist) |

Subscription code:

```java
mListeningAction = mRemoteControlService.getCommandObserve()
        .subscribe(this::processCommand,
                   error -> /* log + toast */,
                   () -> /* stream closed; normally never */);
```

`startListening()` does not subscribe immediately. It posts `startListeningInt` with a **10 s delay** (`APP_INIT_DELAY_MS`) to stay out of app startup.

### A.6.2 `processCommand` — two switches

The first switch maintains `mConnected`: `STOP` and `DISCONNECTED` set it false; `IDLE`, `UNDEFINED` and `UPDATE_PLAYLIST` leave it alone; everything else sets it true. The second switch performs the action. The behaviours that are easy to get wrong:

- **Open video:** hides the overlay, calls `movePlayerToForeground()`, builds `Video.from(videoId)` with `remotePlaylistId`, `playlistIndex`, `isRemote = true`, stores `mNewVideoPositionMs`, then `openNewVideo`.
- **`openNewVideo` dedupes:** if the same video is already playing in the foreground, it just seeks and re-posts state instead of reloading.
- **Seek / play / pause / next / previous:** if the player exists, act on it and echo state. If not (app closed or a different screen), fall back to `openNewVideo(lastVideo)` so a remote "play" can wake an idle app.
- **Volume:** `delta != -1` means the phone's volume buttons were used: apply `current + delta`. Otherwise use the absolute `volume`. After applying, record `mVolumeSelfChangeMs` and post the new volume.
- **Volume echo suppression:** a `ContentObserver` posts system volume changes to the phone, but ignores changes within 1 s of one the remote caused, to avoid a feedback loop. It is registered on `CONNECTED`, unregistered on `DISCONNECTED`.
- **D-pad:** maps to `KeyEvent`s injected via `Utils.sendKey`. LEFT/RIGHT send `ACTION_DOWN`, then `ACTION_UP` 500 ms later, to enable the app's hold-to-seek behaviour.
- **Voice:** forwards to the app's search presenter.
- **Disconnected:** if the user enabled *finish on disconnect*, shows a toast and closes the app. The code comments warn of false disconnects when the phone app is unloaded from memory.
- **Subtitles:** matches the requested language code against available subtitle tracks by comparing the lowercase display language name.

### A.6.3 Posting state

```java
private boolean isRemoteDisabled() {
    return !mRemoteControlData.isDeviceLinkEnabled() || !isConnectedBefore() || isEmbedPlayer();
}
```

Every `post…` method returns early if that is true, and **disposes the previous in-flight post of the same kind** before starting a new one (`RxHelper.disposeActions(mPostStateAction)`). That is the throttle: the latest state always wins; stale ones are dropped.

### A.6.4 Pairing UI

`RemoteControlSettingsPresenter` ("Add device" button) → enables the link, starts the foreground service, asks for overlay permission if missing, then calls `AddDevicePresenter.start()`, which starts `AddDeviceActivity` (a Leanback `GuidedStepSupportFragment`). `onViewInitialized` calls `getPairingCodeObserve()` on a background thread and pushes the result to `AddDeviceFragment.showCode(code)`, which writes it into the title view. The "Continue" button just closes the screen. There is **no polling for success**: when the phone pairs, the already-running listener receives `remoteConnected`, and the settings screen is not involved.

### A.6.5 Staying alive

| Piece | Purpose |
|---|---|
| `RemoteControlData.isDeviceLinkEnabled()` | Single source of truth. Persisted in prefs as `device_link_data` |
| `Utils.updateRemoteControlService()` | Starts or stops the foreground service to match that flag. Skipped on API ≤ 19 |
| `RemoteControlService` | `startForeground(...)` with a notification; `onStartCommand` → `PlaybackPresenter.instance()`; returns `START_STICKY` |
| `RemoteControlReceiver` | Declared for `BOOT_COMPLETED`, `QUICKBOOT_POWERON`, `SCREEN_ON`, `TIME_SET`, `REBOOT`, `LOCKED_BOOT_COMPLETED`, power-connected, HTC quick-boot, etc. Each just calls `updateRemoteControlService` |
| `RemoteControlWorker` | WorkManager periodic job (30 min) that touches `PlaybackPresenter`. The call that schedules it is commented out in the receiver; I could not find an active caller |
| Overlay permission | `SYSTEM_ALERT_WINDOW`, needed on Android 10+ to start an activity from the background |

The long receiver action list exists because Android TV vendors differ in which broadcast they send after boot or wake *(inferred from the comments such as "Nvidia Shield autostart fix?")*.

### A.6.6 Persistence

Two stores, both plain prefs:

- `RemoteControlData` (`device_link_data`): `deviceLinkEnabled`, `finishOnDisconnect`, `connectMessages`, `remoteHistoryDisabled`, `lastVideo`, `connectedBefore`, serialised as one delimited string.
- `MediaServiceData` (library): `screenId`, `deviceId`. `resetData()` nulls both.

---

# Part B — What to copy, replace and drop

| SmartTube piece | In your app |
|---|---|
| `LoungeService` + `BindParams` + `CommandParams` + models | **Re-implement** (Part C) or lift. This is the protocol |
| Retrofit interfaces, `@JsonPath`/`@RegExp` converters, `RetrofitHelper`, `RetrofitOkHttpHelper` | **Drop.** Use OkHttp + any JSON library |
| `RemoteControlService` interface, `Command`, `YouTubeCommand` | **Keep the idea**: a small interface between protocol and player |
| RxJava wrappers (`RxHelper`) | **Replace** with coroutines/threads |
| `RemoteController` | **Rewrite** against your player. Keep the logic described in A.6.2–A.6.3 |
| `Video`, `PlaybackPresenter`, `ViewManager`, `Utils.sendKey`, leanback UI | **Replace** with your equivalents |
| `RemoteControlData` | **Replace** with your prefs/DataStore |
| `RemoteControlService`, `RemoteControlReceiver`, manifest entries, overlay permission | **Keep the pattern** |
| `MediaServiceData` account/auth plumbing | **Drop.** Don't send Google credentials with lounge calls |

**What your player must expose** (everything `RemoteController` touches):

```kotlin
interface RemotePlayer {
    fun open(videoId: String, playlistId: String?, index: Int, startMs: Long)
    fun play(); fun pause(); fun next(); fun previous(); fun stop()
    fun seekTo(ms: Long)
    val isPlaying: Boolean; val positionMs: Long; val durationMs: Long; val currentVideoId: String?
    var volume: Int                       // 0..100
    fun bringToForeground()
    fun sendKey(key: RemoteKey)           // optional: only if you support D-pad
}
```

---

# Part C — Reference implementation (Kotlin, OkHttp, coroutines)

New code derived from the protocol. **Not compiled, not run.** Treat it as a precise sketch. Dependencies: `okhttp`, `kotlinx-coroutines-android`, and `org.json` (built into Android).

## C.1 Data types

```kotlin
sealed interface LoungeCommand {
    data class OpenVideo(val videoId: String, val playlistId: String?, val index: Int, val startMs: Long) : LoungeCommand
    data class UpdatePlaylist(val playlistId: String?) : LoungeCommand
    data class Seek(val ms: Long) : LoungeCommand
    data class SetVolume(val volume: Int?, val delta: Int?) : LoungeCommand
    data class Dpad(val key: String) : LoungeCommand           // UP DOWN LEFT RIGHT ENTER BACK
    data class Voice(val started: Boolean) : LoungeCommand
    data class Subtitles(val videoId: String?, val languageCode: String?) : LoungeCommand
    data class Connected(val deviceId: String?, val name: String?) : LoungeCommand
    data class Disconnected(val deviceId: String?, val name: String?) : LoungeCommand
    object Play : LoungeCommand; object Pause : LoungeCommand
    object Next : LoungeCommand; object Previous : LoungeCommand
    object Stop : LoungeCommand; object GetNowPlaying : LoungeCommand
}

interface LoungeStore {                       // back this with SharedPreferences/DataStore
    var screenId: String?
    var deviceId: String?                     // generate UUID.randomUUID() on first use
}
```

## C.2 Protocol client

```kotlin
class LoungeClient(
    private val store: LoungeStore,
    private val screenName: String,                       // e.g. "Living Room TV (MyApp)"
    private val userAgent: String,                        // see note below
    baseHttp: OkHttpClient = OkHttpClient(),
) {
    private companion object {
        const val BASE = "https://www.youtube.com/api/lounge"
        const val APP = "lb-v4"
        const val BIND_QS = "device=LOUNGE_SCREEN&theme=cl&capabilities=dsp%2Cmic%2Cdpa" +
            "&mdxVersion=2&VER=8&v=2&t=1&app=$APP&AID=42&zx=xxxxxxxxxxxx"
        const val TOKEN_TTL_MS = 30 * 60 * 1000L
    }

    // API calls get UA + Referer (as SmartTube does); the stream uses a bare client (as SmartTube does).
    private val api = baseHttp.newBuilder().addInterceptor { c ->
        c.proceed(c.request().newBuilder()
            .header("User-Agent", userAgent)
            .header("Referer", "https://www.youtube.com/tv").build())
    }.build()
    private val streamHttp = baseHttp.newBuilder().readTimeout(60, TimeUnit.SECONDS).build()

    @Volatile private var token: String? = null
    @Volatile private var tokenAt = 0L
    @Volatile private var sid: String? = null
    @Volatile private var gsid: String? = null
    @Volatile private var ctt: String? = null
    @Volatile private var listId: String? = null
    @Volatile private var curIndex: String? = null
    private val ofs = AtomicInteger(0)

    // ---- identity -----------------------------------------------------------
    private fun deviceId(): String = store.deviceId ?: UUID.randomUUID().toString().also { store.deviceId = it }

    private fun ensureToken() {
        if (token != null && System.currentTimeMillis() - tokenAt < TOKEN_TTL_MS) return
        var screen = store.screenId
        if (screen == null) {
            screen = get("$BASE/pairing/generate_screen_id").trim()      // bare string
            store.screenId = screen
        }
        val body = post("$BASE/pairing/get_lounge_token_batch", form("screen_ids" to screen))
        token = JSONObject(body).getJSONArray("screens").getJSONObject(0).getString("loungeToken")
        tokenAt = System.currentTimeMillis()
    }

    /** Show this to the user, grouped in threes. Forces a session restart afterwards, like SmartTube. */
    fun fetchPairingCode(): String {
        ensureToken()
        val body = post("$BASE/pairing/get_pairing_code?ctx=pair", form(
            "lounge_token" to token!!, "screen_id" to store.screenId!!,
            "screen_name" to screenName, "access_type" to "permanent",
            "app" to APP, "device_id" to deviceId(), "qr" to "1"))
        token = null                                                     // triggers rebind
        // Pinned SmartTube parses JSON {"code":"…"}; newer upstream sees plain digits. Accept both.
        val digits = Regex("\"code\"\\s*:\\s*\"?(\\d+)").find(body)?.groupValues?.get(1)
            ?: Regex("^\\s*(\\d+)\\s*$").find(body)?.groupValues?.get(1)
            ?: error("Unexpected pairing response")
        return digits.chunked(3).joinToString(" ")
    }

    fun resetIdentity() { store.screenId = null; store.deviceId = null; token = null }

    // ---- session loop -------------------------------------------------------
    /** Cold flow; collect on Dispatchers.IO. Cancelling the collector stops the loop. */
    fun commands(): Flow<LoungeCommand> = callbackFlow {
        while (isActive) {
            try {
                ensureToken()
                if (openSession()) streamInto(this)        // returns when the stream ends or token is nulled
            } catch (e: CancellationException) { throw e }
              catch (e: Exception) { /* log; keep going */ }
            delay(3_000)                                   // never hammer the endpoint
        }
        awaitClose()
    }.flowOn(Dispatchers.IO)

    private fun bindUrl(rid: String, extra: Map<String, String?> = emptyMap()): HttpUrl =
        "$BASE/bc/bind?$BIND_QS&RID=$rid".toHttpUrl().newBuilder().apply {   // builder percent-encodes values
            addQueryParameter("name", screenName)
            addQueryParameter("id", deviceId())
            addQueryParameter("loungeIdToken", token)
            extra.forEach { (k, v) -> if (v != null) addQueryParameter(k, v) }
        }.build()

    private fun openSession(): Boolean {
        val resp = post(bindUrl("1337").toString(), form("count" to "0"))
        val items = parseFrame(resp)
        if (items.isEmpty()) { token = null; return false }          // expired token / too frequent
        for ((_, name, payload) in items) when (name) {
            "c" -> sid = payload as? String
            "S" -> gsid = payload as? String
        }
        return sid != null && gsid != null
    }

    private suspend fun streamInto(out: ProducerScope<LoungeCommand>) {
        val url = bindUrl("rpc", mapOf("SID" to sid, "gsessionid" to gsid, "CI" to "0"))
        streamHttp.newCall(Request.Builder().url(url).build()).execute().use { r ->
            val reader = r.body!!.charStream().buffered()
            val buf = StringBuilder()
            while (out.isActive) {
                val line = reader.readLine() ?: break
                if (token == null) break                              // restart signal
                buf.append(line).append('\n')
                if (line == "]") {
                    val items = parseFrame(buf.toString())
                    items.forEach(::remember)
                    items.mapNotNull(::toCommand).forEach { out.send(it) }
                    buf.setLength(0)
                }
            }
        }
    }

    // ---- parsing ------------------------------------------------------------
    private data class Item(val index: Int, val name: String, val payload: Any?)

    /** Frame = optional length line, then a JSON array of [index,[name,payload?]]. */
    private fun parseFrame(raw: String): List<Item> {
        val json = raw.lines().dropWhile { it.isBlank() || it.trim().all(Char::isDigit) }
            .joinToString("\n").trim()
        if (json.isEmpty()) return emptyList()
        val arr = JSONArray(json)
        return (0 until arr.length()).map { i ->
            val e = arr.getJSONArray(i); val cmd = e.getJSONArray(1)
            Item(e.getInt(0), cmd.getString(0), if (cmd.length() > 1) cmd.get(1) else null)
        }
    }

    private fun remember(i: Item) {                                   // echoed back in nowPlaying
        (i.payload as? JSONObject)?.let { p ->
            p.optString("ctt").takeIf { it.isNotEmpty() }?.let { ctt = it }
            p.optString("listId").takeIf { it.isNotEmpty() }?.let { listId = it }
            p.optString("currentIndex").takeIf { it.isNotEmpty() }?.let { curIndex = it }
        }
    }

    private fun toCommand(i: Item): LoungeCommand? {
        val p = i.payload as? JSONObject
        fun ms(s: String?) = ((s?.toDoubleOrNull() ?: 0.0) * 1000).toLong()
        return when (i.name) {
            "setPlaylist" -> p?.let { LoungeCommand.OpenVideo(it.optString("videoId"), it.optString("listId").ifEmpty { null },
                                it.optString("currentIndex").toIntOrNull() ?: 0, ms(it.optString("currentTime"))) }
            "updatePlaylist" -> LoungeCommand.UpdatePlaylist(p?.optString("listId")?.ifEmpty { null })
            "seekTo" -> LoungeCommand.Seek(ms(p?.optString("newTime")))
            "setVolume" -> LoungeCommand.SetVolume(p?.optString("volume")?.toIntOrNull(), p?.optString("delta")?.toIntOrNull())
            "play" -> LoungeCommand.Play;   "pause" -> LoungeCommand.Pause
            "next" -> LoungeCommand.Next;   "previous" -> LoungeCommand.Previous
            "stopVideo" -> LoungeCommand.Stop; "getNowPlaying" -> LoungeCommand.GetNowPlaying
            "dpadCommand" -> p?.optString("key")?.let { LoungeCommand.Dpad(it) }
            "voiceCommand" -> LoungeCommand.Voice(p?.optString("status") == "INITIATED")
            "setSubtitlesTrack" -> LoungeCommand.Subtitles(p?.optString("videoId"), p?.optString("languageCode"))
            "remoteConnected" -> LoungeCommand.Connected(p?.optString("id"), p?.optString("name"))
            "remoteDisconnected" -> LoungeCommand.Disconnected(p?.optString("id"), p?.optString("name"))
            else -> null                                              // c, S, noop, loungeStatus …
        }
    }

    // ---- outbound state -----------------------------------------------------
    fun postNowPlaying(videoId: String?, posMs: Long, durMs: Long) {
        post(listOf(base(posMs, durMs, "nowPlaying") + mapOf(
            "req0_state" to "3", "req0_videoId" to videoId, "req0_ctt" to ctt,
            "req0_listId" to listId, "req0_currentIndex" to curIndex)))
        // The caller then calls postState(...) with the real playing flag, as SmartTube's postStartPlaying does.
    }

    fun postState(posMs: Long, durMs: Long, playing: Boolean) {
        val pos = if (posMs < 0) kotlin.math.abs(posMs) else posMs              // live-stream fix
        if (durMs > 0 && pos <= durMs)
            post(listOf(base(pos, durMs, "onStateChange") + mapOf(
                "req0_state" to if (playing) "1" else "2", "req0_cpn" to "foo")))
    }

    fun postVolume(v: Int) { if (v != -1)
        post(listOf(base(-1, -1, "onVolumeChanged") + mapOf("req0_volume" to "$v", "req0_muted" to "false"))) }

    private fun base(posMs: Long, durMs: Long, name: String): Map<String, String?> = buildMap {
        put("count", "1"); put("ofs", ofs.getAndIncrement().toString()); put("req0__sc", name)
        if (posMs >= 0) put("req0_currentTime", (posMs / 1000f).toString())
        if (durMs > 0) { put("req0_duration", (durMs / 1000f).toString()); put("req0_seekableEndTime", (durMs / 1000f).toString()) }
        put("req0_loadedTime", "0"); put("req0_seekableStartTime", "0")
    }

    private fun post(cmds: List<Map<String, String?>>) {
        val s = sid; val g = gsid; if (s == null || g == null || token == null) return
        val url = bindUrl("1337", mapOf("SID" to s, "gsessionid" to g))
        val fb = FormBody.Builder().also { b -> cmds.single().forEach { (k, v) -> if (v != null) b.add(k, v) } }.build()
        api.newCall(Request.Builder().url(url).post(fb).build()).execute().close()
    }

    // ---- tiny HTTP helpers --------------------------------------------------
    private fun form(vararg p: Pair<String, String>) = FormBody.Builder().apply { p.forEach { add(it.first, it.second) } }.build()
    private fun get(url: String) = api.newCall(Request.Builder().url(url).build()).execute().use { it.body!!.string() }
    private fun post(url: String, body: RequestBody) =
        api.newCall(Request.Builder().url(url).post(body).build()).execute().use { it.body!!.string() }
}
```

Notes on the code:

- The `CI=0` stream parameter: SmartTube's stream URL constant already includes `&RID=rpc&CI=0`. In the sketch above `bindUrl("rpc", …)` adds `RID=rpc` and the extra map adds `CI=0`, which produces the same query. Check the final URL when you test.
- `postNowPlaying` sends only `nowPlaying`. SmartTube's `postStartPlaying` sends `onStateChange` right after it; `RemoteBridge.reportNowPlaying` below does the same with the real `isPlaying` value.
- `User-Agent`: use the Fire TV/Cobalt string from `MediaServiceCore .../googlecommon/common/helpers/DefaultHeaders.kt` (`USER_AGENT_FIRE_TV`), which SmartTube sends on API calls.
- The sketch does **not** send any Google account credentials. SmartTube's Retrofit stack may attach them for signed-in users; you almost certainly shouldn't.
- `parseFrame` skips pure-digit lines as the length prefix. I inferred the frame layout from the parser and the `isLastLine` heuristic. Verify it against a captured response.
- Unlike SmartTube, this parses and ignores `noop` frames instead of letting them accumulate into the next frame. If you see odd behaviour, restore SmartTube's heuristic (skip the flush when the buffer ends with `"noop"]\n]\n`).
- `ProducerScope.send` is a suspending call, and `streamInto` is `suspend` but calls blocking `readLine()`. Keep it on `Dispatchers.IO` (the `flowOn` does). Cancelling the collector will not interrupt a blocked `readLine()` until the 60 s timeout or data arrives; close the `Response` from a `invokeOnCancellation` handler if you need prompt cancellation.

## C.3 The bridge to your player (port of `RemoteController`)

```kotlin
class RemoteBridge(
    private val client: LoungeClient,
    private val player: RemotePlayer,
    private val audio: AudioManager,
    private val prefs: RemotePrefs,                    // enabled, connectedBefore, lastVideoId
    private val scope: CoroutineScope,
) {
    private var job: Job? = null
    private var connected = false
    private var pendingSeekMs = 0L
    private var lastSelfVolumeChange = 0L

    fun start() {                                     // call from the foreground service
        if (job?.isActive == true) return
        job = scope.launch {
            delay(10_000)                             // SmartTube waits 10 s after app start
            client.commands().collect(::handle)
        }
    }
    fun stop() { job?.cancel(); job = null }

    private fun handle(cmd: LoungeCommand) {
        when (cmd) {
            LoungeCommand.Stop, is LoungeCommand.Disconnected -> connected = false
            else -> connected = true                  // same rule as SmartTube (minus IDLE/UPDATE_PLAYLIST)
        }
        when (cmd) {
            is LoungeCommand.OpenVideo -> {
                player.bringToForeground()
                pendingSeekMs = cmd.startMs
                if (player.currentVideoId == cmd.videoId) {        // dedupe: same video already playing
                    if (pendingSeekMs > 0) { player.seekTo(pendingSeekMs); pendingSeekMs = 0 }
                    reportNowPlaying()
                } else player.open(cmd.videoId, cmd.playlistId, cmd.index, cmd.startMs)
            }
            LoungeCommand.Play  -> { player.bringToForeground(); player.play();  reportState() }
            LoungeCommand.Pause -> { player.bringToForeground(); player.pause(); reportState() }
            is LoungeCommand.Seek -> { player.seekTo(cmd.ms); reportState() }
            LoungeCommand.Next -> player.next()
            LoungeCommand.Previous -> player.previous()
            LoungeCommand.Stop -> player.stop()
            LoungeCommand.GetNowPlaying -> reportNowPlaying()
            is LoungeCommand.SetVolume -> {
                val target = cmd.delta?.let { audio.pct() + it } ?: cmd.volume ?: return
                audio.setPct(target); lastSelfVolumeChange = System.currentTimeMillis()
                scope.launch(Dispatchers.IO) { client.postVolume(audio.pct()) }
            }
            is LoungeCommand.Dpad -> player.sendKey(cmd.key)
            is LoungeCommand.Connected -> prefs.connectedBefore = true      // + register volume observer
            is LoungeCommand.Disconnected -> prefs.connectedBefore = false  // + optionally finish the app
            else -> Unit
        }
    }

    // Call these from your player's listener callbacks:
    fun onVideoLoaded() { if (pendingSeekMs > 0) { player.seekTo(pendingSeekMs); pendingSeekMs = 0 }; reportNowPlaying() }
    fun onPlayStateChanged() = reportState()
    fun onPlayerReleased() = reportState(forcePaused = true)

    private fun reportNowPlaying() = io {
        if (!allowed()) return@io
        client.postNowPlaying(player.currentVideoId, player.positionMs, player.durationMs)
        client.postState(player.positionMs, player.durationMs, player.isPlaying)
    }
    private fun reportState(forcePaused: Boolean = false) = io {
        if (allowed()) client.postState(player.positionMs, player.durationMs, player.isPlaying && !forcePaused)
    }
    private fun allowed() = prefs.enabled && (connected || prefs.connectedBefore)

    private var inflight: Job? = null
    private fun io(block: () -> Unit) { inflight?.cancel(); inflight = scope.launch(Dispatchers.IO) { block() } } // latest wins
}
```

`io { }` mirrors SmartTube's "dispose the previous post before sending a new one". A system-volume `ContentObserver` should call `client.postVolume(...)` unless `System.currentTimeMillis() - lastSelfVolumeChange < 1000` (the echo-suppression rule from A.6.2).

## C.4 Android wiring

**Manifest** (modelled on SmartTube's `common/src/main/AndroidManifest.xml`):

```xml
<uses-permission android:name="android.permission.INTERNET"/>
<uses-permission android:name="android.permission.FOREGROUND_SERVICE"/>
<uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED"/>
<uses-permission android:name="android.permission.SYSTEM_ALERT_WINDOW"/>   <!-- Android 10+ background start -->

<service android:name=".remote.RemoteControlService" android:enabled="true"/>
<receiver android:name=".remote.BootReceiver" android:exported="true">
  <intent-filter>
    <action android:name="android.intent.action.BOOT_COMPLETED"/>
    <action android:name="android.intent.action.LOCKED_BOOT_COMPLETED"/>
    <action android:name="android.intent.action.QUICKBOOT_POWERON"/>
    <action android:name="com.htc.intent.action.QUICKBOOT_POWERON"/>
  </intent-filter>
</receiver>
```

On modern Android (14+), foreground services also need a declared `foregroundServiceType`, and the app must satisfy the platform's restrictions on starting foreground services from the background. SmartTube's code has this commented out (`FOREGROUND_SERVICE_DATA_SYNC`), so it does not show the current best practice. Check the platform docs for your target SDK.

**Service:**

```kotlin
class RemoteControlService : Service() {
    override fun onBind(i: Intent?) = null
    override fun onCreate() { super.onCreate(); startForeground(ID, buildNotification()) }
    override fun onStartCommand(i: Intent?, f: Int, s: Int): Int {
        AppGraph.remoteBridge(this).start()       // same trick as PlaybackPresenter.instance(): force the listener to exist
        return START_STICKY
    }
}
fun updateRemoteService(ctx: Context, enabled: Boolean) {          // port of Utils.updateRemoteControlService
    val i = Intent(ctx, RemoteControlService::class.java)
    if (enabled) ContextCompat.startForegroundService(ctx, i) else ctx.stopService(i)
}
```

`BootReceiver.onReceive` calls `updateRemoteService(ctx, prefs.enabled)`.

**Pairing screen:** a `ViewModel` calls `withContext(Dispatchers.IO) { client.fetchPairingCode() }` and shows the digits in very large text, plus a short instruction ("In the YouTube app: Settings → Watch on TV → Link with TV code"). Show a retry button on failure. The screen needs no success callback: the listener is already running and will receive `remoteConnected`. (If you want the screen to close automatically, observe `Connected` from the same bridge.)

**Settings:** an on/off switch (writes `prefs.enabled`, calls `updateRemoteService`), "Add device" (enables, requests overlay permission if missing, opens the pairing screen) and "Remove all devices" (`client.resetIdentity()`, disable, stop service).

---

# Part D — Build order and test plan

1. **Protocol only, no UI.** Write a JVM `main` that runs `ensureToken` → `fetchPairingCode` → prints the code. Pair a real phone. Confirm the phone accepts the code.
2. **Log the stream.** Open the session and print raw frames while you press things on the phone. Confirm the framing assumptions (length line, `]` terminator, noop shape) and compare them with `parseFrame`.
3. **Receive-only.** Wire `commands()` to your player. Cast a video from the phone. Check play/pause/seek/next.
4. **Send state.** Add `nowPlaying` and `onStateChange`. The phone's mini-player should show the title, progress and play/pause state. If it shows a spinner, the posts are not being accepted: check `SID`/`gsessionid`, the `ofs` counter, and field names.
5. **Volume, D-pad, voice** as needed.
6. **Lifecycle.** Foreground service, boot receiver, overlay permission. Test: reboot the TV and cast without opening the app; leave it idle for hours; toggle Wi-Fi.
7. **Resilience.** Airplane-mode toggles, token expiry (leave it for over 30 min), "Remove all devices" then re-pair.

**What to watch for while testing:** the phone may list the TV under `screen_name`, so make it something recognisable. Pairing is bound to `screenId`, so wiping it orphans all phones. Rate-limit your reconnect loop.

---

# Part E — Risks and caveats

- **Unofficial, undocumented, and it has changed.** The library moved to `screenIdSecret` and a plain-text pairing response after the commit SmartTube pins (see the first report, §10). Parse defensively and expect to maintain this. If the secret is now required, you will need the newer flow: `generate_screen_id?enable_screen_id_secret_generation=true`, then send `screenIdSecret` and `enforce_screen_id_secret_validation=true` on the pairing, bind and stream calls. I read that code but did not test it.
- **Terms of service.** Impersonating a TV client with another vendor's user agent against an undocumented Google API may violate YouTube's terms. Decide whether that risk is acceptable for your app.
- **Credentials.** `screenId`, `screenIdSecret` (newer flow) and `loungeToken` let anyone act as your screen. Keep them in private storage and out of logs. SmartTube's debug logging prints full command payloads.
- **No LAN discovery here.** This yields the "enter a TV code" path only. The cast icon discovering the TV needs DIAL/SSDP, which neither SmartTube nor this guide implements (see the first report, §9).
- **Verification status.** Part A is read from source. Part C is new, uncompiled and unrun.
