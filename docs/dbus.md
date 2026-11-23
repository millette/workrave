# Workrave D-Bus interface

Workrave exposes its core state and some UI actions on the D-Bus **session
bus**. Other programs can use it to read timers, react to breaks, change the
operation mode, read or write settings, or drive a panel applet.

The bindings are generated from annotated C++ headers (`// @rpc...` comments)
by the tool in `libs/rpc/tool`. The Qt (QtDBus) and GTK (GDBus) builds expose
the same names, paths, and signatures. For how the code generation works, see
[`libs/rpc/DBUS_DESIGN.md`](../libs/rpc/DBUS_DESIGN.md).

D-Bus is available only on platforms and builds that enable it (`HAVE_DBUS`,
`HAVE_CORE_DBUS`), which in practice means Linux and other Unix desktops.

## Overview

| Bus name | Object path | Interface | Source header |
| --- | --- | --- | --- |
| `org.workrave.Workrave` | `/org/workrave/Workrave/Core` | `org.workrave.CoreInterface` | `libs/core/src/Core.hh` |
| `org.workrave.Workrave` | `/org/workrave/Workrave/Core` | `org.workrave.ConfigInterface` | `libs/config/include/config/IConfigurator.hh` |
| `org.workrave.Workrave` | `/org/workrave/Workrave/Break/<name>` | `org.workrave.BreakInterface` | `libs/core/src/Break.hh` |
| `org.workrave.Workrave` | `/org/workrave/Workrave/UI` | `org.workrave.ControlInterface` | `ui/app/Menus.hh` |
| `org.workrave.Workrave` | `/org/workrave/Workrave/UI` | `org.workrave.AppletInterface` | `ui/app/GenericDBusApplet.hh` |

`<name>` in a break path is one of:

| Break | Object path |
| --- | --- |
| Micro-break | `/org/workrave/Workrave/Break/micro_pause` |
| Rest break | `/org/workrave/Workrave/Break/rest_break` |
| Daily limit | `/org/workrave/Workrave/Break/daily_limit` |

`AppletInterface` is registered only while the generic D-Bus applet plugin is
active (for example when a panel applet embeds Workrave).

The service is D-Bus activatable: `org.workrave.Workrave.service` starts
`workrave` when a client calls the bus name and Workrave is not running.

### Errors

Calls fail with standard D-Bus errors:

| Error | When |
| --- | --- |
| `org.freedesktop.DBus.Error.InvalidArgs` | Wrong number or type of arguments, or an unknown enum string. |
| `org.freedesktop.DBus.Error.UnknownMethod` | The method does not exist on the interface. |
| `org.freedesktop.DBus.Error.Failed` | Any other failure inside Workrave. |

### String enumerations

Enumerations travel as lower-case strings (D-Bus type `s`). An unknown value
is rejected with `InvalidArgs`.

| Type | Values |
| --- | --- |
| Break id | `microbreak`, `restbreak`, `dailylimit` |
| Break hint | `normal`, `userinitiated`, `naturalbreak` |
| Operation mode | `normal`, `suspended`, `quiet` |
| Usage mode | `normal`, `reading` |
| Break stage | `none`, `snoozed`, `prelude`, `taking`, `delayed` |
| Break event | `show_prelude`, `show_break`, `show_break_forced`, `break_start`, `break_idle`, `break_stop`, `break_ignored`, `break_postponed`, `break_skipped`, `break_taken` |
| Config flags | `none`, `initial`, `immediate` |

### Durations

A duration argument is a string of `<number><unit>` tokens, where the unit is
`h`, `m`, or `s` (case-insensitive), optionally separated by spaces. A bare
number means minutes. Examples: `"90"`, `"90m"`, `"1h30m"`, `"1h 30m"`.

## `org.workrave.CoreInterface`

Object path: `/org/workrave/Workrave/Core`

### Methods

| Method | In | Out | Description |
| --- | --- | --- | --- |
| `IsActive` | | `b` result | `true` if the user is currently active (typing or using the mouse). |
| `IsTaking` | | `b` result | `true` if any break is in progress. |
| `ForceBreak` | `s` id, `as` break_hint | | Start the break `id` (break id) now. `break_hint` is a list of break hints, combined; pass `[]` or `["normal"]` for none. |
| `GetActiveOperationMode` | | `s` result | The operation mode in effect, including temporary overrides. |
| `GetOperationMode` | | `s` result | The regular operation mode, ignoring overrides. |
| `IsOperationModeAnOverride` | | `b` result | `true` if the active mode is a temporary override. |
| `SetOperationMode` | `s` mode | | Set the operation mode. |
| `SetOperationModeFor` | `s` mode, `s` duration | | Set the operation mode for a limited time (see [Durations](#durations)), then return to the previous mode. |
| `GetUsageMode` | | `s` result | The usage mode. |
| `SetUsageMode` | `s` mode | | Set the usage mode. In `reading` mode, idle time does not count as a break, so timers keep running while you read. |
| `ReportActivity` | `s` who, `b` act | | Report activity from an external source. `act = true` counts the user as active for the next 10 seconds; call it repeatedly while the activity lasts. `act = false` withdraws the report for `who`. |

### Signals

| Signal | Arguments | Emitted when |
| --- | --- | --- |
| `OperationModeChanged` | `s` value | The operation mode changes. |
| `UsageModeChanged` | `s` value | The usage mode changes. |

## `org.workrave.BreakInterface`

Object paths: `/org/workrave/Workrave/Break/{micro_pause,rest_break,daily_limit}`

All times are in seconds.

### Methods

| Method | In | Out | Description |
| --- | --- | --- | --- |
| `GetName` | | `s` result | The break name (`micro_pause`, `rest_break`, `daily_limit`). |
| `IsEnabled` | | `b` result | `true` if the break is enabled. |
| `IsActive` | | `b` result | `true` while the break's prelude or break window is in progress (not idle or snoozed). |
| `IsTaking` | | `b` result | `true` if this break is in progress. |
| `IsTimerRunning` | | `b` result | `true` if the timer is counting. |
| `GetTimerElapsed` | | `i` result | Active time accumulated since the last break. |
| `GetTimerIdle` | | `i` result | Idle time accumulated since the user stopped being active. |
| `GetTimerRemaining` | | `i` result | Time until the break is due, `0` when overdue, `-1` when the limit is disabled. |
| `GetTimerOverdue` | | `i` result | Total time the break has been overdue. |
| `GetLimit` | | `x` result | Time between breaks. |
| `IsLimitEnabled` | | `b` result | `true` if the limit is enabled. |
| `GetAutoReset` | | `x` result | Break duration: idle time after which the timer resets. |
| `IsAutoResetEnabled` | | `b` result | `true` if auto reset is enabled. |
| `IsMaxPreludesReached` | | `b` result | `true` if the break reached its maximum number of prelude reminders. |
| `GetBreakState` | | `s` result | The break state: `none`, `prelude`, or `break`. See [Break state](#break-state). |
| `PostponeBreak` | | | Postpone the break. |
| `SkipBreak` | | | Skip the break. |

### Signals

| Signal | Arguments | Emitted when |
| --- | --- | --- |
| `BreakEvent` | `s` value | Something happens to the break; `value` is a break event. |
| `BreakStateChanged` | `s` value | The break state changes; `value` is the new break state, as returned by `GetBreakState`. |
| `BreakStageChanged` | `s` value | The internal break stage changes; `value` is a break stage. See [Break stage](#break-stage). |

### Break state

`GetBreakState` and `BreakStateChanged` share one vocabulary:

| Value | Meaning |
| --- | --- |
| `none` | No prelude or break window is shown. This includes a break that was ignored and will remind the user again later. |
| `prelude` | The prelude (the "time for a break" reminder) is shown. |
| `break` | The break window is shown. |

Workrave sometimes holds a due break back for a moment before showing it.
`BreakStateChanged` is not sent for that, and `GetBreakState` returns an empty
string while it lasts.

### Break stage

`BreakStageChanged` reports every change of Workrave's internal break state
machine, including the stages that `BreakStateChanged` merges or skips. Use it
when the difference matters to you, for example to tell an ignored break from
an idle one. Otherwise prefer `BreakStateChanged`.

| Stage | Meaning | Break state |
| --- | --- | --- |
| `none` | The break is not due. | `none` |
| `snoozed` | The prelude was ignored; Workrave will remind the user again later. | `none` |
| `delayed` | The break is due but held back for a moment. | not sent |
| `prelude` | The prelude is shown. | `prelude` |
| `taking` | The break window is shown. | `break` |

Workrave sends `BreakStageChanged` in addition to `BreakStateChanged`, not
instead of it, so clients of `BreakStateChanged` see no change.

## `org.workrave.ConfigInterface`

Object path: `/org/workrave/Workrave/Core`

Reads and writes Workrave settings. Keys are slash-separated paths, for
example `timers/micro_pause/limit` or `timers/rest_break/auto_reset`. The
GSettings schema (`org.workrave.gschema.xml`) lists the available settings.

The `flags` argument of the setters is a config flag: `none` for a normal
write, `initial` to set an initial value, `immediate` to apply the value
without the usual write delay.

### Methods

| Method | In | Out | Description |
| --- | --- | --- | --- |
| `RemoveKey` | `s` key | | Delete a key. |
| `RenameKey` | `s` key, `s` new_key | | Rename a key. |
| `HasUserValue` | `s` key | `b` result | `true` if the user set the key (not just the default). |
| `GetString` | `s` key | `s` out, `b` result | Read a string. `result` is `false` if the key is missing; `out` is then meaningless. |
| `GetBool` | `s` key | `b` out, `b` result | Read a boolean. |
| `GetInt` | `s` key | `i` out, `b` result | Read a 32-bit integer. |
| `GetInt64` | `s` key | `x` out, `b` result | Read a 64-bit integer. |
| `GetDouble` | `s` key | `d` out, `b` result | Read a double. |
| `GetStringWithDefault` | `s` key, `s` s | `s` out | Read a string, or return `s` if the key is missing. |
| `GetBoolWithDefault` | `s` key, `b` def | `b` out | Read a boolean, or return `def`. |
| `GetIntWithDefault` | `s` key, `i` def | `i` out | Read a 32-bit integer, or return `def`. |
| `GetInt64WithDefault` | `s` key, `x` def | `x` out | Read a 64-bit integer, or return `def`. |
| `GetDoubleWithDefault` | `s` key, `d` def | `d` out | Read a double, or return `def`. |
| `SetString` | `s` key, `s` v, `s` flags | | Write a string. |
| `SetInt` | `s` key, `i` v, `s` flags | | Write a 32-bit integer. |
| `SetInt64` | `s` key, `x` v, `s` flags | | Write a 64-bit integer. |
| `SetBool` | `s` key, `b` v, `s` flags | | Write a boolean. |
| `SetDouble` | `s` key, `d` v, `s` flags | | Write a double. |

## `org.workrave.ControlInterface`

Object path: `/org/workrave/Workrave/UI`

Triggers the same actions as the Workrave menu.

| Method | In | Description |
| --- | --- | --- |
| `OpenMain` | | Show the main window. |
| `Preferences` | | Open the preferences dialog. |
| `ReadingMode` | `b` on | Turn reading mode on or off. |
| `Statistics` | | Open the statistics dialog. |
| `Exercises` | | Open the exercises dialog. |
| `RestBreak` | | Start a rest break now. |
| `Quit` | | Quit Workrave. |
| `About` | | Open the about dialog. |

## `org.workrave.AppletInterface`

Object path: `/org/workrave/Workrave/UI`

Used by panel applets (GNOME Shell, Cinnamon, MATE, Xfce, ...) that draw
Workrave's timers and menu inside the desktop panel.

### Methods

| Method | In | Out | Description |
| --- | --- | --- | --- |
| `Embed` | `b` enabled, `s` sender | | Announce that an applet shows Workrave (`enabled = true`) or stopped (`false`). `sender` is the applet's bus name; Workrave watches it and treats the applet as gone when that name leaves the bus. |
| `Command` | `i` command | | Activate the menu item with this command number (from `GetMenu`). |
| `MenuAction` | `s` action | | Activate the menu item with this action id (from `GetMenu`). |
| `ButtonClicked` | `u` button | | The applet was clicked. Cycles the timer shown. `button` is currently ignored. |
| `GetMenu` | | `a(sssuyy)` menuitems | The full menu as a flat list of menu items. |
| `GetTrayIconEnabled` | | `b` enabled | `true` if the user wants the tray icon shown next to the applet. |

### Signals

| Signal | Arguments | Emitted when |
| --- | --- | --- |
| `TimersUpdated` | `(siuuuuuu)` micro, `(siuuuuuu)` rest, `(siuuuuuu)` daily | Every timer update (about once per second). |
| `MenuUpdated` | `a(sssuyy)` menuitems | The menu structure changes. |
| `MenuItemUpdated` | `(sssuyy)` menuitem | One menu item changes (for example a check box). |
| `TrayIconUpdated` | `b` enabled | The tray icon setting changes. |

### Timer data `(siuuuuuu)`

The three structs are display slots, not breaks: `slot` tells which break
the slot shows.

| # | Type | Field | Meaning |
| --- | --- | --- | --- |
| 1 | `s` | bar_text | Time text to display, for example `"4:32"`. |
| 2 | `i` | slot | Break shown: `0` micro-break, `1` rest break, `2` daily limit, `-1` none. |
| 3 | `u` | bar_secondary_color | Color id of the secondary bar. |
| 4 | `u` | bar_secondary_val | Value of the secondary bar. |
| 5 | `u` | bar_secondary_max | Maximum of the secondary bar. |
| 6 | `u` | bar_primary_color | Color id of the primary bar. |
| 7 | `u` | bar_primary_val | Value of the primary bar. |
| 8 | `u` | bar_primary_max | Maximum of the primary bar. |

Color ids: `0` active, `1` inactive, `2` overdue, `3` inactive over active,
`4` inactive over overdue, `5` background.

### Menu item `(sssuyy)`

| # | Type | Field | Meaning |
| --- | --- | --- | --- |
| 1 | `s` | text | Label. |
| 2 | `s` | dynamic_text | Label with live content, if any. |
| 3 | `s` | action | Action id, for `MenuAction`. |
| 4 | `u` | command | Command number, for `Command`. |
| 5 | `y` | type | Item type, see below. |
| 6 | `y` | flags | Bit set: `1` active (checked), `2` visible. |

Item types: `1` submenu begin, `2` submenu end, `3` radio group begin,
`4` radio group end, `5` action, `6` check, `7` radio, `8` separator.
Begin/end items bracket the items that belong to a submenu or radio group.

## Examples

### `gdbus`

```sh
# Is the user active?
gdbus call --session --dest org.workrave.Workrave \
  --object-path /org/workrave/Workrave/Core \
  --method org.workrave.CoreInterface.IsActive

# Go quiet for 1 hour 30 minutes
gdbus call --session --dest org.workrave.Workrave \
  --object-path /org/workrave/Workrave/Core \
  --method org.workrave.CoreInterface.SetOperationModeFor quiet 1h30m

# Start a rest break now
gdbus call --session --dest org.workrave.Workrave \
  --object-path /org/workrave/Workrave/Core \
  --method org.workrave.CoreInterface.ForceBreak restbreak '["userinitiated"]'

# Seconds until the next micro-break
gdbus call --session --dest org.workrave.Workrave \
  --object-path /org/workrave/Workrave/Break/micro_pause \
  --method org.workrave.BreakInterface.GetTimerRemaining

# Read a setting
gdbus call --session --dest org.workrave.Workrave \
  --object-path /org/workrave/Workrave/Core \
  --method org.workrave.ConfigInterface.GetInt timers/micro_pause/limit

# Print the full introspection data
gdbus introspect --session --dest org.workrave.Workrave \
  --object-path /org/workrave/Workrave/Core

# Watch all Workrave signals
gdbus monitor --session --dest org.workrave.Workrave
```

### Python (`dbus-python`)

```python
import dbus
from dbus.mainloop.glib import DBusGMainLoop
from gi.repository import GLib

DBusGMainLoop(set_as_default=True)
bus = dbus.SessionBus()

core = dbus.Interface(
    bus.get_object("org.workrave.Workrave", "/org/workrave/Workrave/Core"),
    "org.workrave.CoreInterface",
)
print("mode:", core.GetActiveOperationMode())

for name in ("micro_pause", "rest_break", "daily_limit"):
    brk = dbus.Interface(
        bus.get_object("org.workrave.Workrave", f"/org/workrave/Workrave/Break/{name}"),
        "org.workrave.BreakInterface",
    )
    brk.connect_to_signal("BreakEvent", lambda event, n=name: print(n, event))

GLib.MainLoop().run()
```

## Changing the interface

The XML above is not hand-written. To add or change a method or signal,
edit the `// @rpc` annotations in the source header listed in the
[overview](#overview), then configure with `-DRPC_CODEGEN=ON` and build the
`rpc_refresh_pregenerated` target to refresh the checked-in bindings in the
matching `gen/` directory. Builds without the
generator use those checked-in files. Keep the names and signatures stable:
external applets and scripts depend on them.
