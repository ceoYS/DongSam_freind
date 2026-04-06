# 건설현장 보드판 OCR 자동화 — Landing Page Rules

## Product Context
- 건설 현장 동산보드판 사진을 업로드하면 AI가 텍스트를 자동 인식하여 엑셀로 변환
- 사진 증빙 자동 매칭, 건설 용어 오타 교정 포함
- 타겟: 건설 현장 관리자, 공무 담당자, 경영지원팀
- 경쟁자: 동산보드판(촬영만), 콘보(사진대지)
- 우리 포지션: "촬영 이후의 모든 것" — 데이터 추출 + 엑셀 변환 + 사진 매칭

## Tone & Voice
- 건설 현장 실무자에게 말하듯 직접적이고 솔직하게
- 기술 용어 최소화, "엑셀", "사진", "보드판" 같은 현장 언어 사용
- 공포/손실 프레이밍 활용 (시간 낭비, 오기입 리스크, 야근)

## Design System
- Theme: Dark (건설 현장의 견고함 + 프리미엄 신뢰감)
- Background: #0a0a0a (primary), #111111 (cards), #161616 (code/accent bg)
- Accent: #FF6B35 (주황 — 건설 현장 안전 컬러, CTA 강조)
- Accent Secondary: #FFB800 (골드 — 데이터/가치 강조)
- Text: #ffffff (heading), #cccccc (body), #999999 (caption)
- Font: 'Pretendard', -apple-system, sans-serif
- Section padding: 80px 0 (mobile) / 120px 0 (desktop)
- Max content width: 960px
- Border-radius: 16px (cards), 8px (buttons), 50% (icons)
- CTA button: background #FF6B35, color #fff, padding 16px 32px, font-weight 700

## Section Order (DO NOT CHANGE)
Hero → Pain/Problem → Solution Demo → How It Works (3 Steps) →
Before-After → Social Proof/Numbers → Pricing → FAQ → Final CTA → Footer

## CTA Rules
- Primary CTA text: "지금 무료로 시작하기 →"
- Secondary CTA text: "보드판 사진 보내고 엑셀 받기 →"
- All CTA hrefs: [앱스토어 또는 PWA 링크 — 배포 후 교체]
- Placeholder href during dev: "#cta"
- Every CTA: target="_blank" rel="noopener noreferrer"
- Minimum 6 CTA buttons across entire page
- CTA 옆에 리스크 제거 문구: "무료 · 설치 5초 · 사진 3장이면 충분합니다"

## Code Rules
- Single HTML file, embedded <style> and minimal <script>
- Mobile-first responsive (breakpoints: 768px, 1024px)
- No external CSS/JS frameworks
- Google Fonts: Pretendard via CDN
- All images: lazy loading, alt text required
- Korean text: correct 띄어쓰기
- Semantic HTML: h1(1개) → h2(섹션별) → h3

## Evaluation Criteria
1. CTA 버튼 ≥ 6개, 모두 동일 href
2. 모바일 375px에서 모든 텍스트 가독성, CTA 탭 가능 (44x44px+)
3. 가로 스크롤 없음 (320px~1440px)
4. Color contrast ≥ 4.5:1
5. No AI slop: 보라색 그라디언트, 제네릭 일러스트, glassmorphism 금지
6. 건설 현장 실무자가 3초 내에 "이거 나한테 필요한 거다" 느낄 것

## File Safety
- DO NOT change section order
- DO NOT modify copy unless explicitly asked
- DO NOT add external dependencies