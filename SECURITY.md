# Security

## Reporting a problem

Please **don't open a public issue** for a security problem. Report it privately on GitHub instead: [Security → Report a vulnerability](https://github.com/flyhighbarney/church-studio-releases/security/advisories/new). You'll get an answer as soon as the maintainer can. Once a fix is out, the advisory is published with credit to you, unless you'd rather stay anonymous.

## Supported versions

Only the latest release gets fixes.

## How releases are checked

Church Studio downloads `manifest.json` from this repo's latest release, then the update installer, and runs it only if its SHA-256 matches the one in the manifest. A way to make it run a file that isn't from a release here is a security problem: please report it privately.

Thanks for helping keep Church Studio and the churches that use it safe.
