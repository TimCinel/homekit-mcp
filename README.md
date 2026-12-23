# HomeKit MCP ... and CLI ... and Room Plan/Apply script

[![GitHub Release](https://img.shields.io/github/v/release/TimCinel/homekit-mcp?style=for-the-badge)](https://github.com/TimCinel/homekit-mcp/releases)
[![GitHub Activity](https://img.shields.io/github/commit-activity/m/TimCinel/homekit-mcp?style=for-the-badge)](https://github.com/TimCinel/homekit-mcp/commits/main)
[![License](https://img.shields.io/github/license/TimCinel/homekit-mcp?style=for-the-badge)](LICENSE)
[![CI](https://img.shields.io/github/actions/workflow/status/TimCinel/homekit-mcp/ci.yml?style=for-the-badge&label=CI)](https://github.com/TimCinel/homekit-mcp/actions/workflows/ci.yml)

HTTP-based Model Context Protocol (MCP) server for HomeKit. Provides tools to list and manage HomeKit accessories and rooms.

Also a CLI for HomeKit.

Also a script to help manage Home Assistant accessories across rooms, which is the actual motivation for all of this.

This is implemented as a macOS app rather than a CLI tool because HomeKit requires a signed binary with proper entitlements that can only be achieved through an Xcode project.

## Prerequisites

- macOS 13.0+ with HomeKit setup
- Xcode (with Command Line Tools)
- Apple ID (free tier sufficient for development)
- HomeKit accessories configured in the Home app

## Quick Start

```bash
git clone https://github.com/TimCinel/HomeKitSync.git
cd HomeKitSync
make build
make run
```

The server will start on `http://localhost:8080`.

Add to Claude Code:
```bash
claude mcp add --transport http homekit http://localhost:8080/mcp
```

## Available MCP Tools

| Tool | Description | Parameters |
|------|-------------|------------|
| `get_all_accessories` | List all HomeKit accessories with names, rooms, categories, and UUIDs | None |
| `get_all_rooms` | List all HomeKit rooms with names and UUIDs | None |
| `set_accessory_room` | Move an accessory to a different room using UUIDs | `accessory_uuid`, `room_uuid` |
| `get_accessory_by_name` | Find a HomeKit accessory by name | `name` |
| `get_room_by_name` | Find a HomeKit room by name | `name` |
| `set_accessory_room_by_name` | Move an accessory to a different room using names | `accessory_name`, `room_name` |
| `rename_accessory` | Rename a HomeKit accessory | `accessory_name`, `new_name` |
| `rename_room` | Rename a HomeKit room | `room_name`, `new_name` |
| `get_room_accessories` | Get all accessories in a specific room | `room_name` |
| `accessory_on` | Turn on an accessory (lights, switches) or open covers | `accessory_name` |
| `accessory_off` | Turn off an accessory (lights, switches) or close covers | `accessory_name` |
| `accessory_toggle` | Toggle an accessory between on/off or open/close | `accessory_name` |
| `set_light_color` | Set light color by hue/saturation (optional brightness); use `accessory_name="all"` for every color-capable light. Purple = hue 270, saturation 100 | `accessory_name`, `hue` (0-360), `saturation` (0-100), optional `brightness` (0-100) |

## Available CLI Tools

### CLI Wrapper

If you would rather script against the HTTP service directly, use the lightweight Python CLI in [scripts/homekitctl.py](scripts/homekitctl.py). It uses only the Python standard library, so it can run from non-macOS machines as long as they can reach the Mac host over HTTP.

```bash
scripts/homekitctl.py --server http://mac-mini.local:8080 rooms
scripts/homekitctl.py --server http://mac-mini.local:8080 accessories
scripts/homekitctl.py --server http://mac-mini.local:8080 find-accessory "Desk Lamp"
scripts/homekitctl.py --server http://mac-mini.local:8080 move "Desk Lamp" Office
scripts/homekitctl.py --server http://mac-mini.local:8080 on "Desk Lamp"
```

The CLI talks to `http://localhost:8080` by default. Override it with `--server` or `HOMEKIT_MCP_URL`:

```bash
python3 scripts/homekitctl.py --server http://localhost:8080 rooms
HOMEKIT_MCP_URL=http://mac-mini.local:8080 python3 scripts/homekitctl.py tools
```

For anything not covered by the convenience commands, use raw tool calls:

```bash
scripts/homekitctl.py --server http://mac-mini.local:8080 call rename_room room_name=Office new_name=Study
```

### Room Manager - Plan and Apply

It's kind of like Terraform but for your HomeKit?

Features:
* Use Room/Area from Home Assistant to assign rooms (plan and apply)
* Back up current state snapshot in CSV
* Edit state snapshot using text editor
* Restore state snapshot using CSV

> [!NOTE]
> In both examples below, **HomeKitMCP.app** is running locally, and the details for Home Assistant
> are provided in the env.

Prereqs:

```
$ export HASS_TOKEN=eyJh...o
$ export HASS_SERVER=https://assistant-home/
$ export HOMEKIT_MCP_URL=http://localhost:8080
...
```

Example plan/apply usage:

```
$ scripts/manage_homekit_rooms.py

Wrote plan CSV: artifacts/homekit-plan-20260312-223133.csv
Accessories scanned: 201
Planned moves: 8
Dry run only. Re-run with --apply to move accessories.

$ ./manage_homekit_rooms.py --apply-plan artifacts/homekit-plan-20260312-223133.csv
Loaded plan CSV: artifacts/homekit-plan-20260312-223133.csv
Rows in plan: 99
Planned moves: 8
Moves applied: 8
Wrote snapshot CSV: artifacts/homekit-snapshot-20260312-223725.csv
```

Example snapshot usage:

```
$ ./manage_homekit_rooms.py --restore artifacts/homekit-snapshot-20260312-223725.csv --apply
Wrote plan CSV: artifacts/homekit-plan-20260312-224133.csv
Accessories scanned: 201
Planned moves: 1
Moves applied: 1
Wrote snapshot CSV: artifacts/homekit-snapshot-20260312-224133.csv
```

## Development

### Testing

Full test suite (requires HomeKit):
```bash
make test
```

CI-friendly tests (no HomeKit dependency):
```bash
make test-ci
```

### Code Quality

```bash
make install-deps  # Install SwiftLint
make lint
make lint-fix      # Auto-fix issues
```

## API Reference

### HTTP Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/mcp` | MCP server discovery |
| `POST` | `/mcp/tools/list` | List available tools |
| `POST` | `/mcp/tools/call` | Execute tools |

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Run tests (`make test-ci`) and linting (`make lint`)
5. Submit a pull request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Troubleshooting

**"No such module 'HomeKit'"**
- Ensure you're building for the correct target
- Verify Xcode is properly installed

**"App cannot run on the current OS version"**
- Check deployment target in Xcode project settings

**"HomeKit permissions denied"**
- Verify HomeKit entitlement is enabled
- Check Apple ID signing configuration

**Server not reachable**
- Ensure app is running and visible in Dock
- Verify server logs in Console.app (search for "MCP") or run `log stream --info --process $(ps aux | grep MCP | grep -v grep | awk '{ print $2 }')`
