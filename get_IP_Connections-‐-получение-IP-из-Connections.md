## Назначение
**get_IP_Connections** предназначен для извлечения IP-адресов из активных соединений (Connections) на устройствах MikroTik с последующей фильтрацией или вовсе без фильтрации данных, для формирования специализированных списков.

> [!NOTE]  
> Скрипт относится к функционалу уровня **additional** - дополнительный. Является вспомогательным компонентом системы **MikroTik-ARMA**.

> [!NOTE]
> Скрипт получает все активные соединения в текущий момент из таблицы ``/ip/firewall/connection``, включая соединения в разных состояниях - **TCP State** (_**established**_, _**syn sent**_, _**close**_, и другие).

## Функционал
 - Подключение к нескольким MikroTik устройствам через RouterOS API
 - Получение полного списка активных сетевых соединений
 - Фильтрации соединений (через фильтры MikroTik) по различным критериям (***``Src. Address``***, ***``Dst. Address``***, ***``Connection Mark``***)
 - Извлечение и валидация IPv4 адресов из отфильтрованных соединений
 - Интеграция с источниками данных системы (AS-номера - ***results-as.json***  и DNS записи - ***results-dns.yaml***)
 - Фильтрация полученных адресов
 - Инкрементальное сохранение результатов (JSON формат)
 - Логирование исполнения

## Структура выходных данных
- Результаты работы сохраняются в файлы (JSON) с автоматически генерируемыми именами, отражающими примененные фильтры (на MikroTik);
- Каждый файл содержит отсортированный список уникальных IP-адресов; 
- Добавление новых адресов происходит к существующим данным без дублирования.

**Пример выходных данных**:
```json
{
  "metadata": {
    "created": "2025-09-12 11:47:58",
    "last_updated": "2025-09-13 10:00:21",
    "total_addresses": 187,
    "source_device": "192.168.0.1",
    "filters_applied": {
      "src_address": "ALL",
      "dst_address": "ALL",
      "conn_mark": "none-mark",
      "asn_filter": "raw-data/list-PrefixAS/AS/results-as.json",
      "dns_filter": "raw-data/list-Domain/DNS/results-dns.yaml"
    }
  },
  "addresses": {
    "1.1.1.1": {
      "first_seen": "2025-09-12 11:47:58",
      "last_seen": "2025-09-12 13:00:26",
      "seen_count": 4
    },
    "9.9.9.9": {
      "first_seen": "2025-09-12 11:47:58",
      "last_seen": "2025-09-13 09:30:21",
      "seen_count": 45
    },
    ...
```
## Запуск
>[!IMPORTANT]
>Перед запуском активировать виртуальное окружение. 
>Убедитесь, что установлены все зависимости из requirements.txt.

Выполнить команду в основной директории проекта: ``python scripts/additional/get_IP_Connections-ExampleDevice.py``

Все настройки предварительно задаются в конфигурационной секции самого скрипта:
```python
# ===== КОНФИГУРАЦИЯ СКРИПТА =====
MIKROTIK_HOST = '192.168.0.1'
MIKROTIK_USER = 'UserConnect'
MIKROTIK_PASS = 'Passw0rd_User_Connect'
API_PORT = 8728                  # API port (8728)
API_SSL_PORT = 8729              # API-SSL port (8729)
SSL = True   # Use SSL (True/False)

# Индивидуальные учетные данные и параметры для конкретных устройств
# Формат: "IP": ("username", "password", SSL, API порт)
# Параметры SSL и порт опциональны
SPECIAL_CREDENTIALS = {
    "192.168.0.1": ("User1", "False", "PasswordUser1"),
    "192.168.1.1": ("User2", "PasswordUser2"),
    "192.168.2.1": ("User3", "False", "PasswordUser3"),
}

# Список устройств для получения списка Connection
DEVICES = [
    "192.168.0.1",    # Connect-Example1
    "192.168.1.1",    # Connect-Example2
    "192.168.2.1",    # Connect-Example3
]

# Внешняя фильтрация
## Пути к файлам (можно указать 'none' для отключения фильтрации)
ASN_FILTER = 'raw-data/list-PrefixAS/AS/results-as.json'  # 'none' или 'path/to/results-as.json'
DNS_FILTER = 'raw-data/list-Domain/DNS/results-dns.yaml' # 'none' или 'path/to/results-dns.yaml'
OUTPUT_DIR = 'raw-data/list-IPServices/'   # Директория для выходных данных *.json

# Фильтрация на уровне устройства
## Фильтрация connections
SRC_ADDRESS = 'ALL' # Фильтр адреса источника (параметры: 'ALL' - все SRC-ADDRESS connections. Или IP адрес источника: '192.168.0.10' или порт ':53')
DST_ADDRESS = 'ALL'  # Фильтр адреса назначения (параметры 'ALL' - все DST-ADDRESS connections. Или IP адрес источника: '1.1.1.1' или порт ':443')
CONN_MARK = 'none-mark' # Фильтр Connection Mark (параметры: none-mark - все соединения, без маркировки. Или наименование Connection Mark).

```

**Пример исполнения**:

```
=== Запуск get_IP_Connections-IPService-HomeMain - анализ соединений (connection) MikroTik ===
2025-09-13 10:00:14 - INFO - Успешное подключение к 192.168.0.1
2025-09-13 10:00:14 - INFO - === НАСТРОЙКИ ФИЛЬТРАЦИИ ===
2025-09-13 10:00:14 - INFO - SRC_ADDRESS: 'ALL'
2025-09-13 10:00:14 - INFO - DST_ADDRESS: 'ALL'
2025-09-13 10:00:14 - INFO - CONN_MARK: 'none-mark'
2025-09-13 10:00:14 - INFO - ASN_FILTER: 'raw-data/list-PrefixAS/AS/results-as.json'
2025-09-13 10:00:14 - INFO - DNS_FILTER: 'raw-data/list-Domain/DNS/results-dns.yaml'
2025-09-13 10:00:14 - INFO - ==============================
2025-09-13 10:00:15 - INFO - Всего соединений на устройстве: 199
2025-09-13 10:00:15 - INFO - После фильтрации осталось 199 соединений
2025-09-13 10:00:15 - INFO - Извлечено 93 уникальных IPv4 адресов (destination)
2025-09-13 10:00:15 - INFO - Загружено 33400 IPv4 префиксов из raw-data/list-PrefixAS/AS/results-as.json
2025-09-13 10:00:21 - INFO - Загружено 3586 IPv4 адресов из raw-data/list-Domain/DNS/results-dns.yaml
2025-09-13 10:00:21 - INFO - После фильтрации по AS префиксам осталось 29 адресов
2025-09-13 10:00:21 - INFO - После фильтрации по DNS IP осталось 8 адресов
2025-09-13 10:00:21 - INFO - Результаты сохранены в raw-data/IPServices/192_168_0_1:src_ALL:dst_ALL:none-mark.json (обработано 8 адресов)
2025-09-13 10:00:21 - INFO - Анализ завершен. Сохранено 8 адресов
2025-09-13 10:00:21 - INFO - Успешное отключение от MikroTik
2025-09-13 10:00:21 - INFO - === Обработка завершена ===
```

Логи скрипт хранит в директории проекта: ***logs/additional/get_IP_Connections***

## Особенности функционирования
### Фильтрация данных

#### Фильтрация на уровне соединений (MikroTik)

**Параметры**: ``SRC_ADDRESS``, ``DST_ADDRESS``, ``CONN_MARK``

**Логика работы** - фильтры применяются первично при получении соединений с устройства. Скрипт получает ВСЕ соединения, а затем программно фильтрует их.

1. **``SRC_ADDRESS``** - фильтр источника:
   - ``'ALL'`` - все соединения (без фильтрации)
   - ``'192.168.1.10'`` - только соединения с указанного IP
   - ``':53'`` - только соединения с порта 53 (DNS)
   - ``'192.168.1.10:443'`` - конкретный IP и порт

2. **``DST_ADDRESS``** - фильтр назначения:
   - ``'ALL'`` - все соединения (без фильтрации)
   - ``'1.1.1.1'`` - только соединения к указанному IP
   - ``':443'`` - только соединения к порту 443 (HTTPS)
   - ``'8.8.8.8:53'`` - конкретный IP и порт

3. **``CONN_MARK``** - фильтр по метке соединения:
   - ``'none-mark'`` - все соединения (без фильтрации)
   - ``'dns-traffic'`` - только соединения с указанной меткой (Mark Connection)

**Пример использования**:

```python
SRC_ADDRESS = ':53'       # Только DNS исходящие соединения
DST_ADDRESS = '1.1.1.1'   # Только к CloudFlare DNS
CONN_MARK = 'dns-mark'    # Только помеченные соединения
```

#### Фильтрация на уровне данных (после получения)

**Параметры**: ``ASN_FILTER``, ``DNS_FILTER``

1. **``ASN_FILTER``** - фильтр по автономным системам. ***Оставляет только IP-адреса***, которые принадлежат указанным в файле автономным системам. Имеет параметры:
   - ``'none'`` - отключить фильтрацию
   - ``'path/to/results-as.json'`` - файл с префиксами AS

2. **``DNS_FILTER``** - фильтр по DNS записям. ***Исключает IP-адреса***, которые есть в DNS данных. Имеет параметры:
   - ``'none'`` - отключить фильтрацию
   - ``'path/to/results-dns.yaml'`` - файл с DNS mapping

### Практические сценарии использования

#### Сценарий 1: Получение списка DNS серверов
```python
SRC_ADDRESS = 'ALL'
DST_ADDRESS = ':53'   # Все адреса назначения DNS
CONN_MARK = 'none-mark'
ASN_FILTER = 'none'     # Без AS фильтра
DNS_FILTER = 'none'    # Без DNS исключений
```

#### Сценарий 2: Трафик к определённой ASN
```python
SRC_ADDRESS = 'ALL'
DST_ADDRESS = 'ALL' 
CONN_MARK = 'none-mark'
ASN_FILTER = 'raw-data/Microsoft/AS/results-as.json'  # Префиксы Microsoft Corporation
DNS_FILTER = 'none'
```

#### Сценарий 3: Неизвестный трафик (исключая известные сервисы)
```python
SRC_ADDRESS = 'ALL'
DST_ADDRESS = 'ALL' 
CONN_MARK = 'none-mark'
ASN_FILTER = 'none'  # Префиксы Microsoft Corporation
DNS_FILTER = 'raw-data/Microsoft/DNS/results-dns.yaml'  # Исключаем известные сервисы
```

> [!TIP]
>Можно комбинировать несколько фильтров для точной настройки.

### Рекомендации по организации скриптов

#### 1. Структура директорий
**1-вариант (для конкретных списков)**:
```
MikroTik-ARMA/
├── scripts
│   ├── additional
│   │   ├── List-Example                                      # Директория для конкретного списка
│   │   │   └── get_IP_Connections-ListExample-DeviceName.py  # Скрипт получения списка соединений с определёнными фильтрами
│   │   └── List-DNS-Servers
│   │       ├── get_IP_Connections-DNSServers-Router01.py
│   │       ├── get_IP_Connections-DNSServers-Router02.py
│   │       └── ...
│   └── ... 
└── ...
```

**2-й вариант (общий список, без указания фильтров)**:
```
MikroTik-ARMA/
├── scripts
│   ├── additional
│   │   ├── get_IP_Connections-ALL-Router01.py
│   │   ├── get_IP_Connections-ALL-Router02.py
│   │   └── ...
│   └── ... 
└── ...
```

### 2. Именования скриптов

В качестве именования используется шаблон: ``get_IP_Connections-{ListName}-{DeviceName}.py``

Где:
- ``get_IP_Connections`` - базовая маска типа скрипта (используется скриптом оркестратором (***main_start.py***) для запуска всех скриптов данного типа)
- ``{ListName}`` - название целевого списка (например: "DNS-Servers", "Game-Services", "CDN-Providers")
- ``{DeviceName}`` - имя устройства (например: "HomeRouter", "OfficeGW", "Branch01")

**Примеры корректных имен**:
- ***get_IP_Connections-DNSServers-HomeRouter.py***
- ***get_IP_Connections-GameServices-OfficeGW.py***
- ***get_IP_Connections-CDNProviders-Branch01.py***

## Прочие заметки

1. Скрипт умеет обрабатывать более одного устройства (указываются через параметр ``DEVICES``);
2. Скрипт взаимодействует только с IPv4 соединениями (``/ip firewall connections``)
