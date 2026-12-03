name: Build APK

on:
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Reassemble zip parts
        run: |
          cat metro-x-part-* > metro-x-code.zip
          unzip -o metro-x-code.zip -d extracted_project
          ls -la extracted_project

      - name: Set up JDK 17
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17

      - name: Set up Android SDK
        uses: android-actions/setup-android@v3

      - name: Build Debug APK
        run: |
          ANDROID_DIR=$(find extracted_project -maxdepth 4 -name "gradlew" -exec dirname {} \; | head -n 1)
          echo "Using Android project at: $ANDROID_DIR"
          cd "$ANDROID_DIR"
          chmod +x gradlew
          ./gradlew assembleDebug

      - name: Upload APK artifact
        uses: actions/upload-artifact@v4
        with:
          name: metro-x-debug-apk
          path: "**/app/build/outputs/apk/debug/*.apk"
