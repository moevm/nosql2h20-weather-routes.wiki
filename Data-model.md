# NoSQL model
![](https://psv4.userapi.com/c856216/u139938256/docs/d9/c7e2c15d52f8/graph_4.png?extra=yj4XfhqTkUDLptSh69yZbh4m-QntdnaqYDQ84wNbrfal8w3GHy4KPM2qb0VFFOmtCEEJy_VSrwTe81wLTPdhP5yQtEJOTFttJkpbytomqVtmiVVuqJ8ckNJfGC7j2D_rNmn0528zLd93LAh3ZQuN0paX)

## Сущности
#### Point - вершина графа, точка на карте:

osm_id (Integer) - идентификатор точки в OpenStreetMap;
 
lon (Float) - долгота точки;

lat (Float) - широта точки;

precipitation_value (Integer) - количество осадков в данной точке.

#### WAY- связь, описывающая путь между точками:

osm_id (Integer) - идентификатор пути в OpenStreetMap;

#### Building - вершина графа, здание на карте:

inner_way_id (Integer) - идентификатор пути, который объединяет точки внутри здания;

outer_way_id (Integer) - идентификатор пути, который объединяет точки снаружи здания;

street (String) - название улицы;

house_number (String) - номер дома;

#### START_POINT- связь, соединяющая описание здания с первыми точками путей, которые в него входят.

way_id (Integer) - идентификатор пути

## Размер данных
Vpoint = V_id + Vosm_id + Vlon + Vlat+ Vp_val = 4B + 8B + 4B+ 4B + 8B = 28B

Vway = V_id + Vosm_id = 4B + 8B = 12B

В среднем название улицы содержит 15 символов, а номер дома - 3 символа => Vstreet = 12B, Vhouse_number = 3B:

Vbuilding = V_id + Vinner_way_id + Vouter_way_id + Vstreet + Vhouse_number = 4B + 8B + 8B + 12B + 3B = 35B

Vstart_point = V_id + Vway_id = 4B + 8B = 12B

В среднем одна точка соединена с тремя другими точками:

 V1 = Vpoint + 3 * Vway = 64B

Каждое здание соединено с двумя точками:

V2 = Vbuilding + 2 * Vstart_point = 35B + 12B = 59B

### Направление роста модели при увеличении количества объектов
При хранении графа с N точками и B зданиями его размер:

 V(N, B) = V1 * N + V2 * P = N * 64B + B * 59B

### Избыточность модели

Фактический объем данных при хранении графа с N точками и B зданиями:

Vfact(N, B) = N * 64B + B * 59B

Чистый объем данных при хранении графа с N точками и B зданиями:

Vclear(N, B) = N * (24B * 3 * 8B) + B * (31B + 2 * 8B) = N * 48B + B * 47B

Избыточность при N = 20B

Vexcess(20B, B) = (N * 20 * 64B + B * 59B) / (B * 20 * 48B + B * 47B) = 1339/1007 = 1.32

## Запросы
### Общие
Получение информации о точке c **osm_id = point_osm_id**.

`MATCH(a {osm_id:point_osm_id}) RETURN a.lat as latitude, a.lon as longitude, a.pracipitation_value as precipitation_value`


Создание пары точек и пути.

`CREATE (c:Point {osm_id: point1_osm_id, lat: point1_lat, lon: point1_lon, precipitation_value: point1_precipitation_value})-[:way]->(b:Point {osm_id: point2_osm_id, lat: point2_lat, lon: point2_lon, precipitation_value: point2_precipitation_value})`

### Use-case запросы:

Поиск точки, максимально близкой к точке с координатами **lat = point_lat** и **lon = point_lon**. Количество запросов - 1.

`MATCH (a) WHERE distance(point({latitude: a.lat, longitude: a.lon}), point({latitude: point_lat, longitude: point_lon})) < distance RETURN a as node, distance(point({latitude: a.lat, longitude: a.lon}), point({latitude: point_lat, longitude: point_lon})) as distance`

Поиск самого короткого пути от точки с **osm_id = point1_osm_id** до точки с **osm_id = point2_osm_id**. Количество запросов - 1.

`MATCH (a { osm_id:point1_osm_id }),(b { osm_id:point2_osm_id }), p = shortestPath((a)-[*..]-(b)) RETURN p`

# SQL model

(В ПРОЦЕССЕ ПЕРЕДЕЛЫВАНИЯ)
![](https://psv4.userapi.com/c856336/u139938256/docs/d17/402d9b72aff6/n_2__2.png?extra=RXkjxpxW3-5PyP64T6UdVdowCjzPH75CxNunnmvoVjdRzg-SN396CFrkGma5_8hkhgPye3jJ9oPpoW3Sac7_WvdOfdwH6nFB9yVYbco1pZBEY0vWYPTuCZrkYVMCgzyll04ia1kMEXRkUhHRw5i8ZT6S)
## Сущности
#### Taблица Point - точка на карте:

id (Integer) - идентификатор точки в OpenStreetMap;
 
lon (Float) - долгота точки;

lat (Float) - широта точки;

precipitation_value (Integer) - количество осадков в данной точке.

#### Таблица Path - путь между двумя точками:

id (Integer) - идентификатор;

start_point_id (Integer) - id первой точки;

end_point_id (Integer) - id второй точки.

### Таблица Path_to_way - таблица для объединения путей между точками в основной путь:

way_id (Integer) - идентификатор основного пути;

path_id (Integer) - идентификатор пути.

### Таблица Building - здание на карте:

id (Integer) - идентификатор здания;

inner_way_id (Integer) - идентификатор основного пути, который объединяет точки внутри здания;

outer_way_id (Integer) - идентификатор основного пути, который объединяет точки снаружи здания;

street (VARCHAR(20)) - название улицы;

house_number (VARCHAR(6)) - номер дома.

## Размер данных
Vpoint = Vid + Vlon+ Vlat = 8B + 4B + 4B + 8B = 24B

Vpath = Vid + Vs_p_id + Ve_p_id = 8B + 8B + 8B = 24B

Vpath_to_way = Vway_id + Vpath_id = 8B + 8B = 16B

Vbuilding = Vid + Vinner_way_id + Vouter_way_id + Vstreet + Vhouse_number = 8B + 8B + 8B + 20B + 6B = 50B

В среднем одна точка соединена с тремя другими:

V1 = Vpoint + 3 * V path = 96B

Каждое здание соединено с двумя основными путями, в каждый основной путь входит в среднем 9 соединительных путей (path):

V2 = Vbuilding + 2 * 9 * V path_to_way = 338B

### Направление роста модели при увеличении количества объектов

При хранении N точек и B зданий:

 V(N, B) = N * V1 + B * V2 = N * 96B + B * 338B

### Избыточность модели

Фактический объем данных при хранении N точек и B зданий:

Vfact(N, B) = N * 96B + B * 338B

Чистый объем данных при хранении графа с N точками и B зданиями:

Vclear(N, B) = N * (16B + 3 * 16B) + B * (42B + 2 * 9 * 16B) = N * 64B + B * 330B

Избыточность при N = 20B

Vexcess(20B, B) = (B * 20 * 96B + B * 338B) / (B * 20 * 64B + B * 330B) = 2258/1610 = 1.59

## Запросы
### Общие
Получение информации о точке c **id = point_id**.

`SELECT point.lat, point.lon, point.precipitation_value FROM "Point" point
WHERE point.id = point_id`

Создание пары точек и пути. Количество запросов - 3.

`INSERT INTO "Point" VALUES (point1_id, point1_lat, point1_lon, point1_precipitation_value);`

`INSERT INTO "Point" VALUES (point2_id, point2_lat, point2_lon, point2_precipitation_value);`

`INSERT INTO "Path" VALUES (path_id, point1_id, point2_id);`

### Use-case запросы:

Поиск точки, максимально близкой к точке с координатами **lat = point_lat** и **lon = point_lon**. Количество запросов - 1.

`SELECT * FROM "Point" point
WHERE (point.lon - point_lon)*(point.lon - point_lon) + (point.lat - point_lat)*(point.lat - point_lat)  < distance;`

Поиск самого короткого пути от точки с **id = point1_id** до точки с **id = point2_id**. Количество запросов - 2 (но больших и страшных).

`WITH RECURSIVE r AS ( SELECT way.start_point_id, way.end_point_id, '1' as path FROM "Path" way WHERE way.start_point_id = point1_id UNION SELECT way2.start_point_id, way2.end_point_id, r.path || ' ' || r.end_point_id FROM "Ways" way2 JOIN r ON way2.start_point_id = r.end_point_id)`

`SELECT * FROM r WHERE r.end_point_id = point2_id AND char_length(path) = (SELECT MIN(char_length(path)) FROM r WHERE r.end_point_id = point2_id);`

# Сравнение двух моделей

По объему памяти при хранении N точек и B зданий SQL модель занимает **N * 96B + B * 338B**, NoSQL модель **N * 64B + B * 59B**.

Избыточность SQL модели при хранении информации о B зданиях и B * 20 точках - **1.59**, NoSQL - **1.32**.

По количеству и сложности требуемых запросов более оптимальной является NoSQL модель.

Вывод: для задачи построения маршрута на карте предпочтительнее использовать NoSQL модель.