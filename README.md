# Home Assistant Blueprints

A collection of Home Assistant blueprints — install them with one click.

## Auto-Update Universal

Updates Home Assistant automatically on a schedule, creates a backup first
and sends notifications before and after the run.

**Default schedule:** last Sunday of the month at 04:30.

### Install

1. Click the import button:

   [![Add your repo to Home Assistant](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https://raw.githubusercontent.com/TraceKemper/Home-Assistant-Blueprints/main/auto_update_universal.yaml)

2. Enter your notification service, for example `mobile_app_your_phone`.
   You find the exact name under **Settings → Devices & services → Mobile App**.
3. Check the schedule and save the automation.

### Requirements

- Home Assistant 2025.8 or newer
- A configured backup location under **Settings → System → Backups**.
  The blueprint uses your existing backup settings automatically, including
  the storage target.
- A notification service for the messages.

### Good to know

- **Only enable this if you have working backups.** Automatic updates can
  break integrations.
- A Core update restarts Home Assistant, which ends the automation run. That
  is expected behaviour — add-ons and integrations are installed before Core.
- Updates that Home Assistant cannot install itself (for example Synology
  package updates) are detected and skipped automatically.
- Works on every installation type: Home Assistant OS, Container and Core.

## Support

Questions or problems? Open an issue in this repository.
