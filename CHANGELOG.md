# Changelog

## 2026-12-06

### 1. SDK 최신화
- **Flutter SDK**: `3.50.1`
- **Dart SDK**: `^3.14.0` (기존 `>=3.3.4 <4.0.0`)

### 2. 주요 패키지 업데이트 내역
| 패키지 | 기존 버전 | 변경 버전 |
| --- | --- | --- |
| `flutter_riverpod` | `^2.5.1` | `^3.4.3` |
| `http` | `^1.2.1` | `^1.6.0` |
| `cupertino_icons` | `^1.0.6` | `^2.0.0` |
| `flutter_lints` | `^3.0.0` | `^6.0.0` |

### 3. 코드 마이그레이션 및 플랫폼 설정 업데이트
- **Riverpod 3.x 마이그레이션 (`lib/family/family_modifier.dart`)**:
  - `flutter_riverpod` 3.x에서 레거시 경로로 이동한 `StateProvider` 및 `StateProvider.family` 사용을 위해 `package:flutter_riverpod/legacy.dart` import 추가
  - `postFutureProviderFamily` 비동기 함수의 명시적 `return null;` 추가
- **코드 정리 (`lib/main.dart`)**:
  - 사용하지 않는 `dart:convert` import 제거
  - `print` 대신 `debugPrint` 사용 (`avoid_print` 린트 대응)
  - 불필요한 문자열 보간 중괄호 정리 (`"${jsonUrl}/1"` -> `"$jsonUrl/1"`) 및 `postFutureProvider` 명시적 `return null;` 추가
- **정적 분석 설정 (`analysis_options.yaml`)**:
  - `build/**` 및 플랫폼 디렉터리 제외 규칙 반영
- **Android Gradle Kotlin DSL 최신화 (`android/`)**:
  - Groovy DSL(`settings.gradle`, `build.gradle`, `app/build.gradle`)에서 Kotlin DSL(`.gradle.kts`)로 전환
  - Gradle Wrapper `7.6.3` -> `9.5.0`, AGP `7.3.0` -> `9.3.1`, Kotlin `1.7.10` -> `2.4.20` 업데이트
  - AGP 9 내장 Kotlin 지원에 맞춰 `id("kotlin-android")` 제거 및 `kotlin { compilerOptions { jvmTarget = JvmTarget.JVM_17 } }` 적용
  - Java `VERSION_1_8` -> `VERSION_17`, `flutter.compileSdkVersion` / `flutter.minSdkVersion` / `flutter.targetSdkVersion` / `flutter.ndkVersion` 적용, `namespace` 및 `applicationId` 유지
  - `android/gradle.properties` JVM 옵션 최신화 및 불필요한 `android.enableJetifier=true` 제거
- **iOS**: `ios/Podfile` 미사용 프로젝트로 별도 수정 사항 없음

### 4. 정적 분석 결과 (`flutter analyze`)
- **에러(Error)**: 0건
- **경고(Warning)**: 0건
- **정보(Info)**: 2건 (`package:flutter/material.dart` deprecated 안내 - Flutter 3.47+ 기본 안내 메시지)
