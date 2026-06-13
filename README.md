# 🔒 SecureShare

> **Offline Browser-Based Zero-Knowledge File Encryption & Key Splitting System**
>
> 100% 오프라인 브라우저 기반의 제로 지식(Zero-Knowledge) 파일 암호화 및 키 분할 시스템

<p align="center">
  <a href="#-english">🇺🇸 English Version</a> | 
  <a href="#-한국어">🇰🇷 한국어 버전</a>
</p>

---

## 🇺🇸 English

### ✨ Key Features

- **100% Client-Side (Zero-Knowledge):** Serverless architecture. All encryption and key-splitting processes run entirely within your local browser. Your data never leaves your machine.
- **Robust File Encryption:** Utilizes the Web Crypto API's `AES-GCM 256-bit` standard to encrypt large files (up to 500MB) securely and rapidly.
- **Shamir's Secret Sharing (SSS):** Splits the master encryption key into **n** shares. The original file can only be restored when at least **t** shares are gathered, providing cryptographic peace of mind.
- **Natural Drag & Drop UX:** Features a seamless file upload zone with interactive visual feedback (dynamic hover scaling, fluid state transitions, and file metadata display).
- **Live Status Check (Real-time Validation):** Dynamically parses the custom share format (`SHARE_[t]_[i]_[Data]`) as you type, instantly displaying the **"Required Shares"** and **"Current Valid Count"** right in the UI.
- **Automated Language Detection:** Detects the browser's language setting via `navigator.language` to automatically serve English or Korean on launch, with a manual override toggle.
- **Single File Architecture:** Merged into a single portable `index.html` file. No build steps, no external dependencies—perfect for air-gapped or offline operations via a USB drive.

### 🛠️ How It Works

#### 1. Encrypt & Split
1. When a file is selected, the browser generates a cryptographically secure random `AES-GCM 256-bit` symmetric key.
2. The file is encrypted locally and instantly triggered for download as a `.secure` file.
3. The symmetric key (secret) is split into **n** distinct `SHARE` strings using Shamir's Secret Sharing, safely embedding the threshold (**t**) metadata within each string.

#### 2. Restore & Decrypt
1. Upload the encrypted `.secure` file.
2. Paste the gathered `SHARE` strings (one per line) into the input field.
3. The moment the first valid share is pasted, the UI automatically detects the required threshold (**t**) and triggers the live status monitor.
4. Once the threshold is met, the decryption engine unlocks, reconstructs the key, and downloads your original file with its authentic filename.

### 🚀 Getting Started

No installation or environment setup required.

1. Clone this repository or download the `index.html` file.
2. Double-click `index.html` to open it in any modern browser (Chrome, Safari, Edge, Firefox, etc.).
3. Works completely **offline** without any internet connection.

```bash
git clone [https://github.com/your-username/SecureShare.git](https://github.com/your-username/SecureShare.git)
cd SecureShare
# Simply open index.html in your browser and you are good to go!
```

### 🔒 Security Guidelines

- **Secrecy of Shares:** While exposing the threshold configuration (**t**) or total count (**n**) is cryptographically safe, the individual `SHARE_...` strings themselves must be kept strictly confidential and distributed through separate secure channels.
- **Browser Memory Limits:** To guarantee stable offline processing and prevent browser crashes, the file size is intentionally limited to **500MB**.

### 📄 License

This project is open-source and available under the [MIT License](LICENSE).

---

## 🇰🇷 한국어

### ✨ 주요 기능

- **100% 클라이언트 사이드 (Zero-Knowledge):** 서버가 없습니다. 모든 암호화 및 키 분할 로직은 사용자의 브라우저 내부에서 완벽히 로컬로 실행되므로 외부로 데이터가 절대 유출되지 않습니다.
- **강력한 파일 암호화:** Web Crypto API의 `AES-GCM 256-bit` 규격을 사용하여 대용량 파일(최대 500MB)도 안전하고 빠르게 암호화합니다.
- **샤미르 비밀 공유 알고리즘 (SSS):** 암호화 키를 **n**개로 분할하고, 그 중 최소 **t**개의 조각만 모이면 원본 파일을 복구할 수 있도록 암호학적으로 안전하게 관리합니다.
- **인간 친화적 UX (Natural Drag & Drop):** 파일 업로드 시 직관적인 시각적 피드백(Dragover 상태 변화, 파일 정보 출력)을 제공합니다.
- **실시간 복구 상태 진단 (Live Status Check):** 복호화 시 공유값 포맷(`SHARE_[t]_[i]_[Data]`)을 실시간으로 파싱하여, 유저에게 **"필요한 최소 개수"**와 **"현재 입력된 유효 개수"**를 UI를 통해 동적으로 안내합니다.
- **글로벌 다국어 및 자동 감지:** `navigator.language`를 기반으로 사용자 브라우저 설정을 감지하여 한국어/영어 기본값을 자동으로 세팅하며, 상단 토글을 통해 언제든 전환할 수 있습니다.
- **단일 파일 아키텍처:** HTML/CSS/JS가 단 하나의 파일로 통합되어 있어 배포가 필요 없고, USB에 담아 폐쇄망(Air-gapped) 환경에서도 즉시 구동 가능합니다.

### 🛠️ 작동 원리

#### 1. 암호화 및 분할 (Encrypt & Split)
1. 사용자가 파일을 선택하면 브라우저가 무작위 `AES-GCM 256-bit` 대칭키를 생성합니다.
2. 해당 키로 파일을 암호화하여 즉시 `.secure` 파일로 다운로드합니다.
3. 대칭키(Secret)를 샤미르 비밀 공유법을 이용해 지정한 **n**개의 `SHARE` 문자열로 쪼갭니다. 이때 각 공유값에는 최소 복구 임계값(**t**) 정보가 안전하게 포함됩니다.

#### 2. 복구 및 복호화 (Restore & Decrypt)
1. 암호화된 `.secure` 파일을 업로드합니다.
2. 참여자들에게 회수한 `SHARE` 조각들을 줄바꿈으로 입력합니다.
3. 첫 번째 조각이 입력되는 순간 시스템은 요구되는 임계값(**t**)을 파악하여 UI에 상태바를 띄웁니다.
4. 최소 조건이 충족되면 복호화 버튼이 활성화되며, 결합된 키로 파일을 복원하여 원본 파일명으로 다운로드합니다.

### 🚀 시작하기

별도의 패키지 설치나 개발 환경 구축이 전혀 필요하지 않습니다.

1. 이 리포지토리를 클론하거나 `index.html` 파일을 다운로드합니다.
2. `index.html` 파일을 더블클릭하여 아무 현대적인 브라우저(Chrome, Safari, Edge, Firefox 등)에서 엽니다.
3. 인터넷 연결이 끊긴 **오프라인 상태**에서도 완벽하게 동작합니다.

```bash
git clone [https://github.com/your-username/SecureShare.git](https://github.com/your-username/SecureShare.git)
cd SecureShare
# index.html 파일을 브라우저로 열기만 하면 끝!
```

### 🔒 보안 가이드라인

- **공유값의 기밀성:** 임계값 설정(**t**)이나 총 개수(**n**)가 노출되는 것은 암호학적으로 안전합니다. 다만, 각 참여자에게 배포된 개별 공유값(`SHARE_...`) 문자열은 절대 타인에게 동시에 노출되어서는 안 됩니다.
- **브라우저 메모리 제한:** 안정적인 오프라인 구동 및 브라우저 크래시 방지를 위해 최대 파일 크기는 **500MB**로 제한되어 있습니다.

### 📄 라이선스

이 프로젝트는 [MIT 라이선스](LICENSE) 하에 배포됩니다. 자유롭게 수정 및 배포가 가능합니다.