## Описание

**dns_logs_collector** - скрипт-демон для централизованного сбора DNS-запросов (лог запросы) из **именованных каналов** (**named pipe**) с поддержкой плагиной архитектуры для парсинга различных форматов логов (напр. **dnscrypt-proxy**, **dnsmasq**), также, осуществляет их нормализацию и сохранения в структурированном формате JSONL с возможностью последующего анализа (напр., [dns_fwd - детектор DNS запросов](https://github.com/FatNik329/MikroTik-ARMA/wiki/dns_fwd-%E2%80%90-%D0%B4%D0%B5%D1%82%D0%B5%D0%BA%D1%82%D0%BE%D1%80-DNS-%D0%B7%D0%B0%D0%BF%D1%80%D0%BE%D1%81%D0%BE%D0%B2)).

> [!WARNING]
> Скрипт является **экспериментальной функциональностью** проекта и представляет собой концептуальную разработку в рамках исследования возможностей сбора DNS-метрик. Реализация носит исследовательский характер "**что если...**". Скрипт разработан и тестировался на ограниченном наборе окружений. **Рекомендуется тщательное тестирование перед внедрением**.

> [!NOTE]
> Система плагинов требует самостоятельной разработки обработчиков под конкретные форматы логов. 
> 
> Подробнее: [dns_logs_collector ‐ руководство по разработке плагинов обработки DNS логов](https://github.com/FatNik329/MikroTik-ARMA/wiki/dns_logs_collector-%E2%80%90-%D1%80%D1%83%D0%BA%D0%BE%D0%B2%D0%BE%D0%B4%D1%81%D1%82%D0%B2%D0%BE-%D0%BF%D0%BE-%D1%80%D0%B0%D0%B7%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%BA%D0%B5-%D0%BF%D0%BB%D0%B0%D0%B3%D0%B8%D0%BD%D0%BE%D0%B2-%D0%BE%D0%B1%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%BA%D0%B8-DNS-%D0%BB%D0%BE%D0%B3%D0%BE%D0%B2).

> [!CAUTION]
> Named pipe имеют ограниченный размер буфера (обычно 64KB-1MB в ядре Linux). При высокой нагрузке DNS-запросов возможна потеря данных если:
> * Коллектор остановлен на длительное время
> * Скорость генерации логов превышает скорость обработки
> * Происходят сетевые или дисковые задержки

## **Функционал**

### **Основной**

1. **Реальное время** - непрерывный сбор логов из named pipe (FIFO)
2. **Мультисервисная поддержка** - одновременная обработка логов от разных DNS-сервисов
3. **Автоматическая ротация** - смена выходных файлов по дате
4. **Отказоустойчивость** - обработка временных сбоев в работе pipe
5. **Структурированное хранение** - сохранение данных в формате JSON Lines (JSONL)

### **Дополнительный**

1. **Система плагинов** - модульная архитектура для поддержки и реализации новых форматов логов сервисов
2. **Health-check endpoint** - REST API для мониторинга состояния демона
3. **Статистика в реальном времени** - отслеживание метрик производительности
4. **Очистка старых данных** - автоматическое удаление устаревших логов

## **Архитектура взаимодействия**

### **Жизненный цикл скрипта**

1. **Инициализация**:
   * Загрузка конфигурации
   * Загрузка плагинов обработки
   * Настройка системы логирования
   * Инициализация компонентов мониторинга
2. **Запуск рабочих потоков**:
   * Pipe Reader - чтение данных из FIFO
   * Processing Worker - обработка сырых логов
   * Flush Worker - периодическая запись на диск
   * Health Check Server - REST API для мониторинга
3. **Обработка данных**:
   * Чтение строк из pipe
   * Парсинг через загруженные плагины
   * Буферизация обработанных записей
   * Пакетная запись в выходной файл
4. **Завершение работы**:
   * Корректная остановка всех потоков
   * Сброс оставшихся данных на диск
   * Закрытие файловых дескрипторов
   * Остановка health-check сервера

## **Структура конфигурации**
Конфигурация скрипта содержится в теле скрипта в самом начале, раздел `DEFAULT_CONFIG`:
```python
# Конфигурация по умолчанию
DEFAULT_CONFIG = {
    # Входные данные
    "input": {
        "pipe_path": "/tmp/example_dns_queries",  # файл или директория с .pipe файлами
    },

    # Выходные данные
    "output": {
        "directory": "/path/to/storage/dns_logs_jsonl",      # Путь сохранения выходных данных
        "filename_pattern": "dns_queries_%Y-%m-%d.jsonl",    # Паттерн сохраняемых данных
        "retention_days": 14,                                # удалять файлы старше N дней
    },

    # Обработка данных
    "processing": {
        "flush_interval_sec": 20,  # интервал принудительной записи
        "batch_size": 200,         # размер данных для одной операции записи
    },


    # Плагины для обработки логов сервисов
    "plugins": {
        "directory": "core/plugins/dns_collect",     # путь к директории с плагинами
        "enabled_plugins": ["dnscrypt", "dnsmasq"],  # список включенных плагинов ("" - использует все плагины)
        "plugin_suffix": "_logs.py",                 # суффикс плагинов
    },

    # Параметры мониторинга
    "monitoring": {
        "stats_interval_sec": 600,  # Интервал вывода статистики в секундах
        "listen_port": 55145,       # Порт для health check сервера (0 - отключить)
    },

    # Логирование демона
    "logging": {
        "level": "INFO",   # Уровень логирования
        "file": "logs/daemon/dns_logs_collector/dns_logs_collector.log", # Путь логов исполнения
        "max_size_mb": 10, # Максимальный размер логов
        "backup_count": 2, # Количество архивов логов
    }
}
```

### **Разделы конфигурации**
**input** - настройки входных данных

* `pipe_path` - путь к pipe-файлу или директории

**output** - настройки выходных данных

* `directory` - директория для хранения логов
* `filename_pattern` - шаблон имени файла с датой
* `retention_days` - срок хранения логов (в днях)

**processing** - настройки обработки

* `flush_interval_sec` - интервал принудительной записи данных на диск в секундах, даже если буфер не заполнен
  * Увеличивать (до 60-300) для снижения нагрузки на диск при низкой или средней нагрузке
  * Уменьшать (до 5-10) для критической важности данных (минимальная потеря при сбое)
* `batch_size` - количество записей, записываемых на диск за одну операцию ввода-вывода.

**plugins** - управление плагинами

* `directory` - путь к директории с плагинами
* `enabled_plugins` - список активных плагинов
* `plugin_suffix` - суффикс файлов плагинов

**monitoring** - настройки мониторинга

* `stats_interval_sec` - интервал вывода статистики
* `listen_port` - порт для health-check сервера

**logging** - настройки логирования демона

* `level` - уровень детализации логов
* `file` - путь к файлу логов демона
* `max_size_mb` - максимальный размер файла логов
* `backup_count` - количество резервных копий

> [!WARNING]
> При изменении параметров конфигурации в **dns_logs_collector** необходимо производить перезапуск скрипта, если он уже запущен.

## **Структура входных данных**

### **Организация файлов**
Входные данные поступают через именованные каналы (**named pipe**/**FIFO**), расположенные в директории, указанной в конфигурации параметра `pipe_path`. 

Поддерживаются два режима работы:
1. **Одиночный pipe** - чтение данных из одного указанного файла
2. **Мониторинг директории** - автоматическое обнаружение всех .pipe файлов в указанной директории

### **Содержимое файлов**

Pipe-файлы содержат текстовые логи в форматах, специфичных для каждого DNS-сервиса:

* Каждая строка представляет отдельный DNS-запрос
* **Формат строки зависит от сервиса-источника**
* Строки разделяются символом новой строки (`\n`)

Пример логов сервиса dnscrypt-proxy:
```text
#формат ltsv
time:1769156950 host:<client_host>    message:google.com     type:A  return:PASS     cached:1        duration:0      server:8.8.8.8
time:1770481136 host:<client_host>    message:example.com   type:HTTPS      return:PASS     cached:0        duration:69     server:8.8.8.8
time:1770481136 host:<client_host>    message:example.com   type:A  return:PASS     cached:0        duration:71     server:8.8.8.8

#формат tsv
[2026-02-07 21:19:41]   <client_host> subdomain.example.ru A       FORWARD 0ms     8.8.8.8
[2026-02-07 21:19:41]   <client_host> yandex.net    A       PASS    69ms    8.8.8.8
[2026-02-07 21:19:44]   <client_host> yandex.net A       PASS    65ms    8.8.8.8
```

### **Особенности входных данных**

1. **Буферизация** - данные накапливаются в буфере ядра при отсутствии читателя
2. **Накопление** - при остановке демона логи продолжают поступать в pipe
3. **Очистка при запуске** - накопленные за время простоя данные автоматически удаляются
4. **Блокирующее чтение** - демон ожидает появления новых данных

## **Структура выходных данных**

### **Содержимое файлов**
Выходные данные сохраняются в формате JSON Lines (JSONL) - каждый JSON-объект на отдельной строке.

**Стандартные поля записи:**
* `timestamp` - временная метка запроса
* `client_ip` - IP-адрес клиента
* `query_domain` - запрашиваемый домен
* `query_type` - тип DNS-запроса (A, AAAA, MX и т.д.)
* `response_code` - код ответа DNS-сервера
* `response_time` - время обработки запроса
* `service` - имя сервиса-источника (dnsmasq, dnscrypt и т.д.)

**Технические поля:**

* `_plugin` - идентификатор плагина, обработавшего запись
* `_collector` - метаданные коллектора
  * `received_at` - время получения записи
  * `pipe_source` - путь к исходному pipe-файлу

Пример обработанных данных в JSONL сервисов **dnsmasq**, **dnscrypt-proxy**:
```json
{"timestamp": "2026-02-09T21:29:08", "server": "dnsmasq", "client_ip": "127.0.0.1", "query_name": "subdomain.example.ru", "query_type": "A", "response": "FORWARDED", "response_ip": [], "cached": false, "raw": "Feb  9 21:29:08 dnsmasq[86122]: query[A] subdomain.example.ru from 127.0.0.1", "metadata": {"original": {"pid": "86122", "message": "query[A] subdomain.example.ru from 127.0.0.1", "month": "Feb", "day": "9", "time": "21:29:08"}}, "_plugin": "dnsmasq", "service": "dnsmasq", "_collector": {"received_at": "2026-02-09T21:29:08.540120", "pipe_source": "/tmp/dns_queries/dnsmasq.log.pipe"}}

{"timestamp": "2026-02-09T21:29:08", "server": "dnsmasq", "client_ip": "", "query_name": "subdomain.example.ru", "query_type": "", "response": "CACHED", "response_ip": [], "cached": true, "raw": "Feb  9 21:29:08 dnsmasq[86122]: cached subdomain.example.ru is 87.240.139.193", "answer_raw": "87.240.139.193", "metadata": {"original": {"pid": "86122", "message": "cached subdomain.example.ru is 87.240.139.193", "month": "Feb", "day": "9", "time": "21:29:08"}}, "_plugin": "dnsmasq", "service": "dnsmasq", "_collector": {"received_at": "2026-02-09T21:29:08.540186", "pipe_source": "/tmp/dns_queries/dnsmasq.log.pipe"}}

{"timestamp": "1770654548", "server": "dnscrypt-proxy", "client_ip": "192.168.255.150", "query_name": "subdomain.example.ru", "query_type": "A", "response": "FORWARDED", "response_ip": [], "cached": false, "processing_time_ms": 0.0, "raw": "time:1770654548\thost:192.168.255.150\tmessage:subdomain.example.ru\ttype:A\treturn:FORWARD\tcached:0\tduration:0\tserver:127.0.0.1:5353", "metadata": {"dnscrypt_provider": "127.0.0.1:5353", "original": {"time": "1770654548", "host": "192.168.255.150", "message": "subdomain.example.ru", "type": "A", "return": "FORWARD", "cached": "0", "duration": "0", "server": "127.0.0.1:5353"}}, "_plugin": "dnscrypt", "service": "dnscrypt-proxy", "_collector": {"received_at": "2026-02-09T21:29:08.617320", "pipe_source": "/tmp/dns_queries/dnscrypt.log.pipe"}}

{"timestamp": "1770654550", "server": "dnscrypt-proxy", "client_ip": "192.168.255.150", "query_name": "my-domain.tc", "query_type": "A", "response": "FORWARDED", "response_ip": [], "cached": false, "processing_time_ms": 5.0, "raw": "time:1770654550\thost:192.168.255.150\tmessage:my-domain.tc\ttype:A\treturn:FORWARD\tcached:0\tduration:5\tserver:127.0.0.1:5353", "metadata": {"dnscrypt_provider": "127.0.0.1:5353", "original": {"time": "1770654550", "host": "192.168.255.150", "message": "my-domain.tc", "type": "A", "return": "FORWARD", "cached": "0", "duration": "5", "server": "127.0.0.1:5353"}}, "_plugin": "dnscrypt", "service": "dnscrypt-proxy", "_collector": {"received_at": "2026-02-09T21:29:10.920443", "pipe_source": "/tmp/dns_queries/dnscrypt.log.pipe"}}
```

### **Health-check endpoint**
Система предоставляет простое API для мониторинга состояния через HTTP-эндпоинт.

**Базовый URL:** `http://<host>:<port>/health`

**Ответ включает:**

* Общий статус демона (_healthy_/_degraded_/_unhealthy_/_stopped_)
* Состояние рабочих потоков
* Метрики производительности
* Информацию о плагинах
* Статистику обработки данных

Пример отдаваемых метрик скриптом:
```json
{
  "status": "healthy",
  "service": "dns-logs-collector",
  "collector_alive": true,
  "pipe_reader_alive": true,
  "writer_alive": true,
  "processing_thread_alive": true,
  "flush_thread_alive": true,
  "metrics": {
    "processed_total": 38017,
    "written_total": 38017,
    "parse_errors_total": 0,
    "buffer_current": 0,
    "queue_current": 0,
    "uptime_seconds": 18993.992741,
    "processing_rate": 2.0,
    "uptime_formatted": "05h:16m:33s"
  },
  "pipe_sources": {
    "/tmp/dns_queries/dnscrypt.log.pipe": {
      "thread_alive": true
    },
    "/tmp/dns_queries/dnsmasq.log.pipe": {
      "thread_alive": true
    }
  },
  "timestamp": "2026-02-09T21:36:24.855951",
  "last_successful_operation": {
    "type": "record_processed",
    "time": "2026-02-09T21:36:03.886554",
    "count": 1
  },
  "errors": [],
  "statistics": {
    "update_cycles": 0,
    "last_update_time": null
  },
  "plugins": {
    "dnsmasq": {
      "service": "dnsmasq",
      "description": "Плагин обработки логов dnsmasq",
      "supported_formats": [
        "syslog"
      ]
    },
    "dnscrypt": {
      "service": "dnscrypt-proxy",
      "supported_formats": [
        "tsv",
        "ltsv"
      ],
      "description": "Плагин обработки логов dnscrypt-proxy"
    }
  },
  "plugins_count": 2
}
```

## **Диагностика**

Скрипт предоставляет несколько уровней диагностики:

1. **Файл логов демона** - логирование работы всех компонентов
2. **Health-check эндпоинт** - мгновенная проверка состояния системы
3. **Консольный вывод** - основные события и статистика
4. **Статистика в реальном времени** - метрики производительности

## **Мониторинг**

### **Метрики HEALTH-CHECK**
Health-check эндпоинт предоставляет следующие метрики:

**Состояние системы:**
* `status` - текущий статус (healthy/degraded/unhealthy/stopping/stopped)
* `collector_alive` - факт работы основного демона
* `pipe_reader_alive` - состояние модуля чтения из pipe
* `writer_alive` - состояние модуля записи на диск

**Метрики производительности:**
* `processed_total` - общее количество обработанных записей
* `written_total` - общее количество записанных записей
* `parse_errors_total` - количество ошибок парсинга
* `buffer_current` - текущий размер буфера в памяти
* `queue_current` - текущий размер очереди обработки
* `processing_rate` - скорость обработки (записей/секунду)
* `uptime_seconds` - время работы демона
* `uptime_formatted` - форматированное время работы

**Информация о источниках:**
* `pipe_sources` - список активных pipe-файлов и их состояние
* `plugins` - информация о загруженных плагинах
* `plugins_count` - количество активных плагинов

## Настройка и запуск сервисов
> [!IMPORTANT]
> 1. Предполагается, что действия производятся в основной директории проекта;
> 2. Виртуальное окружение активировано: `source env/bin/activate`

**Для запуска скрипта необходимо**:
1. Создать FIFO-файл: `mkfifo /tmp/example_dir_fifo/example_fifo` ;
2. Выдать права для чтения и записи данных в файл/ы FIFO;
3. Указать путь до FIFO файла или директорию (где находятся FIFO файлы) в конфигурации скрипта (`pipe_path`);
4. Запустить скрипт-коллектор **dns_logs_collector.py** ;
5. Запустить DNS сервис (прим. dnscrypt, dnsmasq, ...).

**Пример вывода исполнения скрипта**:

> [!NOTE]
> Логирование может отличаться от действующей реализации:
```shell
2026-02-15 14:02:02 - root - INFO -
 =============== Запуск - DNS Logs Collector ===============
2026-02-15 14:02:02 - root - INFO - Активные плагины обработки: dnsmasq (dnsmasq), dnscrypt (dnscrypt-proxy)
2026-02-15 14:02:02 - root - INFO - Всего плагинов: 2
2026-02-15 14:02:02 - root - INFO - Health check сервер запущен на порту 55145
2026-02-15 14:02:02 - root - INFO - Найдено 1 .pipe файлов в директории /tmp/dns_queries
2026-02-15 14:02:02 - root - INFO - Запуск чтения из существующего pipe: /tmp/dns_queries/dnscrypt.log.pipe
2026-02-15 14:02:02 - root - INFO - Запуск чтения из pipe: /tmp/dns_queries/dnscrypt.log.pipe
2026-02-15 14:02:02 - root - INFO - Запущено чтение из 1 pipe файлов
2026-02-15 14:02:02 - root - INFO - DNS Logs Collector запущен
2026-02-15 14:02:02 - core.maintenance.monitoring - INFO - Health check сервер запущен на порту 55145
2026-02-15 14:02:03 - root - INFO - Успешно открыт pipe: /tmp/dns_queries/dnscrypt.log.pipe
2026-02-15 14:02:03 - root - INFO - Очистка накопленных данных в pipe: /tmp/dns_queries/dnscrypt.log.pipe
2026-02-15 14:02:07 - root - INFO - Найдено 1 .pipe файлов в директории /tmp/dns_queries
2026-02-15 14:02:22 - root - INFO - Открыт файл для записи: /path/to/storage/dns_logs/dns_queries_2026-02-15.jsonl (размер: 26738406 байт)
2026-02-15 14:10:00 - root - INFO - Статистика за 00h:07m:58s: обработано 512 записей, записано 512
2026-02-15 14:12:07 - root - INFO - Найдено 1 .pipe файлов в директории /tmp/dns_queries
2026-02-15 14:20:00 - root - INFO - Статистика за 00h:17m:58s: обработано 617 записей, записано 616
2026-02-15 14:22:07 - root - INFO - Найдено 1 .pipe файлов в директории /tmp/dns_queries
2026-02-15 14:30:00 - root - INFO - Статистика за 00h:27m:58s: обработано 752 записей, записано 751
2026-02-15 14:32:07 - root - INFO - Найдено 1 .pipe файлов в директории /tmp/dns_queries
#...
```

### Фоновый режим (Linux -> Systemd)
Пример Systemd файла для запуска коллектора в фоновом режиме ``/etc/systemd/system/dns_logs_collector.service``:
```bash
[Unit]
Description=MikroTik-ARMA: DNS Logs Collector
After=network.target

[Service]
Type=simple
User=<ChangeUser>
Group=<ChangeGroup>
WorkingDirectory=/path/to/MikroTik-ARMA

# Активация виртуального окружения и запуск
ExecStart=/path/to/MikroTik-ARMA/env/bin/python3 /path/to/MikroTik-ARMA/scripts/daemon/dns_logs_collector.py

# Перезапуск при падении
Restart=on-failure
RestartSec=10

# Логирование
StandardOutput=journal
StandardError=journal
SyslogIdentifier=arma-dns-collector

# Ограничения безопасности (опционально)
NoNewPrivileges=yes

[Install]
WantedBy=multi-user.target
```

### Примеры конфигураций DNS сервисов

> [!CAUTION]
> Не все DNS-сервисы поддерживают вывод логов в named pipe (FIFO) "из коробки". Для некоторых сервисов (например, dnsmasq), может, потребоваться > специальная настройка конфигурационных параметров и строгий порядок запуска всей цепочки (dns_logs_collector -> dnsmasq).

> [!NOTE]
> Тестирование и разработка велась с использованием DNS сервисов: dnscrypt-proxy, dnsmasq.
> Конфигурация примеров, также, акцентирована на использовании данных сервисов.

> [!WARNING]
> Функционал экспериментальный. Возможны баги и нестабильность в работе.

#### dnscrypt-proxy

Для настройки записи логов в pipe канал следует обращаться к актуальной [инструкции оф. документации](https://github.com/DNSCrypt/dnscrypt-proxy/wiki/Logging#custom-log-format--log-processors).

Пример конфигурационного файла **dnscrypt-proxy** (`*.toml`) настройки записи запросов в pipe:
```toml
###############################
#        Query logging        #
###############################

## Log client queries to a file

[query_log]

## Path to the query log file (absolute, or relative to the same directory as the config file)
## Can be set to /dev/stdout in order to log to the standard output.

file = '/tmp/example_dns_queries/dns_queries.pipe'      # <-- Путь до лог файла FIFO

## Query log format (currently supported: tsv and ltsv)

format = 'ltsv'                                         # <-- Формат лога dnscrypt

#...
```

#### dnsmasq

Пример конфигурационного файла dnsmasq (`*.conf`) настройки записи запросов в pipe:

```bash
# For debugging purposes, log each DNS query as it passes through
# dnsmasq.
#Enable logs queries
log-queries

#Path to log writes
log-facility=/tmp/example_dns_queries/dns_queries.pipe

#Enable asynchronous logging and optionally set the limit on the number of lines which will be queued by dnsmasq when writing to the syslog is slow. Dnsmasq can log asynchronously: this allows it to continue functioning without being blocked by syslog, and allows syslog to use dnsmasq for DNS queries without risking deadlock. If the queue of log-lines becomes full, dnsmasq will log the overflow, and the number of messages lost. The default queue length is 5, a sane value would be 5-25, and a maximum limit of 100 is imposed.
log-async=100

#...
```

> [!IMPORTANT]
> dnsmasq полноценной поддержки записи в pipe **не** предусматривает.
>
> Перед применением конфигурации dnsmasq **необходимо** (для избегания блокировки pipe):
>
> 1. Cкрипт коллектор (**dns_logs_collector** настроен на чтение данных из FIFO файла (параметр `pipe_path` );
> 2. Запустить скрипт коллектор (**dns_logs_collector**);
> 3. Запустить **dnsmasq**.

## Плагинная система

### Описание
Плагин в контексте коллектора DNS логов - программный модуль, обеспечивает поддержку конкретного DNS сервиса (например, dnscrypt-proxy, dnsmasq, AdGuard Home и других). 

Плагины решают ключевую задачу: трансформацию разнородных логов в единый стандартизированный формат (в рамках системы **MikroTik-ARMA**).

Разные DNS сервисы:
- Используют разные форматы логов (TSV, LTSV, JSON, plain text);
- По-разному записывают временные метки;
- Используют индивидуальную терминологию для статусов ответов;
- Содержат специфичные поля.

Плагин:
- Распознаёт строки лога своего DNS сервиса
- Извлекает ключевую информацию (клиент, домен, тип запроса, статус ответа)
- Нормализует данные (приводит к единому формату времени, статусам)
- Обогащает запись служебной информацией (метаданные сервиса)
- Передаёт результат в коллектор для сохранения


### **Загрузка и обнаружение плагинов**

#### **Автоматическое обнаружение**

При запуске коллектор автоматически сканирует директорию `core/plugins/dns_collect/` и загружает все файлы, соответствующие шаблону `*_logs.py`.

#### Выборочная загрузка плагинов
Скрипт поддерживает выборочную загрузку плагинов через конфигурационный параметр ``enabled_plugins``:

```python
"plugins": {
    "directory": "core/plugins/dns_collect",
    "enabled_plugins": ["dnscrypt", "dnsmasq", ...],  # Загружаются только указанные плагины
    "plugin_suffix": "_logs.py"
}
```

**Если ``enabled_plugins`` пуст или не указан, загружаются все найденные плагины.**

> [!NOTE]
> При последовательной обработке каждая строка лога проверяется всеми загруженными плагинами. Чем больше плагинов загружено, тем выше нагрузка на систему.

Дополнительный пример:
```python
enabled_plugins = ["dnsmasq"] # Загрузит только плагин dnsmasq
enabled_plugins = []          # Загрузит ВСЕ найденные плагины
```

> [!TIP]
> Использовать только те плагины, которые соответствуют реально используемым DNS сервисам в инфраструктуре.

### Свобода разработки
Плагины - это открытая для творчества область.

Содержание в скриптах-плагинах ([dnscrypt_logs.py](https://github.com/FatNik329/MikroTik-ARMA/blob/master/core/plugins/dns_collect/dnscrypt_logs.py), [dnsmasq_logs.py](https://github.com/FatNik329/MikroTik-ARMA/blob/master/core/plugins/dns_collect/dnsmasq_logs.py)) - это рабочие примеры реализации, а не жёсткий стандарт.

- Можно создавать свои плагины для любых DNS сервисов;
- Можно дорабатывать существующие плагины - улучшать парсинг, добавлять новые поля, оптимизировать регулярные выражения;
- Можно делиться решениями - если реализовали поддержку нового сервиса или улучшили существующий плагин.

[Информация для разработки плагинов](https://github.com/FatNik329/MikroTik-ARMA/wiki/dns_logs_collector-%E2%80%90-%D1%80%D1%83%D0%BA%D0%BE%D0%B2%D0%BE%D0%B4%D1%81%D1%82%D0%B2%D0%BE-%D0%BF%D0%BE-%D1%80%D0%B0%D0%B7%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%BA%D0%B5-%D0%BF%D0%BB%D0%B0%D0%B3%D0%B8%D0%BD%D0%BE%D0%B2-%D0%BE%D0%B1%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%BA%D0%B8-DNS-%D0%BB%D0%BE%D0%B3%D0%BE%D0%B2).