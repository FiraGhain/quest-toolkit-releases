# Quest Toolkit releases

Windows installers for Quest Toolkit, a desktop app for quest writers who run
number/roll-based systems: character sheets, power systems, stat thresholds, and text/BBCode export
for readers.

Download the latest `-setup.exe` from [Releases](../../releases/latest). Once installed, the app
updates itself.

The installer isn't code-signed yet, so Windows SmartScreen may warn you. Click "More info" and
then "Run anyway".

## Publishing a version

Put the new `latest.json` and signed `Quest.Toolkit_X.Y.Z_x64-setup.exe` (from
`scripts/make-latest-json.mjs` in the app repo) into `dist/`, replacing the old ones, and push.
The "Publish release" workflow turns them into release `vX.Y.Z`.
