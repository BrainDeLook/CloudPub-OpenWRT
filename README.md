# CloudPub для OpenWrt

Интеграция CloudPub для маршрутизаторов на OpenWrt. Она позволяет публиковать локальные сервисы в интернете через защищённый туннель CloudPub и управлять публикациями из LuCI.

[![Последний стабильный релиз](https://img.shields.io/github/v/release/BrainDeLook/CloudPub-OpenWRT?label=stable)](https://github.com/BrainDeLook/CloudPub-OpenWRT/releases/latest)
[![Сборка](https://img.shields.io/github/actions/workflow/status/BrainDeLook/CloudPub-OpenWRT/build.yml?label=build)](https://github.com/BrainDeLook/CloudPub-OpenWRT/actions)

## Возможности

- публикация HTTP, HTTPS, TCP, UDP, WebDAV, Minecraft, RTSP и 1C-сервисов;
- управление токеном, публикациями и службой через LuCI;
- автоматическая регистрация и восстановление публикаций после перезагрузки роутера;
- сохранение назначенных доменов при добавлении и удалении других публикаций;
- точное сопоставление публикаций по GUID и адресу, включая несколько сервисов на одном хосте;
- автоматический перезапуск CloudPub после применения настроек;
- проверка и установка стабильных обновлений прямо из LuCI;
- поддержка OpenWrt 25.12.5 и более старых выпусков OpenWrt.

## Установка

### Быстрая установка

Установщик сам определяет архитектуру роутера и выбирает подходящий пакетный менеджер:

```sh
wget -qO- https://github.com/BrainDeLook/CloudPub-OpenWRT/releases/latest/download/install.sh | sh
```

### Установка через wget

Если быстрая команда завершилась без сообщения об установке, воспользуйтесь этим способом. Он показывает ход загрузки и использует `wget` для скачивания обоих пакетов:

```sh
wget -O /tmp/cloudpub-install.sh https://github.com/BrainDeLook/CloudPub-OpenWRT/releases/latest/download/install.sh &&
  test -s /tmp/cloudpub-install.sh &&
  sed \
    -e 's/if command -v uclient-fetch .*; then/if false; then/' \
    -e 's/wget -q -O/wget -O/' \
    /tmp/cloudpub-install.sh > /tmp/cloudpub-install-wget.sh &&
  sh /tmp/cloudpub-install-wget.sh
```

После установки откройте **LuCI → Службы → CloudPub**, вставьте API-токен и добавьте публикации.

### Ручная установка пакетов

Архитектуру можно проверить так:

```sh
. /etc/openwrt_release
echo "$DISTRIB_ARCH"
```

Для OpenWrt 24.10 и старше используются пакеты `.ipk`:

```sh
opkg install ./cloudpub_*.ipk ./luci-app-cloudpub_*.ipk
```

Для OpenWrt 25.12 и новее используются пакеты `.apk`:

```sh
apk add --allow-untrusted ./cloudpub-*.apk ./luci-app-cloudpub-*.apk
```

Готовые файлы находятся в разделе [Releases](https://github.com/BrainDeLook/CloudPub-OpenWRT/releases).

## Настройка через LuCI

1. Получите API-токен в [личном кабинете CloudPub](https://cloudpub.ru/dashboard).
2. Откройте **Службы → CloudPub**.
3. Вставьте токен и включите службу.
4. В разделе **Публикации** добавьте локальные сервисы, указав протокол, имя и адрес назначения, например `192.168.1.10:8123`.
5. Нажмите **Сохранить и применить**.

После применения CloudPub перезапустится автоматически. Публичные адреса появятся в блоке **Активные публикации**. Названия и URL в этом блоке являются кликабельными.

## Настройка через SSH

```sh
uci set cloudpub.main.enabled='1'
uci set cloudpub.main.token='ВАШ_ТОКЕН'

uci add cloudpub publish
uci set cloudpub.@publish[-1].enabled='1'
uci set cloudpub.@publish[-1].proto='http'
uci set cloudpub.@publish[-1].target='192.168.1.1:80'
uci set cloudpub.@publish[-1].name='OpenWRT'

uci commit cloudpub
/etc/init.d/cloudpub restart
```

Список активных публикаций:

```sh
/usr/bin/clo --conf /etc/cloudpub/client.toml ls
```

Логи службы:

```sh
logread -e cloudpub
```

## Конфигурация UCI

Основные параметры в `/etc/config/cloudpub`:

| Параметр | По умолчанию | Описание |
|---|---:|---|
| `enabled` | `0` | включение службы |
| `token` | — | API-токен CloudPub |
| `log_level` | `info` | уровень логирования: `error`, `warn`, `info`, `debug` |
| `unsafe_tls` | `0` | отключение проверки TLS-сертификата, только для self-hosted-серверов |

Параметры секции `publish`:

| Параметр | Описание |
|---|---|
| `enabled` | включение публикации, по умолчанию `1`; выключение останавливает туннель, но сохраняет его GUID и домен |
| `proto` | `http`, `https`, `tcp`, `udp`, `webdav`, `minecraft`, `rtsp` или `1c` |
| `target` | локальный порт, адрес `хост:порт` или путь |
| `name` | отображаемое имя публикации |
| `auth` | выбирается при создании: `none`, `basic` или `form`; форма доступна для HTTP, HTTPS, 1C и WebDAV (для WebDAV — только через браузер) |
| `acl` | задаются при создании в формате `email:роль`; роль `writer` — только для WebDAV |
| `header` | дополнительные HTTP-заголовки в формате `Имя:Значение` |

Авторизацию и ACL существующей публикации изменяйте в панели CloudPub: повторное сохранение секции LuCI не меняет их на сервере и не пересоздаёт публикацию, чтобы сохранить её домен.

## Сохранение публикаций

### Обновление до ветки 3.7

Пакет использует официальный готовый клиент `clo` версии `3.7.937`,
а не сборку из публичного GitHub-репозитория клиента. В официальном
[changelog 3.7.0](https://cloudpub.ru/docs/changelog) перечислены исправления
UDP на серверах с несколькими IP, проверки IDN/Punycode-доменов,
обработки привязки компьютера к другому аккаунту и работы бастиона.
Часть этих исправлений относится к серверу CloudPub, а не к LuCI.

Команды регистрации и управления публикациями сохранены. CI проверяет
перенос `agent_id` и `hwid` из конфигурации клиента `3.6.902`,
а также сохранение GUID при перезапуске и добавлении/удалении записей.
Проверка идентичности выполняется без подключения к рабочему аккаунту;
перезагрузку реального роутера нужно проверить после установки беты.

Клиент обновлён до CloudPub `3.7.937` (ветка 3.7). Постоянные файлы
`/etc/cloudpub/client.toml` (включая `agent_id` и `hwid`) и
`/etc/cloudpub/publications.state` сохраняются при обновлении пакета.
Для проверки беты устанавливайте её поверх существующего пакета, без удаления
этих файлов: они связывают роутер с уже выданными доменами.

Состояние связок между UCI-публикациями и GUID CloudPub хранится в:

```text
/etc/cloudpub/publications.state
```

При изменении конфигурации служба сопоставляет публикации по протоколу, локальному адресу и сохранённому GUID. Поэтому удаление одной записи не должно менять домены остальных публикаций.

Не смешивайте публикации, созданные вручную командами `clo register` или `clo publish`, с публикациями из LuCI: UCI-конфигурация является источником истины для этого пакета.

## Поддерживаемые архитектуры

| Архитектура OpenWrt | Сборка клиента |
|---|---|
| `aarch64_*` | `aarch64` |
| `arm_cortex-a*`, `arm_arm1176*` | `arm` |
| `arm_arm926ej-s`, `arm_xscale`, `arm_fa526` | `armv5te` |
| `mipsel_24kc`, `mipsel_74kc`, `mipsel_mips32` | `mipsel` |
| `x86_64` | `x86_64` |

Big-endian MIPS (`mips_24kc`, многие ath79/ar71xx) не поддерживается клиентом CloudPub. Для установки требуется примерно 10–15 МБ свободного места.

Официальный бинарник `x86_64` использует glibc; его работа на стандартном
OpenWrt с musl не подтверждена. Статический бинарник `aarch64` проверяется
в CI, включая команды настройки и сохранение идентичности клиента.

## Сборка

Стабильные релизы называются `CloudPub OpenWrt v<версия клиента>`
и используют тег `v<версия клиента>`, например `v3.6.902`.
Версия LuCI указывается в пакете, без добавления к названию релиза.

Для самостоятельной сборки на Linux:

```sh
./build.sh
ARCHS="mipsel_24kc:mipsel" ./build.sh
CLO_VERSION=3.7.937 ./build.sh
```

Пакеты также можно собрать через OpenWrt SDK:

```sh
make package/cloudpub/compile package/luci-app-cloudpub/compile V=s
```

## Ссылки

- [Личный кабинет CloudPub](https://cloudpub.ru/dashboard)
- [Документация CloudPub](https://cloudpub.ru/docs)
- [Тарифы CloudPub](https://cloudpub.ru/plans/)
- [История релизов](https://github.com/BrainDeLook/CloudPub-OpenWRT/releases)
- [Исходный код клиента CloudPub](https://github.com/ermak-dev/cloudpub)

## Лицензия

Собственный код проекта распространяется под [Apache-2.0](LICENSE),
кроме адаптированного скрипта `cloudpub/files/cloudpub-run`, который
распространяется под [MPL-2.0](LICENSES/MPL-2.0.txt).
Источники и условия сторонних компонентов перечислены в
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
В пакетах тексты лицензий и уведомления устанавливаются в
`/usr/share/licenses/cloudpub/` и `/usr/share/licenses/luci-app-cloudpub/`.

## Уведомление

Данное приложение для OpenWrt является неофициальным и не связано с CloudPub. CloudPub — это сервис, предоставляемый его разработчиками.

Приложение не является официальным продуктом CloudPub и не поддерживается командой CloudPub. Ответственность за изменения в API CloudPub или возможное прекращение работы сервиса не лежит на разработчике приложения.

Информация о тарифах CloudPub предоставлена исключительно в справочных целях. Актуальные условия, цены и ограничения всегда доступны на официальном сайте [CloudPub](https://cloudpub.ru/plans/).
