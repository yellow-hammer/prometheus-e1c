# prometheus-e1c

[![OpenYellow](https://openyellow.openintegrations.dev/data/badges/1181941167.svg)](https://openyellow.org/grid?filter=top&repo=1181941167)
[![telegram chat](https://img.shields.io/badge/telegram-chat-green.svg)](https://t.me/wonder_yellow)
[![Ask DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/yellow-hammer/prometheus-e1c)

Расширение `prometheus-client` отдаёт метрики информационной базы 1С:Предприятия по HTTP.
Можно считать события в коде приложения или собирать по расписанию показатели производительности
и обменов из Библиотеки стандартных подсистем (БСП).

## Первый запрос

1. Установите `prometheus-client.cfe` из [выпуска](https://github.com/yellow-hammer/prometheus-e1c/releases).
   Для версии с калькулятором нужна платформа 8.3.23 или новее. В выпуске 1.0.7 калькулятора ещё нет.
2. Опубликуйте HTTP-сервис расширения `PrometheusMetricsEndpoint`.
   Назначьте пользователю мониторинга роль `PrometheusОсновнаяРоль`.
3. Откройте `<адрес публикации>/hs/metrics`. При публикации базы по пути `/ib`
   полный путь к метрикам будет `/ib/hs/metrics`.

При первом обращении к новой базе ответ содержит эти строки. Дальше счётчик растёт с каждым запросом.

```text
prometheus_client_http_requests_total{handler="/metrics"} 1
prometheus_client_up 1
```

[Подключение и диагностика](doc/README.md) · [Пример prometheus.yml](examples/prometheus.yml)

## Что измерять

| Задача | С чего начать |
| --- | --- |
| Считать события в проектном коде | [Счётчик с сохранением значения и демонстрационная обработка](examples/README.md) |
| Оценить скорость операций и состояние обменов | [Настройка калькулятора, описание показателей и пример выдачи](doc/calculator.md) |
| Собирать свои показатели по расписанию | [Подключение своего источника](examples/README.md#свой-источник) |
| Отличить задержку обмена от остановки сбора | [Запросы PromQL](examples/promql.md) |

Калькулятор входит в клиент. Задание **Prometheus. Калькулятор метрик** по умолчанию выключено.
Для APDEX включите замеры БСП, задайте целевое время в профиле ключевых операций и включите задание.
Для собственных метрик БСП не нужна.

## Разработка

- [Исходники расширений](src/cfe/README.md) и [тесты YAxUnit](tests/README.md)
- [Как внести изменения](CONTRIBUTING.md) и [как подготовить выпуск](doc/release.md)
- Библиотека [prometheus](https://github.com/yellow-hammer/prometheus)
  и сервис [prometheus-metrics](https://github.com/yellow-hammer/prometheus-metrics) для OneScript

## Лицензия

MIT License. Подробности см. в файле [LICENSE](LICENSE).

## Автор

Ivan Karlo (<i.karlo@outlook.com>)

Поддержать автора можно по одной из ссылок ниже.

- [Boosty](https://boosty.to/1carlo/donate)
- [Чаевые](https://pay.cloudtips.ru/p/d752cb43)
