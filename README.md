# Flutter 난독화 테스트 프로젝트

Flutter 애플리케이션에서 Dart 코드 난독화 전후의 차이점을 비교 분석한 실험 프로젝트입니다.

## 테스트 결과

### FlutterShark을 통한 패키지 탐지 비교

[FlutterShark](https://play.google.com/store/apps/details?id=com.fluttershark.fluttershark)는 Android Play Store에서 제공하는 앱으로, Flutter 애플리케이션에서 사용된 패키지 정보를 분석할 수 있는 도구입니다.

**난독화 전 (Before Obfuscation)**

<img src="screenshots/before_obfuscation.jpeg" alt="FlutterShark - Before Obfuscation" width="300">

- FlutterShark가 4개 패키지를 성공적으로 탐지
- 다음 패키지들이 명확하게 식별됨:
  - `collection`
  - `material_color_utilities`
  - `obfuscate_test` (메인 앱 패키지)
  - `vector_math`

**난독화 후 (After Obfuscation)**

<img src="screenshots/after_obfuscation.jpeg" alt="FlutterShark - After Obfuscation" width="300">

- FlutterShark를 통한 패키지 탐지가 완전히 차단됨
- "Sorry, no package found currently." 메시지 표시
- 심볼 이름이 무의미한 문자열로 변경되어 분석 도구가 패키지 구조를 인식하지 못함

### 빌드 크기 비교

난독화 적용 시 앱 크기 감소 효과를 확인했습니다:

| 빌드 타입 | 일반 빌드 | 난독화 빌드 | 크기 차이 |
|----------|-----------|-------------|-----------|
| APK | 41.3MB | 39.6MB | -1.7MB (-4.1%) |
| App Bundle (AAB) | 38.2MB | 37.4MB | -0.8MB (-2.1%) |

*긴 변수명/함수명들이 짧은 난독화된 이름으로 바뀌면서 바이너리 크기 감소*

**참고**: 빌드 시간은 flutter clean 후 재빌드 시에도 일정하지 않아 유의미한 차이를 확인하기 어려웠습니다.

## 난독화 적용 방법

Flutter에서 Dart 코드 난독화 적용 (Release 모드에서만 동작):

> 📚 [Flutter 공식 문서 - Obfuscate Dart code](https://docs.flutter.dev/deployment/obfuscate)

**Android 빌드**
```bash
# APK 빌드
flutter build apk --release --obfuscate --split-debug-info=build/app/outputs/symbols

# App Bundle 빌드
flutter build appbundle --release --obfuscate --split-debug-info=build/app/outputs/symbols
```

**iOS 빌드**
```bash
flutter build ios --release --obfuscate --split-debug-info=build/ios/symbols
```

> **⚠️ 중요**: `--split-debug-info` 디렉토리의 심볼 파일은 반드시 백업하세요. 프로덕션 크래시 로그 분석에 필요합니다.

## 제한사항 및 주의사항

### 플랫폼 제한
- **Release 모드 전용**: Debug 모드에서는 동작하지 않음
- **Web 미지원**: Web 앱은 minification만 가능
- **지원 플랫폼**: Android, iOS, Desktop (Linux, macOS, Windows)

### 코드 작성 시 주의사항
- `runtimeType.toString()` 의존 코드는 실패할 수 있음
- Enum 이름은 현재 난독화되지 않음
- 리플렉션 기반 코드에서 문제 발생 가능

### 디버깅 관련
- 프로덕션 스택 트레이스 해석이 복잡해짐
- `flutter symbolize` 명령어로 난독화된 스택 트레이스 디코딩 가능
- SYMBOLS 파일 백업이 필수

### 보안 한계
- **완전한 보안 솔루션 아님**: 심볼 이름만 변경하므로 완전한 역공학 방지 불가
- API 키나 비밀번호는 여전히 별도 보호 필요
- 이미지나 기타 리소스는 암호화되지 않음

## 결론

**테스트 환경**: Flutter 3.35.2, Android

Flutter 난독화는 FlutterShark 같은 자동화된 분석 도구의 패키지 탐지를 효과적으로 차단하고, 앱 크기 감소라는 부가적인 이점도 제공합니다. 다만 완전한 보안 솔루션은 아니므로 다른 보안 조치와 함께 사용해야 합니다.