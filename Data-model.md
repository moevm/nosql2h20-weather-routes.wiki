# NoSQL model
![](https://psv4.userapi.com/c856436/u139938256/docs/d5/42f311bc1ab8/graph_6.png?extra=ZnrsB30XUVEzR4bcIuNOV2Z-h_EmekfxN0cPig3RyBFX19NNFY0h46gXsVoWbqVwh-f0mFSHqDjCRk_WJeRdMXUMX_PMrWsc1XquuDZ-FRxPh7IJMXe2y17CRYElQBk9lQbeYWCvqcxTbCVlbYWRKO3T)

## Сущности
#### Point - вершина графа, точка на карте:

osm_id (Integer) - идентификатор точки в OpenStreetMap;
 
lon (Float) - долгота точки;

lat (Float) - широта точки;

precipitation_value (Integer) - количество осадков в данной точке.

#### WAY- связь, описывающая путь между точками.

#### Object- вершина графа, объект на карте:

name (String) - название объекта;

street (String) - название улицы;

house_number (String) - номер дома.

#### MEMBER- связь, соединяющая описание объекта с точками путей, которые в него входят.

## Размер данных
Vpoint = V_id + Vosm_id + Vlon + Vlat+ Vp_val = 4B + 8B + 4B+ 4B + 8B = 28B

Vway = V_id = 4B = 4B

В среднем название объекта и название улицы содержит 12 символов, а номер дома - 3 символа => Vname = 15B, Vstreet = 15B, Vhouse_number = 3B:

Vobject = V_id + Vname + Vstreet + Vhouse_number = 4B + 15B + 15B + 3B = 37B

Vmember = V_id = 4B = 4B

В среднем одна точка соединена с тремя другими точками:

 V1 = Vpoint + 3 * Vway = 40B

В каждый объект в среднем входит 20 точек:

V = Vobject + 20 * (Vmember + V1) = 917B

### Направление роста модели при увеличении количества объектов
При хранении графа с N объектами его размер:

V(N) = N * V = N * 917B

### Избыточность модели

Фактический объем данных при хранении графа с N объектами:

Vfact(N) = N * 917B

Чистый объем данных при хранении графа с N объектами:

Vclear(N) = N * (33B + 20 * 24B) = N * 513B 

Избыточность

Vexcess(N) = (N * 917B) / (N * 513B) = 1.79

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
![](https://psv4.userapi.com/c856532/u139938256/docs/d10/bf8beb069461/n_2__4.png?extra=qdvyzaTfQt3jqIMG7n4AVLfwudZd4QAb7hy7FzC-91MvoOJ9CpmaeURm32ghKEpZY3ZGk5RPMUUm__M3Y6-UPcifwnFHVNVJezWkj-1Y1RrzO3SZ5RbQNR7aCJXPssvqj5LuW9C4SmSVKFWnGFfF0kMi)
## Сущности
#### Taблица Point - точка на карте:

id (Integer) - идентификатор точки в OpenStreetMap;
 
lon (Float) - долгота точки;

lat (Float) - широта точки;

precipitation_value (Integer) - количество осадков в данной точке.

#### Таблица WAY - путь между двумя точками:

start_point_id (Integer) - id первой точки;

end_point_id (Integer) - id второй точки.

### Таблица Object - объект на карте:

id (Integer) - идентификатор объекта;

name (VARCHAR(20)) - название объекта;

street (VARCHAR(20)) - название улицы;

house_number (VARCHAR(6)) - номер дома.

### Таблица Point_to_object - показывает принадлежность точки к объекту:

object_id (Integer) - идентификатор объекта;

point_id (Integer) - идентификатор точки.

## Размер данных
Vpoint = Vid + Vlon+ Vlat = 8B + 4B + 4B + 8B = 24B

Vway = Vs_p_id + Ve_p_id = 8B + 8B = 16B

Vobject = Vid + Vname+ Vstreet + Vhouse_number = 8B + 20B + 20B + 6B = 54B

Vpoint_to_object = Vobject_id + Vpoint_id = 8B + 8B = 16B

В среднем одна точка соединена с тремя другими:

V1 = Vpoint + 3 * V way = 72B

В среднем к одному объекту принадлежит 20 точек:

V = Vobj + 20 * (Vpoint_to_object + V1) = 1814B

### Направление роста модели при увеличении количества объектов

При хранении N объектов:

 V(N) = N * V = N * 1814B

### Избыточность модели

Фактический объем данных при хранении N объектов:

Vfact(N) = N * 1814B

Чистый объем данных при хранении N объектов:

Vclear(N) = N * 1646B 

Избыточность

Vexcess(N) = (N *1814B) / (N * 1646B) = 1.1 

## Запросы
### Общие
Получение информации о точке c **id = point_id**.

`SELECT point.lat, point.lon, point.precipitation_value FROM "Point" point
WHERE point.id = point_id`

Создание пары точек и пути. Количество запросов - 3.

`INSERT INTO "Point" VALUES (point1_id, point1_lat, point1_lon, point1_precipitation_value);`

`INSERT INTO "Point" VALUES (point2_id, point2_lat, point2_lon, point2_precipitation_value);`

`INSERT INTO "Path" VALUES (point1_id, point2_id);`

### Use-case запросы:

Поиск точки, максимально близкой к точке с координатами **lat = point_lat** и **lon = point_lon**. Количество запросов - 1.

`SELECT * FROM "Point" point
WHERE (point.lon - point_lon)*(point.lon - point_lon) + (point.lat - point_lat)*(point.lat - point_lat)  < distance;`

Поиск самого короткого пути от точки с **id = point1_id** до точки с **id = point2_id**. Количество запросов - 2 (но больших и страшных).

`WITH RECURSIVE r AS ( SELECT way.start_point_id, way.end_point_id, '1' as path FROM "Way" way WHERE way.start_point_id = point1_id UNION SELECT way2.start_point_id, way2.end_point_id, r.path || ' ' || r.end_point_id FROM "Way" way2 JOIN r ON way2.start_point_id = r.end_point_id)`

`SELECT * FROM r WHERE r.end_point_id = point2_id AND char_length(path) = (SELECT MIN(char_length(path)) FROM r WHERE r.end_point_id = point2_id);`

# Сравнение двух моделей

По объему памяти при хранении N объектов SQL модель занимает **N * 1814B**, NoSQL модель **N * 917B**.

Избыточность SQL модели при хранении информации о N объектах - **1.1**, NoSQL - **1.79**.

По количеству и сложности требуемых запросов более оптимальной является NoSQL модель.

Вывод: для задачи построения маршрута на карте предпочтительнее использовать NoSQL модель.