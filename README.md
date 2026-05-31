# Автотесты бэкенда системы

## Запуск


Запустить сервис (https://github.com/kaarakin/seminar-service/tree/seminar11)

Находясь в репозитории  выполнить команду

```bash
docker compose up -d
```


Запустить тесты в этом репозитории:


```bash
gradlew test
```

Allure отчет:

```bash
gradlew allureServe
```

Запустить сразу и тесты и открытие Allure отчета (пользовательская цель сборки добавлена в
build.gradle.kts):

```bash
gradlew testAndReport
```

## Allure отчет

Cкриншот из Allure отчета:

![report](img/report.png)


