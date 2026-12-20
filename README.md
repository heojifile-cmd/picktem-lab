# 픽템연구소 — 무료 링크 허브

`heoji.file` 인스타그램(픽템연구소) 프로필의 **웹사이트(링크)** 칸에 연결하는 한 장짜리 모바일 링크 허브입니다.
GitHub Pages로 무료 배포되며 서버·비용·쿠키·추적 스크립트가 없습니다.

- 배포 주소: https://heojifile-cmd.github.io/picktem-lab/
- 저장소: https://github.com/heojifile-cmd/picktem-lab

## 구성

| 파일 | 설명 |
| --- | --- |
| `index.html` | 페이지 본체 (HTML + CSS 한 파일, 외부 리소스 없음) |
| `.nojekyll` | GitHub Pages가 Jekyll 빌드를 건너뛰도록 하는 빈 파일 |

## 현재 등록된 상품 링크 (2026-12-20 기준 · 최신순 · 6 PICK)

| 순서 | 제품명 | 규격 배지 | 쿠팡 파트너스 단축 링크 |
| --- | --- | --- | --- |
| 1 | 코멧 아웃도어 논슬립 체인 아이젠 | 체인 아이젠 | https://link.coupang.com/a/jCJtu26wU0 |
| 2 | 알뜰공식 비상용 보온 은박 담요 대 | 10개입 | https://link.coupang.com/a/jCFWhuwOnk |
| 3 | 리빙굿 정전기방지 스프레이 로즈향 | 10개입 | https://link.coupang.com/a/jA6XMgCgGO |
| 4 | 탐사 3중 단열뽁뽁이 10m | 10m | https://link.coupang.com/a/jzOnAwDNqm |
| 5 | 더클래스 안티포그 자동차 김서림 방지제 | 120ml | https://link.coupang.com/a/jzOqQ7lGM0 |
| 6 | 카프 충전식 손난로 보조배터리 | KF-HW1 | https://link.coupang.com/a/jzNMo8NwS4 |

링크 6개는 모두 쿠팡 파트너스 채널 아이디 `TikTokPick`으로 생성된 단축 링크입니다.
카드에는 회차 번호(`06화` 등)를 표시하지 않고 제품명만 노출합니다. 차량용 성에 제거기는 인스타에 올리지 않아 제외했습니다.

## 새 상품 추가 방법

1. `index.html`의 `<nav class="list">` 안에서 맨 위 카드(`<a class="card" ...> ... </a>`)를 통째로 복사해 위에 붙입니다(최신순).
2. 바꿀 값만 수정합니다.
   - `href` → 새 쿠팡 파트너스 단축 링크
   - `.spec` → 규격·모델명 (없으면 지워도 됩니다)
   - `<h3>` → 제품명, `<p>` → 한 줄 소개
3. 목록 개수가 바뀌면 `<span class="count">6 PICK</span>` 숫자와 `<meta name="description">`·`og:description`의 개수 표현도 맞춥니다.
4. 커밋·푸시하면 1~2분 안에 GitHub Pages에 자동 반영됩니다.

```bash
git add index.html
git commit -m "상품 링크 추가"
git push
```

## 지켜야 할 것

- 카드에 회차 번호(`01화`, `06화` 등)를 다시 넣지 않습니다 — 제품명만 표시합니다.
- 하단 고정 고지문(`이 페이지는 쿠팡 파트너스 활동의 일환으로, 이에 따른 일정액의 수수료를 제공받습니다.`)은 지우거나 바꾸지 않습니다.
- 쿠팡파트너스 운영정책상 페이지에 쿠팡 로고·로켓 이미지, `링크 눌러주세요` 같은 직접 클릭 요청 문구는 넣지 않습니다.
- 상품 가격·재고는 수시로 바뀌므로 페이지에 고정 가격을 적지 않습니다.
