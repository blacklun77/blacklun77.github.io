# 📱 blacklun's Portfolio
> **Secure, Local-first, and Data-Driven Mobile Solutions.**

안녕하세요, 사용자의 데이터를 안전하게 관리하고 시각화하는 앱 개발자 **blacklun**입니다.  
저는 복잡한 데이터를 직관적인 차트로 보여주면서도, 모든 정보를 기기 내부에 암호화하여 저장하며, 사용자 경험과 성능을 극대화하는 개발 철학을 실천하고 있습니다.

---

## 🛠 Tech Stack

### Framework & Language
- ![Flutter](https://img.shields.io/badge/Flutter-%2302569B.svg?style=flat&logo=Flutter&logoColor=white) 
- ![Dart](https://img.shields.io/badge/Dart-%230175C2.svg?style=flat&logo=dart&logoColor=white)

### State Management & Game Engine
- **BLoC (`flutter_bloc 9.x`)**: 단방향 이벤트/상태 흐름 기반의 게임 및 비즈니스 상태 관리 (`GameBloc`, `LevelBloc`, `SudokuBloc` 등)
- **Riverpod (3.x)**: AsyncNotifier 기반의 고도화된 선언형 상태 관리 및 반응형 데이터 동기화
- **Provider (ChangeNotifier)**: 단방향 데이터 흐름을 기반으로 한 독립적인 비즈니스 로직 격리
- **Flame**: 60fps 2D 게임 렌더링, 오브젝트 풀링(`CandyComponentPool`), 파티클 이펙트 및 반응형 보드

### Database & Security
- **SQLite (SQLCipher & `sqlite3mc` / Drift)**: 기기 내 로컬 데이터베이스의 AES-256 하드웨어 수준 암호화 및 타입 안전 쿼리
- **Hive (AES-256)**: OS 하드웨어 보안 스토리지(`flutter_secure_storage`) 연동 기반 암호화 캐싱 및 빠른 Key-Value 저장소
- **Authenticated Asset Encryption**: gzip 압축 후 AES-256-GCM 알고리즘 및 HMAC-SHA256 디지털 서명 기반 에셋 무결성 검증
- **Local-first Architecture**: 백그라운드 화면 보호(Security Overlay), 임시 파일 즉각 파기(FileLifecycleService), 안티치트(HMAC 서명) 및 오프라인 우선의 독립적 데이터 제어

### DevOps, Ads & Tools
- **CI/CD**: Codemagic, GitHub Actions
- **Backend (Remote Control)**: Firebase Remote Config (HTTPS 화이트리스트 및 불변 상태 하드닝 래퍼 적용)
- **Monetization & Compliance**: Unity LevelPlay Mediation, AdMob, Google UMP(GDPR/CCPA) 및 무효 클릭 어뷰징 방지(`AdFraudProtectionService`)

---

## 🚀 Featured Projects

### 1. 내 평가 기록 (My Eval Record)
- **Description**: 개인 성과 지표 관리 및 시각화 솔루션
- **Key Features**: 
  - 라인 차트 추이 분석 및 최고/최저 성과점 자동 하이라이트 (TalkBack/VoiceOver 무장애 차트 지원)
  - Clean Architecture 기반 UseCase 계층 캡슐화 및 Dart 3 Sealed Classes 패턴 매칭을 통한 상태 통제
  - 안드로이드 Impeller 엔진 명시 도입 및 햅틱/암묵적 애니메이션(Implicit Animations)을 통한 프리미엄 UX
  - SQLCipher 로컬 DB 암호화, 독립적인 `AchievementSanitizer` (XSS 방어), 백그라운드 블러 화면 보호 적용
- **Link**: [iOS App Store](https://apps.apple.com/app/my-eval-record/id6759724181) | [Google Play Store](https://play.google.com/store/apps/details?id=com.ks.my_eval_record)

### 2. 내 경조사 장부 (My Event Ledger)
- **Description**: 축의금, 조의금 등 다양한 경조사 비용을 한눈에 기록하고 관리하는 장부 앱
- **Key Features**: 
  - 금액 입력 퀵 버튼, 통계 대시보드 및 문화권(로케일) 맞춤 수입/지출 자동 색상 시스템
  - 데이터의 오입력을 원천 차단하는 수정 화면 내 고정 필드 뱃지 UI 분리 설계
  - Android 백업 우회 차단(`allowBackup=false` 및 exclude 규칙) 및 민감 로그 차단
  - CSV 백업 및 복원 기능 탑재, 백그라운드 즉각 블러 보안 오버레이 적용
- **Link**: [iOS App Store](https://apps.apple.com/app/%EB%82%B4-%EA%B2%BD%EC%A1%B0%EC%82%AC-%EC%9E%A5%EB%B6%80/id6759233404) | [Google Play Store](https://play.google.com/store/apps/details?id=com.ks.mymoneylog)

### 3. 공과금 기록 (Utility Log)
- **Description**: 전기, 수도, 가스 등 월별 공과금 사용량 및 비용을 관리하는 분석 앱
- **Key Features**: 
  - **온디바이스 OCR 기능 (Privacy-First)**: 카메라로 영수증/지로 용지를 촬영해 금액과 사용량 자동 추출
  - 카테고리별 통계 리포트 시각화 및 고해상도 PDF 리포트 생성/공유
  - CSV 데이터 백업/복원 시 생성되는 모든 임시 파일을 안전하게 파기하는 통합 생명주기 관리
  - 전역 에러 핸들러와 UIHelper를 통한 릴리즈 Red Screen 차단 및 자가 진단 피드백 제공
- **Link**: [iOS App Store](https://apps.apple.com/app/%EA%B3%B5%EA%B3%BC%EA%B8%88-%EA%B8%B0%EB%A1%9D/id6760272670) | [Google Play Store](https://play.google.com/store/apps/details?id=com.ks.utility_log)

### 4. 쉬운 불경 (Easy Sutra)
- **Description**: 반야심경, 금강경 등 대승 불교 경전을 오프라인 환경에서 공부할 수 있는 리딩 플랫폼
- **Key Features**: 
  - 결정론적 `group_id` 및 Row 분리형 다국어 스키마 구조로 DB 재설치 시에도 북마크와 메모를 완벽히 유지
  - **지연 시딩 (Lazy Seeding)** 및 O(1) 파일 접근 최적화 번들을 통한 앱 초기 실행 속도 비약적 향상
  - OS 내장 TTS 기반 끊김 없는 연속 독송, 탭-투-리드(Tap-to-Read) 및 100px 임계값 기반 스마트 이어읽기(Resume)
  - SQLite FTS5 풀텍스트 엔진을 활용한 실시간 고속 본문 검색
- **Link**: [iOS App Store](https://apps.apple.com/app/easy-sutra/id6761761924) | [Google Play Store](https://play.google.com/store/apps/details?id=com.easysutra.app)

### 5. 쉬운 독서 (ReadEase: Easy Reading)
- **Description**: 고전 문학 및 다양한 서적을 오프라인 환경에서 쾌적하게 읽고 메모하는 프리미엄 독서 앱
- **Key Features**: 
  - **지능형 계층적 시딩(Hierarchical Seeding)** 기법을 도입하여 본문 데이터 저장 공간을 최대 83% 절감
  - 완독 도서 수, 진행률 시각화 대시보드 및 100% 완독 달성 시 🏆 배지를 부여하는 성취 통계 제공
  - Sealed Class 기반 타입 안전 카테고리 관리 및 평소엔 본문에 집중하는 Pull-to-Reveal 필터 UI
  - AdMob 지능형 전면 광고 및 완독 시 흐름을 방해하지 않는 축하 동영상 광고(Video Interstitial) 탑재
- **Link**: [iOS App Store](https://apps.apple.com/app/readease-easy-reading/id6766005685) | [Google Play Store](https://play.google.com/store/apps/details?id=com.easyreadbook.app)

### 6. 쉬운 성경 (Easy Read Bible)
- **Description**: 다양한 성경 번역본을 오프라인에서 병렬로 대조해 읽고 묵상하는 프리미엄 성경 앱
- **Key Features**: 
  - **매일 묵상하는 오늘의 말씀 (Daily Verse)**: 햅틱 피드백을 동반한 마이크로 인터랙션 새로고침 및 실시간 다국어 동적 연동
  - 태블릿 등 대화면 기기를 지원하는 번역문/원문 상하 분할 보기 (Split-View) 및 단락별 심층 해설(Commentary)
  - 6개 국어 다국어 지원(한국어, 영어, 일본어, 중국어 3종) 및 미지원 로케일 접속 시 영어(en) 자동 Fallback
  - gzip+AES-256-GCM 암호화 에셋 패키징 및 디지털 서명(`manifest.sig`) 무결성 런타임 검증
- **Link**: [iOS App Store](https://apps.apple.com/app/easy-read-bible/id6770253137) | [Google Play Store](https://play.google.com/store/apps/details?id=com.easyreadbible.app)

### 7. Bloomix Merge
- **Description**: 정통 2048 룰에 귀여운 '이모지 진화 체인' 모드와 타임어택을 더한 반응형 머지 퍼즐 게임
- **Key Features**: 
  - **글로벌 독창적 이모지 모드**: 동물(알🐣→드래곤🐉), 에너지(불꽃🔥→초신성💥) 체인 테마 및 실시간 무중단 테마 전환
  - 3×3부터 6×6까지 동적 그리드 최적화, `CustomPainter` 캔버스 직접 렌더링(60fps) 및 타임어택 모드(`sealed class`)
  - `flutter_bloc 9.x` 기반 클린 아키텍처, 글로벌 리더보드 연동, 보드 이미지 공유 및 CSV 기록 내보내기
  - **자가 치유 부트스트랩 (Self-healing)**: 암호키 매칭 실패 등 DB 손상 시 자동 복원 및 7회 탭 보조용 Auto Play 이스터 에그
- **Link**: [iOS App Store](https://apps.apple.com/app/bloomix-merge/id6782909683) | [Google Play Store](https://play.google.com/store/apps/details?id=com.bloomix2048.app)

### 8. Bloomix Crush
- **Description**: Flutter와 Flame 게임 엔진으로 구축한 크로스 플랫폼 매치-3(Match-3) 퍼즐 게임
- **Key Features**: 
  - **Flame 60fps 렌더링 & 오브젝트 풀링**: `CandyComponentPool`로 GC 스터터링을 방지하고 화려한 파티클 타격감 구현
  - **특수 블록 & 스마트 힌트**: 8종 특수 사탕 조합 콤보(Strategy Pattern) 및 5초 무입력 시 우선순위 힌트 안내
  - **5종 전략 아이템 & 일일 충전**: NTP 네트워크 타임 기반 시간 조작 방어 및 50개 이상 스테이지 레벨 맵 진행
  - `sqlite3mc` AES-256 암호화 DB, HMAC 기반 안티치트, Unity LevelPlay 광고/어뷰징 방지 및 30개국 다국어 지원
- **Link**: [iOS App Store](https://apps.apple.com/app/bloomix-crush/id6791850251) | [Google Play Store](https://play.google.com/store/apps/details?id=com.bloomixcrush.game)

### 9. Bloomix Sudoku
- **Description**: 유일해 보장 백트래킹 엔진과 3종 플라워 테마를 담은 프리미엄 스도쿠 퍼즐 게임
- **Key Features**: 
  - **유일해 보장 엔진 & 3단계 스마트 힌트**: `Naked Single` → `Hidden Single` → `Direct` 논리 추론 힌트 및 50단계 Undo 지원
  - **3종 플라워 테마 & 꽃 도감**: 파스텔, 살아 숨쉬는 WebP 모션(Swaying & Breathing), 실사 사진 테마 및 9종 꽃 도감
  - **반응형 UX & 포토카드 공유**: 핀치 줌/이동, 4종 라인 완성 애니메이션, 승리/통계/도감 포토카드 공유 및 CSV 내보내기
  - `ThemeExtension` 라이트/다크 디자인 시스템, `sqlite3mc` AES-256 암호화 DB, 30개국 다국어 및 스크린리더 접근성 최적화
- **Link**: [iOS App Store](https://apps.apple.com/us/app/bloomix-sudoku/id6804439417) | [Google Play Store](https://play.google.com/store/apps/details?id=com.bloomixsudoku.game)

---

## 🌐 Interactive Web Demos
외부 라이브러리나 서버 의존성 없이 단일 HTML 파일로 동작하는 오프라인 인터랙티브 웹 데모입니다.

- **인터랙티브 3D 지구본** (`demos/globe.html`): 다크/라이트 테마 및 전체 화면 반응형 캔버스를 지원하는 완전 오프라인 3D 지구본 데모
- **한글 따라 그리기** (`demos/hangul-tracer.html`): 오프라인 환경에서 한글 자모와 글자를 따라 그리며 익히는 학습 웹 데모
- **영어 알파벳 따라 그리기** (`demos/alphabet-tracer.html`): 오프라인 환경에서 영어 알파벳을 따라 그리며 익히는 학습 웹 데모
- **천자문 · 명심보감 · 사자성어 따라 그리기** (`demos/hanja-tracer.html`): 1,278자 오프라인 WOFF2 폰트 4종이 내장된 한자 따라 그리기 학습 웹 데모
- **사계절 창가 시계 (Seasonal Window Clock)** (`demos/seasonal-clock.html`): 사계절·낮과 밤·날씨 연동, 도시 선택, 실내 라이트/다크 테마를 지원하는 단일 HTML 인터랙티브 시계 데모
- **디지털 드로잉 스튜디오 (Digital Drawing Studio)** (`demos/digital-drawing-studio.html`): 엄격한 CSP 적용, 다크/라이트 테마 및 단일 HTML 파일로 동작하는 오프라인 드로잉 웹 앱 데모

---

## 🧰 Web Utility Tools
모든 처리를 사용자 브라우저 내부에서 수행하며 외부 서버로 데이터를 전송하지 않는 오프라인 유틸리티 도구입니다.

- **FP 작성 도우미** (`tools/fp_helper.html`): 엄격한 CSP 적용 및 시스템 다크/라이트 모드를 지원하는 기능점수(FP) 작성 보조 도구
- **이미지 압축 도구** (`tools/image_compressor.html`): Blob Worker 기반 PNG/JPEG/WebP 로컬 압축 및 절감률 시각화 도구
- **PDF 툴킷** (`tools/pdf_toolkit.html`): 문서 업로드 없이 브라우저에서 바로 PDF 작업을 처리하는 단일 HTML 오프라인 툴킷

---

## 🔒 Security Philosophy
1. **Zero Server Transmission (Local-first)**: 사용자의 어떠한 개인 데이터도 서버로 수집하거나 전송하지 않고 전적으로 기기 내에 격리 관리합니다.
2. **Robust Multi-layer Encryption**: SQLCipher(SQLite) 및 Hive AES-256 암호화를 사용하며, 보안 키는 OS 수준 하드웨어 보안 스토리지(Keystore/Keychain)에 안전하게 소스 보호합니다.
3. **Data Integrity & Decoy Defense**: 에셋 파일의 디지털 서명 검증을 통한 무결성 런타임 확인 및 허니팟 지능형 방어로 무단 소스 분석 시도를 완벽히 차단합니다.
4. **Data Mobility**: CSV 백업/복원 및 PDF 리포팅 등 사용자가 자신의 정보에 대한 통제권을 보장합니다.

---

## 📫 Contact
- **Email**: [blacklun.yoo@gmail.com](mailto:blacklun.yoo@gmail.com)
- **Github**: [blacklun77.github.io](https://blacklun77.github.io/)

---
© 2026 blacklun. Built with Flutter.
