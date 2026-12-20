# Currency Converter API

An ASP.NET Core learning project for converting currencies.

## What it demonstrates

The project separates a conversion interface and rate provider from the HTTP controller. A unit-test project covers converter behavior, and a stub rate provider is included.

## How to explore

Open `CurrencyConvertApiApp.sln` in a .NET development environment. Inspect `CurrencyConvertApiApp/Api/CurrenciesController.cs`, the converter, and `CurrencyConvertApiAppUnitTests/`.

## Scope

The repository includes a stub rate provider; do not assume exchange rates are live. Runtime setup and tests have not been independently verified for this README.
