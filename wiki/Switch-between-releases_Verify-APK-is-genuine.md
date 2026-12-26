This fork is distributed through GitHub Releases only. It is not published on F-Droid or Google Play, and it is signed with its own release key rather than the upstream Syncthing-Fork key.

**1. GitHub release build**

* Published on the [fork's release page](https://github.com/freefelt/syncthing-android/releases).
* File names are like `com.github.freefelt.syncthing_release_v<version>.apk` (universal) and `com.github.freefelt.syncthing_release_v<version>_<abi>.apk`.
* Signed with the fork's own release keystore. The upstream build provenance attestations and F-Droid reproducible builds do not apply to this fork.

**2. GitHub debug build**

* Built by the fork's [Build App workflow](https://github.com/freefelt/syncthing-android/actions/workflows/build-app.yaml) and uploaded as a workflow artifact.
* For maintainers and contributors who need a second installation for testing.
* Debug builds use the public, untrusted debug signing key. They are for testing only and are not production ready.

The package ID of this fork is `com.github.freefelt.syncthing` (debug: `com.github.freefelt.syncthing.debug`). It differs from the upstream Syncthing-Fork package, so both can be installed side by side. App-private settings are not shared; use Import & Export in the app to move them.
