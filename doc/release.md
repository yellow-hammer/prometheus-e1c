# Выпуск клиента

1. Установите одинаковую версию в свойстве `Version` [расширения клиента](../src/cfe/prometheus-client/Configuration.xml)
   и в вызове `.Версия(...)` в [packagedef](../packagedef). Префикс `v` нужен только в теге.
2. Проверьте [обе тестовые базы](../tests/README.md). При изменении API проверьте также
   [пример проектного кода](../examples/README.md) и обновите инструкции для пользователей.
3. После слияния в `main` создайте на проверенном коммите тег вида `vX.Y.Z` и отправьте его в основной репозиторий.
4. Проверьте результат [Release](../.github/workflows/release.yml). Он вызывает
   [Check](../.github/workflows/check.yml), сверяет версии с тегом, обновляет `CHANGELOG.md` и публикует файлы.

В [выпуске](https://github.com/yellow-hammer/prometheus-e1c/releases) должны появиться
`prometheus-client.cfe`, `prometheus-project-example.cfe` и `1Cv8.cf`. Калькулятор входит в клиент.
БСП используется только для проверки источников и в комплект поставки не входит.
