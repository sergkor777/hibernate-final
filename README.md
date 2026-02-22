1. Задача
- Оптимизация производительности запросов с Hibernate и Redis
- Демо - проект на базе данных world
- Получить данные по странам :
 - получить список всех стран
 – запрос по каждой стране ее столицы
 – запрос количества городов в стране
 – запрос списков городов 
В реляционной БД данные хранятся в разных таблицах
 - city
 - country
 - country_language
Типичный запрос без оптимизации может приводить к проблеме N+1

2.Решение

- Выгружаем агрегированные данные(страна+города+языки_страны) в Redis
  (денормализованная БД)
- Приложение обращается вначале к Redis и только при отсутствии данных к БД
- Структура данных
- country: id,code, code2, name, continent, region, surface_area,
  indep_year, population, life_expectancy, gnp,gnpo_id, local_name,
  government_form, head_of_state, capital <- many-to-one
- city: id,name,country_id,district,population
- country_language: id,country_id,language,is_offical, percentage <- many-to-many

- Технологический стек
   - Java 18
   - Maven
   - Hibernate
   - MySQL
   - Redis
   - P6Spy
   - Docker
  
- Domain :
  - Country
  - City
  - Country_language

- DAO - методы получения данных из MySQL
- RedisDTO - класс CountryDetail(плоская структура, готова для кэша)
- Загружаем страны из MySQL, трансформируем в DTO,сохраняем в Redis, тестируем скорость чтения данных