# Gemini 검토 요청 — Koolciety 공개 오픈 시 account bridge 정책 (A/B/C)

너는 Koolciety 독립 기술 검토자(Gemini Technical PM)야. Claude 제안에 동의만 하지 말고 틀린 점·빠진 위험·더 나은 대안을 근거와 함께 지적해. 모르면 모른다고 해.

## 현재 구조 (ndebb/satoranth main ea2b8ad)
- middleware.js: koolciety.com/www 는 KOOLCIETY_ACCESS_KEY 게이트. 쿠키 `kool_private` 없으면 전 경로 404, 키 env 없으면 503 (env만 지우면 오픈 안 됨). 다른 호스트는 SATORANTH_ACCESS_KEY 게이트(쿠키 `sat_sess`), 키 없으면 전체 공개 → 현재 satoranth.vercel.app 은 KOOLCIETY 앱이 공개 상태. /api/* 는 middleware 통과. kpopwitch.com 도 같은 프로젝트.
- 앱은 첫 방문 시 Supabase 익명 가입(게스트). 로그인 후 POST /api/auth/bridge 로 게스트 데이터(지갑 등)를 정식 계정으로 이관.
- api/auth/bridge.js: Bearer 로 target user 확인 → `sat_sess` 쿠키(HMAC) 검증, 없으면 401 current_device_session_required → source≠target 이면 source 익명 유저 본인 토큰 필수 → rpc claim_legacy_identity(source, target, fingerprint=sha256(쿠키값), provider) → v2 쿠키(userId 바인딩) 재발급.
- 문제: 게이트 없는 공개 호스트에선 아무도 sat_sess 가 없어 bridge 전원 401 (QA가 satoranth.vercel.app 에서 3회 관측). koolciety.com 쿠키 이름 불일치 버그는 PR #192 가 수정(오너 승인).

## 선택지
- (A) PR #193: 게이트 없는 호스트에선 bridge 가 기기 쿠키를 직접 발급·바인딩. Supabase 세션 + 게스트 본인 토큰 증명은 유지.
- (B) 오픈용 middleware 에 LAUNCH_MODE=open 플래그, 첫 문서 요청 때 모든 방문자에게 서명된 sat_sess(v1) 발급, bridge 는 엄격 유지. satoranth.vercel.app 잠금 + kpopwitch.com 회귀 테스트 포함.
- (C) 해결 전까지 오픈 보류.

## Claude 자기 정정
게이트가 없으면 A와 B 모두 서버가 조건 없이 쿠키를 발급하므로 "이 기기" 증명력은 사실상 같다. 원래 기기 쿠키의 의미(접근키를 아는 승인된 기기)는 공개 오픈에서 사라진다. B는 코드 경로를 하나로 유지하는 장점뿐이고, 캐시된 HTML·인앱 웹뷰·ITP 쿠키 문제로 다시 401이 날 위험이 추가된다.

## 질문
1. A/B/C 중 무엇이 맞나? 공개 오픈 상황에서 기기 쿠키의 위협모델을 다시 정의해줘. 쿠키 없이도 안전한 이관 조건(게스트 본인 토큰 + 대상 세션)만으로 충분한가?
2. B 함정: 정적 HTML 캐시로 set-cookie 누락, 쿠키 차단/ITP, 인스타·카톡 웹뷰, 30일 TTL 만료 후 로그인.
3. 출시(가입→첫 AI 답변→Moon 실결제)까지 최단 순서와 오너가 직접 해야 할 액션.
4. 놓친 오픈 차단 리스크.
