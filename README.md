# Atheria Studio test builds

Tester builds of Atheria Studio (Windows and Android) and their update feed. This repository holds no source.

- `tester.json` and `tester.json.minisig`: the tester channel's update feed and its minisign signature. Tester builds
  from 371 read them from this branch and take a feed only when its signature checks with the key built into them.
- The packages are the assets of each release `build-N`: the Windows portable zip and the Android APK.
- Public releases are in [atheria-releases](https://github.com/hankh92/atheria-releases).
- **[User manual](manual/README.md)** for Windows and Android: read it right here on GitHub (`manual/README.md`), or as a web page (`manual/index.html`); its pictures are in `manual/img/`.
