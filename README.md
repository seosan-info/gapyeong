# 가평군 생활정보 — `gapyeong`

경기도 가평군(1읍 5면) 생활정보를 한 장에 모은 정적 사이트입니다.
`seosan-info` 지역 생활정보 사이트 공통 구조(9개 탭 · 2026-12-12 슬림화 UI)를 그대로 따릅니다.

- 주소(개통 후): `https://seosan-info.github.io/gapyeong/`
- 상단 허브: `/gyeonggi/?me=1` (경기도 통합생활정보)
- 맨 위 띠배너: `https://seosan-info.github.io/hotdeal/` (`data-hotdeal-topbar="1"`, 모바일 41px · PC 40px)

## 탭과 수록량 (2026-12-12 기준)

| 탭 | 수량 | 출처 |
|---|---|---|
| 🏥 병의원·약국 | 123곳 (약국 29 · 치과 22 · 보건기관 21 · 일반의원 15 · 한의원·한방 15 · 병원·요양병원 9 · 정형외과·외과 5 · 내과·가정의학과 4 · 피부과·비뇨기과·신경과 2 · 안과·기타 1) | 카카오맵 가평군 전수(군 전체 + 6개 읍·면 교차) + 건강보험심사평가원·E-Gen 진료시간 교차(카카오 panel3) |
| 🛒 마트·편의 | 227곳 (편의점 149 · 동네마트 61 · 대형마트·슈퍼 7 · 전통시장 6 · 생활·편의 4) | 카카오맵 |
| 💪 운동·체육 | 123곳 (골프 65 · 공공체육·수영 24 · 태권도·무예 14 · 헬스 12 · 요가·필라테스 8) | 카카오맵 |
| 🛝 놀이터·키즈 | 37곳 (근린공원·놀이터 32 · 키즈카페 5) | 카카오맵 |
| 🚗 나들이 | 486곳 (1시간 136 · 1~2시간 286 · 2~3시간 64) | 카카오맵 여행 카테고리 + OSRM 실제 도로 소요시간(가평군청 출발, ×1.03 보정) · 아침고요수목원·쁘띠프랑스·이탈리아마을·자라섬·남이섬 선착장·가평레일파크·호명호수·용추계곡 포함 |
| 🎉 축제·공연 | 4건 (축제·행사 2 · 공연 1 · 전시 1) | 아침고요수목원 공식(오색별빛정원전·겨울동화), 쁘띠프랑스·이탈리아마을 보도자료(2026-12-06) — 2026-12-12 ~ 2027-03-01 창 |
| 🎁 내주변할인 | 36개 브랜드 · 99개 지점 | 브랜드 공식 2026년 12월 이벤트 + 카카오맵 가평 매장 실측 |
| 🚌 버스노선표 | 62개 노선 · 정류장 2,984곳(50개 노선) + 광역버스 9개 노선 시간표 | 국토교통부 TAGO(가평군 `31370`) 노선·정류장 + 노선별 경유 정류소 순서 교차, 가평군 공식 운행시간표(2026-03) 잠실·청량리 시각 |
| 🔥 실시간핫딜 | 12카드 | `hotdeal/deals.json` 실시간 연동, 인피드 `litt.ly/coupanghalin` 유지 |

## 파일

- `index.html` — 빌드 산출물(데이터 내장, 약 1.0MB)
- `index.template.html` — 템플릿(`const DATA = __DATA__;` 자리 표시자)
- `data-clinic.js` — 병의원·약국 분리 데이터(`window.GAPYEONG_CLINIC`, 123곳)
- `routes.json` — 노선·정류장(노선도 모달, 50개 노선·2,984개 정류장)
- `guide/` — 주제별·읍·면 정적 SEO 페이지 16개(읍·면 6곳), `sitemap.xml`, `robots.txt`

## 데이터 갱신 방법

`/workspace/gp/build/` 의 수집·조립 스크립트를 씁니다.

```
python3 build/clinic_harvest2.py   # 카카오맵 병의원·약국 (군 전체 + 읍·면별)
python3 build/panel_fetch.py       # 진료시간(심평원·E-Gen)
python3 build/cat_harvest.py mart big,small,market,cvs,life
python3 build/cat_harvest.py fit public,gym,yoga,golf,martial
python3 build/cat_harvest.py park play,kids
python3 build/tour_harvest.py      # 나들이 후보(3시간 권역)
python3 build/kids_build.py        # OSRM 실제 소요시간 → kids_selected.json
python3 build/bus_build.py         # TAGO 노선·정류장 → routes.json
python3 build/bus_term.py          # 가평군 공식 시간표 → 시외·광역 시각
python3 build/clinic_build.py      # → data-clinic.js
python3 build/data_build.py        # → index.html
python3 tools/gen_guide.py         # → guide/, sitemap.xml
```

## 확인 사항

- 개인 휴대전화(`010`) 번호는 수집 단계에서 지웁니다(화면·검색·가이드 0건).
- 위치 스샷 팝업 3탭(삼성 인터넷·갤럭시 크롬·아이폰 사파리), 푸터 제보 폼은 `가평군` 프리필.
- `무료주차` 필터·태그·문구는 쓰지 않습니다(0건).
- 상단 할인정보 링크는 쿠팡 파트너스 활동의 일환으로 수수료를 받을 수 있다는 문구를 1회 표시합니다.
