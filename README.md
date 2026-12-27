# Dalbit Voice (달빛 보이스) — Official Releases / 공식 배포 저장소

This public repository hosts **Windows release binaries only** for **Dalbit Voice (달빛 보이스)** — an ultra-light global voice dictation utility. *(Source code is maintained in a separate private repository.)*

본 저장소는 Windows 초경량 전역 음성 받아쓰기 유틸리티 **달빛 보이스 (Dalbit Voice)** 의 **배포 바이너리 호스팅 전용** 공개 저장소입니다. *(소스 코드는 별도 비공개 저장소에서 관리합니다.)*

---

## 🇰🇷 한국어 (Korean)

### 다운로드 및 가이드
- **공식 다운로드 페이지 (v1.3.2)**: https://www.dalbitai.com/dalbit-voice
- **1분 API 키 발급 가이드 (초보자용)**: https://www.dalbitai.com/dalbit-voice/api-key-guide
- **최신 릴리즈 (GitHub Releases)**: https://github.com/coffeelike5282/dalbit-voice-releases/releases/latest

### 주요 특징
- **GPU 0% · 로컬 모델 설치 0MB** (Google `gemini-transcribe-1` 클라우드 STT)
- **SMART 문장 정리**: 추임새 제거 및 자연스러운 조사·어미 보정
- **한/영 다국어 지원**: OS 표시 언어 자동 감지 & `[ 한 | EN ]` 즉시 토글
- **실제 토큰 사용량·비용 집계**: 오늘 / 이번 달 / 누적 토큰 및 정밀 비용 표시 + OAuth 2.0 **GCP 사용량/청구서 ↗** 바로가기
- **디지털 무전기 DTMF 효과음** (`시작 2580` / `종료 0852`) & **원클릭 자동 업데이트**
- **보안 & 복구**: Windows DPAPI API 키 암호화 저장 · 실패한 마지막 녹음 1건 재변환 · 익명 사용 통계(음성/텍스트/키 제외, 옵트아웃 가능)

### 설치 안내
1. 최신 릴리즈에서 **`DalbitVoice-Setup-v1.3.2-win64.exe`** (`27.1 MB`, 일반 사용자 추천) 또는 무설치 포터블 **`DalbitVoice-v1.3.2-win64.zip`** (`37.8 MB`) 을 내려받습니다.
2. 포터블 ZIP은 압축 파일 안에서 바로 열지 말고 **원하는 폴더에 압축을 푼 뒤** `DalbitVoice.exe`를 실행하세요.
3. 첫 실행 시 Windows SmartScreen 파란 경고창이 뜨면 **`[추가 정보]` → `[실행]`**을 눌러 진행하세요.

### v1.3.2 SHA-256 체크섬
- `DalbitVoice-v1.3.2-win64.zip`: `ECD726515EE31F9754A3DD8AC3F84FD493C48EB4FEE91D646720F772DC544DAF`
- `DalbitVoice-Setup-v1.3.2-win64.exe`: `DA97D08C4856E3116FBC670EAA90ACA12C27DD23AD90833975DC25EEBB12190F`

---

## 🇺🇸 English

### Downloads & Guides
- **Official Download Page (v1.3.2)**: https://www.dalbitai.com/en/dalbit-voice
- **1-Minute API Key Guide (Beginners)**: https://www.dalbitai.com/en/dalbit-voice/api-key-guide
- **Latest Release (GitHub Releases)**: https://github.com/coffeelike5282/dalbit-voice-releases/releases/latest

### Highlights
- **GPU 0% · 0MB local model install** (Google `gemini-transcribe-1` cloud STT)
- **SMART Cleanup**: removes filler words and polishes phrasing for any Windows input box
- **Bilingual EN/KO UI**: auto-detects Windows display language with instant `[ 한 | EN ]` switching
- **Actual Token Usage & Cost Tracking**: Today / This Month / Total tokens and cost estimates + OAuth 2.0 **GCP Usage / Billing ↗** links
- **Digital Radio DTMF Beeps** (`Start 2580` / `Stop 0852`) & **One-Click Auto-Update**
- **Local Security & Recovery**: Windows DPAPI key encryption, 1-clip memory retry on disconnect & privacy-safe anonymous analytics (opt-out anytime)

### Install
1. Download **`DalbitVoice-Setup-v1.3.2-win64.exe`** (`27.1 MB`, recommended per-user installer, no UAC prompt) or **`DalbitVoice-v1.3.2-win64.zip`** (`37.8 MB`, portable) from the latest release.
2. If using the portable ZIP, extract it to a folder first before running `DalbitVoice.exe`.
3. If Windows SmartScreen ("Windows protected your PC") appears on first launch, click **`[More info]` → `[Run anyway]`**.

### v1.3.2 SHA-256 Checksums
- `DalbitVoice-v1.3.2-win64.zip`: `ECD726515EE31F9754A3DD8AC3F84FD493C48EB4FEE91D646720F772DC544DAF`
- `DalbitVoice-Setup-v1.3.2-win64.exe`: `DA97D08C4856E3116FBC670EAA90ACA12C27DD23AD90833975DC25EEBB12190F`
