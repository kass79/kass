name: Build APK

on:
  push:
    branches: [ main ]
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: 저장소 코드 가져오기
        uses: actions/checkout@v4

      - name: zip 압축 풀기
        run: unzip -o SinjeongShuttle.zip -d extracted

      - name: 프로젝트 루트 찾기
        id: findroot
        run: |
          ROOT=$(dirname "$(find extracted -name gradlew | head -n 1)")
          echo "root=$ROOT" >> "$GITHUB_OUTPUT"

      - name: JDK 설치
        uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: '17'

      - name: 실행 권한 부여
        run: chmod +x "${{ steps.findroot.outputs.root }}/gradlew"

      - name: APK 빌드
        working-directory: ${{ steps.findroot.outputs.root }}
        run: ./gradlew assembleDebug

      - name: 결과 업로드
        uses: actions/upload-artifact@v4
        with:
          name: app-debug-apk
          path: ${{ steps.findroot.outputs.root }}/app/build/outputs/apk/debug/app-debug.apk
