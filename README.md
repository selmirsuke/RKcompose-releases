# RKcompose releases

Installers for **RKcompose**, an AI writing assistant for the desktop: select text in any
application, press a hotkey, and it is corrected, rewritten or translated. It can also write from
an instruction.

## Download

Get the newest installer from the [latest release](../../releases/latest).

| Platform | File |
|---|---|
| Windows 10 and 11 | `RKcompose_<version>_x64-setup.exe` |

The installer is not code-signed yet, so Windows SmartScreen may warn on first run. Choose
**More info**, then **Run anyway**.

## Updates

RKcompose checks this repository for a newer version when it starts and once a day. When there is
one, open **System → Updates** in the app and choose **Install and restart**. Every update is
verified against a signature built into the app before it is installed.

The `.sig` and `latest.json` files attached to each release are what the app's updater reads. You
do not need to download them.
