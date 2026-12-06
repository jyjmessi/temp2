# 만원의 본전 추천템 모음

같은 값이면 진짜 본전 뽑는 아이템만 골라 비교하는 쇼핑 쇼츠 채널 **만원의 본전**(@manwon_pick)의 추천템 링크 모음 페이지입니다.

- 유튜브: https://www.youtube.com/@manwon_pick
- 인스타그램: https://www.instagram.com/manwon_pick/
- 틱톡: https://www.tiktok.com/@manwon_pick

## 구성

- `index.html` — 링크 모음 페이지 (모바일 최적화, 단일 파일 · 외부 라이브러리 없음)
- `assets/` — 채널 아이콘, 파비콘, 공유 미리보기 이미지

## 운영

쇼츠가 올라갈 때마다 `index.html`의 카드 목록 **맨 위**에 새 편을 추가합니다.

```html
<article class="card" id="ep11">
  <div class="top">
    <span class="ep">EP.11</span>
    <span class="cat">아이콘 카테고리</span>
    <span class="new">NEW</span>
  </div>
  <h3 class="name">제품명</h3>
  <p class="hook">한 줄 후킹</p>
  <ul class="specs"><li>스펙1</li><li>스펙2</li></ul>
  <div class="buy">
    <div class="price">가격<small>원</small></div>
    <a class="btn" href="쿠팡파트너스단축링크" target="_blank" rel="nofollow sponsored noopener">최저가 보러가기</a>
  </div>
  <a class="video" href="유튜브쇼츠URL" target="_blank" rel="noopener">▶ 영상으로 보기</a>
</article>
```

새 편을 추가할 때 `NEW` 배지는 직전 편에서 떼고 새 카드에만 붙입니다.

## 표기 원칙

- 페이지 상단에 쿠팡 파트너스 대가성 문구를 원문 그대로 표시합니다.
- 가격은 영상 제작 시점 기준이며, 변동 안내 문구를 함께 둡니다.
- 개인정보(실명·연락처·이메일)는 페이지와 저장소 어디에도 넣지 않습니다.

## 배포

현재 라이브 주소: https://jyjmessi.github.io/ammora-swap/manwon/

2026-12-06 기준, 이 GitHub 연결은 저장소 생성·Pages 설정 권한이 없어 **Pages가 이미 켜져 있는 `jyjmessi/ammora-swap` 저장소의 `gh-pages` 브랜치 `/manwon/` 폴더**로 배포했습니다. (루트 파일은 건드리지 않음)

```bash
git clone --branch gh-pages --depth 1 https://github.com/jyjmessi/ammora-swap.git
cd ammora-swap && mkdir -p manwon
cp -r <이 폴더>/index.html <이 폴더>/assets manwon/
git add manwon && git commit -m "Update 만원의 본전 추천템 모음" && git push origin gh-pages
```

주의: `ammora-swap`을 다시 배포하면 `/manwon/` 폴더가 지워질 수 있습니다. 그때는 위 명령으로 다시 올리면 됩니다. 영구 주소로 옮기려면 `manwon-pick` 저장소를 만들어 `https://jyjmessi.github.io/manwon-pick/` 로 배포하고, 쿠팡 파트너스 채널 URL도 함께 바꿔 주세요.

## 라이선스

페이지 코드는 자유롭게 사용하되, 상품 이미지·상표는 각 권리자에게 있습니다.
