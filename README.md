# Hong Kong day route — interactive Mapbox map

Интерактивная карта однодневного маршрута по Гонконгу (14 основных точек).

## Публикация на GitHub Pages

1. В Mapbox создай новый public token:
   - URL restriction: `https://andypogoreloff-collab.github.io/*`
   - scopes: `styles:tiles`, `styles:read`, `fonts:read`
   - не используй неограниченный Default Public Token.
2. GitHub → Settings → Secrets and variables → Actions → New repository secret.
3. Имя секрета: `MAPBOX_TOKEN`; значение — новый ограниченный `pk.` token.
4. GitHub → Settings → Pages → Build and deployment → Source: GitHub Actions.
5. Workflow опубликует сайт после push в `main`.

Ожидаемый адрес: `https://andypogoreloff-collab.github.io/Honkkog/`

Токен не хранится в репозитории: workflow создаёт config.js только во время публикации. Public token виден в браузере, поэтому URL restriction обязателен.

## Актуальная последовательность

- West Kowloon → Harbour City → Avenue of Stars → Star Ferry → Central Pier 7.
- Пешком через One Dim Sum, Man Mo Temple и Hollywood Road к Western Market Tram Terminus.
- Ding Ding eastbound: Western Market → Pedder Street.
- Пешком к Central Pier 5; двухэтажный Citybus №15 до The Peak.
- Peak Tower; спуск на Peak Tram до Garden Road; MTR Hong Kong → Kowloon и пешком до West Kowloon.
- Отправление G6505 по исходному плану — 22:26; время сверить с билетом.

## Реализовано

- 14 нумерованных точек.
- Фильтры: пешком, Star Ferry, Ding Ding, Citybus 15, Peak Tram, MTR.
- Наведение/нажатие на точку или линию показывает информацию.
- Боковая панель сворачивается; на мобильном открывается как нижняя панель.
- Citybus 15 от Central Pier 5 до The Peak восстановлен через последовательность официальных остановок и дорожную геометрию Mapbox.
- Встроено ориентировочное расписание с резервом до поезда G6505.

## Ограничения точности

- Пешие участки рассчитаны по пешеходной сети Mapbox.
- Линия Citybus 15 построена через последовательность официальных остановок и дорожную сеть Mapbox; это не GPS-трек автобуса.
- Линия Ding Ding построена по дорожному коридору между остановками; это не GPS-трек трамвая.
- Линия Peak Tram сглажена по координатам шести станций; точную KML-геометрию следует подставить отдельно.
- Линия MTR между Hong Kong и Kowloon показана схематично под гаванью.
- Линия Star Ferry показана как схема перехода между причалами.

## Источники

- Citybus route 15: https://www.citybus.com.hk/routes/routeinfo.aspx?company=7&intLangID=1&route=15&routenumber=15&routetype=D&searchtype=1&textOnly=true
- Transport Department KML dataset: https://data.gov.hk/en-data/dataset/hk-td-tis_24-routes-fares-kml
- Peak Tram KML: https://static.data.gov.hk/td/routes-fares-kml/KML_PTRAM.zip
- MTR Tung Chung Line: https://www.mtr.com.hk/en/corporate/operations/route_tcl.html
- West Kowloon Station access: https://www.td.gov.hk/en/transport_in_hong_kong/land_based_cross_boundary_transport/access_to_hong_kong_west_kowloon_station/index.html

Карта предназначена для планирования и ориентации, а не заменяет актуальные указатели операторов.
