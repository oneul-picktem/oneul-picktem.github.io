# 오늘의 픽템 (@oneul_picktem)

인스타그램 릴스에 나온 상품 번호를 입력하면 바로 상품 페이지로 연결되는 모바일용 링크 페이지입니다.

- 주소: <https://oneul-picktem.github.io/>
- 저장소: <https://github.com/oneul-picktem/oneul-picktem.github.io>
- 구성: `index.html` (화면·검색), `data.js` (상품 목록)

## 상품 추가하는 법

`data.js`의 `window.PICKTEM_PRODUCTS` 배열에 한 항목을 추가하고 `main` 브랜치에 올리면 1~2분 안에 반영됩니다.

항목은 다음 여섯 가지입니다.

- `no` — 릴스에 적는 번호와 동일 (앞자리 0이 있어도 없어도 같은 상품: `1` = `01`)
- `name` — 상품 이름
- `desc` — 한 줄 설명
- `url` — 상품 링크. 없으면 `null` (클릭하면 안내 문구만 표시)
- `tag` — 선택. 예: `쿠팡`
- `keywords` — 선택. 검색 동의어 배열

## 배포

GitHub Pages, `main` 브랜치 루트. 올린 뒤 자동 빌드됩니다.

