# NOSQL model
![](https://psv4.userapi.com/c856528/u139938256/docs/d4/dad2b8a3eb1a/graph_1.png?extra=X77V2jfUrgnZ-r2ztlFkMJIih9VhPvjxI_72tANVzDdAkRA8kMidmx0gL1brqIVVleFIEah9h8nd5BGh7h5jOrXqeC8Z_uoIZTFwDQqVVz7JJiptU5u4gzKp5t_EhsITGi3vzXIY3UhtM8SBKX8ZHib0)

## Сущности
#### Point - вершина графа, точка на карте:

osm_id (Integer) - идентификатор точки в OpenStreetMap;
 
lon (Float) - долгота точки;

lat (Float) - широта точки;

precipitation_value (Integer) - количество осадков в данной точке.


#### Way - связь, описывающая путь между точками.

## Размер данных
Vpoint = V_id + Vosm_id + Vlon + Vlat+ Vp_val = 4B + 8B + 4B+ 4B + 8B = 28B;

Vway = V_id = 4B;

В среднем одна точка соединена с тремя другими точками:

 V = Vpoint + 3 * Vway = 40B;

### Направление роста модели при увеличении количества объектов
При хранении графа из N узлов его размер:

 V(N) = V * N = N * (Vpoint + 3 * Vway) = N*40B.

### Избыточность модели
Так как данные не дублируются, модель не является избыточной.

## Запросы
### Общие
Получение информации о точке c **osm_id = point_osm_id**:

`MATCH(a {osm_id:point_osm_id}) RETURN a.lat as latitude, a.lon as longitude`


Создание пары точек и пути:

`CREATE (c:Point {osm_id: point1_osm_id, lat: point1_lat, lon: point1_lon, precipitation_value: point1_precipitation_value})-[:way]->(b:Point {osm_id: point2_osm_id, lat: point2_lat, lon: point2_lon, precipitation_value: point2_precipitation_value})`

### Use-case запросы:

Поиск точки, максимально близкой к точке с координатами **lat = point_lat** и **lon = point_lon**. Количество запросов - 1.

`MATCH (a) WHERE distance(point({latitude: a.lat, longitude: a.lon}), point({latitude: point_lat, longitude: point_lon})) < distance RETURN a as node, distance(point({latitude: a.lat, longitude: a.lon}), point({latitude: point_lat, longitude: point_lon})) as distance`

Поиск самого короткого пути от точки с **osm_id = point1_osm_id** до точки с **osm_id = point2_osm_id**. Количество запросов - 1.

`MATCH (a { osm_id:point1_osm_id }),(b { osm_id:point2_osm_id }), p = shortestPath((a)-[*..]-(b)) RETURN p`

Поиск пути от точки point_1 до точки point_2 через точки с количеством осадков не больше max_precipitation_val. Количество запросов - 

``

# SQL model
![](https://psv4.userapi.com/c856428/u139938256/docs/d7/4a2f74dd44ef/n_2.png?extra=UmnUxa3xCa3BQ0qL1hJ9tQoY0BrQDxQaSUDhbYQUvgO1TLMb8kIu_w5GIZcoB31d4xS3TOTen-gZFHq4bQkIbo6HbVy73qu_ae9-EzhHpQ3aMu_v9Cxse63CKzh5_I0Rv11wX1Q7BJ6rPDSP2DrrjKog)
## Сущности
#### Taблица Point - точка на карте.

id (Integer) - идентификатор точки в OpenStreetMap;
 
lon (Float) - долгота точки;

lat (Float) - широта точки;

precipitation_value (Integer) - количество осадков в данной точке.

#### Таблица Way - путь между двумя точками.

start_point_id (Integer) - id первой точки;

end_point_id (Integer) - id второй точки.

## Размер данных
Vpoint = Vid + Vlon+ Vlat = 8B + 4B + 4B + 8B = 24B;

Vway = Vs_p_id + Ve_p_id = 8B + 8B = 16B;

В среднем одна точка соединена с тремя другими точками:

 V = Vpoint + 3 * Vway = 72B;

### Направление роста модели при увеличении количества объектов
При хранении N точек:

 V(N) = V * N = N * (Vpoint + 3 * Vway) = N*72B.

### Избыточность модели
Так как данные не дублируются, модель не является избыточной.

## Запросы
### Общие
Получение информации о точке c **osm_id = point_osm_id**:

``


Создание пары точек и пути:

``

### Use-case запросы:

Поиск точки, максимально близкой к данной. Количество запросов - 

``

Поиск пути от точки point_1 до точки point_2 глубиной не больше depth. Количество запросов - 

``

Поиск пути от точки point_1 до точки point_2 через точки с количеством осадков не больше max_precipitation_val. Количество запросов - 

``