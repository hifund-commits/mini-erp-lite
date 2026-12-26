# 장비·유지보수 미니 ERP 라이트 데모

> **100% 브라우저 로컬 데모 · 서버 없음 · 외부 요청 없음 · MIT License**

장비·유지보수 계약의 **월 공급가액 · 부가세(10%) · 입금완료 · 미수금**을 한 화면에서 관리하는 단일 HTML 파일 데모입니다.
`index.html` 파일 하나만 있으면 설치·계정·서버·인터넷 연결 없이 바로 동작합니다.

> ⚠️ **샘플 데이터 안내** — 화면에 들어 있는 설비 5건(설비 A-01 ~ E-05)은 **전부 가상의 예시**입니다. 실제 회사·인물·장비·계약 정보가 아닙니다.

---

## 주요 기능

| 기능 | 설명 |
|------|------|
| 요약 카드 3개 | 총 계약 건수(입금완료/미입금), 당월 청구 합계(VAT 포함 · 공급가액/부가세 분리 표시), 미수금 합계(VAT 포함 · 미입금 건수) |
| 상태 필터 | 전체 / 정상 / 점검예정 / 수리중 |
| 검색 | 장비명 또는 구역/라인으로 즉시 필터 |
| 계약 표 | 장비명, 구역/라인, 상태 배지, 공급가액, 부가세(10%), 합계(VAT 포함), 입금완료 체크박스, 삭제 |
| 새 계약 추가 | 장비명(필수), 구역/라인(비우면 `기타`), 상태, 월 공급가액(0 이상 정수), 입금완료 — 잘못된 입력은 인라인 메시지로 안내 |
| CSV 내보내기 | UTF-8 BOM으로 Excel에서 한글 안깨짐 · CSV 이스케이프 · 수식 주입 방지 |
| 샘플 데이터 복원 | 확인 대화상자(confirm) 후 가상 샘플 5건으로 초기화 |
| 로컬 저장 | 새로고침해도 변경 내용 유지 (`localStorage`) |

## 동작 방식: Zero-server · localStorage

- 모든 데이터는 사용 중인 브라우저의 `localStorage`(키: `mini-erp-lite:v1:contracts`)에만 저장됩니다.
- 백엔드, API 호출, 외부 CDN, 외부 폰트, 이미지, 분석 도구가 전혀 없습니다. 페이지에는 `Content-Security-Policy: default-src 'none'`이 적용되어 외부 연결을 차단합니다.
- 데이터는 다른 사람·다른 기기와 자동 동기화되지 않습니다. 브라우저 사이트 데이터를 지우면 입력한 내용도 함께 사라집니다.
- **처음 열었을 때**(`localStorage`에 저장된 키가 없을 때)에만 가상 샘플 5건이 표시됩니다.

## 파일 구성

| 파일 | 설명 |
|------|------|
| `index.html` | 앱 본체 (HTML + CSS + vanilla JavaScript 단일 파일, 외부 의존성 0개) |
| `LICENSE` | MIT License (© 2026 Gopro AI Lab) |
| `README.md` | 이 문서 |

## GitHub Pages 배포 방법

1. GitHub에서 새 저장소를 만듭니다. (예: `mini-erp-lite`)
2. 이 폴더의 `index.html`, `LICENSE`, `README.md` 세 파일을 저장소 루트에 올립니다.
3. 저장소의 **Settings → Pages → Build and deployment**에서 Source를 `Deploy from a branch`, Branch를 `main` / `/ (root)`로 선택하고 **Save**를 누릅니다.
4. 1~3분 뒤 `https://<사용자명>.github.io/mini-erp-lite/` 주소로 열립니다.

명령줄로 올리는 경우:

```bash
cd mini-erp-lite
git init
git add index.html README.md LICENSE
git commit -m "Add mini ERP lite demo"
git branch -M main
git remote add origin https://github.com/<username>/mini-erp-lite.git
git push -u origin main
```

> 저장소 **Settings → Pages** 설정은 위 3번과 동일합니다.

### 로컬에서 바로 열기

`index.html`을 더블클릭하면 브라우저에서 바로 열립니다. 별도 서버가 필요 없습니다.

## 데이터·보안 메모

- 장비명·구역 등 사용자 입력은 `textContent`와 DOM 노드로만 화면에 표시합니다. `innerHTML`을 사용하지 않아 입력값이 HTML이나 스크립트로 실행되지 않습니다.
- 모든 데이터는 브라우저 밖으로 나가지 않습니다. (네트워크 요청 0건)
- CSV 내보내기는 **현재 필터·검색 결과**를 대상으로 하며, 금액은 천 단위 구분 없이 숫자로 기록되어 Excel에서 숫자로 인식됩니다.
- Excel 수식 주입을 막기 위해 `=`, `+`, `-`, `@`, 탭, 캐리지 리턴으로 시작하는 값 앞에는 `'`를 붙입니다. 쉼표·큰따옴표·줄바꿈은 CSV 규칙대로 이스케이프(`"`로 감싸고 `"`는 `""`로)합니다.
- 실제 고객·거래처 정보를 입력하기 전에 불필요한 개인정보는 지우고 사용하세요. 이 데모는 로그인·권한·백업 기능이 없는 연습·시연용 도구입니다.

## 부가세 계산 규칙

- 부가세(10%) = `Math.round(공급가액 × 0.1)` (원 단위 반올림)
- 합계(VAT 포함) = 공급가액 + 부가세
- 요약 카드의 합계는 각 행의 부가세를 더한 값입니다.

## 샘플 데이터와 기대값 (초기 상태)

| # | 장비명 | 구역/라인 | 상태 | 공급가액 | 부가세(10%) | 합계 | 입금완료 |
|---|--------|-----------|------|---------:|------------:|-----:|:--------:|
| 1 | 설비 A-01 (자동 검사기) | 제1라인 | 정상 | 1,200,000 | 120,000 | 1,320,000 | ✔ |
| 2 | 설비 B-02 (정밀 컨베이어) | 제1라인 | 점검예정 | 850,000 | 85,000 | 935,000 | – |
| 3 | 설비 C-03 (유압 프레스) | 제2라인 | 수리중 | 1,500,000 | 150,000 | 1,650,000 | – |
| 4 | 설비 D-04 (비전 센서 유닛) | 제2라인 | 정상 | 640,000 | 64,000 | 704,000 | ✔ |
| 5 | 설비 E-05 (열처리 챔버) | 제3라인 | 점검예정 | 980,000 | 98,000 | 1,078,000 | ✔ |
| | **합계** | | | **5,170,000** | **517,000** | **5,687,000** | 입금 3건 / 미입금 2건 |

- **총 계약 건수**: 5건 (입금완료 3건 · 미입금 2건)
- **당월 청구 합계(VAT 포함)**: 5,687,000원 (공급가액 5,170,000원 · 부가세 517,000원)
- **미수금 합계(VAT 포함)**: 2,585,000원 (미입금 2건 · 공급가액 2,350,000원)

## 라이선스

MIT License · Copyright © 2026 Gopro AI Lab. `LICENSE` 파일을 참고하세요. 자유롭게 사용·수정·재배포할 수 있습니다.

## 전체 설계 프롬프트 키트 (선택)

일할 계산·무상기간·은행 입금 대사·미수금 이월·정기점검 로그·대시보드·백업까지 담은 7탭 미니 ERP를 직접 만들고 싶다면 고프로 AI 랩에서 판매 중인 유료 **전체 설계 프롬프트 키트**를 참고해 보세요.

👉 **전체 설계 프롬프트 키트 보기 → https://ctee.kr/item/store/139371**

---
---

# Equipment Maintenance Mini ERP Lite Demo (English)

> **100% browser-local demo · no server · no external requests · MIT License**

A single-file demo for tracking equipment maintenance contracts: monthly supply amount, 10% VAT, payment status, and outstanding receivables. Just open `index.html` — no installation, account, server, or internet connection is required.

> ⚠️ **Sample data notice** — All five sample rows (Equipment A-01 to E-05) are **strictly fictional** and do not represent any real company, person, equipment, or contract.

## Features

- **3 summary cards**: total contracts (paid vs. unpaid), monthly billing total incl. VAT (supply + VAT breakdown), outstanding total incl. VAT
- **Filter & search**: status filter (All / Normal / Scheduled / In Repair) and search by equipment name or zone/line
- **Contract table**: supply amount, VAT (10%), total incl. VAT, paid checkbox, delete with confirmation
- **Add contract form** with inline validation (name required; zone defaults to `기타`; numeric supply ≥ 0)
- **CSV export**: UTF-8 BOM for Excel (Korean text), RFC-style quoting, formula-injection guard (`'` prefix for values starting with `=`, `+`, `-`, `@`)
- **Restore sample data** with a confirmation dialog

## How it works (zero-server architecture)

- All data is stored **only** in the browser's `localStorage` under the key `mini-erp-lite:v1:contracts`.
- There are **zero network requests**: no backend, no API calls, no external CDNs/fonts/images, no analytics. A `Content-Security-Policy` with `default-src 'none'` blocks outbound connections.
- Data is not synced across browsers or devices. Clearing site data resets the demo.
- The five fictional sample rows are loaded only when no saved key exists yet.

## Files

| File | Purpose |
|------|---------|
| `index.html` | The entire app (HTML + CSS + vanilla JS, zero dependencies) |
| `LICENSE` | MIT License (© 2026 Gopro AI Lab) |
| `README.md` | This document |

## Deploy to GitHub Pages

1. Create a new repository (for example `mini-erp-lite`).
2. Upload `index.html`, `LICENSE`, and `README.md` to the repository root.
3. In the repository, go to **Settings → Pages → Build and deployment**, choose **Deploy from a branch**, select `main` / `/ (root)`, then **Save**.
4. After a minute or two the site is live at `https://<username>.github.io/mini-erp-lite/`.

Or with the command line:

```bash
cd mini-erp-lite
git init
git add index.html README.md LICENSE
git commit -m "Add mini ERP lite demo"
git branch -M main
git remote add origin https://github.com/<username>/mini-erp-lite.git
git push -u origin main
```

## Security & privacy notes

- Every user-entered string is rendered with `textContent` / DOM nodes; the app never uses `innerHTML`, so injected HTML or scripts cannot execute.
- No data leaves the browser.
- CSV export covers the **currently filtered/searched rows**. Numbers are written without thousands separators so Microsoft Excel treats them as numbers.
- Formula injection guard: any text value beginning with `=`, `+`, `-`, `@`, tab, or carriage return is prefixed with a single quote (`'`).

## VAT rule

- VAT (10%) = `Math.round(supply × 0.1)` in KRW; total = supply + VAT. Summary totals sum the per-row VAT.

## Sample data expectations (initial state)

- Total contracts: **5** (3 paid, 2 unpaid)
- Monthly billing total incl. VAT: **5,687,000 KRW** (supply 5,170,000 + VAT 517,000)
- Outstanding total incl. VAT: **2,585,000 KRW** (2 unpaid items; supply 2,350,000)

## License

MIT License © 2026 Gopro AI Lab. See `LICENSE`.

## Full design prompt kit (optional)

Want to build the larger 7-tab mini ERP (prorated billing, free periods, bank reconciliation, receivables, maintenance logs, dashboard, backup)? See the paid **Full Design Prompt Kit** from Gopro AI Lab:

👉 **https://ctee.kr/item/store/139371**
