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

## 현재 등록된 상품 링크 (2026-12-20 기준 · 최신순)

| 순서 | 상품 | 쿠팡 파트너스 단축 링크 |
| --- | --- | --- |
| 06화 | 리빙굿 정전기방지 스프레이 로즈향 (60ml × 10개) | https://link.coupang.com/a/jA6XMgCgGO |
| 03화 | 탐사 3중 단열뽁뽁이 10m | https://link.coupang.com/a/jzOnAwDNqm |
| 02화 | 더클래스 안티포그 자동차 김서림 방지제 | https://link.coupang.com/a/jzOqQ7lGM0 |
| 01화 | 카프 충전식 손난로 보조배터리 (KF-HW1) | https://link.coupang.com/a/jzNMo8NwS4 |

링크 4개는 모두 쿠팡 파트너스 채널 아이디 `TikTokPick`으로 생성된 단축 링크입니다. 05화(성에 제거기)·07화(은박 담요)는 인스타에 올린 뒤 추가합니다.

## 새 상품(다음 화) 추가 방법

1. `index.html`의 `<nav class="list">` 안에서 마지막 카드(`<a class="card" ...> ... </a>`)를 통째로 복사해 아래에 붙입니다.
2. 바꿀 값만 수정합니다.
   - `href` → 새 쿠팡 파트너스 단축 링크
   - `01화` → 다음 화 번호 (`04화` …)
   - `.spec` → 규격·모델명 (없으면 지워도 됩니다)
   - `<h3>` → 상품명, `<p>` → 한 줄 소개
3. 목록 개수가 바뀌면 `<span class="count">4 PICK</span>`의 숫자도 맞춥니다. 새 화는 목록 맨 위(최신순)에 넣습니다.
4. 커밋·푸시하면 1~2분 안에 GitHub Pages에 자동 반영됩니다.

```bash
git add index.html
git commit -m "04화 상품 링크 추가"
git push
```

## 지켜야 할 것

- 하단 고정 고지문(`이 페이지는 쿠팡 파트너스 활동의 일환으로, 이에 따른 일정액의 수수료를 제공받습니다.`)은 지우거나 바꾸지 않습니다.
- 쿠팡파트너스 운영정책상 페이지에 쿠팡 로고·로켓 이미지, `링크 눌러주세요` 같은 직접 클릭 요청 문구는 넣지 않습니다.
- 상품 가격·재고는 수시로 바뀌므로 페이지에 고정 가격을 적지 않습니다.
