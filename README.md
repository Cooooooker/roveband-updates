# Roveband updates

The over-the-air update feed of [Roveband](https://github.com/Cooooooker/roveband)'s installers: `latest.json`, its
signature `latest.json.sig`, and the signed code packages it names, under `<version>/`.

Everything here is signed. Installed apps verify the manifest with the update key and each package's signature chain
to the root they were built with, so a file changed here is refused, not run. Nothing in this repository is secret.

Files are published by Roveband's `scripts/release.sh`: the package first, the manifest last.
