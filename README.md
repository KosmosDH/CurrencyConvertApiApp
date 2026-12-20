# Currency Converter API

[Русская версия ↓](#на-русском)

An ASP.NET Core learning project for converting currencies.

## What it demonstrates

The project separates a conversion interface and rate provider from the HTTP controller. A unit-test project covers converter behavior, and a stub rate provider is included.

## How to explore

Open `CurrencyConvertApiApp.sln` in a .NET development environment. Inspect `CurrencyConvertApiApp/Api/CurrenciesController.cs`, the converter, and `CurrencyConvertApiAppUnitTests/`.

## Scope

The repository includes a stub rate provider; do not assume exchange rates are live. Runtime setup and tests have not been independently verified for this README.

## На русском

Учебный проект на ASP.NET Core для конвертации валют.

### Что здесь показано

Интерфейс конвертера и поставщик курсов отделены от HTTP-контроллера. В отдельном проекте есть модульные тесты конвертера. Также предусмотрен тестовый поставщик курсов.

### Как посмотреть

Откройте `CurrencyConvertApiApp.sln` в среде разработки .NET. Посмотрите `CurrencyConvertApiApp/Api/CurrenciesController.cs`, реализацию конвертера и `CurrencyConvertApiAppUnitTests/`.

### Ограничения

В репозитории есть поставщик-заглушка: не следует считать курсы актуальными. При обновлении документации запуск проекта и тестов отдельно не проверялся.
