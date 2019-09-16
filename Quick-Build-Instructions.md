# Quick Build Environment

Github site: https://github.com/google/depan

## Quick Release

The following commands should build **DepAn** from scratch on a suitable platform (with Java-8, Maven, and bash installed)

```
git clone git@github.com:google/depan.git
cd depan
Tools/purgeDepanMaven.sh
Tools/buildOxygenRelease.sh
```

After completion, an installable zip will be available in `depan-win64-release/target/products/com.pnambic.depan.win64.release-win32.win32.x86_64.zip`.  Unziping this file will provide a `DepAn.exe` file that should be used to launch the application.
