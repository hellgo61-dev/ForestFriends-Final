# Forest Friends — Android 2D 라이브 배경화면 프로젝트

Ember(검은 여우), Moss(노란 다람쥐), Ripple(하얀 수달) 세 캐릭터가 살아 숨 쉬는 숲속 세계 Android 라이브 배경화면 프로젝트입니다.

## 포함된 구성
- `app/` — Kotlin 기반 `WallpaperService` 및 한국어 설정 화면(`SettingsActivity`)
- `app/src/main/assets/sprites/` — 추출된 캐릭터 애니메이션 프레임 리소스
- `design/reference/` — 확정된 배경·캐릭터·스프라이트 참고 일러스트
- `design/animation/ANIMATION_PLAN_KO.md` — 애니메이션 및 행동 설계 문서
- `.github/workflows/android-apk.yml` — GitHub Actions 자동 APK 빌드 워크플로우 (Java 17, Gradle 8.9, Android SDK 35, 구형 `tools` 패키지 제외 및 라이선스 자동 승인 반영)

## GitHub Actions로 APK 빌드하는 방법
1. 이 ZIP 파일의 압축을 풀고 `ForestFriends-Final` 폴더 내용을 GitHub 저장소의 `main` 브랜치에 업로드(Push)합니다.
2. GitHub 저장소 상단의 **Actions** 탭으로 이동합니다.
3. **Build Forest Friends APK** 워크플로우가 자동 실행되며, 수동 실행이 필요하면 **Run workflow**를 누릅니다.
4. 빌드가 완료되면 하단 **Artifacts** 영역에서 `ForestFriends-debug-apk`를 다운로드해 갤럭시 Z Fold에 설치합니다.

## 로컬(Android Studio) 빌드 방법
1. Android Studio에서 본 프로젝트 폴더를 엽니다.
2. JDK 17 및 Android SDK 35 (`platforms;android-35`, `build-tools;35.0.0`)가 설치되어 있는지 확인합니다.
3. Gradle Sync 완료 후 **Build > Build Bundle(s) / APK(s) > Build APK(s)**를 실행합니다.
