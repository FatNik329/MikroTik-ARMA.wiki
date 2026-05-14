## **Назначение**

Скрипт **tld_parser** - предназначен для автоматического сбора, обработки и систематизации списка всех доменов верхнего уровня [TLD](https://ru.wikipedia.org/wiki/%D0%94%D0%BE%D0%BC%D0%B5%D0%BD_%D0%B2%D0%B5%D1%80%D1%85%D0%BD%D0%B5%D0%B3%D0%BE_%D1%83%D1%80%D0%BE%D0%B2%D0%BD%D1%8F) с официального реестра [IANA](https://www.iana.org/domains/root/db).

> [!NOTE]
>
> Скрипт относится к функционалу уровня additional - дополнительный. Предназначен для автоматизации процесса получения списка TLD доменов и генерации шаблонов по которым будет формироваться список TLD доменов. Является вспомогательным компонентом системы MikroTik-ARMA и предназначен для работы в связке с другими [модулями](https://github.com/FatNik329/MikroTik-ARMA/wiki/dns_fwd-%E2%80%90-%D0%B4%D0%B5%D1%82%D0%B5%D0%BA%D1%82%D0%BE%D1%80-DNS-%D0%B7%D0%B0%D0%BF%D1%80%D0%BE%D1%81%D0%BE%D0%B2) системы и её выходящими данными.

## **Функционал**
* Скачивание актуального списка TLD с сайта [IANA.org](https://www.iana.org)
* Парсинг HTML/TXT и извлечение доменных имен
* Инкрементальное сохранение доменов с сортировкой
* Генерация YAML-шаблонов для каждого TLD домена
* Автоматическая обработка IDN-доменов (Punycode конвертация)

## **Параметры и структура конфигурации**
Настройки скрипта указываются через параметры в скрипте:
```python
# ========== КОНФИГУРАЦИЯ ==========
INPUT_FILE_TLD = "configs/AddressLists/TLD-ALL-list/Template/tld_database"  # Источник данных (iana.org), файл - создаётся при скачивании из источника
OUTPUT_FILE_TLD = "configs/AddressLists/TLD-ALL-list/Template/tld_domains.txt"   # Выходной TXT файл - создаётся при парсинге
DOWNLOAD_URL = "https://data.iana.org/TLD/tlds-alpha-by-domain.txt"  # URL для скачивания TLD
#Источники данных TLD:
#HTML -> https://www.iana.org/domains/root/db
#TXT -> https://data.iana.org/TLD/tlds-alpha-by-domain.txt
TEMPLATE_DIR_YAML = "configs/AddressLists/TLD-ALL-list/DNS" # Путь сохранения YAML шаблонов
```

```text
configs/AddressLists/TLD-list/
├── Template/
│   ├── tld_database.html      # Скачанный HTML/TXT файл
│   └── tld_domains.txt        # Обработанный список TLD
└── DNS/                       # YAML шаблоны для каждого TLD
    ├── aaa.yaml
    ├── aarp.yaml
    ├── xn--p1ai.yaml          # Пример IDN домена (.рф)
    └── ...
```

## **Структура входных данных**

* **Источник данных**: IANA.org
  - HTML: ``https://www.iana.org/domains/root/db``
  - TXT: ``https://data.iana.org/TLD/tlds-alpha-by-domain.txt``
* **Формат данных**: 
  - HTML: страница со списком TLD
  - TXT: текстовый файл со списком TLD

## **Структура выходных данных**

**1. TLD список (txt):**
```text
.aaa
.aarp
.abarth
.abb
...
```

**2. YAML шаблоны:**

Пример: aaa.yaml
```yaml
#.aaa
target_domains:
- .aaa
```

Пример: xn--p1ai.yaml
```yaml
#.рф
target_domains:
- .xn--p1ai
```

> [!TIP]
> Сгенерированные YAML шаблоны могут быть использованы модулем [dns_fwd - детектор DNS запросов](https://github.com/FatNik329/MikroTik-ARMA/wiki/dns_fwd-%E2%80%90-%D0%B4%D0%B5%D1%82%D0%B5%D0%BA%D1%82%D0%BE%D1%80-DNS-%D0%B7%D0%B0%D0%BF%D1%80%D0%BE%D1%81%D0%BE%D0%B2)

**3. Логи исполнения хранятся:** `logs/additional/tld_parser/tld_parser.log`

## **Запуск**

> [!IMPORTANT]
>
> Перед запуском активировать виртуальное окружение. Убедитесь, что установлены все зависимости из **requirements.txt**.

Выполнить команду в основной директории проекта: `python scripts/additional/utils/tld_parser.py`

Пример исполнения:

> [!NOTE]
> Может иметь отличия от действующей реализации.

```shell session
2025-11-13 21:41:02 - INFO -
=== Запуск tld_parser - скрипт получения и парсинга TLD доменов ===
2025-11-13 21:41:02 - INFO - Скачивание файла URL: https://www.iana.org/domains/root/db
2025-11-13 21:41:03 - INFO - Файл успешно скачан и сохранен: configs/AddressLists/TLD-list/Template/tld_database.html
2025-11-13 21:41:03 - INFO - Файл прочитан успешно: configs/AddressLists/TLD-list/Template/tld_database.html
2025-11-13 21:41:03 - INFO - Всего найдено доменов: 1532
2025-11-13 21:41:03 - INFO - Загружено 1532 существующих доменов
2025-11-13 21:41:03 - INFO - Сохранено доменов: 1532 (новых: 0)
2025-11-13 21:41:03 - INFO - Результаты сохранены в: configs/AddressLists/TLD-list/Template/tld_domains.txt
2025-11-13 21:41:03 - INFO - Генерация YAML шаблонов
2025-11-13 21:41:03 - INFO - Директория для YAML файлов: /MikroTik-ARMA/configs/AddressLists/TLD-list/DNS
2025-11-13 21:41:03 - INFO - YAML шаблонов: создано 146, пропущено 1386, ошибок 0
2025-11-13 21:41:03 - INFO - YAML шаблоны успешно созданы
2025-11-13 21:41:03 - INFO - Скрипт успешно завершил работу
```

## **Особенности функционирования**

**Инкрементальное обновление:**

* Скрипт сохраняет только новые домены, существующие не дублируются
* Автоматическая сортировка по алфавиту

**Обработка IDN доменов:**

* Домены с национальными символами автоматически конвертируются в Punycode
* Пример: `.рф` → `xn--p1ai.yaml`

**Создание YAML:**

* Файлы создаются только если они не существуют
* Избегание перезаписи существующих шаблонов

**Обработка ошибок:**

* Логирование всех этапов работы
* Продолжение работы при ошибках отдельных доменов
* Автоматическое создание необходимых директорий