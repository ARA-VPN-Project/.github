<picture>
  <source media="(max-width: 700px)" srcset="https://raw.githubusercontent.com/ARA-VPN-Project/ARA-VPN/main/docs/assets/hero-mobile.svg">
  <img src="https://raw.githubusercontent.com/ARA-VPN-Project/ARA-VPN/main/docs/assets/hero.svg" width="100%" alt="Устройство подключается к входу в России. Для части сайтов настроен выход через Нидерланды с тремя транспортами на выбор.">
</picture>

# [ARA VPN](https://github.com/ARA-VPN-Project/ARA-VPN)

Телефон и домашний роутер могут использовать одну подписку. Например, видео идёт через Нидерланды, а местные сайты видят IP-адрес российского узла. Если у сервиса появится новый домен, добавьте его в правило на сервере. Ссылка на устройствах останется прежней.

Начать можно с одного VPS на Debian 13. Если для разных сайтов нужны разные адреса выхода, подключите второй сервер. Вход можно разместить дома, если у вас есть белый IP и возможность пробросить порт. Для проверки откройте с телефона два сайта с разными правилами и сравните адреса выхода.

Если даёте доступ друзьям или родным, рекомендуем [выдать каждому отдельную подписку](https://github.com/ARA-VPN-Project/ARA-VPN/blob/main/docs/USE_CASES.md#как-дать-доступ-близким) только с профилем «По правилам сервера». Вы выбираете выход для каждого сервиса. Близким не приходится менять профиль, чтобы после просмотра видео открыть приложение банка.

**В версии 0.1.7** можно заранее настроить два аварийных пути для одной пары серверов. Если обычные подключения перестанут проходить, ARA сможет направить трафик к тому же выходу по WireGuard поверх IPIP или GRE. В панели видно, какой путь работает и сколько времени занимает ответ. [Как настроить резерв](https://github.com/ARA-VPN-Project/ARA-VPN/blob/main/docs/EMERGENCY_PATHS.md)

[v0.1.7](https://github.com/ARA-VPN-Project/ARA-VPN/releases/tag/v0.1.7) · [Установить](https://github.com/ARA-VPN-Project/ARA-VPN/blob/main/docs/GETTING_STARTED.md) · [Выбрать схему сети](https://github.com/ARA-VPN-Project/ARA-VPN/blob/main/docs/USE_CASES.md) · [Посмотреть панель](https://github.com/ARA-VPN-Project/ARA-VPN/blob/main/docs/SCREENSHOTS.md) · [Обновить сервер](https://github.com/ARA-VPN-Project/ARA-VPN/blob/main/docs/RELEASE_0.1.7.md)

## English

Use one VPN subscription on your phone and home router. Send video traffic through a server in the Netherlands while local sites see the IP address of your Russian exit. When a service adds a domain, change the rule once on the server. Both devices keep their subscription link.

Start with one Debian 13 VPS. Add a second server when you need a different exit for selected sites. A home entry needs a public IP address and port forwarding. Try two sites with different rules and check which IP each sees.

For friends and family, we recommend [a separate subscription for each person](https://github.com/ARA-VPN-Project/ARA-VPN/blob/main/docs/USE_CASES.en.md#sharing-access-with-friends-and-family) with just the **Server routing rules** profile. You choose the exit for each service. They can keep using the same profile.

**Version 0.1.7** lets you prepare two emergency paths between a pair of servers. If ordinary connections fail, ARA can reach the same exit over WireGuard carried by IPIP or GRE. The dashboard shows the active path and round-trip times. [Set up emergency paths](https://github.com/ARA-VPN-Project/ARA-VPN/blob/main/docs/EMERGENCY_PATHS.en.md)

[v0.1.7](https://github.com/ARA-VPN-Project/ARA-VPN/releases/tag/v0.1.7) · [How it works](https://github.com/ARA-VPN-Project/ARA-VPN/blob/main/README.en.md) · [Install](https://github.com/ARA-VPN-Project/ARA-VPN/blob/main/docs/GETTING_STARTED.en.md) · [Compare setups](https://github.com/ARA-VPN-Project/ARA-VPN/blob/main/docs/USE_CASES.en.md) · [Upgrade](https://github.com/ARA-VPN-Project/ARA-VPN/blob/main/docs/RELEASE_0.1.7.en.md)
