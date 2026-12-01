# 법적 문서 (개인정보처리방침·이용약관)

앱과 스토어에 내는 법적 문서입니다. 외부 라이브러리·폰트·스크립트 없이 단일 HTML 파일로 동작하므로
어떤 정적 호스팅에도 그대로 올릴 수 있습니다.

| 파일 | 문서 | 언어 |
| --- | --- | --- |
| `index.html` | 문서 목록(랜딩) | 한/영 |
| `privacy.ko.html` | 개인정보처리방침 | 한국어 |
| `privacy.en.html` | Privacy Policy | English |
| `terms.ko.html` | 이용약관 | 한국어 |
| `terms.en.html` | Terms of Service | English |

- 시행일 2026-12-01 · 문서 버전 1.2
- 사업자: 루프앤메이크 (LOOPNMAKE) · 대표 유재영 · fksak80@gmail.com
- 기준 주소(앱 기본값): `https://jaeyeong94.github.io/subcut/legal/`
  - `src/config.ts` 의 `LEGAL_BASE_URL`, 또는 `EXPO_PUBLIC_LEGAL_BASE_URL` 로 덮어쓸 수 있습니다.
- 앱 연결 위치: `app/paywall.tsx`(하단 링크 4개), `app/index.tsx`(푸터). 링크 정의는 `src/lib/legal.ts`.

## 공개 호스팅 — 확인 결과와 선택지 (2026-11-30 기준)

`jaeyeong94/subcut` 은 **private** 레포입니다. GitHub Pages 는 **public 레포**에서는 무료 계정도 쓸 수 있지만,
**private 레포의 Pages 는 GitHub Pro 이상**이 필요합니다. 현재 GitHub App 토큰으로는
`GET /repos/jaeyeong94/subcut/pages` 가 403(`Resource not accessible by integration`)이라
계정 요금제·Pages 설정을 API 로 확인할 수 없었습니다. 즉 **현재 그대로는 Pages 호스팅이 보장되지 않습니다.**

선택지 (위에서부터 권장):

1. **public 레포 하나를 법적 문서 전용으로 만들기** — `subcut-legal` 같은 이름, 이 폴더만 커밋,
   Settings → Pages → Source: `Deploy from a branch` / `main` / `/ (root)`.
   주소: `https://jaeyeong94.github.io/subcut-legal/` → 앱에서 `EXPO_PUBLIC_LEGAL_BASE_URL=https://jaeyeong94.github.io/subcut-legal`
   로 지정. (주의: 새 public 레포 생성은 사용자 확인이 필요한 작업입니다.)
2. **GitHub Pro 로 전환** — 이 레포 Settings → Pages → Source: `main` / `/docs`.
   주소가 `https://jaeyeong94.github.io/subcut/legal/` 가 되어 앱 기본값과 일치합니다.
3. **다른 정적 호스팅** — Cloudflare Pages, Netlify Drop, Vercel 등에 이 폴더를 그대로 올립니다.
   로그인 없이 열리고 HTTPS 면 스토어 심사 요구사항을 충족합니다.

어떤 방법을 쓰든 **스토어 등록정보의 개인정보처리방침 URL 과 앱 안 링크가 같은 문서**를 가리켜야 합니다.
URL 을 정한 뒤 `EXPO_PUBLIC_LEGAL_BASE_URL` 을 EAS 환경변수(development/preview/production)에 넣고 빌드하세요.

## 제출 전에 채워야 할 것

- [ ] 사업자등록번호 · 사업장 주소 · 대표 전화 (이용약관 하단 "사업자 정보") —
      전자상거래법상 유료 콘텐츠 판매자는 표시 의무가 있습니다. 현재 문서에는 상호·대표자·이메일만 있습니다.
- [ ] 개인정보 보호책임자 연락처가 실제 수신되는지 확인 (fksak80@gmail.com).
- [ ] RevenueCat 이 실제로 처리하는 항목과 문서 §2-2·§6 표가 일치하는지 대시보드에서 확인.
- [ ] 문서 URL 을 정한 뒤 `docs/store/metadata.md` 의 URL 항목과 앱 환경변수를 같은 값으로 맞추기.
- [ ] (권장) 법률 검토 — 유료 구독을 파는 앱이므로 변호사 검토를 권합니다. 이 문서는 법률 자문이 아닙니다.

## 문구를 고칠 때

- 앱의 실제 동작과 다르게 쓰면 스토어 심사(데이터 안전성·개인정보 영양표)에서 반려됩니다.
  특히 **알림 접근(NotificationListenerService)**, **클립보드 읽기**, **RevenueCat 전송 항목**은
  코드(`modules/subcut-notification-listener`, `src/hooks/useClipboardDetector.ts`, `src/services/purchases.ts`)와
  반드시 같아야 합니다.
- 한국어·영어 문서의 내용을 함께 고칩니다.
