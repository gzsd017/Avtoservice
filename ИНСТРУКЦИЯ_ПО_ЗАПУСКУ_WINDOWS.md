# Инструкция по запуску проекта Avtoservice на Windows

## Требования

1. **.NET 9.0 SDK** — среда для разработки и запуска ASP.NET Core приложений
2. **PostgreSQL** — система управления базами данных (версия 12 или выше)
3. **Git** (опционально) — для клонирования репозитория

---

## Шаг 1: Установка .NET 9.0 SDK

1. Перейдите на официальную страницу загрузки: [https://dotnet.microsoft.com/download/dotnet/9.0](https://dotnet.microsoft.com/download/dotnet/9.0)
2. Скачайте установщик **.NET 9.0 SDK** для Windows (x64)
3. Запустите установщик и следуйте инструкциям
4. После установки откройте командную строку (cmd) или PowerShell и проверьте установку:
   ```bash
   dotnet --version
   ```
   Должна отобразиться версия SDK (например, `9.0.x`)

---

## Шаг 2: Установка PostgreSQL

1. Перейдите на сайт PostgreSQL: [https://www.postgresql.org/download/windows/](https://www.postgresql.org/download/windows/)
2. Скачайте установщик (рекомендуется версия 15 или 16)
3. Запустите установщик:
   - Укажите путь установки (по умолчанию `C:\Program Files\PostgreSQL\16`)
   - **Запомните пароль**, который вы зададите для пользователя `postgres` — он понадобится для подключения
   - Порт оставьте по умолчанию: **5432**
4. После установки добавьте PostgreSQL в переменную PATH (обычно установщик делает это автоматически)

---

## Шаг 3: Подготовка базы данных

1. Откройте **pgAdmin 4** (устанавливается вместе с PostgreSQL) или любой другой клиент PostgreSQL
2. Подключитесь к серверу, используя:
   - Host: `localhost`
   - Port: `5432`
   - Username: `postgres`
   - Password: ваш пароль, заданный при установке
3. Создайте новую базу данных с именем **`Avtoservice`**:
   ```sql
   CREATE DATABASE "Avtoservice";
   ```
4. База данных готова. При первом запуске приложения таблицы будут созданы автоматически благодаря Entity Framework Core.

---

## Шаг 4: Настройка подключения к базе данных

1. Откройте файл **`Avtoservice/appsettings.json`** в проекте
2. Найдите секцию `ConnectionStrings`:
   ```json
   "ConnectionStrings": {
     "DefaultConnection": "Host=localhost;Port=5432;Database=Avtoservice;Username=s;Password=2612467"
   }
   ```
3. **Измените параметры подключения** под вашу систему:
   - `Username` — имя пользователя PostgreSQL (обычно `postgres`)
   - `Password` — пароль, который вы задали при установке PostgreSQL
   - `Host` и `Port` обычно оставляют без изменений (`localhost` и `5432`)
   
   Пример для стандартной установки:
   ```json
   "ConnectionStrings": {
     "DefaultConnection": "Host=localhost;Port=5432;Database=Avtoservice;Username=postgres;Password=ваш_пароль"
   }
   ```

---

## Шаг 5: Запуск проекта

### Вариант 1: Через Visual Studio 2022 (рекомендуется)

1. Установите **Visual Studio 2022** с workload **ASP.NET and web development**
2. Откройте файл решения **`Avtoservice.sln`**
3. Нажмите **F5** или кнопку **Run** (зелёный треугольник)
4. Приложение запустится в браузере по адресу `https://localhost:7000` или `https://localhost:7001`

### Вариант 2: Через командную строку (без Visual Studio)

1. Откройте **Command Prompt (cmd)** или **PowerShell**
2. Перейдите в папку с проектом:
   ```bash
   cd путь\к\папке\Avtoservice
   ```
   Например: `cd C:\Projects\Avtoservice`
3. Восстановите зависимости и запустите проект:
   ```bash
   dotnet restore
   dotnet run
   ```
4. В консоли появится адрес, по которому доступно приложение, например:
   ```
   Now listening on: https://localhost:7000
   Now listening on: http://localhost:5000
   ```
5. Откройте браузер и перейдите по адресу `https://localhost:7000` или `http://localhost:5000`

---

## Шаг 6: Применение миграций (если необходимо)

Если при запуске возникают ошибки, связанные с базой данных, выполните миграции вручную:

1. Откройте командную строку в папке с проектом
2. Выполните команду:
   ```bash
   dotnet ef database update
   ```
   Эта команда создаст все необходимые таблицы в базе данных `Avtoservice`.

> **Примечание:** Для выполнения миграций должен быть установлен пакет `Microsoft.EntityFrameworkCore.Tools` (уже есть в проекте).

---

## Возможные проблемы и решения

### Ошибка: "The .NET SDK can't find a project"
- Убедитесь, что вы находитесь в папке с файлом `.csproj` или `.sln`
- Запускайте команды из корневой папки проекта

### Ошибка подключения к базе данных
- Проверьте правильность учётных данных в `appsettings.json`
- Убедитесь, что служба PostgreSQL запущена (через Services.msc или pgAdmin)
- Проверьте, что база данных `Avtoservice` существует

### Ошибка: "A suitable database provider could not be found"
- Убедитесь, что пакет `Npgsql.EntityFrameworkCore.PostgreSQL` установлен
- Выполните `dotnet restore` для восстановления зависимостей

### Порт 5000/7000 уже занят
- Закройте другие приложения, использующие эти порты
- Или измените порты в файле `Properties/launchSettings.json`

---

## Краткая памятка

1. Установить .NET 9.0 SDK
2. Установить PostgreSQL, создать БД `Avtoservice`
3. Настроить `appsettings.json` (логин/пароль от PostgreSQL)
4. Запустить: `dotnet run`
5. Открыть в браузере: `https://localhost:7000`

---

## Дополнительная информация

- **Технологии:** ASP.NET Core 9.0, Entity Framework Core, PostgreSQL, Bootstrap
- **Архитектура:** MVC (Model-View-Controller)
- **Основные сущности:** Пользователи, Клиенты, Механики, Услуги, Запчасти, Заказ-наряды