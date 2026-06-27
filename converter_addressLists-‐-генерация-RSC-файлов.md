## Назначение
**converter_addressLists** является модулем конвейера обработки данных. Его задача - преобразование необработанных структурированных данных (**raw-data**) доменных имён (**DNS**) и автономных систем (**ASN**), а также, DNS Forwarders (DNS Fwd) правила в готовые для импорта конфигурационные файлы (**RSC**) для Address List устройств **MikroTik**.

## Функционал
1. **Чтение и парсинг входных данных**:
   - Загрузка YAML-файлов с DNS-данными (**results-dns.yaml**);
   - Загрузка JSON-файлов с ASN-данными (**results-as.json**).
2. **Валидация и фильтрация**:
   - Проверка корректности IP-адресов (IPv4/IPv6) и CIDR-префиксов;
   - Отсеивание невалидных записей с записью в лог;
   - Обработка доменных имен (IDN);
   - Транслитерация кириллических символов в комментариях для лучшей читаемости в интерфейсе MikroTik (например, компания.рф -> kompaniya.rf (xn--80atjc.xn--p1ai)
3. **Генерация конфигурации MikroTik**:
   - Создание .rsc-файлов с командами для разделов ``/ip firewall address-list`` и ``/ipv6 firewall address-list``.
   - Формирование понятных комментариев к каждой записи, указывающих на источник (категорию, домен или номер AS).
4. **Кэширование комментариев**:
   - Сохранение сгенерированных комментариев в кэш-файлы для последующих запусков;
   - Предотвращение "мигания" (изменения) комментариев в уже импортированных списках на роутере при обновлении данных.
5. **Дедупликация записей**:
   - Механизм поиска и удаления дублирующихся IP-адресов и доменов в пределах одного списка;
   - Сохранение первой найденной записи и удаление последующих дубликатов (критично для корректной работы синхронизации Firewall).
6. **Управление через конфигурацию**:
   - Возможность точечного отключения генерации IP файлов, доменов или ASN через главный конфиг (***configs/config.yaml***).
7. **Логирование и статистика**:
   - Запись этапов работы, предупреждений и ошибок в лог-файл и вывод в консоль;
   - Формирование итоговой статистики по обработанным данным и найденным дубликатам.

## Структура конфигурации
Настройки скрипта задаются в файле ***configs/config.yaml*** в секции ``converter_add_list``:

Структура ***configs/config.yaml***:
```yaml
converter_add_list:

  logging:                    # Настройки логирования
    log_level: "INFO"         ## Уровень детализации логов: DEBUG, INFO, WARNING, ERROR, CRITICAL

  list_name: ["Example Lists1", "..."]  ## Обработка конкретных Address Lists
  path_to_public_suffix: "raw-data/path/to/public_suffix_list.dat" ## none - не указывать файл (используются заложенные значения из скрипта). Путь до Public Suffix (используется при генерации DNS Forwarders)
  
  settings_gen:                # Настройки генерации файлов *.rsc
    skip_domains: false        ## Пропустить генерацию файлов с доменами (true/false)
    skip_ips: false            ## Пропустить генерацию файлов с IP на основе доменных имён (true/false)
    skip_asn: false            ## Пропустить генерацию файлов с AS префиксами (true/false)
    skip_dnsFWD: false            ## Пропустить генерацию файлов DNS Forwarder (true/false)
    max_private_components: 2     ## Ограничить до 2 компонентов перед PRIVATE суффиксом
    merge_private_suffixes: true  ## Использовать только PRIVATE суффикс при генерации

  cache_sett:                  # Настройки кэша
    ttl: 7                     ## Время актуальности кэша (дни) = 7 дней
```

## Структура выходных данных
Скрипт создает древовидную структуру файлов и директорий в ***output-data/***.
```
output-data/
└── <имя_списка>/                 # Russian-Domain, Blocked-List, ExampleList
    ├── DNS/
    │   ├── Категория-1-dnsForward.rsc  # Файл с правилами DNS Forwarder
    │   ├── Категория-1-domains-v4.rsc  # Файл с доменами для IPv4
    │   ├── Категория-1-domains-v6.rsc  # Файл с доменами для IPv6
    │   ├── Категория-1-ipv4.rsc        # Файл с IPv4-адресами для категории
    │   ├── Категория-1-ipv6.rsc        # Файл с IPv6-адресами для категории
    │   ├── Категория-2-domains-v4.rsc
    │   ├── Категория-2-dnsForward.rsc
    │   └── ...
    └── AS/
        ├── AS12345-ipv4.rsc      # Файл с IPv4-префиксами для AS12345
        ├── AS12345-ipv6.rsc      # Файл с IPv6-префиксами для AS12345
        ├── AS67890-ipv4.rsc
        └── ...
```

> [!TIP]
> Как было отмечено в описании модуля [dns_fwd](https://github.com/FatNik329/MikroTik-ARMA/wiki/dns_fwd-%E2%80%90-%D0%B4%D0%B5%D1%82%D0%B5%D0%BA%D1%82%D0%BE%D1%80-DNS-%D0%B7%D0%B0%D0%BF%D1%80%D0%BE%D1%81%D0%BE%D0%B2#%D0%BF%D1%80%D0%B0%D0%B2%D0%B8%D0%BB%D0%B0-%D0%B8%D0%BC%D0%B5%D0%BD%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D1%8F-%D1%84%D0%B0%D0%B9%D0%BB%D0%BE%D0%B2-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D0%BE%D0%B2-yaml), правильное и понятное название YAML файлов при создании шаблонов имеет важное значение "_имя файла становится значением поля Category в raw-data (раздел в который попадут все подходящие домены обрабатываемого файла, а в последствии и именем при генерации `*.rsc` файлов и категорией в комментарии)_".

> [!NOTE]  
> В качестве источника данных IP адресов доменов (raw-data/\<list_name>/DNS/results-dns.yaml) скрипт использует раздел historical (исторические) т.е. все IP адреса, что были зафиксированы у домена.

Свой лог файл исполнения скрипт хранит в ***logs/base/converter_addressLists/converter_addressLists.log*** .

## Выходные данные (структура файлов)
Генерируемые ``.rsc``-файлы имеют заданный формат для MikroTik:

Пример содержимого файла с IP (IPv4) адресами доменов (***Russian-ipv4.rsc***):
```
/ip firewall address-list
add address=192.0.2.1 list=Russian-Domain comment="Russian -> example.com"
add address=203.0.113.45 list=Russian-Domain comment="Russian -> sample.domain"
...
```

Пример содержимого файла с IP (IPv6) адресами доменов (***Russian-ipv6.rsc***):
```
/ipv6 firewall address-list
add address=2a02:6b8::2:242 list=GeoIP-Russia-Domain comment="Russian -> ya.ru"
add address=2a02:6b8::473 list=GeoIP-Russia-Domain comment="Russian -> kinopoisk.ru"
...
```

Пример содержимого файла с доменами (***Russian-domains-v4.rsc***):
```
/ip firewall address-list
add address=example.com list=Russian-Domain comment="Russian"
add address=xn--80atjc.xn--p1ai list=Russian-Domain comment="Russian -> kompaniya.rf"
...
```

Пример содержимого файла с ASN префиксами-IPv4 (***AS12345-ipv4.rsc***):
```
/ip firewall address-list
add address=192.0.2.0/24 list=my_block_list comment="AS12345"
add address=203.0.113.0/24 list=my_block_list comment="AS12345"
...
```

Пример содержимого файла с ASN префиксами-IPv6 (***AS12345-ipv6.rsc***):
```
/ipv6 firewall address-list
add address=2001:db8::/32 list=my_block_list comment="AS12345"
```

### Генерация DNS Forwarder файлов (``*-dnsForward.rsc``)
Начиная с определённой версии, скрипт поддерживает генерацию файлов ``-dnsForward.rsc``. Эти файлы создаются для настройки статических DNS-записей типа FWD на роутерах MikroTik, что позволяет перенаправлять DNS-запросы для указанных доменов на специальный адрес-лист (``DNS-to-{list_name}``).

### Принцип работы
Для каждого домена из категории вычисляется домен второго уровня (или его эквивалент).

Для корректного определения домена используется [публичный список суффиксов](https://publicsuffix.org/list/public_suffix_list.dat) (Public Suffix List), который загружается из файла, указанного в параметре ``path_to_public_suffix``.

> [!IMPORTANT]
> Для корректной работы этого функционала настоятельно рекомендуется указать актуальный файл ``public_suffix_list.dat`` в параметре ``path_to_public_suffix``. Без него скрипт будет использовать упрощённый встроенный список (двухуровневые зоны), что может привести к неверному определению доменов.

> [!TIP]
> Для автоматического получения и обновления версии файла суффиксов можно использовать скрипт [get_suffixList ‐ получение публичных суффиксов (PSL)](https://github.com/FatNik329/MikroTik-ARMA/wiki/get_suffixList-%E2%80%90-%D0%BF%D0%BE%D0%BB%D1%83%D1%87%D0%B5%D0%BD%D0%B8%D0%B5-%D0%BF%D1%83%D0%B1%D0%BB%D0%B8%D1%87%D0%BD%D1%8B%D1%85-%D1%81%D1%83%D1%84%D1%84%D0%B8%D0%BA%D1%81%D0%BE%D0%B2-(PSL))

> [!TIP]
> После импорта сгенерированного ``-dnsForward.rsc`` файла на роутере MikroTik убедитесь, что имеется соответствующий адрес-лист Forwarders ``DNS-to-{list_name}``, на который будут перенаправляться запросы.

Генерируется один общий файл (_в директории **raw-data/{list_name}/DNS**_): ``{category}-dnsForward.rsc`` для каждой категории. В него записываются уникальные домены в формате:
``/ip dns static add address-list={list_name} comment="{category}" forward-to=DNS-to-{list_name} match-subdomain=yes name={domain} type=FWD``

Для управления этим функционалом добавлены следующие параметры в секции ``settings_gen``:

``max_private_components (целое число)`` - определяет максимальное количество компонентов (частей домена, разделённых точками), которые будут взяты перед суффиксом, если домен принадлежит к PRIVATE (частной) секции Public Suffix List. Этот параметр работает только если ``merge_private_suffixes`` установлен в ``false``.

Примеры работы параметра с различными значениями:
- ``max_private_components: 1`` - домен ``sub1.sub2.sub3.example.com`` → преобразован ``sub3.example.com``
- ``max_private_components: 2`` - домен ``sub1.sub2.sub3.example.com`` → преобразован ``sub2.sub3.example.com``
- ``max_private_components: 3`` - домен ``sub1.sub2.sub3.example.com`` → преобразован ``sub1.sub2.sub3.example.com``
- ``max_private_components: 4`` - домен ``sub1.sub2.sub3.sub4.example.com`` → преобразован ``sub1.sub2.sub3.sub4.example.com``

> [!WARNING]
>  ``max_private_components`` применяется ТОЛЬКО для ``PRIVATE`` суффиксов. Для ``ICANN`` суффиксов всегда берется 1 компонент перед суффиксом, независимо от значения max_private_components.

``merge_private_suffixes (true/false)`` - управляет обработкой доменов из PRIVATE (частной) секции Public Suffix List.
- ``true`` - включает объединение. Для домена будет использован только сам частный суффикс (например, ``my-private-cloud.co.uk``). **Это необходимо, если все поддомены должны обрабатываться одинаково и избегать чрезмерной избыточности Forwarder правил**.
- ``false`` - выключает объединение. Будут использоваться компоненты домена до суффикса (с учётом ограничения ``max_private_components``).

## Запуск
> [!IMPORTANT]
> Перед запуском активировать виртуальное окружение. Убедитесь, что установлены все зависимости из requirements.txt.

Запуск скрипта: ``python scripts/base/converter_addressLists.py``

Вывод исполнения:
> [!NOTE]
> Может иметь отличия от действующей реализации.

```
2025-09-02 19:40:47 - INFO -
===== Запуск converter_addressLists.py - генератор RSC файлов для MikroTik =====
2025-09-02 19:40:47 - INFO -
=== Обработка списка: TestList-Services ===
2025-09-02 19:40:47 - INFO - Создан output-data/TestList-Services/DNS/EpicGames-domains-v4.rsc (43 доменов с IPv4)
2025-09-02 19:40:47 - INFO - Создан output-data/TestList-Services/DNS/EpicGames-domains-v6.rsc (4 доменов с IPv6)
2025-09-02 19:40:47 - INFO - Создан output-data/TestList-Services/DNS/EpicGames-ipv4.rsc (159 IPv4)
2025-09-02 19:40:47 - INFO - Создан output-data/TestList-Services/DNS/EpicGames-ipv6.rsc (14 IPv6)
2025-09-02 19:40:47 - INFO - Создан output-data/TestList-Services/DNS/Ubisoft-domains-v4.rsc (9 доменов с IPv4)
2025-09-02 19:40:47 - INFO - Создан output-data/TestList-Services/DNS/Ubisoft-domains-v6.rsc (2 доменов с IPv6)
2025-09-02 19:40:47 - INFO - Создан output-data/TestList-Services/DNS/Ubisoft-ipv4.rsc (178 IPv4)
2025-09-02 19:40:47 - INFO - Создан output-data/TestList-Services/DNS/Ubisoft-ipv6.rsc (24 IPv6)
2025-09-02 19:40:47 - INFO - Создан output-data/TestList-Services/DNS/Gog-domains-v4.rsc (1 доменов с IPv4)
2025-09-02 19:40:47 - INFO - Создан output-data/TestList-Services/DNS/Gog-ipv4.rsc (182 IPv4)
2025-09-02 19:40:47 - INFO - Создан output-data/TestList-Services/DNS/Gog-ipv6.rsc (24 IPv6)
2025-09-02 19:40:47 - INFO - Создан output-data/TestList-Services/DNS/Blizzard-domains-v4.rsc (10 доменов с IPv4)
2025-09-02 19:40:47 - INFO - Создан output-data/TestList-Services/DNS/Blizzard-domains-v6.rsc (6 доменов с IPv6)
2025-09-02 19:40:47 - INFO - Создан output-data/TestList-Services/DNS/Blizzard-ipv4.rsc (240 IPv4)
2025-09-02 19:40:47 - INFO - Создан output-data/TestList-Services/DNS/Blizzard-ipv6.rsc (60 IPv6)
2025-09-02 19:40:47 - INFO - Создан output-data/TestList-Services/DNS/Github-domains-v4.rsc (21 доменов с IPv4)
2025-09-02 19:40:47 - INFO - Создан output-data/TestList-Services/DNS/Github-domains-v6.rsc (8 доменов с IPv6)
2025-09-02 19:40:47 - INFO - Создан output-data/TestList-Services/DNS/Github-ipv4.rsc (308 IPv4)
... остальные данные списка TestList-Services
2025-09-02 19:40:47 - WARNING - ASN файл не найден: raw-data/TestList-Services/AS/results-as.json
2025-09-02 19:40:47 - INFO - Обработка дубликатов IP v4 для списка 'TestList-Services' (DNS+AS):
2025-09-02 19:40:47 - INFO -   Всего IP v4: 355 -> Уникальных: 244
2025-09-02 19:40:47 - INFO -   Дублирующиеся IP v4: 62
2025-09-02 19:40:47 - INFO - Обработка дубликатов IP v6 для списка 'TestList-Services' (DNS+AS):
2025-09-02 19:40:47 - INFO -   Всего IP v6: 111 -> Уникальных: 59
2025-09-02 19:40:47 - INFO -   Дублирующиеся IP v6: 20
2025-09-02 19:40:47 - INFO - Обработка дубликатов для списка 'TestList-Services':
2025-09-02 19:40:47 - INFO -   Всего доменов: 151 -> Уникальных: 151
2025-09-02 19:40:47 - INFO -   Всего IP: 466 -> Уникальных: 303
2025-09-02 19:40:47 - INFO -   Дублирующиеся IP: 82
2025-09-02 19:40:47 - INFO -
=== Обработка списка: list-PrefixAS ===
... обработка следующих списков
=== Итоговая статистика ===
2025-09-02 19:41:18 - INFO - Обработано списков: 8
2025-09-02 19:41:18 - INFO - Обработано категорий DNS: 43
2025-09-02 19:41:18 - INFO - Всего доменов: 8256
2025-09-02 19:41:18 - INFO - Всего IPv4 адресов: 61425
2025-09-02 19:41:18 - INFO - Всего IPv6 адресов: 38096
2025-09-02 19:41:18 - INFO - Пропущено невалидных IP: 0
2025-09-02 19:41:18 - INFO - Обработано AS: 62
2025-09-02 19:41:18 - INFO - IPv4 префиксов: 40427
2025-09-02 19:41:18 - INFO - IPv6 префиксов: 11858
2025-09-02 19:41:18 - INFO - Общее время выполнения: 25.45 секунд
2025-09-02 19:41:18 - INFO - Генерация завершена успешно!
2025-09-02 19:41:18 - INFO -
=== Статистика дубликатов ===
2025-09-02 19:41:18 - INFO - Всего дубликатов доменов: 1402
2025-09-02 19:41:18 - INFO - Всего дубликатов IP: 10401
2025-09-02 19:41:18 - INFO - Удалено доменов: 1532
2025-09-02 19:41:18 - INFO - Удалено IP: 55632

```

## Особенности функционирования
- **Кэширование данных** - механизм кэширования комментариев. Если для IP-адреса или домена из предыдущего запуска уже был сгенерирован комментарий и сохранен в кэш, скрипт использует его. Это предотвращает "скачущие" комментарии в MikroTik при обновлении списков. ``.rsc``-файлы каждый раз создаются с нуля на основе данных из ***raw-data/***. Время жизни кэша определяется в конфигурационном файле ***configs/config.yaml*** через параметр в соответствующем разделе ``converter_add_list.cache_sett.ttl``, по истечению которого кэш файл удаляется и создаётся по новой с актуальными данными.
- **Дедупликация данных** - скрипт обеспечивает, чтобы в пределах конкретно обрабатываемого адрес листа не было повторяющихся адресов. Наличие одного и того же адреса в разных листах - не влияет на его удаление.

> [!NOTE]  
> В связи с этим функционалом (дедупликация), может возникать ощущение, что скрипт "теряет" некоторые IP при генерации файлов (IP адрес отсутствует в ожидаемом файле RSC). Такое случается, когда на IP адрес ссылается более одного домена. По факту, скрипт обрабатывает все данные (raw-data) и оставляет лишь уникальные значения.

- **Разделение по версиям в путях** - для доменов скрипт создает отдельные файлы ***\*-domains-v6.rsc***. Содержание данных (доменов) идиентично файлам ***\*-domains-v4.rsc*** , кроме, пути синхронизации ```/ipv6 firewall address-list```.