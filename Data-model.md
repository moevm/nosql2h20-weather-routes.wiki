# NOSQL model
![](https://psv4.userapi.com/c856528/u139938256/docs/d4/dad2b8a3eb1a/graph_1.png?extra=X77V2jfUrgnZ-r2ztlFkMJIih9VhPvjxI_72tANVzDdAkRA8kMidmx0gL1brqIVVleFIEah9h8nd5BGh7h5jOrXqeC8Z_uoIZTFwDQqVVz7JJiptU5u4gzKp5t_EhsITGi3vzXIY3UhtM8SBKX8ZHib0)

## Сущности
#### Point - вершина графа, точка на карте:

osm_id (Integet) - идентификатор точки в OpenStreetMap;
 
lon (Float) - долгота точки;

lat (Float) - широта точки;

precipitation_value (Integer) - количество осадков в данной точке.


#### Way - связь, описывающая путь между точками.

## Размер данных
Vpoint = V_id + Vosm_id + Vlon + Vlat+ Vp_val = 4B + 8B + 4B+ 4B + 8B = 28b;

Vway = V_id = 4B;

В среднем одна точка соединена с тремя другими точками:

 V = Vpoint + 3 * Vway = 40B;

### Направление роста модели при увеличении количества объектов каждой сущности
При хранении графа из N узлов его размер:

 V(N) = V * N = N * (Vpoint + 3 * Vway) = N*40B.

### Избыточность модели
Так как данные не дублируются, модель не является избыточной.

## Запросы

