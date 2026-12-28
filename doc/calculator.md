# Калькулятор метрик

Регламентное задание `Prometheus. Калькулятор метрик` раз в 5 минут опрашивает источники и сохраняет их показатели в
реестре. `GET /metrics` отдаёт результат последнего сбора и к таблицам БСП не обращается. Если сбор завершился ошибкой,
показатели остаются прежними, а причина записывается в журнал регистрации. Вызов `СохранитьРеестр()` в проектном коде
показатели калькулятора не меняет.

В расширении два источника:

- `PrometheusCalculatorApdex` - APDEX и время ключевых операций за последний час, подсистема БСП «Оценка
  производительности»;
- `PrometheusCalculatorExchange` - состояние обменов по узлам и направлениям, подсистема БСП «Обмен данными».

Если подсистемы в конфигурации нет, нет и её показателей. Проверено на БСП 3.1.11.392, 3.1.12.188 и 3.2.1.541. Модель
сервиса не поддерживается.

## Настройка

1. В базе с БСП снимите у расширения `prometheus-client` флажок `Безопасный режим`.
2. Включите регламентное задание. В базе с БСП это делается в форме `Регламентные и фоновые задания`, там же меняется
   расписание.
3. Для APDEX установите в форме БСП `Обслуживание` флажок `Оценка производительности` и создайте профиль ключевых
   операций с целевым временем.

Источник отключается флажком `Включен` в регистре сведений `Prometheus. Источники метрик`, записи появляются в нём после
первого сбора. Чтобы добавить свой источник, создайте серверный общий модуль с функцией `СобратьМетрики()` по образцу
`PrometheusCalculatorApdex` и впишите его имя в этот регистр.

В лейбле `node` - имя плана обмена и код узла. Чтобы заменить их понятным именем, добавьте запись с этим значением и
псевдонимом в регистр сведений `Prometheus. Псевдонимы узлов обмена`.

## Пример выдачи

Без строк `# TYPE`:

```text
# HELP onec_apdex APDEX за последний час
onec_apdex{operation="Проведение заказа",profile="Склад"} 0.5
# HELP onec_apdex_target_seconds Целевое время из профиля ключевых операций
onec_apdex_target_seconds{operation="Проведение заказа",profile="Склад"} 2
# HELP onec_apdex_samples Число замеров за последний час
onec_apdex_samples{operation="Проведение заказа",profile="Склад"} 3
# HELP onec_apdex_errors Число замеров с ошибкой за последний час
onec_apdex_errors{operation="Проведение заказа",profile="Склад"} 1
# HELP onec_apdex_mean_seconds Среднее время за последний час
onec_apdex_mean_seconds{operation="Проведение заказа",profile="Склад"} 6.333
# HELP onec_apdex_min_seconds Минимальное время за последний час
onec_apdex_min_seconds{operation="Проведение заказа",profile="Склад"} 2
# HELP onec_apdex_max_seconds Максимальное время за последний час
onec_apdex_max_seconds{operation="Проведение заказа",profile="Склад"} 9
# HELP onec_exchange_last_success_timestamp_seconds Время последнего успешного обмена, Unix time (0 - не было)
onec_exchange_last_success_timestamp_seconds{direction="Получение",node="Полный/001"} 1798303503
# HELP onec_exchange_last_completion_timestamp_seconds Время последней завершённой попытки обмена, Unix time (0 - не было)
onec_exchange_last_completion_timestamp_seconds{direction="Получение",node="Полный/001"} 1798388823
# HELP onec_exchange_last_status Результат последнего обмена (0 - успешно, 1 - ошибка, 2 - предупреждение)
onec_exchange_last_status{direction="Получение",node="Полный/001"} 1
# HELP onec_exchange_warnings Число нерассмотренных предупреждений обмена
onec_exchange_warnings{direction="Получение",node="Полный/001"} 2
# HELP onec_exchange_last_duration_seconds Длительность последней завершённой попытки обмена
onec_exchange_last_duration_seconds{direction="Получение",node="Полный/001"} 120
# HELP onec_metrics_last_collection_timestamp_seconds Время последнего успешного сбора, Unix time
onec_metrics_last_collection_timestamp_seconds 1798392031
```

До первой завершённой попытки обмена статуса и длительности в выдаче нет.

## Запросы PromQL

Обмен просрочен: последний успешный был больше часа назад. Остановка калькулятора на результат не влияет.

```promql
onec_metrics_last_collection_timestamp_seconds
  - ignoring (node, direction) group_right () onec_exchange_last_success_timestamp_seconds > 3600
and onec_exchange_last_success_timestamp_seconds > 0
```

Успешных обменов ещё не было:

```promql
onec_exchange_last_success_timestamp_seconds == 0
```

Калькулятор остановлен или завершается с ошибкой: последний успешный сбор был больше 15 минут назад.

```promql
time() - onec_metrics_last_collection_timestamp_seconds > 900
```
