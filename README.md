name: Build & Release
on:
  push:
    branches: [main]
  workflow_dispatch:
permissions:
  contents: write
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Ekstrak proyek dari zip (jika ada)
        run: if [ -f DroidLand.zip ]; then unzip -o DroidLand.zip; fi
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.9'
      - name: Build APK
        run: gradle assembleRelease --no-daemon
      - name: Siapkan file rilis
        run: |
          VERSION=$(grep versionName app/build.gradle.kts | cut -d'"' -f2)
          echo "VERSION=$VERSION" >> $GITHUB_ENV
          cp app/build/outputs/apk/release/app-release.apk DroidLand-$VERSION.apk
      - uses: softprops/action-gh-release@v2
        with:
          tag_name: v${{ env.VERSION }}
          name: DroidLand ${{ env.VERSION }}
          files: DroidLand-${{ env.VERSION }}.apk
