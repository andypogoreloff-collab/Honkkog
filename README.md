# Hong Kong day route — interactive Mapbox map

Интерактивная карта однодневного маршрута по Гонконгу на 3 января 2027 года.

## Публикация на GitHub Pages

Mapbox token хранится в GitHub Actions Secret `MAPBOX_TOKEN`; он не включается в репозиторий. После push в `main` GitHub Actions публикует содержимое `site/`.

Ожидаемый адрес: https://andypogoreloff-collab.github.io/Honkkog/

## Актуальная последовательность

- West Kowloon Station → Harbour City → памятник Брюсу Ли → Avenue of Stars и набережная.
- Star Ferry: Tsim Sha Tsui Pier → Central Pier 7.
- Пешком: Central / Pedder Street / инсталляция Louis Vuitton → Central–Mid-Levels Escalators → One Dim Sum → Man Mo Temple.
- Пешком к Western Market Tram Stop; Ding Ding eastbound до Causeway Bay / SOGO.
- Ding Ding westbound обратно до Pedder Street.
- Двухэтажный Citybus 15C от Pedder Street до Garden Road Peak Tram Station.
- Peak Tram вверх до Victoria Peak; посещение Peak Tower; Peak Tram вниз до Garden Road.
- Пешком до Hong Kong Station; MTR до Kowloon Station; пешком до West Kowloon Station.
- Отправление G6505 — 22:26; время сверить с билетом.

## Реализовано

- 19 нумерованных точек и отдельные маркеры транспортных узлов/остановок.
- Цветовые фильтры: пешком, Star Ferry, Ding Ding, Citybus 15C, Peak Tram, MTR.
- Наведение/нажатие на точку показывает её описание; наведение/нажатие на линию показывает вид транспорта, участок, ориентировочное время и примечание.
- Панель маршрута сворачивается и не перекрывает карту постоянно; на мобильных устройствах открывается как нижняя панель.
- В расписании отражён новый порядок точек и возвращение от SOGO на Ding Ding до Pedder Street с пересадкой на Citybus 15C.
- Citybus 15C имеет официальные остановки Pedder Street и Garden Road Peak Tram Station; это связка до нижнего терминала Peak Tram.

## Ограничения точности

- Пешеходные участки построены по пешеходной сети Mapbox.
- Линии Ding Ding показаны как схематический коридор по уличной сети, не GPS-трек.
- Citybus 15C показан по дорожной геометрии Mapbox между официальными остановками, не GPS-трек автобуса.
- Линии Peak Tram и MTR схематические; линия MTR под гаванью не является точной геометрией тоннеля.
- Линия Star Ferry схематическая между причалами.
- Инсталляция Louis Vuitton может быть временной; её наличие к январю 2027 нужно перепроверить.
- Время движения и расписание транспорта на 3 января 2027 не гарантируются; проверять у операторов перед поездкой.

## Источники

- Citybus 15C: https://www.citybus.com.hk/routes/routeinfo.aspx?company=7&intLangID=1&route=15C&routenumber=15&routetype=D&searchtype=1
- Hong Kong Tramways: https://www.hktramways.com/
- Star Ferry: https://www.starferry.com.hk/
- Peak Tram: https://www.thepeak.com.hk/en/getting-to-the-peak/transportation
- MTR Tung Chung Line: https://www.mtr.com.hk/en/corporate/operations/route_tcl.html
- Mapbox Directions API: https://docs.mapbox.com/api/navigation/directions/

Карта предназначена для планирования и ориентации, а не заменяет актуальные указатели операторов.
