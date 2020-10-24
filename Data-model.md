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
Получение информации о точке:

`MATCH(a {osm_id:1}) RETURN a.lat as latitude, a.lon as longitude`


Создание пары точек и пути:

`CREATE (c:Point {osm_id: 1, lat: 113.4, lon: 113.4, precipitation_value = 0})-[:way]->(b:Point {osm_id: 2, lat: 114.4, lon: 114.4, precipitation_value = 0})`

### Use-case запросы:

Поиск точки, максимально близкой к данной. Количество запросов - 

``

Поиск пути от точки point_1 до точки point_2 глубиной не больше depth. Количество запросов - 

``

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
Получение информации о точке:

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