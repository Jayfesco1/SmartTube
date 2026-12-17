# Technical Report: How YouTube Mobile Apps Connect to SmartTube ("Link with TV code")

**Scope:** How the YouTube phone/tablet app connects to SmartTube and remote-controls it, and how to implement the TV (receiver) side.
**Repos analysed:**
- `SmartTube` @ `03d294a` (app-side: UI, service, player integration)
- `MediaServiceCore` @ `9d00edb` — the commit SmartTube pins as a submodule (protocol-side: the `lounge` package). The submodule is empty in this checkout, so I fetched this exact commit from GitHub.

**Status of claims:** Everything marked *(code)* is read directly from the source. Everything marked *(inferred)* is my interpretation of the behaviour from the client code. The Lounge protocol is undocumented and reverse-engineered. I did **not** run any of it against live YouTube servers.

---

## 1. Executive summary

YouTube's "Watch on TV" feature is built on YouTube's **Lounge API** (also called *MDX*, Multi-Device eXperience), under `https://www.youtube.com/api/lounge/…`. SmartTube acts as a **Lounge *screen*** (a receiver), and the YouTube phone app acts as a **Lounge *remote*** (a sender).

The connection has three stages:

1. **Register a screen.** The TV asks YouTube for a persistent `screen_id`, then exchanges it for a short-lived `lounge_token`.
2. **Show a pairing code.** The TV requests a 12-digit pairing code bound to its screen. The user types it into the phone app (*Settings → Watch on TV → Link with TV code*). The phone resolves the code to the screen on YouTube's servers.
3. **Open a session and listen.** The TV opens a long-lived HTTP "bind" session and long-polls it. The phone's commands (play, pause, seek, cast a video, D-pad, volume, voice) arrive as a stream of JSON arrays. The TV posts its own playback state back over the same session so the phone's UI stays in sync.

**There is no direct phone-to-TV network connection.** Both devices talk only to YouTube's servers, so pairing works across subnets and VPNs. The TV needs outbound HTTPS and no open ports.

SmartTube implements **only the manual-code path**. It has no LAN auto-discovery (SSDP/DIAL), which is why the cast icon in the phone app does not find it by itself. See §9.

---

## 2. Architecture

```
┌──────────────────────┐        HTTPS         ┌──────────────────────┐        HTTPS         ┌─────────────────────┐
│ YouTube phone app    │ ───────────────────▶ │ youtube.com          │ ◀─────────────────── │ SmartTube (TV)      │
│ (Lounge "remote")    │ ◀─────────────────── │ /api/lounge/*        │ ───────────────────▶ │ (Lounge "screen")   │
└──────────────────────┘  commands / state    └──────────────────────┘  long-poll + POSTs   └─────────────────────┘
```

### 2.1 SmartTube layers

| Layer | Class | Role |
|---|---|---|
| UI – settings | `RemoteControlSettingsPresenter` | Device-link switch, **Add device** button, **Remove all devices**, misc options |
| UI – pairing screen | `AddDevicePresenter` + `AddDeviceFragment` (`smarttubetv/.../adddevice/`) | Fetches and displays the pairing code |
| Persistence | `RemoteControlData` | Prefs key `device_link_data`: enabled flag, finish-on-disconnect, remote-history-disabled, last video, connected-before |
| Keep-alive | `RemoteControlService` (foreground service), `RemoteControlReceiver` (boot), `RemoteControlWorker` | Keep the process alive so the TV can be woken by the phone |
| Command handling | `RemoteController` (`common/.../playback/controllers/`) | Subscribes to commands, drives the player, posts state back |
| Service interface | `RemoteControlService` interface (MediaServiceCore `mediaserviceinterfaces`) | Protocol-agnostic API the app codes against |
| Adapter | `YouTubeRemoteControlService` | Rx wrapper over `LoungeService` |
| **Protocol** | `LoungeService`, `BindParams`, `CommandParams`, `BindManager`, `InfoManager`, `CommandManager` + models | The actual Lounge implementation |

---

## 3. The connection flow, step by step

*(code)* unless noted. References are to MediaServiceCore @ `9d00edb`, under `youtubeapi/src/main/java/com/liskovsoft/youtubeapi/lounge/`.

### Sequence

```
TV (SmartTube)                          YouTube servers                        Phone (YouTube app)
──────────────                          ───────────────                        ───────────────────
1. GET  generate_screen_id        ───▶  screen_id
2. POST get_lounge_token_batch    ───▶  loungeToken (valid ~30 min client-side)
3. POST get_pairing_code?ctx=pair ───▶  { "code": "123456789012" }
   show "123 456 789 012"
                                                                       user types the code
                                                                 ◀───  phone resolves code → screen
4. POST bc/bind  (count=0)        ───▶  chunk: ["c", SID], ["S", gsessionid] …
5. GET  bc/bind?RID=rpc&CI=0      ═══▶  (held open; streamed chunks)
                                  ◀═══  remoteConnected {name, id}
                                  ◀═══  getNowPlaying
6. POST bc/bind (nowPlaying)      ───▶
                                  ◀═══  setPlaylist {videoId, listId, currentIndex, currentTime}
   (SmartTube opens the video)
7. POST bc/bind (onStateChange)   ───▶  (phone UI updates)
                                  ◀═══  pause / seekTo / setVolume / dpadCommand …
```

### Step 1 — Create a screen id (once per install)

`GET https://www.youtube.com/api/lounge/pairing/generate_screen_id`  (`BindManager.createScreenId`)

The response is a bare string (parsed with the `.*` regex) and is persisted via `MediaServiceData.setScreenId`. It is the **permanent identity of this TV**. `LoungeService.getTokenInfo()` only creates one if none is stored.

A random `deviceId` (`UUID.randomUUID()`) is generated and persisted the same way (`MediaServiceData.getDeviceId`).

### Step 2 — Exchange the screen id for a lounge token

`POST https://www.youtube.com/api/lounge/pairing/get_lounge_token_batch`, form body `screen_ids=<screenId>`  (`InfoManager.getTokenInfo`)

Response (JSON, read with `$.screens[*].screenId` / `.loungeToken`): the first element's `loungeToken` is kept.

The token has a server-side lifetime. The client refreshes it after `TOKEN_ACTIVE_TIME_MS = 30 min` (a client-chosen constant) and also whenever a bind attempt fails.

### Step 3 — Request a pairing code

`POST https://www.youtube.com/api/lounge/pairing/get_pairing_code?ctx=pair` (`InfoManager.getPairingCodeV2`)

Form fields:

| Field | Value in SmartTube |
|---|---|
| `lounge_token` | token from step 2 |
| `screen_id` | screen id from step 1 |
| `screen_name` | `"<user device name> (<app label>)"`, e.g. `Living Room TV (SmartTube)` — this is what the phone shows in its device list |
| `access_type` | `permanent` |
| `app` | `lb-v4` |
| `device_id` | the persisted UUID |
| `qr` | `1` |

Response (JSON at this commit): `{"code": "123456789012"}`, read via `$.code`. SmartTube inserts a space every 3 digits for display (`ServiceHelper.insertSeparator(code, " ", 3)`). The code comment says `XXX-XXX-XXX-XXX` but the separator is a space.

After fetching the code, `LoungeService` sets `mLoungeToken = null`. This is deliberate: it makes the listening loop notice the change and **re-open the session**, so the new pairing is picked up.

**What the user sees:** `AddDeviceFragment` shows the code as the title of a Leanback guided-step screen. The description string says to enter it in the phone app under *Settings → Watch on TV* (English string `add_device_view_description`).

### Step 4 — Open a session (the "bind")

`POST https://www.youtube.com/api/lounge/bc/bind?<base params>&RID=1337&name=…&id=…&loungeIdToken=…`, form body `count=0`  (`CommandManager.getSessionData`)

Constant base query parameters (`BindParams`):

```
device=LOUNGE_SCREEN  theme=cl  capabilities=dsp,mic,dpa  mdxVersion=2
VER=8  v=2  t=1  app=lb-v4  AID=42  zx=xxxxxxxxxxxx
```

The `capabilities` value is `dsp,mic,dpa`. From the command set SmartTube handles, I infer these mean on-screen display/subtitles, microphone/voice, and D-pad. (inferred)

The response is a framed chunk of the form `<length>\n[[0,["c","<SID>", …]],[1,["S","<gsessionid>"]], …]`. `JsonPathSkipTypeAdapter` drops the first (length) line and parses the rest as JSON. The two values SmartTube extracts:

- command `"c"` → **SID**, the session id
- command `"S"` → **gsessionid**

If this response is empty, SmartTube assumes the token is expired (or that it is requesting too often), nulls the token, and retries after 3 s.

### Step 5 — Long-poll for commands

`GET https://www.youtube.com/api/lounge/bc/bind?<base params>&RID=rpc&CI=0&name=…&id=…&loungeIdToken=…&SID=…&gsessionid=…`

- Uses a dedicated `OkHttpClient` with a **60 s read timeout**. Silence for a minute is treated as a hung connection.
- The response is read **line by line, never closed by the server** under normal operation.
- A chunk is complete when a line equals `]`. Chunks that end in a `"noop"` keep-alive are **not** flushed, so they accumulate and are parsed together with the next real chunk *(inferred from the `isLastLine` heuristic)*. This is a quirk to know about, not something to rely on.
- On `SocketTimeoutException` or EOF the outer loop (`startListening`) sleeps 3 s and **re-binds from step 4**. This is expected, since the stream is routinely dropped.
- `InterruptedException` / `InterruptedIOException` / `NullPointerException` stop the loop. Any other exception is logged and the loop continues.

### Step 6 — Phone connects; commands flow in

Each chunk is a JSON array of `[index, [commandName, params…]]`.

| Lounge command | Params (JSON object at `$[1][1]`) | Mapped to | SmartTube behaviour (`RemoteController.processCommand`) |
|---|---|---|---|
| `remoteConnected` | `{id, name, pairingType}` | `TYPE_CONNECTED` | Registers a volume observer; sets `connectedBefore=true` |
| `remoteDisconnected` | same | `TYPE_DISCONNECTED` | Optionally closes the app (*finish on disconnect*); clears `connectedBefore` |
| `getNowPlaying` | — | `TYPE_GET_STATE` | Brings the app forward and posts `nowPlaying` |
| `setPlaylist` | `videoId, listId, currentIndex, currentTime, ctt` | `TYPE_OPEN_VIDEO` | Opens the video at `currentTime` (seconds→ms) |
| `updatePlaylist` | `listId` | `TYPE_UPDATE_PLAYLIST` | Reloads the remote queue if one is playing |
| `play` / `pause` | — | `TYPE_PLAY` / `TYPE_PAUSE` | Sets play-when-ready, echoes state back |
| `next` / `previous` | — | `TYPE_NEXT` / `TYPE_PREVIOUS` | `loadNext()` / `loadPrevious()` |
| `seekTo` | `newTime` (seconds) | `TYPE_SEEK` | Seeks, echoes state |
| `setVolume` | `volume` (0–100) **or** `delta` | `TYPE_VOLUME` | Absolute volume, or current ± delta; echoes `onVolumeChanged` |
| `stopVideo` | — | `TYPE_STOP` | Closes the player |
| `dpadCommand` | `key`: `UP/DOWN/LEFT/RIGHT/ENTER/BACK` | `TYPE_DPAD` | Injects a key event; LEFT/RIGHT simulate a long press (500 ms) for fast seek |
| `voiceCommand` | `status`: `INITIATED` / `CANCELED` | `TYPE_VOICE` | Starts or cancels voice search |
| `setSubtitlesTrack` | `videoId, languageCode` | `TYPE_SUBTITLES` | Opens the video and selects the matching subtitle track |
| `loungeStatus`, `noop` | — | `TYPE_IDLE` / ignored | Keep-alive / status; no player action |

`LoungeService.updateData` remembers the latest `ctt`, `listId` and `currentIndex` from incoming commands. They are **echoed back** in the next `nowPlaying` message, which is how the phone keeps its queue in sync.

### Step 7 — Report state back to the phone

All outbound messages are `POST …/bc/bind` with `SID` and `gsessionid` query parameters and a form body (`CommandParams`). Every message carries:

```
count=1                 (number of commands in this POST)
ofs=<n>                 (a monotonically increasing counter, sOfsCounter++)
req0__sc=<commandName>
req0_<field>=<value>
```

Times are sent in **seconds** as floats (`positionMs / 1000f`).

| Command | Fields | When SmartTube sends it |
|---|---|---|
| `nowPlaying` | `videoId`, `state=3`, `currentTime`, `duration`, `loadedTime=0`, `seekableStartTime=0`, `seekableEndTime`, `ctt`, `listId`, `currentIndex` | On `getNowPlaying`, when a video finishes loading, or when the same video is re-opened. Immediately followed by `onStateChange`. |
| `onStateChange` | `state` (SmartTube sends 1 = playing or 2 = paused; 3 = idle appears only inside `nowPlaying`), `currentTime`, `duration`, `cpn=foo`, plus the same loaded/seekable fields | On play, pause, seek, end of playback, player release |
| `onVolumeChanged` | `volume` (0–100), `muted=false` | On a `setVolume` command and when the system volume changes |
| `onHasPreviousNextChanged` | `hasPrevious`, `hasNext` | Defined, but the sending method is private and unused at this commit |

Notes:
- `onStateChange` is **only sent when `duration > 0` and `position <= duration`**. Live streams (negative position) use `abs(position)`.
- SmartTube cancels any in-flight post of the same kind before sending a new one (`RxHelper.disposeActions`), so only the newest state is sent.
- State posting is **disabled** unless device link is enabled, the phone has connected before, and the player is not an embed (`RemoteController.isRemoteDisabled`).

### Step 8 — Disconnect / reset

*Remove all devices* calls `resetData()`, which clears the persisted `screenId` and `deviceId` and nulls the token. The next start creates a brand-new screen identity, so every phone that had paired with the old one is orphaned.

---

## 4. Android lifecycle and keep-alive (how the TV stays reachable)

The phone can only start playback on a TV that is **already listening**. SmartTube's approach:

1. `RemoteControlData.isDeviceLinkEnabled()` is the master switch (persisted).
2. `Utils.updateRemoteControlService()` starts or stops `RemoteControlService`, a **foreground service** with a notification (`startForeground`). It is declared in `common/src/main/AndroidManifest.xml`. Its `onStartCommand` instantiates `PlaybackPresenter`, which constructs `RemoteController`, which subscribes to the command stream. It returns `START_STICKY`.
3. `RemoteControlReceiver` listens for `BOOT_COMPLETED` / `QUICKBOOT_POWERON` and restarts the service, so the TV is reachable after a reboot.
4. `RemoteController.startListening()` waits **10 s** (`APP_INIT_DELAY_MS`) after app start before subscribing. This avoids doing network work during app startup.
5. When a command arrives while the app is in the background, `ViewManager.movePlayerToForeground()` launches the player. On Android 10+ this needs the **"Draw over other apps" (`SYSTEM_ALERT_WINDOW`) permission**. `RemoteControlSettingsPresenter` prompts for it when the user enables linking or adds a device. A retry is posted 5 s later because the first attempt can fail while the device is waking.

Required manifest permissions (from `common/` and `smarttubetv/` manifests): `INTERNET`, `FOREGROUND_SERVICE`, `RECEIVE_BOOT_COMPLETED`, `SYSTEM_ALERT_WINDOW`. `RECORD_AUDIO` is for voice search.

---

## 5. How to implement the receiver (TV) side

This section is a protocol-level recipe, independent of SmartTube's code layout.

### 5.1 Minimum viable implementation

1. **Persist** `screenId` and `deviceId` (UUID). Create the screen id once.
2. **Fetch a lounge token** (step 2). Cache it with a timestamp. Refresh after about 30 min, or on any failed bind.
3. **Fetch and display the pairing code** (step 3). Show it in a large font, grouped in threes.
4. **Run the session loop** (steps 4–5) on a background thread:
   - POST the bind (`count=0`). Extract `SID` and `gsessionid`.
   - GET the `RID=rpc` stream with a 60 s read timeout. Parse chunks. Dispatch commands.
   - On any end of stream, wait about 3 s and go back to the bind.
5. **Handle commands** at minimum: `setPlaylist`, `play`, `pause`, `seekTo`, `getNowPlaying`, `stopVideo`, `remoteConnected`, `remoteDisconnected`.
6. **Report state** (step 7): `nowPlaying` followed by `onStateChange`. Without these the phone shows a spinner or "connecting".

### 5.2 Reference skeleton

Illustrative Java using OkHttp. It is not copied from SmartTube and has not been run against the live service. Add error handling, backoff and proper JSON parsing in real code.

```java
final class LoungeScreen {
    private static final String BASE = "https://www.youtube.com/api/lounge";
    private static final String BIND_PARAMS =
        "device=LOUNGE_SCREEN&theme=cl&capabilities=dsp%2Cmic%2Cdpa&mdxVersion=2"
      + "&VER=8&v=2&t=1&app=lb-v4&AID=42&zx=xxxxxxxxxxxx";

    private final OkHttpClient http = new OkHttpClient();
    private String screenId, deviceId, loungeToken, sid, gsessionid;
    private final String screenName;          // shown on the phone
    private int ofs = 0;

    // --- steps 1-3 -----------------------------------------------------------
    String generateScreenId() throws IOException {
        return get(BASE + "/pairing/generate_screen_id").trim();
    }

    String fetchLoungeToken() throws IOException {
        String body = post(BASE + "/pairing/get_lounge_token_batch",
                           new FormBody.Builder().add("screen_ids", screenId).build());
        return new JSONObject(body).getJSONArray("screens")
                                   .getJSONObject(0).getString("loungeToken");
    }

    String fetchPairingCode() throws IOException {
        FormBody form = new FormBody.Builder()
            .add("lounge_token", loungeToken).add("screen_id", screenId)
            .add("screen_name", screenName).add("access_type", "permanent")
            .add("app", "lb-v4").add("device_id", deviceId).add("qr", "1").build();
        String code = new JSONObject(post(BASE + "/pairing/get_pairing_code?ctx=pair", form))
                          .getString("code");
        loungeToken = null;               // force a fresh bind, as SmartTube does
        return code.replaceAll("(\\d{3})(?=\\d)", "$1 ");
    }

    // --- step 4: open session ------------------------------------------------
    void openSession() throws IOException {
        HttpUrl url = HttpUrl.parse(BASE + "/bc/bind?" + BIND_PARAMS + "&RID=1337")
            .newBuilder()
            .addQueryParameter("name", screenName)        // let OkHttp percent-encode
            .addQueryParameter("id", deviceId)
            .addQueryParameter("loungeIdToken", loungeToken).build();
        String resp = post(url.toString(), new FormBody.Builder().add("count", "0").build());
        JSONArray chunk = new JSONArray(skipFirstLine(resp));
        for (int i = 0; i < chunk.length(); i++) {
            JSONArray cmd = chunk.getJSONArray(i).getJSONArray(1);
            if ("c".equals(cmd.getString(0))) sid        = cmd.getString(1);
            if ("S".equals(cmd.getString(0))) gsessionid = cmd.getString(1);
        }
    }

    // --- step 5: stream ------------------------------------------------------
    void listen(CommandHandler handler) throws IOException {
        HttpUrl url = HttpUrl.parse(BASE + "/bc/bind?" + BIND_PARAMS + "&RID=rpc&CI=0")
            .newBuilder()
            .addQueryParameter("name", screenName).addQueryParameter("id", deviceId)
            .addQueryParameter("loungeIdToken", loungeToken)
            .addQueryParameter("SID", sid).addQueryParameter("gsessionid", gsessionid).build();
        OkHttpClient streaming = http.newBuilder().readTimeout(60, TimeUnit.SECONDS).build();
        try (Response r = streaming.newCall(new Request.Builder().url(url).build()).execute();
             BufferedReader in = new BufferedReader(r.body().charStream())) {
            StringBuilder buf = new StringBuilder();
            String line;
            while ((line = in.readLine()) != null) {
                buf.append(line).append('\n');
                if (line.equals("]")) {
                    handler.onChunk(skipFirstLine(buf.toString()));  // JSON array of commands
                    buf.setLength(0);
                }
            }
        }
        // stream ended → caller sleeps ~3s, then re-runs openSession() + listen()
    }

    // --- step 7: outbound state ---------------------------------------------
    void postStateChange(long posMs, long durMs, int state /*1 play,2 pause,3 idle*/) throws IOException {
        Map<String,String> f = new HashMap<>();
        f.put("count", "1");            f.put("ofs", String.valueOf(ofs++));
        f.put("req0__sc", "onStateChange");
        f.put("req0_state", String.valueOf(state));
        f.put("req0_currentTime", String.valueOf(posMs / 1000f));
        f.put("req0_duration",    String.valueOf(durMs / 1000f));
        f.put("req0_seekableEndTime", String.valueOf(durMs / 1000f));
        f.put("req0_seekableStartTime", "0"); f.put("req0_loadedTime", "0");
        f.put("req0_cpn", "foo");
        postBind(f);
    }
    // postBind(): POST BASE/bc/bind?BIND_PARAMS&RID=1337&name&id&loungeIdToken&SID&gsessionid
    //             with the map as a form body.
}
```

### 5.3 Implementation pitfalls (learned from the code)

- **URL-encode the query parameters.** The pinned `BindParams.createBindRpcUrl` builds the stream URL with `String.format`, putting the raw screen name (spaces, parentheses) into the URL. The library's later commits switched to `HttpUrl.Builder`, and the commit message is "query builder fix". Use a URL builder.
- **Reconnects are normal.** Design the loop so that "stream ended" is the common case, not an error. Keep the 3 s pause so you do not hammer the endpoint.
- **Treat an empty bind response as an expired token**, not a fatal error: discard the token and fetch a new one.
- **Don't flood state posts.** Cancel the previous in-flight post before sending a new one, and only send when something changed.
- **Echo back `ctt`, `listId`, `currentIndex`** from incoming `setPlaylist` messages in your `nowPlaying`, or the phone's queue UI will not track.
- **Keep the process alive.** On Android that means a foreground service plus a boot receiver. Without them the OS will kill the listener and the phone will report the TV as unavailable.
- **Connection state is inferred.** SmartTube treats *any* non-idle command as "a remote is connected" (`mConnected = true`). The phone's `id`/`name` come from the `remoteConnected` params.
- **Security.** The `screenId` and `loungeToken` are bearer-style credentials: anyone holding them can act as that screen. Store them in app-private storage and never log them. (SmartTube logs command payloads at debug level, which would include video ids.)

---

## 6. Implementation checklist for adding this to another app

- [ ] Persistent store for `screenId`, `deviceId`
- [ ] Token fetch and 30-min refresh logic
- [ ] Pairing-code UI (large digits; regenerate on demand)
- [ ] Background session loop with reconnect
- [ ] Chunk framing and JSON parsing (skip the length line)
- [ ] Command dispatcher (§3 step 6 table)
- [ ] State reporter: `nowPlaying`, `onStateChange`, `onVolumeChanged`
- [ ] Foreground service, boot receiver, overlay permission on Android 10+
- [ ] "Remove all devices" → wipe `screenId` / `deviceId`
- [ ] Integration test against a real phone (the only reliable test; see §8)

---

## 7. Mapping of SmartTube files → responsibilities (for navigation)

SmartTube (`/home/user/SmartTube`):

| File | Purpose |
|---|---|
| `common/.../presenters/settings/RemoteControlSettingsPresenter.java` | Settings dialog, "Add device", "Remove all devices" |
| `common/.../presenters/AddDevicePresenter.java` | Requests the pairing code, pushes it to the view |
| `smarttubetv/.../ui/adddevice/AddDeviceFragment.java` | Leanback screen that shows the code |
| `common/.../playback/controllers/RemoteController.java` | Command → player mapping; state posting; volume sync |
| `common/.../misc/RemoteControlService.java` | Foreground keep-alive service |
| `common/.../misc/RemoteControlReceiver.java` | Boot-time restart |
| `common/.../prefs/RemoteControlData.java` | Persisted settings |
| `common/.../utils/Utils.java` (`updateRemoteControlService`) | Starts/stops the service |
| `common/src/main/AndroidManifest.xml` | Service, receiver, permissions |

MediaServiceCore @ `9d00edb` (`youtubeapi/.../lounge/`): `LoungeService`, `BindParams`, `CommandParams`, `BindManager`, `InfoManager`, `CommandManager`, `models/**`; adapter at `service/YouTubeRemoteControlService.java`, `service/data/YouTubeCommand.java`.

---

## 8. Caveats, limits, and things I did not verify

- **Undocumented, unofficial API.** All endpoint behaviour here is what the client code does, not a published contract. Google can change it, and has: see §10.
- **Not tested live.** I did not call any YouTube endpoint. Response shapes in §3 come from the model classes and parsers, not captured traffic.
- **HTTP headers.** I did not audit the default headers (such as User-Agent) that `RetrofitHelper` attaches. The library's test sets `DefaultHeaders.APP_USER_AGENT`, so a client may need a plausible UA.
- **Terms of service.** Using an undocumented Google endpoint from a third-party app may conflict with YouTube's terms. Worth considering before shipping anything similar.
- **Phone-side internals are out of scope.** I only describe what the phone does insofar as the TV code reveals it (code resolution happens server-side; the phone then joins the same lounge).

---

## 9. What SmartTube does *not* implement: DIAL / auto-discovery

The official YouTube phone app also finds TVs **automatically** via the cast icon, using **DIAL** (SSDP discovery on the local network, then an HTTP launch request). SmartTube does not do this:

- `smarttubetv/src/main/AndroidManifest.xml` contains a commented-out Amazon `whisperplay` DIAL entry marked *"Not implemented yet"*.
- A repo-wide search found no SSDP, mDNS/NSD, or multicast-lock code in `SmartTube`.

So the **manual TV code** is the only supported route. The DIAL path is only a sketch here, based on the public DIAL specification and not on code in these repos *(inferred / general knowledge)*:

1. TV answers SSDP `M-SEARCH` for `urn:dial-multiscreen-org:service:dial:1` and serves a device description with an `Application-URL`.
2. The phone `POST`s to `<Application-URL>/YouTube` with a body containing `pairingCode=<code>` (plus launch parameters).
3. The TV must register that code with YouTube so the phone's session lands on this screen.

Note that the *newer* MediaServiceCore code (see §10) adds a `registerPairingCode` call for step 3 (`POST /api/lounge/pairing/register_pairing_code`), which suggests upstream is heading in that direction. SmartTube at this commit does not call it.

---

## 10. Upstream drift: MediaServiceCore HEAD vs. the pinned commit

The pinned commit (`9d00edb`, 2025-11-10) differs materially from the library's current default branch (`7fb6662`). If you update the submodule, expect:

| Area | Pinned `9d00edb` (what SmartTube builds against) | Newer HEAD |
|---|---|---|
| Screen id | `generate_screen_id` → plain string | `generate_screen_id?enable_screen_id_secret_generation=true` → returns `screenId` **and** `screenIdSecret` |
| Secret | none | `screenIdSecret` sent on pairing, bind and stream (`enforce_screen_id_secret_validation=true`) |
| Pairing code response | JSON `{"code": …}` | Parsed from plain text (digits only), JSON still accepted. A regression test notes the server answered `text/plain` |
| URL building | `String.format`, no encoding | `HttpUrl.Builder` |
| Outbound state | boolean `isPlaying` | int state (playing / paused / idle) |
| New messages | — | `onSubtitlesTrackChanged`, `onVideoQualityChanged`, `setDiscoveryDeviceId`, multi-command packaging |
| New API | — | `registerPairingCode` (DIAL), `postSubtitleChangeObserve` |

Two implications:
1. **Server behaviour has changed over time** (screen-id secrets, plain-text pairing response). A from-scratch implementation should be written defensively, tolerating both shapes.
2. SmartTube's `RemoteController` calls `postStartPlayingObserve(..., boolean isPlaying)`. That matches the pinned commit and would **not compile** against the newer HEAD without changes (the signature there takes an `int` state).

---

## 11. Suggested next steps (if you want to extend this)

1. **Validate on a real phone.** Pair, then capture the traffic (a debugging proxy on the TV's network) to confirm the framing and field names above against live responses.
2. **Harden URL building** in `BindParams.createBindRpcUrl` (encode the screen name).
3. **Evaluate bumping MediaServiceCore** to pick up `screenIdSecret` support, with the matching `RemoteController` signature changes.
4. **Optional: add DIAL discovery** (SSDP responder + `/apps/YouTube` endpoint + `registerPairingCode`) so the phone's cast icon finds SmartTube without typing a code. That is the largest feature gap against the stock YouTube TV app.
