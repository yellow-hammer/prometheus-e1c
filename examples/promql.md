# Проверка сбора и обменов в PromQL

Запросы рассчитаны на [задание `onec`](prometheus.yml) с одной целью на базу.
Если у вас другое имя задания, замените `onec` в селекторах. При нестандартной разметке
включите в `on(job, instance)` все метки, которые различают базы.

Сначала проверьте доступность цели и время [снимка](../doc/calculator.md). Устаревший снимок
может показывать старый статус обмена даже при работающем HTTP-сервисе.

## Опрос HTTP-сервиса не удался

```promql
up{job="onec"} == 0
```

Если сама цель отсутствует в **Targets**, проверьте конфигурацию сбора. Для отсутствующей цели
ряд `up` со временем исчезнет.

## Цель доступна, но времени сбора нет

```promql
(up{job="onec"} == 1)
  unless on(job, instance) onec_metrics_last_collection_timestamp_seconds{job="onec"}
```

Проверьте версию расширения, включение задания и результат первого запуска.
Без калькулятора отсутствие этой метрики ожидаемо.

## Снимок старше 15 минут

```promql
(time() - onec_metrics_last_collection_timestamp_seconds{job="onec"} > 900)
  and on(job, instance) (up{job="onec"} == 1)
```

Результат показывает возраст снимка в секундах. Порог 900 секунд соответствует трём интервалам
штатного расписания. Измените его во всех запросах, если сбор настроен реже.

## Успешного обмена ещё не было

```promql
(onec_exchange_last_success_timestamp_seconds{job="onec"} == 0)
  and on(job, instance) (time() - onec_metrics_last_collection_timestamp_seconds{job="onec"} <= 900)
  and on(job, instance) (up{job="onec"} == 1)
```

Если время завершения последней попытки тоже равно нулю, в этом направлении ещё нет завершённых попыток.
Пустой результат возможен и при отсутствии узлов. Проверяйте наличие серий для нужного `node`.

## С последнего успеха прошло больше часа

```promql
(
  onec_metrics_last_collection_timestamp_seconds{job="onec"}
    - ignoring(node, direction) group_right() onec_exchange_last_success_timestamp_seconds{job="onec"}
  > 3600
)
  and (onec_exchange_last_success_timestamp_seconds{job="onec"} > 0)
  and on(job, instance) (time() - onec_metrics_last_collection_timestamp_seconds{job="onec"} <= 900)
  and on(job, instance) (up{job="onec"} == 1)
```

Задержка считается на момент снимка. [Оператор `group_right`](https://prometheus.io/docs/prometheus/latest/querying/operators/#many-to-one-and-one-to-many-vector-matches)
сопоставляет одно время сбора с несколькими узлами и направлениями этой базы.
Результат содержит задержку в секундах только для направлений, где уже был успех и прошло больше часа.

## APDEX ниже 0,85 при 20 замерах и более

```promql
(onec_apdex{job="onec"} < 0.85)
  and (onec_apdex_samples{job="onec"} >= 20)
  and on(job, instance) (time() - onec_metrics_last_collection_timestamp_seconds{job="onec"} <= 900)
  and on(job, instance) (up{job="onec"} == 1)
```

Порог и минимальное число замеров приведены для примера. Каждая пара `profile` и `operation`
проверяется отдельно. [Как рассчитывается APDEX](../doc/calculator.md#apdex-и-время-операций).
