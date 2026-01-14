## Назначение

**bgp_announce_routes** - скрипт взаимодействующий через интерфейс API с **ExaBGP** (для **динамического анонсирования и отзыва BGP-маршрутов**) на основе изменений IP адресов в текстовых файлах (TXT). Предназначен для автоматизации управления маршрутами в сетевой инфраструктуре.

> [!TIP]
>
> **ExaBGP** - это BGP-демон, написанный на Python, который позволяет программно управлять BGP-сессиями и маршрутами. Данный **README** покрывает все основные аспекты использования и взаимодействие архитектуры. Для более подробного ознакомления с функционалом и понимания ExaBGP -\> [оф. страница](https://github.com/Exa-Networks/exabgp) и [документация](https://github.com/Exa-Networks/exabgp/wiki) проекта.

> [!WARNING]
>
> **ExaBGP требует корректной настройки BGP-сессий (на клиентах), а также, собственной конфигурации**.
>
> В качестве клиентов подразумеваются маршрутизаторы MikroTik, но в данном случае, это не должно иметь критичного значения. ExaBGP реализован в соответствии [RFC 4271](https://github.com/Exa-Networks/exabgp/wiki#rfc-compliance) и должен иметь совместимость с любыми вендорами (поддерживающие BGP маршрутизацию).

> [!NOTE]
>
> **ExaBGP** прописан в [файле зависимостей](https://github.com/FatNik329/MikroTik-ARMA/blob/master/requirements.txt) проекта и используется через виртуальное окружение.

> [!CAUTION]
>
> **Скрипт не охватывает обширный функционал возможностей инструмента ExaBGP**. Что в принципе и не ставилось целью при его разработке.

## Функционал

### Основные возможности:

1. **Динамический мониторинг** текстовых файлов (TXT) с IP адресами;
2. **Автоматический анонс/отзыв** (announce/withdraw) при изменениях в исходных данных (TXT);
3. **Группировка маршрутов** с индивидуальными атрибутами
4. **Поддержка базовых BGP-атрибутов:** communities, AS-path, local-preference, MED, origin;
5. **Удаление дубликатов** и валидация префиксов (при обработке исходных данных);
6. **Health-check HTTP сервер** для мониторинга работы скрипта и ExaBGP.

### Дополнительный функционал:

* **Graceful shutdown** - корректный отзыв всех маршрутов при завершении
* **Bulk операции** - массовая обработка маршрутов
* **Кэширование состояния** - для определения вносимых изменений в маршруты
* **Рекурсивный поиск** всех TXT файлов в указанных директориях
* **Логирование** операций

## Архитектура взаимодействия
```text
┌─────────────────────────────────────────────────────────┐
│                     Система мониторинга                 │
│                  (Prometheus, Zabbix, etc.)             │
└─────────────┬───────────────────────────────────────────┘
              │ HTTP /health
              ▼
┌─────────────────────────────────────────────────────────┐
│              Скрипт bgp_announce_routes.py              │
│                                                         │
│  ┌────────────┐  ┌────────────┐  ┌──────────────────┐   │
│  │ Мониторинг │  │Формирование│  │  Взаимодействие  │   │
│  │файлов (TXT)│  │ маршрутов  │  │   с API ExaBGP   │   │
│  └────────────┘  └────────────┘  └──────────────────┘   │
│          │                 │                │           │
│          └─────────────────┼────────────────┘           │
│                            ▼                            │
│                 ┌────────────────────┐                  │
│                 │   Кэш состояния    │                  │
│                 │  (JSON-файл)       │                  │
│                 └────────────────────┘                  │
└───────────────────────────┬─────────────────────────────┘
                            │ stdin/stdout (пайпы)
                            ▼
┌─────────────────────────────────────────────────────────┐
│                      ExaBGP процесс                     │
│                                                         │
│  ┌──────────────────────────────────────────────────┐   │
│  │        Парсинг команд → Формирование BGP         │   │
│  └──────────────────────────────────────────────────┘   │
│                            │                            │
│                            ▼                            │
│  ┌──────────────────────────────────────────────────┐   │
│  │          Сессии BGP с соседями (BGP peers)       │   │
│  └──────────────────────────────────────────────────┘   │
└───────────────────────────┬─────────────────────────────┘
                            │ BGP протокол (TCP/179)
                            ▼
┌─────────────────────────────────────────────────────────┐
│                  Соседи BGP (BGP Peers)                 │
│                (Маршрутизаторы, upstream)               │
└─────────────────────────────────────────────────────────┘
```

### Жизненный цикл скрипта
1. **Инициализация**:
   * Загрузка конфигурации
   * Запуск health-check сервера
   * Ожидание готовности ExaBGP
2. **Первоначальный анонс**:
   * Сканирование всех директорий
   * Анонс всех найденных маршрутов
   * Сохранение состояния в кэш
3. **Цикл мониторинга**:
   * Проверка изменений файлов (хеши, mtime)
   * Сравнение с кэшированным состоянием
   * Определение добавленных/удаленных маршрутов
   * Анонс/отзыв изменившихся маршрутов
4. **Graceful shutdown**:
   * Получение SIGTERM/SIGINT
   * Отзыв ВСЕХ анонсированных маршрутов
   * Корректное завершение работы

## Структура конфигурации
Вся конфигурация скрипта содержится в самом скрипте (в начале):
```python
# ============
# КОНФИГУРАЦИЯ
# ============
DEFAULT_CONFIG = {
# ОБЩИЕ ПАРАМЕТРЫ ХРАНЕНИЯ И ОБРАБОТКИ ДАННЫХ
    # Настройки логирования
    'logging': {
        'log_level': 'INFO',  # DEBUG, INFO, WARNING, ERROR, CRITICAL
    },
    # Директория хранения логов (указать абсолютный путь)
    'logs_dir': '/path/to/MikroTik-ARMA/logs/daemon/bgp_announce_routes',

    # Мониторинг система
    'monitoring': {
        'listen_port': 55144,         # TCP порт для health check (0 = отключить)
        'health_check_interval': 30,  # Интервал проверки состояния ExaBGP (секунды)
        'exabgp_response_timeout': 5, # Таймаут ожидания ответа от ExaBGP
    },

    # Обязательные параметры - пути к TXT файлам с IP (указать абсолютный путь)
    ## Каждый путь - это отдельная группа адресов для маршрутизации.
    ### Каждая группа - это маршрутный лист с собственными атрибутами BGP (если не переопределены).
    'path_list_announce': {
        'ExampleListRoutes-1': '/path/to/MikroTik-ARMA/raw-data/ExampleListRoutes-1/TXT', # 1-я группа маршрута
        'ExampleListRoutes-2': '/path/to/MikroTik-ARMA/raw-data/ExampleListRoutes-2/TXT', # 2-я группа маршрута
        ...
    },

    # Директория хранения кэш файла JSON (указать абсолютный путь)
    'cache_dir': '/path/to/MikroTik-ARMA/cache/bgp_announce_routes',
    # Интервал обновления маршрутов в секундах (3600 = 1 час)
    'update_interval': 3600,

    # Настройки поиска и обработки исходных данных (TXT)
    'recursive_search': True,   # Рекурсивный поиск TXT файлов в поддиректориях

    'remove_duplicates': True,  # Удаление дубликатов IP адресов в пределах конкретного листа.
                                # Пересечение адресов (между маршрутными листами) не учитывается.

#------------------------------------------------------------------------
# ПАРАМЕТРЫ МАРШРУТНЫХ ЛИСТОВ И АТРИБУТОВ
    # Переопределения атрибутов для конкретных групп (при необходимости)
    'group_attributes': {
        'ExampleListRoutes-1': {
            'communities': ['65530:100'], # BGP community для группы
            'as_path': ['65001 65002'],   # Искусственный AS-path
            'local_preference': 100,      # Приоритет маршрута
        },
        'ExampleListRoutes-2': {
            'communities': ['65530:200'],
            'as_path': ['65003 65004'],
            'med': 200,
        },
    },

    # Общие BGP-атрибуты (используются если не переопределены)
    'next_hop': 'self',        # Использовать локальный IP роутера
    'communities': 'none',     # или в формате ['65001:100']
    'as_path': [],             # Пустой список по умолчанию
    'local_preference': None,  # По умолчанию не установлено
    'med': None,               # Multi-Exit Discriminator - по умолчанию не установлено
    'origin': 'igp',           # Источник маршрута igp|egp|incomplete

#----------------------------------------------------------------------------
# ПАРАМЕТРЫ ВЗАИМОДЕЙСТВИЯ С ExaBGP
# ИЗМЕНЯТЬ С ОСТОРОЖНОСТЬЮ - подобраны и выставлены оптимальные параметры

    # Настройки ограничения скорости отправки команд
    'rate_limiting': {
        'routes_per_second': 100,         # Максимальное количество маршрутов в секунду (выше не рекомендуется)
        'batch_size': 50,                 # Размер пачки (50 маршрутов)
        'delay_between_batches': 0.5,     # Задержка между пачками (секунды)
        'delay_between_routes': 0.01,     # Базовая задержка между маршрутами (10мс)
        'max_delay_between_routes': 0.1,  # Максимальная задержка при перегрузке (100мс)
    },
    # Режим отправки маршрутов
    'announce_mode': 'bulk',           # 'bulk' - эффективнее и быстрее, 'individual' - медленнее надежнее
    'bulk_size': 100,                  # Максимальное количество маршрутов в одной bulk команде
    'use_bulk_for_withdrawals': True,  # Использовать bulk для отзыва
}
```

> [!WARNING]
>
> Параметры раздела "**ПАРАМЕТРЫ ВЗАИМОДЕЙСТВИЯ С ExaBGP**" подобраны экспериментально для оптимальной работы с ExaBGP. **Изменять с осторожностью!** 
>
> Неправильные настройки могут привести к:
>
> * "Захлебыванию" ExaBGP (перегрузка обработки команд);
> * Закрытию сокета и блокировке pipe-канала;
> * Потере маршрутов или нестабильности BGP-сессий.
>
> Золотое правило "**Если работает как задумано - не трогай.**"

## Структура входных данных

### Организация файлов

Пример хранения TXT данных:
```text
/path/to/routes/


├── group1-List/
│   ├── service_a.txt
│   ├── service_b.txt
│   └── subfolder/
│       └── prefix.txt
└── group2-List/
    ├── prefixes-Services.txt
    └── ExampleRoutes.txt
```

### Содержимое файлов
```text
1.1.1.1
203.0.113.0/24
198.51.100.0/24
8.8.8.8
...
```

### Особенности входных данных:

1. **Один префикс или IP на строку;**
2. **Поддержка IPv4** (на IPv6 не проверялось);
3. **Автоматическая нормализация** (добавление /32 если маска отсутствует);
4. **Игнорирование пустых строк** и комментариев.

> [!TIP]
>
> Генерировать TXT можно следующими инструментами:
> - [yaml_to_txt ‐ конвертер YAML в TXT](https://github.com/FatNik329/MikroTik-ARMA/wiki/yaml_to_txt-%E2%80%90-%D0%BA%D0%BE%D0%BD%D0%B2%D0%B5%D1%80%D1%82%D0%B5%D1%80-YAML-%D0%B2-TXT)
>
> - [json_to_txt ‐ конвертер JSON в TXT](https://github.com/FatNik329/MikroTik-ARMA/wiki/json_to_txt-%E2%80%90-%D0%BA%D0%BE%D0%BD%D0%B2%D0%B5%D1%80%D1%82%D0%B5%D1%80-JSON-%D0%B2-TXT)
>
> - [getting_saving_addressLists ‐ выгрузчик адрес‐листов](https://github.com/FatNik329/MikroTik-ARMA/wiki/getting_saving_addressLists-%E2%80%90-%D0%B2%D1%8B%D0%B3%D1%80%D1%83%D0%B7%D1%87%D0%B8%D0%BA-%D0%B0%D0%B4%D1%80%D0%B5%D1%81%E2%80%90%D0%BB%D0%B8%D1%81%D1%82%D0%BE%D0%B2)

## Структура выходных данных

### **Команды для ExaBGP**
```text
# Анонс маршрута
announce route 192.0.2.0/24 next-hop 203.0.113.1 community [65000:100]

# Отзыв маршрута
withdraw route 192.0.2.0/24 next-hop 203.0.113.1 community [65000:100]

# Bulk операции
announce attributes next-hop 203.0.113.1 community [65000:100] nlri 192.0.2.0/24 198.51.100.0/24
```

### Health-check endpoint
```json
  "status": "healthy",
  "exabgp_alive": true,
  "last_exabgp_check": "2025-12-28T21:16:36.830952",
  "last_successful_operation": {
    "type": "update_cycle",
    "time": "2025-12-28T21:16:36.830944",
    "count": 1
  },
  "errors": [],
  "statistics": {
    "total_routes_announced": 5404,
    "total_routes_withdrawn": 48,
    "last_update_time": "2025-12-28T21:16:36.830929",
    "update_cycles": 162
  },
  "monitoring": {
    "status": "up",
    "response_time": 0,
    "timestamp": "2025-12-28T21:17:19.019264"
  },
  "metrics": {
    "routes_total": 5356,
    "routes_announced": 5404,
    "routes_withdrawn": 48,
    "update_cycles": 162,
    "errors_count": 0,
    "uptime_seconds": 9749.63292479515,
    "active_routes": 5356
  },
  "timestamp": "2025-12-28T21:17:19.019279",
  "script_uptime": 9749.632927894592,
  "groups": {
    "ExampleListRoutes-1": {
      "enabled": true,
      "last_checked": "2025-12-28T20:35:26.466061",
      "routes_count": 4620,
      "status": "active"
    },
    "ExampleListRoutes-2": {
      "enabled": true,
      "last_checked": "2025-12-28T20:35:26.471344",
      "routes_count": 736,
      "status": "active"
    }
	...
  },
  "config": {
    "update_interval": 1800,
    "groups_count": 2,
    "monitoring_port": 55144
  }
}
```

## Настройка и запуск сервиса
> [!WARNING]
>
> Приведённая ниже настройка носит **ознакомительный характер** и демонстрирует базовый вариант настройки конфигурации для работы в рамках проекта **MikroTik-ARMA**.

> [!IMPORTANT]
> Предполагается, что:
> 1. Действия производятся в основной директории проекта;
> 2. ExaBGP установлен в виртуальном окружении проекта из [файла зависимостей](https://github.com/FatNik329/MikroTik-ARMA/blob/master/requirements.txt);
> 3. Виртуальное окружение активировано: `source env/bin/activate`
> 4. Примеры конфигураций находятся в `configs/exabgp`

1. Создаём конфигурационный файл для **ExaBGP**. Базовая конфигурация с несколькими Peer-клиентами:
```text
# Минимальное содержимое конфигурационного файла
neighbor 192.168.88.1 {                  # IP peer-клиент1 для анонсирования
    # Обязательные параметры
    router-id 192.168.255.200;           # ID сервера (на котором работает скрипт)
    local-address 192.168.255.200;       # IP адрес сервера
    local-as 64512;                      # ASN сервера
    peer-as 65530;                       # ASN peer-клиента

    # Опциональный параметр
    description "BGP-Peer-1";

    # Address families
    family {
        ipv4 unicast;
    }

    # Capabilities
    capability {
        route-refresh;
        graceful-restart;
    }

    # API конфигурация
    api {
        processes [ dynamic-routes ];
    }
}

neighbor 192.168.1.1 {                   # IP peer-клиент2 для анонсирования
    # Обязательные параметры
    router-id 192.168.255.200;           # ID сервера (на котором работает скрипт)
    local-address 192.168.255.200;       # IP адрес сервера
    local-as 64512;                      # ASN сервера
    peer-as 65531;                       # ASN peer-клиента2

    # Опциональный параметр
    description "BGP-Peer-2";

    # Address families
    family {
        ipv4 unicast;
    }

    # Capabilities
    capability {
        route-refresh;
        graceful-restart;
    }

    # API конфигурация
    api {
        processes [ dynamic-routes ];
    }
}

...

# Process definitions (global)
process dynamic-routes {
    run /path/to/MikroTik-ARMA/scripts/daemon/bgp_announce_routes.py; # путь до скрипта 
bgp_announce_routes.py (абсолютный путь)
    encoder text;
}
```

2. Создаём **named pipes** для CLI:
```bash
mkfifo env/run/exabgp.{in,out}
chmod 600 env/run/exabgp.{in,out}
```

3. **Скрипт "bgp_announce_routes.py" должен имеет права на исполнение** (в соответствии [оф. документации](https://github.com/Exa-Networks/exabgp/wiki/First-BGP-Session#api-process-not-starting)):
```bash
chmod +x scripts/daemon/bgp_announce_routes.py # назначение прав на исполнение
ls -la scripts/daemon/bgp_announce_routes.py # просмотр назначенных прав
```

4. Создать вручную директорию для хранения кэша и назначить необходимые права, чтобы сервис мог сохранять данные об маршрутах:
```bash
mkdir cache/bgp_announce_routes # создание директории
chmod -R 755 cache/bgp_announce_routes # рекурсивное назначение прав директории
```

5. Повторить предыдущий этап, только с директорией для хранения лог файла исполнения:
```bash
mkdir logs/daemon/bgp_announce_routes
chmod -R 755 logs/daemon/bgp_announce_routes
```

6. Запуск ExaBGP с конфиг файлом: `exabgp configs/exabgp.conf`

8. ExaBGP запустится в режиме интерактивного исполнения с указанным конфигурационным файлом. Следует учитывать тот факт, что peer-клиенты, также, настроены и подготовлены к работе по BGP протоколу, но даже если клиенты ещё не подготовлены, сервис в любом случае начнёт анонсирование.

При корректной конфигурации всего и вся ожидаем увидеть в терминале:
```bash
welcome         Thank you for using ExaBGP
cli control     named pipes for the cli are:
cli control     to send commands  /path/to/MikroTik-ARMA/env/run/exabgp.in
cli control     to read responses /path/to/MikroTik-ARMA/env/run/exabgp.out
================================================================
Запуск bgp_announce_routes - динамический анонс маршрутов ExaBGP
================================================================
Используемая конфигурация: рекурсивный поиск = True, удаление дубликатов = True
Интервал обновления: 1800 секунд
Мониторинг доступен на порту 55144
Health check endpoint: http://localhost:55144/health
ExaBGP готов к запуску
----------------------------------------------------------------
Первоначальный анонс маршрутов
----------------------------------------------------------------
Обработка группы: ExampleListRoutes-1
Рекурсивный поиск TXT файлов в /path/to/MikroTik-ARMA/raw-data/ExampleListRoutes-1/TXT
Найдено 13 TXT файлов в /path/to/MikroTik-ARMA/raw-data/ExampleListRoutes-1/TXT
В маршрутном листе 'ExampleListRoutes-1': 4619 уникальных маршрутов
Bulk анонсирование 4619 маршрутов из группы ExampleListRoutes-1
Прогресс 'ExampleListRoutes-1': отправлено 1000/4619 маршрутов
Прогресс 'ExampleListRoutes-1': отправлено 2000/4619 маршрутов
Прогресс 'ExampleListRoutes-1': отправлено 3000/4619 маршрутов
Прогресс 'ExampleListRoutes-1': отправлено 4000/4619 маршрутов
Завершён bulk анонс 'ExampleListRoutes-1': 4619/4619 маршрутов в 47 пачках
Обработка группы: ExampleListRoutes-2
Рекурсивный поиск TXT файлов в /path/to/MikroTik-ARMA/raw-data/ExampleListRoutes-2/TXT
Найдено 10 TXT файлов в /path/to/MikroTik-ARMA/raw-data/ExampleListRoutes-2/TXT
В маршрутном листе 'ExampleListRoutes-2': 734 уникальных маршрутов
Bulk анонсирование 734 маршрутов из группы ExampleListRoutes-2
Завершён bulk анонс 'ExampleListRoutes-2': 734/734 маршрутов в 8 пачках
Первоначальный анонс завершён. Всего анонсировано 5353 маршрутов
Переход в режим мониторинга изменений...
...
```

### **Фоновый режим (Linux -\> Systemd)**

После того, как всё проверено и протестировано (всё функционирует). Необходимо запустить сервис в постоянном фоновом режиме, например, один из способов через Systemd службу.

1. Создать unit файл: `sudo nano /etc/systemd/system/bgp_announce_routes.service`
2. Шаблон содержимого **bgp_announce_routes.service**:
```bash
[Unit]
Description=MikroTik-ARMA: ExaBGP Dynamic Route Announcer
After=network.target
Wants=network-online.target

[Service]
Type=simple
User=<Your_Username>        # изменить
Group=<Your_Group_Username> # изменить
WorkingDirectory=/path/to/MikroTik-ARMA # изменить

# Запуск ExaBGP через виртуальное окружение Python + конфиг # изменить при необходимости
ExecStart=/path/to/MikroTik-ARMA/env/bin/exabgp /path/to/MikroTik-ARMA/configs/exabgp.conf 

# Перезапуск при падении
Restart=on-failure
RestartSec=10

# Логирование
StandardOutput=journal
StandardError=journal
SyslogIdentifier=arma-exabgp-announcer

# Ограничения безопасности (опционально)
NoNewPrivileges=yes

[Install]
WantedBy=multi-user.target
```
2. Перезагрузить systemd: `sudo systemctl daemon-reload`
3. Запустить созданный сервис: `sudo systemctl start bgp_announce_routes.service`
4. Проверить логи сервиса: `sudo journalctl -u bgp_announce_routes -f`
5. Добавить в автозагрузку: `sudo systemctl enable bgp_announce_routes.service`
6. Проверить вывод статус сервиса: `sudo systemctl status bgp_announce_routes.service`
```bash
● bgp_announce_routes.service - MikroTik-ARMA: ExaBGP Dynamic Route Announcer
     Loaded: loaded (/etc/systemd/system/bgp_announce_routes.service; enabled; preset: enabled)
     Active: active (running) since Mon 2025-12-29 11:38:29 +05; 4h 50min ago
 Invocation: 49d318f446e2414f8aa68a3a55a683c4
   Main PID: 145290 (exabgp)
      Tasks: 4 (limit: 2257)
     Memory: 87.1M (peak: 88.6M)
        CPU: 2min 27.456s
     CGroup: /system.slice/bgp_announce_routes.service
... # остальной вывод сервиса
```
7. Также, можно убедиться, что сервис добавился в автозагрузчик: `sudo systemctl is-enabled bgp_announce_routes.service`

### Диагностика

1. Скрипт имеет отдельное логирование в файл (место хранения указ. через параметр `'logs_dir'`). Логирование в файл является более содержательным, по сравнению с выводом ExaBGP в stdout. Также, скрипт имеет сообщения уровня **DEBUG** - настраивается через параметр `'logging'`;
2. Для вывода сообщений уровня `DEBUG` самого ExaBGP необходимо использовать команду: `exabgp -d configs/exabgp.conf 2>&1 | tee debug.log` - exabgp запустится в дебаг режиме с использованием конфигурации и будет сохранять все сообщения в файл debug.log;

### Мониторинг

Несмотря на то, что функционал ExaBGP [предусматривает](https://github.com/Exa-Networks/exabgp/wiki/Healthcheck-Module) различные методы проверок, тестирования и прочего инструментария для работоспособности, в скрипте реализована простая health-check система для проверки работоспособности ExaBGP и самого скрипта, что называется "из коробки". `/health` - полный статус системы, путь для получения метрик: `http://localhost:55144/health`

Для проверки показателей можно использовать:
```bash
curl -s http://localhost:55144/health | jq .monitoring.status # получить статус работы системы

"up" # статус работы системы
```

#### Метрики HEALTH-CHECK
##### 1. Общий статус системы
```json
"status": "healthy"
```

**Обозначения:**

* `healthy` - всё работает нормально :white_check_mark:
* `degraded` - есть проблемы, но работа не нарушена (имеются ошибки - `'errors_count'`) :warning:
* `unhealthy` - критические проблемы :x:
* `starting` - начальная инициализация :arrows_counterclockwise:
* `shutting_down` - выполняется graceful shutdown :hourglass_flowing_sand:

##### 2. Состояние ExaBGP
```json
"exabgp_alive": true,
"last_exabgp_check": "2025-12-29T14:24:17.962028"
```

**Обозначения:**

* `true` - ExaBGP отвечает :white_check_mark:
* `false` - проблемы с ExaBGP :x:
* `last_exabgp_check` - когда последний раз проверялось

##### 3. Последняя операция
```json
"last_successful_operation": {
  "type": "update_cycle",
  "time": "2025-12-29T14:24:17.962019",
  "count": 1
}
```

**Обозначения:**

* `type` - тип выполняемой операции: `announce`, `withdraw`, `update_cycle`
* `time` - время последнего выполнения
* `count` - сколько операций (для announce/withdraw)

**Статистика общая**
```json
"statistics": {
  "total_routes_announced": 5439,      # Всего маршрутов анонсировано за всё время
  "total_routes_withdrawn": 108,       # Всего маршрутов отозвано за всё время
  "last_update_time": "2025-12-29T14:24:17.962004",  # Пследняя проверка изменений
  "update_cycles": 166                 # Количество раз выполнялся цикл проверки за всё время
}
```

**Метрики в реальном времени**
```json
"metrics": {
  "routes_total": 5331,           # Сейчас активно анонсировано (announced - withdrawn)
  "routes_announced": 5439,       # Всего анонсировано (дублирует statistics)
  "routes_withdrawn": 108,        # Всего отозвано (дублирует statistics)
  "update_cycles": 166,           # Циклов проверки (дублирует statistics)
  "errors_count": 0,              # Ошибок в буфере (последние 10)
  "uptime_seconds": 9959.97,      # Сколько работает скрипт (секунды)
  "active_routes": 5331           # Активные маршруты (совпадает с routes_total)
}
```

Остальные метрики выводят +- общую информацию по обрабатываемым маршрутным листам и общей конфигурации обрабатываемых данных.

> [!TIP]
>
> Метрики можно использовать в различных системах мониторинга: Prometheus, Zabbix, Uptime Kuma, ...