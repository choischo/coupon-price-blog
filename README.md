# 쿠폰·상품권 시세 비교 블로그

모바일상품권·기프티콘 **오늘의 매입가 vs 카카오 선물하기 90% 환불**을 비교하는 정적 블로그입니다.
GitHub Pages로 `main` 브랜치 루트(`/`)에서 자동 배포됩니다.

- 사이트 주소: https://choischo.github.io/coupon-price-blog/
- 저장소: https://github.com/choischo/coupon-price-blog

## 폴더 구조

```
index.html                                         시세표 · 실수령액 계산기 · 글 목록 · 안전 수칙
posts/2026-12-22-starbucks-shinsegae-compare.html  1편: 스타벅스 e카드·신세계 모바일상품권 비교
assets/style.css                                   공용 스타일 (라이트/다크 모드·반응형, 외부 CDN 없음)
sitemap.xml                                        검색엔진 사이트맵
robots.txt                                         크롤링 허용 + 사이트맵 위치
.nojekyll                                          Jekyll 처리 없이 정적 파일 그대로 배포
```

## 자주 하는 업데이트

### 1) 오늘의 시세 갱신 (매일)

`index.html`에서 아래 세 곳을 같은 숫자로 맞춥니다.

1. **시세표** `<table class="rates">` 행: 상품권 이름 · 매입률(`rate-num`, `width`) · 실수령액 · 90% 환불 대비 · 한 줄 판단
2. **계산기** `<select id="product">` 옵션의 `value`(매입률)와 `<script>` 안 `PRODUCTS` 배열의 `rate`
3. 머리말·표 캡션·푸터 고지의 기준 시각(예: `2026년 12월 22일 19:09`)

> 기준선인 카카오 공식 환불(90.0%)은 그대로 두고, 각 상품권 매입률이 90%보다 높은지 낮은지만 보면 됩니다.
> 90% 이상 행은 `pill good`, 90% 미만 행은 `tr class="is-low"` + `pill bad`로 표시합니다.

### 2) 새 글 추가

1. `posts/YYYY-MM-DD-제목.html` 파일을 만듭니다.
   - 기존 글 `posts/2026-12-22-starbucks-shinsegae-compare.html`을 복사해 제목·메타·본문만 바꾸는 방법이 가장 빠릅니다.
   - `<link rel="stylesheet" href="../assets/style.css">`, `<link rel="canonical">`, Open Graph `og:url`을 새 주소에 맞게 수정하세요.
2. `index.html`의 `<section id="posts">`에 글 카드(`<article class="post-card">`)를 추가합니다.
3. `sitemap.xml`에 `<url>` 항목을 추가합니다.
4. 커밋 메시지에 날짜와 바뀐 내용을 짧게 적습니다(예: `시세 갱신 2026-12-23`).

### 3) 배포

```bash
git add -A
git commit -m "시세 갱신 2026-12-23"
git push origin main
```

`main`에 push하면 1~2분 안에 GitHub Pages가 자동으로 다시 배포합니다.
확인: <https://choischo.github.io/coupon-price-blog/>

## 지켜야 할 원칙

- **개인 정보 금지**: 이름·전화번호·이메일·주소·계좌번호 등은 페이지에 넣지 않습니다.
- **공개 시세 고지 유지**: 모든 페이지 하단에 "공개 시세 참고용 · 신청 직전 각 업체 고시가 재확인 필수" 문구를 유지합니다.
- **외부 의존 최소화**: 폰트·스크립트 CDN 없이 HTML/CSS/바닐라 JS만으로 동작합니다.
- **표현 주의**: 특정 업체를 보증하거나 수익을 보장하는 문구는 쓰지 않습니다.

## GitHub Pages 설정 확인

저장소 **Settings → Pages**에서 Source가 `Deploy from a branch` → `main` / `/ (root)`로 되어 있으면 됩니다.
