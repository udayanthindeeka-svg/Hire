name: Build APK
on: [push, workflow_dispatch]
jobs:
  apk:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
      - uses: subosito/flutter-action@v2
        with:
          channel: stable
      - name: Build
        run: |
          unzip -q '*.zip'
          cd hire_meter
          flutter create --platforms=android .
          for p in INTERNET ACCESS_FINE_LOCATION ACCESS_COARSE_LOCATION FOREGROUND_SERVICE FOREGROUND_SERVICE_LOCATION WAKE_LOCK; do
            sed -i "s|<application|<uses-permission android:name=\"android.permission.$p\"/>\n    <application|" android/app/src/main/AndroidManifest.xml
          done
          flutter pub get
          flutter test
          flutter build apk
      - uses: actions/upload-artifact@v4
        with:
          name: hire-meter-apk
          path: hire_meter/build/app/outputs/flutter-apk/app-release.apk
