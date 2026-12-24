## Назначение
**converter_addressLists.py** - модуль базового конвейера, который преобразует необработанные структурированные данные (**raw-data**) о доменных именах (**DNS**), IP-адресах и автономных системах (**ASN**) в готовые для импорта конфигурационные файлы (**RSC**) для Address List устройств **MikroTik**, а также формирует правила DNS Forwarders (`type=FWD`).

Место модуля в базовой цепочке:

```
dns_fwd.py            → raw-data/<list>/DNS/results-dns.yaml ┐
fetch_as_prefixes.py  → raw-data/<list>/AS/results-as.json   ┴→ converter_addressLists.py
                             → output-data/<list>/DNS/*.rsc и output-data/<list>/AS/*.rsc
                             → sync_master.py (загрузка на MikroTik)
```

Скрипт не обращается к MikroTik и в штатном режиме работает только с файлами проекта (сетевое обращение возможно лишь в tldextract-фолбэке при обновлении PSL, см. раздел про DNS Forwarders).

## Функционал
1. **Чтение и разбор входных данных**:
   - `raw-data/<list_name>/DNS/results-dns.yaml` - домены по категориям с их IPv4/IPv6 адресами;
   - `raw-data/<list_name>/AS/results-as.json` - префиксы ASN (результат `fetch_as_prefixes.py`).
2. **Валидация и фильтрация**:
   - проверка корректности IP-адресов (`ip_address`) и наличия `/`/`:` в префиксах;
   - обработка IDN-доменов: транслитерация в комментарии (домен остаётся в punycode, а в комментарий попадает читаемое `idn_name`);
   - выбор, какие группы файлов генерировать (`settings_gen`).
3. **Генерация конфигурации MikroTik**:
   - `.rsc`-файлы с командами для `/ip firewall address-list` и `/ipv6 firewall address-list`;
   - комментарии к записям с указанием категории, домена или номера AS;
   - отдельные файлы DNS Forwarders для `/ip dns static`.
4. **Кэширование комментариев**:
   - сохранение комментариев в `cache/converter_addressLists/<list_name>.json` с метаданными и TTL;
   - предотвращение «мигания» комментариев в уже импортированных списках при обновлении данных.
5. **Дедупликация записей** в пределах одного адрес-листа (отдельно для доменов v4, доменов v6, IPv4 и IPv6, с объединением источников DNS и AS для IP).
6. **Логирование и статистика** в `logs/base/converter_addressLists/converter_addressLists.log` и консоль.

## Структура конфигурации

Актуальный способ задания параметров - модульный файл **`configs/modules/base/converter_addressLists.yaml`**. Для скрипта без дефиса в имени модульный файл имеет **плоскую** структуру: его ключи верхнего уровня и есть параметры скрипта.

Скрипт читает конфигурацию через менеджер конфигурации `core/maintenance/config_manager.py`:
- базой служит секция `converter_addressLists` файла `configs/config.yaml` (поддерживается для совместимости);
- поверх неё накладывается содержимое `configs/modules/**/converter_addressLists.yaml` (поиск по имени файла), вложенные словари объединяются, скаляры и списки заменяются целиком.

При установке `setup.sh` копирует `configs/example-configs/modules/base/converter_addressLists.yaml.example` в `configs/modules/base/converter_addressLists.yaml`, только если такого файла ещё нет. Пример - иллюстративный, его нужно править под свои списки и пути (см. предупреждения ниже).

### Пример конфигурации (фактически ожидаемая схема)

```yaml
# configs/modules/base/converter_addressLists.yaml

log_level: "INFO"                # читается только ключ верхнего уровня: DEBUG, INFO, WARNING, ERROR, CRITICAL

list_name:                       # какие каталоги raw-data обрабатывать, [] или отсутствие ключа - все каталоги
  - "ExampleList"

path_to_public_suffix: "raw-data/path/to/public_suffix_list.dat"   # файл PSL для DNS Forwarders

settings_gen:                    # настройки генерации *.rsc
  skip_domains: false            # не генерировать *-domains-v4/-v6.rsc
  skip_ips:                      # ОБЯЗАТЕЛЬНО словарь, а не true/false
    ipv4: false                  # не генерировать *-ipv4.rsc
    ipv6: false                  # не генерировать *-ipv6.rsc
  skip_asn: false                # не обрабатывать results-as.json и не генерировать AS/*.rsc
  skip_dnsFWD: false             # не генерировать *-dnsForward.rsc
  max_private_components: 4      # действует только для PRIVATE-суффиксов, по умолчанию в коде - 4
  merge_private_suffixes: false  # true - использовать только PRIVATE-суффикс, по умолчанию в коде - false

cache_sett:                      # кэш комментариев
  ttl: 7                         # время жизни кэша, дней (по умолчанию 7)
```

### Параметры

| Ключ | Тип | Значение по умолчанию в коде | Описание |
|---|---|---|---|
| `log_level` | строка | `"INFO"` | Уровень логирования. Читается из корня конфига. |
| `list_name` | список строк | `[]` | Имена подкаталогов `raw-data/`, которые нужно обработать. Пустой список - обрабатываются все каталоги `raw-data/*`. Это не выборка из `configs/address_lists.yaml`: имена должны совпадать с именами каталогов `raw-data`. |
| `path_to_public_suffix` | строка | `""` | Путь к файлу `public_suffix_list.dat`. Используется только для DNS Forwarders. Пустое значение или отсутствие файла включает tldextract-фолбэк (см. раздел про DNS Forwarders). |
| `settings_gen.skip_domains` | bool | ключа нет - обязателен при наличии DNS-файла | Не генерировать `*-domains-v4.rsc` / `*-domains-v6.rsc`. Ключ читается прямым обращением `config["settings_gen"]["skip_domains"]`. |
| `settings_gen.skip_ips.ipv4` | bool | `false` | Не собирать IPv4 доменов и не генерировать `*-ipv4.rsc`. |
| `settings_gen.skip_ips.ipv6` | bool | `false` | Не собирать IPv6 доменов и не генерировать `*-ipv6.rsc`. |
| `settings_gen.skip_asn` | bool | `false` | Полностью пропустить обработку `AS/results-as.json`. |
| `settings_gen.skip_dnsFWD` | bool | `false` | Не вычислять домены 2-го уровня и не генерировать `*-dnsForward.rsc`. |
| `settings_gen.max_private_components` | целое | `4` | Сколько последних компонентов перед PRIVATE-суффиксом оставлять при `merge_private_suffixes: false`. |
| `settings_gen.merge_private_suffixes` | bool | `false` | `true` - для PRIVATE-суффикса брать только сам суффикс, `false` - компоненты домена до суффикса с учётом `max_private_components`. |
| `cache_sett.ttl` | целое/число | `7` | Срок жизни кэша комментариев в днях. |

> [!NOTE]
> Значения `max_private_components: 2` и `merge_private_suffixes: true` в поставляемом примере - лишь пример переопределения. Значения по умолчанию в коде - `4` и `false`, действует то, что записано в вашем рабочем файле.

Список `list_name` дополнительно проверяется на наличие в `configs/address_lists.yaml` (секция `addressList`): при отсутствии имён скрипт пишет **WARNING**, но работу не прерывает. Отсутствие самого `configs/address_lists.yaml` или секции также не является ошибкой для этого скрипта - проверка просто пропускается.

## Входные данные

### `raw-data/<list_name>/DNS/results-dns.yaml`
Формируется модулем `dns_fwd.py`. Ожидаемая структура:

```yaml
categories:
  CategoryName:                    # имя категории = имя будущей категории в именах *.rsc и комментарии
    example.com:
      ipv4:
        current: ["192.0.2.10"]
        historical:                # используются как источник IP-адресов
          "192.0.2.10": "2026-01-01 12:00:00"
      ipv6:
        current: ["2001:db8::10"]
        historical:
          "2001:db8::10": "2026-01-01 12:00:00"
      idn_name: "пример.рф"        # необязательно, для IDN-доменов
```

- `ipv4`/`ipv6` могут быть либо списком IP (упрощённый/устаревший вид), либо словарём с `current` и `historical`.
- Для **IP-файлов** (`*-ipv4.rsc`, `*-ipv6.rsc`) из словаря берутся ключи **`historical`** - все исторически зафиксированные IP домена (не только `current`).
- Наличие непустого `current` или `historical` определяет, попадёт ли домен в `*-domains-v4.rsc` / `*-domains-v6.rsc`.
- Имя каталога `raw-data/<list_name>/` становится именем адрес-листа (`list=<list_name>`) во всех генерируемых командах.

### `raw-data/<list_name>/AS/results-as.json`
Формируется `fetch_as_prefixes.py`. Используется секция `as_data`:

```json
{
  "as_data": {
    "AS12345": {
      "prefixes_v4": ["192.0.2.0/24", "198.51.100.0/24"],
      "prefixes_v6": ["2001:db8::/32"]
    }
  }
}
```

- Имя ключа `as_data` (`AS12345` и т. п.) становится именем файла и комментарием `comment="AS12345"`.
- Префиксы с `/` (IPv4) и с `:` (IPv6) проходят простую валидацию, `prefixes_v4`/`prefixes_v6` должны быть списками строк.
- Если `results-as.json` отсутствует, а `skip_asn: false` - в журнал пишется WARNING, DNS-часть при этом продолжает обрабатываться.

## Выходные данные

Дерево в `output-data/`:

```
output-data/
└── <list_name>/
    ├── DNS/
    │   ├── <Category>-domains-v4.rsc
    │   ├── <Category>-domains-v6.rsc
    │   ├── <Category>-ipv4.rsc
    │   ├── <Category>-ipv6.rsc
    │   ├── <Category>-dnsForward.rsc
    │   └── ... (по каждому имени категории из results-dns.yaml)
    └── AS/
        ├── AS12345-ipv4.rsc
        ├── AS12345-ipv6.rsc
        ├── AS67890-ipv4.rsc
        └── ...
```

Файл создаётся только при наличии непустых данных соответствующего вида (например, `*-ipv4.rsc` - только если для категории нашёлся хотя бы один валидный IPv4-адрес, `AS12345-ipv6.rsc` - только если у AS есть `prefixes_v6`).

### Форматы файлов

`<Category>-domains-v4.rsc`:
```
/ip firewall address-list
add address=example.com list=ExampleList comment="Category"
add address=xn--80atjc.xn--p1ai list=ExampleList comment="Category -> kompaniya.rf"
```

`<Category>-domains-v6.rsc`:
```
/ipv6 firewall address-list
add address=example.com list=ExampleList comment="Category"
```

`<Category>-ipv4.rsc` (и аналогично `-ipv6.rsc` с заголовком `/ipv6 firewall address-list`):
```
/ip firewall address-list
add address=192.0.2.10 list=ExampleList comment="Category -> example.com"
add address=203.0.113.45 list=ExampleList comment="Category -> sample.domain"
```

`AS12345-ipv4.rsc`:
```
/ip firewall address-list
add address=192.0.2.0/24 list=ExampleList comment="AS12345"
add address=198.51.100.0/24 list=ExampleList comment="AS12345"
```

`AS12345-ipv6.rsc`:
```
/ipv6 firewall address-list
add address=2001:db8::/32 list=ExampleList comment="AS12345"
```

`<Category>-dnsForward.rsc`:
```
/ip dns static
add address-list=ExampleList comment="Category" forward-to=DNS-to-ExampleList match-subdomain=yes name=example.com type=FWD
```

Комментарии к доменам/адресам:
- для обычных доменов в `*-domains-*.rsc` - имя категории;
- для IDN-доменов (ключ начинается с `xn--` или задан `idn_name`) - `"<категория> -> <транслитерированное имя>"`;
- для IP-адресов - `"<категория> -> <домен>"`;
- для AS-префиксов - номер AS (`AS12345`).

## Генерация DNS Forwarders (`*-dnsForward.rsc`)

Файлы создаются в `output-data/<list_name>/DNS/` для каждой категории, если `skip_dnsFWD: false` и во входных данных вообще есть домены: `<Category>-dnsForward.rsc`. Внутри - заголовок `/ip dns static` и строки вида:

```
add address-list=<list_name> comment="<Category>" forward-to=DNS-to-<list_name> match-subdomain=yes name=<domain> type=FWD
```

Перед генерацией для каждого домена категории вычисляется «домен 2-го уровня» (базовый суффикс):

1. **Основной путь** - по файлу Public Suffix List из `path_to_public_suffix`. Скрипт читает секции `ICANN` и `PRIVATE`.
   - Для ICANN-суффикса берётся один компонент перед суффиксом (`example.co.uk` → `example.co.uk`).
   - Для PRIVATE-суффикса:
     - `merge_private_suffixes: true` - возвращается только сам суффикс;
     - `merge_private_suffixes: false` - все компоненты домена до суффикса + суффикс, если компонентов до суффикса больше `max_private_components`, берутся только последние `max_private_components` из них.
2. **Фолбэк** - если `path_to_public_suffix` пуст, файл не найден или не удалось его разобрать, используется `tldextract` (со встроенным снимком PSL и сетевым обновлением списка, кэш - `cache/converter_addressLists/tldextract`). Это аварийный путь: корректность отнесения суффиксов к ICANN/PRIVATE в нём не гарантируется (см. предупреждение ниже).

> [!IMPORTANT]
> Для корректной классификации ICANN/PRIVATE указывайте актуальный файл `public_suffix_list.dat` в `path_to_public_suffix`. На tldextract-фолбэк (без файла PSL) полагаться для ответственной генерации не следует: различение ICANN/PRIVATE в нём недостоверно, и домены могут вырезаться неверно. Файл PSL можно получать скриптом [get_suffixList](https://github.com/FatNik329/MikroTik-ARMA/wiki/get_suffixList-%E2%80%90-%D0%BF%D0%BE%D0%BB%D1%83%D1%87%D0%B5%D0%BD%D0%B8%D0%B5-%D0%BF%D1%83%D0%B1%D0%BB%D0%B8%D1%87%D0%BD%D1%8B%D1%85-%D1%81%D1%83%D1%84%D1%84%D0%B8%D0%BA%D1%81%D0%BE%D0%B2-(PSL)).

> [!TIP]
> После импорта `*-dnsForward.rsc` на MikroTik убедитесь, что на устройстве существует адрес-лист `DNS-to-<list_name>`, на который правилами перенаправляются запросы.

> [!WARNING]
> `max_private_components` применяется **только** к PRIVATE-суффиксам. Для ICANN-суффиксов всегда берётся один компонент перед суффиксом, независимо от значения параметра. `skip_domains` не отключает генерацию DNS Forwarders - для этого есть отдельный `skip_dnsFWD`.

## Запуск

> [!IMPORTANT]
> Запускайте из корня проекта (скрипт использует относительные пути `raw-data/`, `output-data/`, `logs/`, `cache/`), предварительно активировав виртуальное окружение и установив зависимости из `requirements.txt`.

```bash
python scripts/base/converter_addressLists.py
```

CLI-аргументов у скрипта нет. Также он может запускаться оркестратором `main_start.py` (секция `launch_chain.base.converter_addressLists` в `configs/config.yaml`) из корня проекта.

Краткий пример вывода (может отличаться от фактического):

```
===== Запуск converter_addressLists.py - генератор RSC файлов для MikroTik =====
=== Обработка списка: ExampleList ===
Создан output-data/ExampleList/DNS/Games-domains-v4.rsc (43 доменов с IPv4)
Создан output-data/ExampleList/DNS/Games-ipv4.rsc (159 IPv4)
Создан output-data/ExampleList/DNS/Games-dnsForward.rsc (58 DNS Forwarders)
Создан output-data/ExampleList/AS/AS12345-ipv4.rsc (12 IPv4 префиксов)
...
=== Итоговая статистика ===
Обработано списков: 1
Обработано категорий DNS: 1
Всего доменов: 43
Всего IPv4 адресов: 159
Создано DNS Forwarders: 58
Обработано AS: 1
IPv4 префиксов: 12
Общее время выполнения: 1.23 секунд
Генерация завершена успешно!
```

## Особенности функционирования

- **Кэш комментариев.** Файл `cache/converter_addressLists/<list_name>.json` хранит ранее использованные комментарии отдельно для доменов v4/v6, IP v4/v6 и AS-префиксов v4/v6. Если для записи есть кэшированный комментарий, он используется вместо вновь вычисленного - это сохраняет стабильные комментарии в MikroTik. Кэш привязан к списку и имеет метаданные с временем создания, по истечении `cache_sett.ttl` дней он удаляется и создаётся заново. Кэш комментариев не является кэшем исходных данных: сами `.rsc`-файлы каждый раз пересобираются из `raw-data/`.
- **Дедупликация.** После генерации выполняется проход по файлам списка отдельно для групп `*-domains-v4.rsc`, `*-domains-v6.rsc`, `*-ipv4.rsc` (DNS + AS вместе) и `*-ipv6.rsc` (DNS + AS вместе). Повторяющиеся адреса удаляются, остаётся первое встреченное вхождение вместе с его комментарием. Дубликаты внутри одного файла также удаляются. В разных адрес-листах одинаковые адреса не конфликтуют.
- **IDN.** Домены хранятся и записываются в RSC в punycode (`xn--...`), для комментария используется транслитерация `idn_name` (через `unidecode`, с очисткой до латиницы/цифр/точек/дефиса/пробелов и скобок).
- **Актуальность выходных файлов.** Скрипт не удаляет `output-data/<list_name>/DNS` и `.../AS` перед генерацией и не удаляет устаревшие файлы. Если категория, домен или AS исчезли из входных данных, ранее созданный для них `.rsc` останется в каталоге и может продолжить синхронизироваться `sync_master.py`. Для полного удаления устаревших данных очищайте соответствующие каталоги `output-data/<list_name>/` вручную (при остановленной синхронизации).
- **Логи.** Файл `logs/base/converter_addressLists/converter_addressLists.log`, вывод дублируется в консоль. Кэш tldextract - `cache/converter_addressLists/tldextract`.
- **Ошибки.** Исключения при обработке DNS-файла или AS-файла перехватываются по отдельности: скрипт пишет ERROR в журнал и продолжает работу с другими частями/списками. Итоговая строка «Генерация завершена успешно!» выводится и в случае, если часть данных не обработана, - смотрите статистику и журнал.
