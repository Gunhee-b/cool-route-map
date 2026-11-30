# Cool-Route Digital Twin — Seoul · Madrid

Team OnEvolution — Part 3: Pedestrian Cool-Route Map

거리별 체감온도·기온·그늘 비율을 색으로 보여주고, 시범 이동 3건의 **최단경로 vs 쿨루트**를 비교하는 웹 지도입니다.

## 구성

| 파일 | 내용 |
|---|---|
| `index.html` | Project home page (English) linking the cool-route map and the 3D digital twin. Theme: Start Bootstrap Agency (MIT), files in `assets/` |
| `cool-route/index.html` | Leaflet 기반 쿨루트 지도 (빌드 불필요) |
| `cool-route/seoul_walkable_streets.geojson` | 서울 중구·명동 보행 구간 1,424개 |
| `cool-route/seoul_cool_paths.geojson` | 서울 시범 이동 3건의 최단경로/쿨루트 |
| `cool-route/madrid_walkable_streets.geojson` | 마드리드 센트로·솔 광장 보행 구간 1,966개 |
| `cool-route/madrid_cool_paths.geojson` | 마드리드 시범 이동 3건의 최단경로/쿨루트 |
| `README.txt` | 데이터 설명 (좌표계 WGS84, 속성 목록) |

## 로컬에서 보기

`fetch()`로 GeoJSON을 불러오므로 파일을 더블클릭하면 열리지 않습니다. 폴더에서 간이 서버를 띄우세요.

```bash
python3 -m http.server 8000
# 브라우저에서 http://localhost:8000  (/cool-route/, /twin/)
```

## 배경지도 출처

© OpenStreetMap contributors (CARTO 키를 넣으면 © CARTO 추가)

## 3D 디지털 트윈 (`twin/`)

서울(종로)·마드리드(솔·라바피에스) 1.8 km 영역의 3D 디지털 트윈입니다. 건물·나무를 3D로 보여주고, 20 m 격자의 기온·체감온도(UTCI), S-DoT 실측 센서, 최단경로 vs 쿨루트를 시간대(10·13·16시)별로 비교합니다.

- 첫 페이지: `twin/index.html` → 배포 후 `/twin/`
- 도시별 뷰어: `twin/seoul/`, `twin/madrid/`
- 생성 방법: heat_twin 패키지에서 `python tools/export_site.py --config config_seoul.yaml config_madrid.yaml --out <이 저장소>/twin`
- 배포: 빌드 단계 없는 정적 사이트입니다. Vercel에서 이 저장소를 Import하고 Framework Preset을 **Other**로 두면 `main`에 push할 때마다 자동 배포됩니다. 설정은 `vercel.json`.

## Site structure

| Path | Content | By |
|---|---|---|
| `/` | Home: story, explore cards, findings, team | Team OnEvolution |
| `/heat-map/` | Urban morphology, Landsat + Random Forest heat model, SHAP, feels-like maps | Raquel Triana |
| `/twin/` | 3D digital twins of Seoul and Madrid, sensor temperature model | Gunhee Bae |
| `/cool-route/` | 2D cool-route map | Stefan Modola |
| `/solutions/` | Heat factors and social measures; pedestrian measures and route results | Jinseo Koo, Ahyun You |
