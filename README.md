# GraphQL Resort API (Rails 8)

Лабораторная работа по GraphQL и Ruby on Rails. Приложение предоставляет API для курортов (`Resort`) и апартаментов (`Apartment`), поддерживает мутации создания данных и включает GraphiQL для отладки.

## Стек
- Ruby 3.3.9
- Rails 8.0.4 (`--api`)
- PostgreSQL 16
- GraphQL Ruby 2.5.x
- GraphiQL Rails 1.10.x

## Установка и запуск
```bash
git clone <repo>
cd resort_api
bundle install
bin/rails db:create
bin/rails db:migrate
bin/rails db:seed
bin/rails server
```

- Сервер: `http://localhost:3000`
- GraphQL endpoint (GET/POST): `http://localhost:3000/graphql`
- GraphiQL IDE: `http://localhost:3000/graphiql`

## GraphQL-схема
- **Query**:
  - `testField`
  - `all_resorts(size: Int)`
  - `resort(id: ID!)`
  - `all_apartments(size: Int)`
  - `apartment(id: ID!)`
- **Mutation**:
  - `createResort(name:, email:, description)`
  - `createApartment(resort_id:, room_type:, description)`

## Проверочные запросы
Сценарий из `тз1.md`/`тз2.md` можно выполнять тремя способами:
1. Браузер/GET URL: `http://localhost:3000/graphql?query={...}`
2. GraphiQL: вставляй запросы, используй Prettify и Docs.
3. Postman: импортируй `api_graphql_postman_collection.json`, задай `{{baseUrl}} = http://localhost:3000` и запускай 8 запросов по порядку (тест, выборки, мутации, повторная проверка).

## Сброс и восстановление БД
Возврат к сидовому состоянию:
```bash
bin/rails db:drop db:create db:migrate
bin/rails db:seed
```
Быстрый способ:
```bash
bin/rails db:reset
```

## Полезные команды
```bash
bin/rails console
bin/rails routes
bin/rails db:migrate:status
```

## Отладка и демонстрация
- GraphiQL даёт автодополнение и историю запросов.
- Postman коллекция демонстрирует работу API «как у клиента».
- Для дополнительных метрик можно воспользоваться `Benchmark.realtime` в Rails console, как описано в ТЗ.

Проект полностью соответствует `тз1.md` и `тз2.md`; README описывает запуск, тестирование и восстановление данных.
