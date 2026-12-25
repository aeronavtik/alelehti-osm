# Promolet.fi OSM export (Финляндия)

Suomen kauppojen viikoittainen poiminta OpenStreetMapista [Promolet.fi-palvelun kauppakarttaa](https://promolet.fi/kaupat/) varten:
ruokakaupat ja kauppakeskukset, apteekit, erikoisliikkeet, maamerkit ja pullonpalautusautomaatit. Tiedostot ovat GitHub Pagesissa
Overpass API:n vastauksen muodossa, kuvaus: https://aeronavtik.github.io/promolet-fi-osm/. Tiedot © OpenStreetMapin tekijät, ODbL.
[Promolet.fi](https://promolet.fi/) kokoaa suomalaisten kauppaketjujen tarjouslehdet yhteen paikkaan.

Еженедельная выгрузка из OpenStreetMap для [карты магазинов](https://promolet.fi/kaupat/) сайта Promolet.fi: продуктовые магазины
и торговые центры, аптеки и магазины товаров для дома, ремонта и авто, ориентиры (вокзалы, автовокзалы, рынки, ратуши, больницы,
почта, церкви, музеи) и автоматы приёма тары (pullonpalautusautomaatit) — только Финляндия с Аландами, обрезка по официальной границе.

Копия [aeronavtik/promolet-pl-osm](https://github.com/aeronavtik/promolet-pl-osm) (выгрузка promolet.pl) с финскими
границей (`ISO3166-1=FI`), тегами `name:fi` / `name:sv` и сетями (спорт и электроника: Intersport, Clas Ohlson, Biltema, Jula, Motonet, Puuilo, Rusta, Tokmanni).

Зачем: все точки карты promolet.fi берутся из OSM (сайты сетей не обходим). Без выгрузки сайт ходит в общие серверы
Overpass по 8 прямоугольникам, а они часто перегружены (13.12.2026 первый импорт так и не прошёл).

Каждую ночь (00:45 UTC) GitHub Actions:

1. скачивает свежую выгрузку Финляндии с [Geofabrik](https://download.geofabrik.de/europe/finland.html) (~600 МБ);
2. вырезает Финляндию по границе и оставляет нужные объекты утилитой [osmium](https://osmcode.org/osmium-tool/);
3. `build.php` пишет файлы в формате ответа Overpass API (`food.json`, `other.json`, `places.json`, `meta.json`);
4. публикует их на GitHub Pages.

Если объектов подозрительно мало (продуктовых меньше 2 500 или прочих меньше 1 000), выгрузка не публикуется,
и на Pages остаются прежние файлы.

## Настройка (один раз)

1. Создайте на GitHub **публичный** репозиторий `promolet-fi-osm` и загрузите в него содержимое этой папки, включая `.github/`.
2. **Settings → Pages → Build and deployment → Source: GitHub Actions.**
3. **Actions → OSM export → Run workflow** — первый запуск вручную.
4. Проверьте, что открывается `https://aeronavtik.github.io/promolet-fi-osm/meta.json`.

Сайт ищет выгрузку по этому адресу сам (`OsmData::exportUrl`, настройка `stores.osm_export` его меняет). Пока
адрес не отвечает, импорт идёт через Overpass; когда выгрузка появится — сайт загружает каждый новый выпуск (раз в неделю).
