# RailEx public update feed

This repository hosts signed RailEx Android APK releases and the `update.json`
manifest consumed by the RailEx app's automatic updater.

- Feed manifest: `https://github.com/jayeshjadhav5672-spec/railex-releases/releases/latest/download/update.json`
- Source repository: private (`jayeshjadhav5672-spec/railex-app`)
- Every APK is signed with the RailEx release key; the manifest carries the
  versionCode, size and SHA-256 checked by the app before installation.
