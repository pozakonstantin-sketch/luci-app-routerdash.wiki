# RouterDash

**RouterDash** — тёмный дашборд для OpenWrt, который ставится одним `.apk`-пакетом
и становится главной страницей роутера. Отдельный пароль не нужен: используется
сессия LuCI.

## Быстрый старт

```sh
wget -O /tmp/routerdash.apk https://github.com/pozakonstantin-sketch/luci-app-routerdash/releases/latest/download/luci-app-routerdash-1.3.1-r1.apk
apk add --allow-untrusted /tmp/routerdash.apk
```

После установки откройте `http://192.168.1.1/` — откроется дашборд.

## Что внутри

- **8 вкладок**: обзор, сеть, Wi-Fi, клиенты, сервисы, загрузки, пакеты, логи.
- **Общее состояние**: сводка по интернету, CPU, памяти, температуре,
  load average, диску, conntrack, службам и Tailscale — с рекомендациями.
- **VPN и туннели**: Tailscale и Tachyon в одной карточке.
- **Перезагрузка** — отдельная кнопка в верхней панели.
- **Быстрые переходы** в разделы LuCI.

## Разделы wiki

- [[Установка]] — требования и пошаговая установка
- [[Обновление]] — как обновлять и откатывать
- [[FAQ]] — частые вопросы
- [[Разработка]] — сборка из исходников и участие
- [[Скриншоты]] — как выглядит дашборд

## Ссылки

- [Репозиторий](https://github.com/pozakonstantin-sketch/luci-app-routerdash)
- [Релизы](https://github.com/pozakonstantin-sketch/luci-app-routerdash/releases)
- [CHANGELOG](https://github.com/pozakonstantin-sketch/luci-app-routerdash/blob/main/CHANGELOG.md)
- [CONTRIBUTING](https://github.com/pozakonstantin-sketch/luci-app-routerdash/blob/main/CONTRIBUTING.md)
