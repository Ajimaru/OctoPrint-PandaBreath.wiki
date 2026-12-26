# Code Reference

> [!NOTE]
> Generated from the Python docstrings and JSDoc comments at commit [`600ede1`](https://github.com/Ajimaru/OctoPrint-PandaBreath/commit/600ede1e8fef87dee4bb86400f40079a9523a142)
> on every wiki sync. Edit the source code, not this page.

**Python:** [`octoprint_pandabreath`](#octoprint_pandabreath) · [`octoprint_pandabreath.controller`](#octoprint_pandabreathcontroller) · [`octoprint_pandabreath.frame_log`](#octoprint_pandabreathframe_log) · [`octoprint_pandabreath.mqtt_bridge`](#octoprint_pandabreathmqtt_bridge) · [`octoprint_pandabreath.protocol`](#octoprint_pandabreathprotocol)

**JavaScript:** [`octoprint_pandabreath/static/js/pandabreath.js`](#octoprint_pandabreathstaticjspandabreathjs) · [`octoprint_pandabreath/static/js/settings_help.js`](#octoprint_pandabreathstaticjssettings_helpjs)

## Python

### `octoprint_pandabreath`

OctoPrint plugin: direct control of the BIQU Panda Breath chamber heater.

#### class `PandabreathPlugin`

Bases: `octoprint.plugin.StartupPlugin`, `octoprint.plugin.ShutdownPlugin`, `octoprint.plugin.SettingsPlugin`, `octoprint.plugin.AssetPlugin`, `octoprint.plugin.TemplatePlugin`, `octoprint.plugin.SimpleApiPlugin`, `octoprint.plugin.BlueprintPlugin`, `octoprint.plugin.EventHandlerPlugin`

Wire the Panda Breath protocol adapter and chamber controller into OctoPrint.

Hooks into OctoPrint's lifecycle, settings, API, event bus, GCODE-
queuing hook and print-starting hook.

<details>
<summary>Methods (24)</summary>

**`__init__()`**

Initialise plugin state; OctoPrint injects framework attributes later.

**`get_settings_defaults()`**

Return defaults for every settings key the plugin reads.

**`get_settings_restricted_paths()`**

Mark device-pairing and TLS settings as admin-only.

**`on_settings_save(data)`**

Persist the new settings and bounce the adapter/controller stack.

**`on_after_startup()`**

Bring up the protocol stack and the safety watchdog.

**`on_shutdown()`**

Tear down the watchdog and protocol stack on OctoPrint shutdown.

**`get_assets()`**

Static assets shipped with the plugin (JS/CSS).

**`get_template_configs()`**

Declare sidebar, settings and navbar templates.

The navbar entry is always registered; its visibility is bound to
the ``navbar_estop_enabled`` setting via ``data_bind`` so toggling
the option takes effect without an OctoPrint reload.

**`get_template_vars()`**

Expose the plugin version to the settings header.

**`is_template_autoescaped()`**

Opt in to template autoescaping.

Without this OctoPrint wraps the templates in ``autoesc false`` and
logs a warning on every start; OctoPrint 2.1 enforces autoescaping
anyway. The templates only output ``_()`` strings and KO bindings.

**`get_additional_permissions(*args, **kwargs)`**

Register the plugin's STATUS / CONTROL / ADMIN permissions.

``*args, **kwargs`` are required by the
``octoprint.access.permissions`` hook contract — OctoPrint may
pass forward-compat arguments here.

**`is_api_protected()`**

Require an authenticated user for every API call.

**`get_api_commands()`**

Declare the SimpleApiPlugin command set and required fields.

**`on_api_get(request)`**

Return the current controller snapshot (with optional frames).

**`is_blueprint_protected()`**

All blueprint routes require an authenticated user.

**`blueprint_list_frame_logs()`**

Route: `GET /frame_logs`

Return the current frame-log file list as JSON.

**`blueprint_download_frame_log(filename)`**

Route: `GET /frame_logs/<string:filename>`

Download a specific frame-log file.

**`blueprint_delete_frame_log(filename)`**

Route: `DELETE /frame_logs/<string:filename>`

Delete a specific frame-log file.

**`blueprint_delete_all_frame_logs()`**

Route: `DELETE /frame_logs`

Delete every frame-log file in the data directory.

**`on_api_command(command, data)`**

Dispatch a SimpleApiPlugin command to the chamber controller.

**`on_event(event, payload)`**

React to print-lifecycle events for auto-on / auto-off.

**`hook_print_starting(comm_instance, filename, user, *args, **kwargs)`**

Refuse to start a print job while the drying interlock is armed.

Signature dictated by OctoPrint's ``octoprint.printer.print.starting``
hook contract. Returning a non-empty string aborts the print start
and surfaces the string as the error shown to the user; returning
``None`` allows it. Fails open (returns None) if the controller
isn't up — the existing drying interlock (heat/movement block) is
the backstop in that case. Connector-agnostic: print start always
goes through OctoPrint core regardless of which connector plugin is
active, unlike hook_gcode_queuing below.

**`hook_gcode_queuing(comm_instance, phase, cmd, cmd_type, gcode, *args, **kwargs)`**

Intercept M141/M191 from the gcode stream and re-target the chamber;
also enforce the drying interlock against heating/movement GCODE.

The full signature is dictated by OctoPrint's
``octoprint.comm.protocol.gcode.queuing`` hook contract; all positional
arguments must be accepted even when we only consume ``cmd`` and
``gcode``. The optional ``subcode``/``tags`` keyword arguments are
absorbed by ``**kwargs`` since this hook does not use them.

**`get_update_information()`**

Software-update hook payload for OctoPrint's update manager.

</details>

#### Functions

<details>
<summary>Functions (4)</summary>

**`validate_custom_preset(name, target, hours)`**

Validate + normalise a custom-preset triple.

Returns a clean ``{"name", "target", "hours"}`` dict or raises
``ValueError`` with a user-safe message. Target/timer reuse the device
dry-mode bounds so a saved preset can always be applied.

**`fw_is_compatible(raw)`**

Return whether a firmware version belongs to a line the plugin supports.

**`parse_fw_history(text)`**

Find the newest firmware versions in BTT's Panda Breath docs.

Entries under "## Firmware History" are newest first and read either
"V1.0.5" or "04.00.00.02".

**Returns:** ``(latest_compatible, newer_incompatible)``: the newest version the plugin supports, and the newest incompatible version listed above it, each None if there is none.

**`fw_supports_mqtt(raw)`**

True if the firmware string is known and &gt;= MQTT_MIN_FW.

Returns False for unknown (None) versions — callers must distinguish
'too old' from 'not yet known' themselves where it matters; for the
hard gate on bridge start, unknown means 'do not start yet'.

</details>

### `octoprint_pandabreath.controller`

ChamberController — UI-side state + command dispatcher for the chamber heater.

The mode names (auto/manual/dry/standby) and their integer encoding
(1/2/3/0) are taken from the upstream projects referenced in the file
header; the integer mapping itself lives in protocol.py.

Earlier revisions of this module ran a local hysteresis regulator that
toggled the heater based on target/chamber temperatures. That was
removed once we confirmed the Panda firmware regulates the chamber on
its own (using ``hotbedtemp`` / ``filtertemp`` thresholds in auto-mode):
two regulators fighting each other re-enabled the heater after the user
clicked OFF. The controller now only forwards explicit user actions and
maintains a UI snapshot — the device is the single source of truth for
when the heater is on.

#### class `ChamberController`

Pass-through controller for the chamber heater.

Sits between :class:`PandaProtocolAdapter` (the transport) and the
plugin's UI/API layer. Forwards user actions (set target, set mode,
heater on/off, dry-mode commands) to the device, mirrors the
device's status frames into a UI-friendly snapshot, and owns the
safety-lock state. Does *not* run a local heater regulator — the
Panda firmware regulates on its own.

The controller intentionally holds a flat set of state attributes
(target, mode, lock, last reason, adapter, listeners); grouping them
into helper structs would obscure the lock invariants and add
ceremony without improving readability.

<details>
<summary>Methods (25)</summary>

**`add_listener(callback)`**

Register ``callback(snapshot)`` for every state change.

**`set_control_sink(sink)`**

Install (or clear with ``None``) the alternate command transport.

``sink(verb, **params) -&gt; bool``: return True if the send was
handled, falsey to fall back to the WebSocket adapter. Used by the
MQTT bridge so operational commands skip the WS reconnect cycle.
Never receives safety frames (see ``__init__`` note).

**`snapshot()`**

Return a thread-safe dict of current controller state.

**`history_samples()`**

Return a list of recent (ts, chamber, target) samples.

**`set_target(value)`**

Push a new target temperature to the device.

The Panda firmware has its own regulator (with the configured
``hotbedtemp`` / ``filtertemp`` thresholds in auto-mode); the
plugin's job is to forward the user's intent, not to second-
guess the on-device controller.

**`set_mode(mode)`**

Switch the work-mode on the device (auto/manual/dry).

**`is_drying_locked()`**

True while the print/heat/movement interlock must be enforced.

Requires both mode == dry and an operator-confirmed
prepare_drying() — merely selecting dry-mode does not park the
bed/toolhead by itself, so the interlock only arms once the
operator has confirmed the printer is in a safe position.

**`prepare_drying()`**

Arm the drying interlock after the operator has parked the printer.

Purely a plugin-side confirmation flag — sends nothing to the
device. The actual parking (bed/toolhead position) is printer-
specific and must be done by the operator beforehand; the plugin
cannot know the safe position for arbitrary kinematics. Only
meaningful in dry-mode; raises if the mode is not dry so the UI
cannot arm the interlock in the wrong context.

**`cancel_prepare_drying()`**

Disarm the drying interlock without changing mode.

**`set_heater(on)`**

Turn the heater on or off, honouring lock and observe-only.

**`lock(reason='user')`**

Engage the safety lock; shuts heater off unless observe-only.

**`emergency_stop(reason='estop')`**

Hard stop: shut down the heater regardless of observe-only.

Matches the Panda WebUI's behaviour for its own "Work Mode off"
toggle, which is the only stop mechanism the device firmware
exposes — a single ``work_on:false`` frame. The firmware
internally stops any running dry cycle and turns the heater off
on its own; sending additional frames (set_temp=0, isrunning=0)
is redundant and not what the operator clicked on the device's
own UI.

**`unlock()`**

Release the safety lock; does not change heater state.

**`set_custom_dry(value, hours)`**

Set both custom dry target and timer atomically + commit.

Sends ``filament_temp`` → ``filament_timer`` → ``commit_dry``
in one transaction. Matches what the WebUI does when the user
edits both fields and the captured commit-after-each-write
contract, but combined into a single user-facing apply so the
operator doesn't pay two reconnect cycles for one change.

**`select_preset_pla()`**

Select the device's built-in PLA dry preset.

**`select_preset_petg()`**

Select the device's built-in PETG/ABS dry preset.

**`set_filter_threshold(value)`**

Set the filter-fan activation threshold (in °C).

The Panda turns its filter fan on once the paired printer's
hotbed temperature crosses this value. Only meaningful in
Auto-mode where the device acts on hotbed readings.

**`set_heater_threshold(value)`**

Set the chamber-heater activation threshold (in °C).

**`start_drying()`**

Trigger the dry-mode timer / heater on the device.

Mirrors the WebUI "Start Drying" button — a bare ``isrunning=1``
write, no commit frame.

**`stop_drying()`**

Stop an in-progress dry cycle on the device.

**`scan_printers()`**

Ask the device to (re-)scan the LAN for printers.

Read-only from the heater's perspective — whitelisted in the
adapter's observe-safe command set, so this works even with
write frames otherwise suppressed.

**`refresh_settings()`**

Force a fresh snapshot from the device.

Drops the WebSocket and lets the adapter reconnect — the device
only emits a full settings payload right after connect, so a
plain ``get_settings`` on an established session is ignored.
Costs a few seconds of disconnect time but is the only reliable
refresh mechanism.

**`is_locked()`**

Return whether the safety lock is currently engaged.

**`on_status(payload)`**

Consume a decoded status frame and re-run the control loop.

**`watchdog_tick()`**

Called periodically by the plugin. Detects stale data.

</details>

### `octoprint_pandabreath.frame_log`

Persistent WebSocket frame logger with daily rotation.

The protocol adapter already keeps a small in-memory ring buffer for the
debug panel; this module persists every frame to disk so an operator can
capture long-running sessions for reverse engineering. One JSONL file per
day, named ``frames_YYYY-MM-DD.jsonl``, rotated lazily on the next write
that crosses the day boundary. Files older than ``retention_days`` are
removed on start and on each rollover.

#### class `FrameLog`

Daily-rotated JSONL writer for raw protocol frames.

Safe to call ``write()`` from any thread. ``close()`` releases the
underlying file handle; subsequent ``write()`` calls re-open lazily.

<details>
<summary>Methods (5)</summary>

**`write(direction, frame, timestamp=None)`**

Append a single frame entry to the current day's log file.

**`list_files()`**

Return a list of ``(filename, size_bytes, mtime_epoch)``.

**`directory()`**

Return the absolute log directory path.

**`path_for(filename)`**

Resolve ``filename`` against the log dir, guarding traversal.

Defence in depth: any of these rejects with ``None``.

* Empty name, leading dot, path separator anywhere — catches
  ``..``, absolute paths and Windows-style traversal.
* Filename must match the ``frames_YYYY-MM-DD.jsonl`` shape and
  the date portion must actually parse — refuses anything the
  writer itself wouldn't have produced.
* Resolved real path must stay inside the log directory
  (``commonpath`` is symlink-/macOS-private-prefix-tolerant
  whereas ``startswith`` is brittle).
* The resolved entry must be a real file, never a symlink, so a
  symlink dropped into the log dir cannot be used to delete or
  download an arbitrary file.

**`close()`**

Release the underlying file handle. Idempotent.

</details>

### `octoprint_pandabreath.mqtt_bridge`

MQTT control/telemetry bridge for Panda Breath firmware V1.0.4+.

Background and the full reverse-engineered protocol live in
``.ideas/ARCHITECTURE_mqtt_control.md`` and
``.ideas/captures/MQTT_HomeAssistant_v1.0.4.md``. Short version:

* The Panda (firmware V1.0.4+) is itself an MQTT client. When bound to a
  broker via its "Bind a Broker" WebUI menu it publishes its state to
  ``panda_breath/&lt;ID&gt;/state`` (~2 Hz) and accepts JSON commands on
  ``panda_breath/&lt;ID&gt;/command``. All nine writable fields were verified
  end-to-end.
* This bridge connects to the *same* broker as a second client. It:
    - learns the device ``&lt;ID&gt;`` from the state topic,
    - **reads** device state from ``panda_breath/&lt;ID&gt;/state``,
    - **sends** control commands to ``panda_breath/&lt;ID&gt;/command``,
    - **publishes** the plugin's own controller snapshot under a
      plugin-owned topic (``&lt;base&gt;/state``, default
      ``octoprint/pandabreath``) — Option B in the architecture doc, so we
      never squat on or duplicate the device's native HA discovery.

Why MQTT at all: the Panda's WebSocket does not ACK TX frames, forcing a
reconnect after every change. MQTT acknowledges delivery and streams state,
so day-to-day control avoids that reconnect churn. Safety (e-stop,
watchdog) and setup stay on the WebSocket — this bridge is control +
telemetry only.

paho-mqtt is a required runtime dependency and pinned to v2 because v1 is
unmaintained and uses an incompatible callback API.

#### class `MqttBridge`

Bridges a ChamberController to an MQTT broker.

Lifecycle mirrors the protocol adapter: construct, :meth:`start`,
:meth:`stop`. Safe to stop more than once. All broker I/O happens on
paho's own network thread (``loop_start``); the only shared mutable
state is the discovered device id, guarded by a lock.

``command_handler`` is called as ``command_handler(action, params)``
for each inbound control message, where ``action`` is one of the
ChamberController-facing verbs (``set_target``, ``set_mode``,
``set_heater``, ``set_custom_dry``, ``set_filter_threshold``,
``set_heater_threshold``, ``start_drying``, ``stop_drying``). The plugin
routes these through the same validated dispatch the HTTP API uses, so
range/lock/observe-only checks all still apply. The bridge deliberately
never maps an e-stop: that stays on the WebSocket.

<details>
<summary>Methods (8)</summary>

**`start()`**

Connect (async) and start the network loop. Idempotent.

**`stop()`**

Stop the loop and disconnect. Idempotent, never raises.

**`publish_state(snapshot)`**

Publish the controller snapshot to the plugin-owned state topic.

Wired as a ChamberController listener; called on every state
change. Best-effort: a publish failure (broker down) must not
disturb the controller, so we swallow and log.

**`send_device_command(payload)`**

Publish a raw JSON command dict to the device command topic.

``payload`` is a dict using the device's own MQTT field names
(e.g. ``{"target_temp": 45}``). No-op until the device id is known.

**`control_sink(verb, **params)`**

Translate a ChamberController verb to a device MQTT command.

Installed on the controller via ``set_control_sink``. Returns True
if the command was translated and published to the device's native
command topic; False to let the controller fall back to the
WebSocket (for verbs without a clean MQTT equivalent, or before the
device id is known).

Never handles ``emergency_stop`` — that is not routed through the
sink at all (safety stays on the WebSocket).

**`device_id()`**

Return the discovered device id, or None if not yet seen.

_staticmethod_ **`ws_mode_to_mqtt(mode)`**

Map a ChamberController mode code to the device MQTT string.

_staticmethod_ **`mqtt_mode_to_ws(mode)`**

Map a device MQTT mode string back to a controller mode code.

</details>

#### Functions

<details>
<summary>Functions (1)</summary>

**`paho_available()`**

Return True if a compatible paho-mqtt (v2) is importable.

</details>

### `octoprint_pandabreath.protocol`

PandaProtocolAdapter — WebSocket transport for the BIQU Panda Breath heater.

The on-the-wire framing implemented here is derived from two upstream
projects (see the file header above for full attribution). Concretely:

* From https://github.com/jeng37/BIQU-Panda-Breath-Mod (Panda.py):
  - Bind frame layout ``{"printer": {"ip", "sn", "access_code"}}``
  - Settings frame ``{"settings": {"work_on", "work_mode", "set_temp"}}``
  - Status field names (``warehouse_temper``, ``set_temp``, ``work_mode``,
    ``work_on``, ``fw_version``)
  - Work-mode mapping: 1=Auto, 2=Manual, 3=Dry, 0=Standby

* From https://github.com/bula87/chamber_control (chamber_control.py):
  - ``{"query": 1}`` poll frame for read-only status pulls
  - Reconnect/poll cadence

Transport modes:

* ``client`` — plugin actively connects to ``ws:&lt;panda_ip&gt;/ws``. This is
  the mode that matches real hardware.
* ``server`` — plugin listens for inbound connections (intended for setups
  where the heater is configured to push to the plugin host, mirroring the
  Bambu-emulation approach in BIQU-Panda-Breath-Mod). For real Panda
  firmware "client" is what you want.

#### class `PandaProtocolAdapter`

Transport + framing for the Panda Breath device.

The adapter owns a background thread. It surfaces inbound device state
via ``on_status`` and accepts outbound commands via
:meth:`send_command`. Reconnect handling lives inside the adapter so
callers do not have to deal with it.

<details>
<summary>Methods (8)</summary>

**`start()`**

Start the background thread for the configured connection mode.

Does nothing when the thread is already running.

**`force_reconnect()`**

Drop the active socket so the run-loop reconnects immediately.

The Panda firmware only emits a full ``get_settings`` snapshot
right after a fresh WebSocket connect — re-sending the request
on an established session is silently ignored. Closing the
socket from here makes the reconnect loop wake up, redo the
bind handshake and pull a fresh snapshot, which is the only
reliable way to refresh runtime state on demand.

**`stop()`**

Stop the background thread, close the socket and mark the adapter
disconnected.

**`is_connected()`**

Return whether a Panda Breath connection is currently established.

**`last_rx_timestamp()`**

Time of the last decoded RX frame, or 0 if not connected.

Returning 0 while disconnected (or just after a forced
reconnect) makes the controller-side watchdog skip its
staleness check — the connection itself is the right signal
for "data is not flowing", not a timer rooted in a value from
before the socket dropped.

**`is_observe_only()`**

Return whether the adapter only observes traffic and never sends commands.

**`get_frame_history()`**

Return a snapshot of recent frames for the debug panel.

**`send_command(command, **params)`**

Translate a high-level command into a Panda settings frame.

Returns True if the frame was handed to the socket without raising.
Write commands are suppressed in observe-only mode; only ``bind``
and ``query`` remain allowed so the device pairing handshake and
status polls still work.

</details>

## JavaScript

### `octoprint_pandabreath/static/js/pandabreath.js`

View model for OctoPrint-PandaBreath: tab, sidebar, navbar emergency stop and settings.

License: MIT

#### `PandabreathViewModel(parameters)`

View model behind the Panda Breath tab, sidebar widget, navbar E-stop and settings.

**Parameters**

- `parameters` (Array): Injected view models: login state, settings and the printer's state and temperature view models.

<details>
<summary>Members (54)</summary>

**`_latestTempSample(series)`**

True if the paired printer's bed or any hotend has a target set or
is still hot — mirrors the backend's _printer_is_heating(). The
temperatureViewModel exposes a `temperatures` observable keyed by
tool0/bed/... each with `actual`/`target` arrays (latest sample
last); fall back to plain numbers defensively.

**Parameters**

- `series` (any): Temperature series or plain number.

**Returns (number):** Latest value.

**`_anyHot(match)`**

True if any entry in a name-filtered subset of the paired
printer's temperatures has a target set or is still hot.
``match`` receives the entry name (e.g. "bed", "tool0") and
decides whether it counts towards this check.

**Parameters**

- `match` (Function): Receives an entry name and returns true if it counts.

**Returns (boolean):** True if a matching heater is set or hot.

property **`incompatibleFwText`**

Warning for a newer firmware the plugin cannot work with.

**Returns (string):** Warning text, or "" if there is no such firmware.

**`_normFw(v)`**

Strip leading "V"/"v" for comparison so "1.0.3" == "V1.0.3".
Exposed on self so Knockout data-bind expressions can call it.

**Parameters**

- `v` (string): Firmware version.

**Returns (string):** Version without the leading V.

**`_updateSettingsFwBadge()`**

Show the "update available" badge in the settings when a newer firmware exists.

**`_updateMqttSettingsDom()`**

Enable or disable the MQTT settings and hints according to firmware support.

**`pbSettings()`**

Return the plugin's settings observables, or null before settings load.

**`readPbSetting(name)`**

Read one plugin setting and unwrap its observable.

**Parameters**

- `name` (string): Setting key.

**Returns (any):** Value, or null when unset.

**`diagField(key)`**

Computed display value for one diagnostics field; empty values show a dash.

**Parameters**

- `key` (string): Field of the diagnostics snapshot.

**Returns (Function):** Knockout computed.

**`formatTs(ts)`**

Format an epoch timestamp as time of day with milliseconds.

**Parameters**

- `ts` (number): Seconds since the epoch.

**Returns (string):** Formatted time.

**`pad(n, w)`**

Left-pad a number with zeros.

**Parameters**

- `n` (number): Number to pad.
- `[w=2]` (number): Minimum width.

**Returns (string):** Zero-padded number.

**`withDisplay(entry)`**

Add a formatted timestamp to a frame history entry.

**Parameters**

- `entry` (Object): Frame entry with `ts`, `dir` and `frame`.

**Returns (Object):** Entry with `tsDisplay`.

**`fmt(value, unit)`**

Format a number with one decimal and a unit; missing values show a dash.

**Parameters**

- `value` (?number): Value to format.
- `[unit]` (string): Unit suffix.

**Returns (string):** Display text.

**`pad(n)`**

Pad a number below ten with a leading zero.

**Parameters**

- `n` (number): Number to pad.

**Returns (string):** Two-digit number.

**`intDisplay(obs, unit)`**

Computed display text for an integer observable with a unit.

**Parameters**

- `obs` (Function): Observable holding the number.
- `[unit]` (string): Unit suffix.

**Returns (Function):** Knockout computed.

**`applyState(state, opts)`**

applyState is called from both the 2 Hz status push and the
explicit REST refresh. To stop edit fields from jittering on
every push, we only sync the editor inputs in the "authoritative"
refresh path (REST GET via self.refresh) — invoked manually
by the user or by autoRefresh after a write.

**Parameters**

- `state` (Object): Controller snapshot from a push or the API.
- `[opts]` (Object): Options.
- `[opts.syncInputs]` (boolean): Also overwrite the editor inputs.

**`fmtBytes(bytes)`**

Format a file size in B, KB or MB.

**Parameters**

- `bytes` (number): Size in bytes.

**Returns (string):** Display text.

**`fmtMtime(epoch)`**

Format a modification time in the browser's locale.

**Parameters**

- `epoch` (number): Seconds since the epoch.

**Returns (string):** Display text.

**`decorateFile(entry)`**

Add display texts and the download URL to a frame log file entry.

**Parameters**

- `entry` (Object): File entry with `name`, `size` and `mtime`.

**Returns (Object):** Entry for the frame log list.

**`applyFrameLogStatus(status)`**

Show the frame log state and its files.

**Parameters**

- `status` (Object): Response of `GET /plugin/pandabreath/frame_logs`.

**`refreshFrameLog()`**

Reload the frame log state and file list.

**`deleteFrameLog(file)`**

Delete one frame log file after confirmation.

**Parameters**

- `file` (Object): File entry from the list.

**`prefillMqttFromDevice()`**

Fill the MQTT broker settings from the broker the device itself
reports (WS `ha` block). Password is never auto-filled — the
device redacts it, so the user must (re-)enter it.

**`refresh()`**

Load the full snapshot from the plugin API and sync the editor inputs.

**`onStartupComplete()`**

OctoPrint callback: load the first snapshot.

**`onSettingsShown()`**

Settings dialog just opened: its DOM now exists, so sync the
MQTT gate/hint/prefill button to current state. Also pull a fresh
snapshot so fw_version (and the ha block) are current.

**`onAfterTabChange(current)`**

OctoPrint fires onAfterTabChange when the user switches tabs.
Re-render the chart so Flot picks up the now-visible canvas
dimensions (it can't measure 0x0 elements).

**Parameters**

- `current` (string): Selector of the tab now shown.

**`onDataUpdaterPluginMessage(plugin, message)`**

OctoPrint callback: apply status pushes, frames and connection changes.

Temperature samples are added to the chart at most every few seconds.

**Parameters**

- `plugin` (string): Sending plugin's identifier.
- `message` (Object): Push message.

**`post(command, payload, opts)`**

Send an API command, apply the returned snapshot and show errors as toasts.

**Parameters**

- `command` (string): Command name.
- `[payload]` (Object): Command parameters.
- `[opts]` (Object): Options.
- `[opts.autoRefresh]` (boolean): Reload the device state after a write.

**`_errorText(xhr)`**

Pull a human-readable message out of a failed request. The API
replies with a JSON body ({"error": "..."}); show just that
string instead of dumping the raw JSON into the toast. Falls
back to the raw text, then to a generic message.

**Parameters**

- `xhr` (Object): Failed request.

**Returns (string):** Message for the toast.

**`scheduleAutoRefresh()`**

Force a reconnect ~1 s after a successful write so the device's
post-write state is reflected in the UI (the firmware doesn't
echo writes on the live session; only a fresh connect re-sends
the full settings payload). The button lockout is driven by
reconnectPending — set here, cleared when the next 'connected'
status push arrives, with a safety timeout as a backstop.

**`applyTarget()`**

Send the chamber target from the input field.

**`applyCustomDry()`**

Combined Custom apply — sends target + timer + commit in one
transaction so the user only pays one reconnect cycle.

**`selectPresetPla()`**

Apply the built-in PLA drying preset.

**`selectPresetPetg()`**

Apply the built-in PETG/ABS drying preset.

**`saveCustomPreset()`**

Save the current Custom target/timer under a user-supplied name.
Client-side validation mirrors the server (which is authoritative):
a friendly early bail keeps a round-trip out of the common cases.
The backend returns {custom_presets: [...]}, which post()-&gt;applyState
feeds straight back into self.customPresets — no device I/O, so no
autoRefresh/reconnect.

**`deleteCustomPreset()`**

Delete the selected custom preset after confirmation.

**`applyFilterThreshold()`**

Send the filter-fan activation threshold for auto mode.

**`applyHeaterThreshold()`**

Send the heater activation threshold for auto mode.

**`startDrying()`**

Start the drying cycle.

**`stopDrying()`**

Stop the drying cycle.

**`prepareDrying()`**

Open the Prepare drying dialog; skips the checklist if the interlock is already armed.

**`confirmPrepareDrying()`**

Arm the drying interlock once the checklist is complete and bed and hotends are cold.

**`prepareDryingKeepGoing()`**

Reachable only from the close-confirmation sub-panel ("keep
going" — i.e. cancel the close, not the drying session).

**`stopDryingAndClose()`**

"Stop drying" both inside the control step and as the close-
confirmation's "stop drying" choice: stops the cycle, disarms
the interlock server-side and actually closes the modal.

**`requestClosePrepareDrying()`**

The modal's own (x) button. Before the checklist is confirmed
there is nothing armed yet, so close outright; once armed, ask
"stop drying, or keep going" instead of closing directly.

**`scanPrinters()`**

Ask the device to scan for printers to pair with.

**`refreshSettings()`**

Make the device re-send its settings and reload the snapshot shortly after.

**`setMode(mode)`**

Switch the chamber mode.

**Parameters**

- `mode` (string): `auto`, `manual`, `dry` or `standby`.

**`setHeater(on)`**

Switch the heater on or off.

**Parameters**

- `on` (boolean): Target power state.

**`lock()`**

Engage the safety lock.

**`unlock()`**

Release the safety lock.

**`renderChart()`**

Re-renders the Flot chart from the current self.history(). Safe
to call from anywhere: bails out if the tab is not in the DOM
(other VMs may push state before the user opens it).

**`confirmEmergencyStop()`**

Ask for confirmation, then trigger the emergency stop.

</details>

### `octoprint_pandabreath/static/js/settings_help.js`

"?" help icons in the settings. This file and css/settings_help.css are the same in
all of Ajimaru's plugins except for the prefix, which keeps plugins with different
versions of it from getting in each other's way. The icons come from the help()
macro at the top of the settings template.

<details>
<summary>Members (4)</summary>

**`getBubble()`**

Return the bubble that shows the help text, creating it on first use. It sits in
the body, so neither the dialog's scroll area nor a dimmed section affects it.

**Returns (HTMLElement):** The bubble.

**`placeBubble(icon)`**

Place the bubble above an icon, or below it without enough room above, and keep it
inside the window.

**Parameters**

- `icon` (HTMLElement): The icon whose help is shown.

**`hideHelp()`**

Hide the bubble.

**`showHelp(icon)`**

Show the help text of an icon.

**Parameters**

- `icon` (HTMLElement): The hovered, focused or tapped icon.

</details>
