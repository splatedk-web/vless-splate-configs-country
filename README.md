# Splate VPN — публичные подписки

Публичные VPN-подписки с серверами, которые проверяются из **Сибири, РФ** каждые **3 ч** — с замером пинга, реальной скорости скачивания, стабильности, доступа к **Gemini / ChatGPT** и **YouTube**.

<p align="center">
  <a href="https://spl-project.cyou/"><img src="https://img.shields.io/badge/Сайт-303545?style=for-the-badge&amp;logo=googlechrome&amp;logoColor=white" alt="Сайт" /></a>
  <a href="https://t.me/splatevpn"><img src="https://img.shields.io/badge/Telegram-2AABEE?style=for-the-badge&amp;logo=telegram&amp;logoColor=white" alt="Telegram" /></a>
  <a href="https://www.donationalerts.com/r/danieldkgt"><img src="https://img.shields.io/badge/%D0%9F%D0%BE%D0%B4%D0%B4%D0%B5%D1%80%D0%B6%D0%B0%D1%82%D1%8C-D65C78?style=for-the-badge" alt="Поддержать" /></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Обновлено-13.12%2010%3A34%20MSK-0ea5e9?style=flat-square" alt="Обновлено" />
  <img src="https://img.shields.io/badge/Интервал-3%20ч-303545?style=flat-square" alt="Интервал" />
  <img src="https://img.shields.io/badge/Рабочих%20узлов-141-22c55e?style=flat-square" alt="Узлы" />
  <img src="https://img.shields.io/badge/Средняя%20скорость-36.1%20Mbps-f97316?style=flat-square" alt="Скорость" />
  <a href="https://github.com/splatedk-web/vless-splate-configs-country/stargazers"><img src="https://img.shields.io/github/stars/splatedk-web/vless-splate-configs-country?style=flat-square&amp;color=f59e0b" alt="Stars" /></a>
  <img src="https://komarev.com/ghpvc/?username=vless-splate-configs-country&amp;label=views&amp;style=flat-square" alt="Просмотры" />
</p>

> Обновлено: **13.12.2026 10:34 МСК** · Средняя скорость: **36.1 Mbps**

---

## Как подключить (для новичков)

> **Совет с телефона:** в правом верхнем углу каждого серого блока со ссылкой ниже есть **кнопка копирования** (два квадратика) — не нужно выделять ссылку пальцем. Либо просто нажмите на кнопку **«Быстрый импорт»** под ссылкой, если клиент уже установлен.

1. Установите любой клиент с поддержкой VLESS / Reality:
   - **Android:** SplateVPN, Happ, Hiddify, Karing, v2rayNG
   - **iOS:** Happ, Hiddify, Streisand, Shadowrocket
   - **Windows / macOS / Linux:** Hiddify, v2rayN, Karing, Throne (Nekoray)
2. Скопируйте нужную ссылку кнопкой копирования ниже (или нажмите «Быстрый импорт»).
3. В клиенте нажмите **«+» → «Добавить подписку по URL»** (или «Из буфера обмена»), вставьте ссылку и обновите список.
4. Выберите сервер и подключитесь.

**Какую подписку выбрать:**
- Для обычного интернета на Wi-Fi — **Общий пул (`vless.txt`)** или **Только VLESS (`only_vless.txt`)**.
- Для мобильного интернета с белыми списками — **Белые списки (`whitelist.txt`)**.
- Для Gemini и ChatGPT — **Для нейросетей (`ai.txt`)**.
- Для YouTube без рекламы — **YouTube без рекламы (`ru_youtube.txt`)**.

---

## Подписки

### Общий пул — `141`
Все рабочие серверы вместе (VLESS, Reality, Shadowsocks, VMess, Trojan, Hysteria2).

```text
https://raw.githubusercontent.com/splatedk-web/vless-splate-configs-country/refs/heads/main/subscriptions/vless.txt
```
Быстрый импорт: [SplateVPN / Happ](happ://add/https://raw.githubusercontent.com/splatedk-web/vless-splate-configs-country/refs/heads/main/subscriptions/vless.txt) · [Hiddify](hiddify://import/https://raw.githubusercontent.com/splatedk-web/vless-splate-configs-country/refs/heads/main/subscriptions/vless.txt) · [v2rayNG](v2rayng://install-sub?url=https%3A%2F%2Fraw.githubusercontent.com%2Fsplatedk-web%2Fvless-splate-configs-country%2Frefs%2Fheads%2Fmain%2Fsubscriptions%2Fvless.txt&remark=Splate%20VPN%20All)

### Только VLESS — `117`
Только VLESS без остальных протоколов — если клиент или панель не поддерживают солянку.

```text
https://raw.githubusercontent.com/splatedk-web/vless-splate-configs-country/refs/heads/main/subscriptions/only_vless.txt
```
Быстрый импорт: [SplateVPN / Happ](happ://add/https://raw.githubusercontent.com/splatedk-web/vless-splate-configs-country/refs/heads/main/subscriptions/only_vless.txt) · [Hiddify](hiddify://import/https://raw.githubusercontent.com/splatedk-web/vless-splate-configs-country/refs/heads/main/subscriptions/only_vless.txt) · [v2rayNG](v2rayng://install-sub?url=https%3A%2F%2Fraw.githubusercontent.com%2Fsplatedk-web%2Fvless-splate-configs-country%2Frefs%2Fheads%2Fmain%2Fsubscriptions%2Fonly_vless.txt&remark=Splate%20Only%20VLESS)

### Для нейросетей (Gemini / ChatGPT) — `112`
Узлы без геоблока и капч. В названии каждого сервера указано, что именно работает (`Gemini+GPT`, `Gemini` или `GPT`).

```text
https://raw.githubusercontent.com/splatedk-web/vless-splate-configs-country/refs/heads/main/subscriptions/ai.txt
```
Быстрый импорт: [SplateVPN / Happ](happ://add/https://raw.githubusercontent.com/splatedk-web/vless-splate-configs-country/refs/heads/main/subscriptions/ai.txt) · [Hiddify](hiddify://import/https://raw.githubusercontent.com/splatedk-web/vless-splate-configs-country/refs/heads/main/subscriptions/ai.txt) · [v2rayNG](v2rayng://install-sub?url=https%3A%2F%2Fraw.githubusercontent.com%2Fsplatedk-web%2Fvless-splate-configs-country%2Frefs%2Fheads%2Fmain%2Fsubscriptions%2Fai.txt&remark=Splate%20AI)

### YouTube без рекламы — `83`
Зарубежные серверы, которые YouTube определяет как РФ (`gl=RU`) — ролики идут без рекламы.

```text
https://raw.githubusercontent.com/splatedk-web/vless-splate-configs-country/refs/heads/main/subscriptions/ru_youtube.txt
```
Быстрый импорт: [SplateVPN / Happ](happ://add/https://raw.githubusercontent.com/splatedk-web/vless-splate-configs-country/refs/heads/main/subscriptions/ru_youtube.txt) · [Hiddify](hiddify://import/https://raw.githubusercontent.com/splatedk-web/vless-splate-configs-country/refs/heads/main/subscriptions/ru_youtube.txt) · [v2rayNG](v2rayng://install-sub?url=https%3A%2F%2Fraw.githubusercontent.com%2Fsplatedk-web%2Fvless-splate-configs-country%2Frefs%2Fheads%2Fmain%2Fsubscriptions%2Fru_youtube.txt&remark=Splate%20YT%20No-Ads)

### Белые списки (БС) — `9`
Серверы из актуальных белых списков под мобильный интернет РФ.

```text
https://raw.githubusercontent.com/splatedk-web/vless-splate-configs-country/refs/heads/main/subscriptions/whitelist.txt
```
Быстрый импорт: [SplateVPN / Happ](happ://add/https://raw.githubusercontent.com/splatedk-web/vless-splate-configs-country/refs/heads/main/subscriptions/whitelist.txt) · [Hiddify](hiddify://import/https://raw.githubusercontent.com/splatedk-web/vless-splate-configs-country/refs/heads/main/subscriptions/whitelist.txt) · [v2rayNG](v2rayng://install-sub?url=https%3A%2F%2Fraw.githubusercontent.com%2Fsplatedk-web%2Fvless-splate-configs-country%2Frefs%2Fheads%2Fmain%2Fsubscriptions%2Fwhitelist.txt&remark=Splate%20Whitelist)

### Российские узлы — `11`
Серверы с российским выходным IP.

```text
https://raw.githubusercontent.com/splatedk-web/vless-splate-configs-country/refs/heads/main/subscriptions/ru.txt
```
Быстрый импорт: [SplateVPN / Happ](happ://add/https://raw.githubusercontent.com/splatedk-web/vless-splate-configs-country/refs/heads/main/subscriptions/ru.txt) · [Hiddify](hiddify://import/https://raw.githubusercontent.com/splatedk-web/vless-splate-configs-country/refs/heads/main/subscriptions/ru.txt) · [v2rayNG](v2rayng://install-sub?url=https%3A%2F%2Fraw.githubusercontent.com%2Fsplatedk-web%2Fvless-splate-configs-country%2Frefs%2Fheads%2Fmain%2Fsubscriptions%2Fru.txt&remark=Splate%20RU)

### Clash / Mihomo / Karing (YAML) — `141`
Готовый конфиг с автовыбором быстрого узла (`url-test`) и правилом `RU -> DIRECT`.

```text
https://raw.githubusercontent.com/splatedk-web/vless-splate-configs-country/refs/heads/main/subscriptions/clash.yaml
```
Быстрый импорт: [Clash / Karing](clash://install-config?url=https%3A%2F%2Fraw.githubusercontent.com%2Fsplatedk-web%2Fvless-splate-configs-country%2Frefs%2Fheads%2Fmain%2Fsubscriptions%2Fclash.yaml&name=Splate%20Clash) · [Hiddify](hiddify://import/https://raw.githubusercontent.com/splatedk-web/vless-splate-configs-country/refs/heads/main/subscriptions/clash.yaml)


<details>
<summary><b>QR-коды для сканирования с телефона</b> (нажмите, чтобы открыть)</summary>
<br/>
<table>
<tr><td align="center"><b>Общий пул</b><br/><img src="https://api.qrserver.com/v1/create-qr-code/?size=180x180&margin=8&data=https%3A%2F%2Fraw.githubusercontent.com%2Fsplatedk-web%2Fvless-splate-configs-country%2Frefs%2Fheads%2Fmain%2Fsubscriptions%2Fvless.txt" width="145" alt="QR Общий пул"/><br/><code>vless.txt</code></td><td align="center"><b>Только VLESS</b><br/><img src="https://api.qrserver.com/v1/create-qr-code/?size=180x180&margin=8&data=https%3A%2F%2Fraw.githubusercontent.com%2Fsplatedk-web%2Fvless-splate-configs-country%2Frefs%2Fheads%2Fmain%2Fsubscriptions%2Fonly_vless.txt" width="145" alt="QR Только VLESS"/><br/><code>only_vless.txt</code></td><td align="center"><b>Для нейросетей (Gemini / ChatGPT)</b><br/><img src="https://api.qrserver.com/v1/create-qr-code/?size=180x180&margin=8&data=https%3A%2F%2Fraw.githubusercontent.com%2Fsplatedk-web%2Fvless-splate-configs-country%2Frefs%2Fheads%2Fmain%2Fsubscriptions%2Fai.txt" width="145" alt="QR Для нейросетей (Gemini / ChatGPT)"/><br/><code>ai.txt</code></td><td align="center"><b>YouTube без рекламы</b><br/><img src="https://api.qrserver.com/v1/create-qr-code/?size=180x180&margin=8&data=https%3A%2F%2Fraw.githubusercontent.com%2Fsplatedk-web%2Fvless-splate-configs-country%2Frefs%2Fheads%2Fmain%2Fsubscriptions%2Fru_youtube.txt" width="145" alt="QR YouTube без рекламы"/><br/><code>ru_youtube.txt</code></td></tr>
<tr><td align="center"><b>Белые списки (БС)</b><br/><img src="https://api.qrserver.com/v1/create-qr-code/?size=180x180&margin=8&data=https%3A%2F%2Fraw.githubusercontent.com%2Fsplatedk-web%2Fvless-splate-configs-country%2Frefs%2Fheads%2Fmain%2Fsubscriptions%2Fwhitelist.txt" width="145" alt="QR Белые списки (БС)"/><br/><code>whitelist.txt</code></td><td align="center"><b>Российские узлы</b><br/><img src="https://api.qrserver.com/v1/create-qr-code/?size=180x180&margin=8&data=https%3A%2F%2Fraw.githubusercontent.com%2Fsplatedk-web%2Fvless-splate-configs-country%2Frefs%2Fheads%2Fmain%2Fsubscriptions%2Fru.txt" width="145" alt="QR Российские узлы"/><br/><code>ru.txt</code></td><td align="center"><b>Clash / Mihomo / Karing (YAML)</b><br/><img src="https://api.qrserver.com/v1/create-qr-code/?size=180x180&margin=8&data=https%3A%2F%2Fraw.githubusercontent.com%2Fsplatedk-web%2Fvless-splate-configs-country%2Frefs%2Fheads%2Fmain%2Fsubscriptions%2Fclash.yaml" width="145" alt="QR Clash / Mihomo / Karing (YAML)"/><br/><code>clash.yaml</code></td></tr>
</table>
</details>

---

## Статистика

<details>
<summary><b>Топ-5 быстрых серверов, страны и график истории</b> (нажмите, чтобы открыть)</summary>

### Топ-5 самых быстрых серверов

| # | Страна | Протокол | Пинг | Скорость | Возможности |
| :-: | :--- | :---: | :---: | :---: | :--- |
| 1 | 🇷🇺 Россия | `TROJAN` | `922 ms` | **101.9 Mbps** | YT без рекламы |
| 2 | 🌐 XX | `VLESS` | `566 ms` | **96.4 Mbps** | GPT, YT без рекламы |
| 3 | 🇩🇪 Германия | `TROJAN` | `746 ms` | **94.3 Mbps** | GPT, YT без рекламы |
| 4 | 🇩🇪 Германия | `VLESS` | `600 ms` | **92.0 Mbps** | GPT, YT без рекламы |
| 5 | 🇫🇮 Финляндия | `VLESS` | `467 ms` | **86.7 Mbps** | GPT, YT без рекламы, БС |

### Страны

🇩🇪 Германия `44` · 🇳🇱 Нидерланды `19` · 🇵🇱 Польша `13` · 🇺🇸 США `11` · 🇷🇺 Россия `11` · 🌐 XX `8` · 🇸🇪 Швеция `7` · 🇫🇮 Финляндия `6` · 🇦🇹 Австрия `4` · 🇰🇿 Казахстан `4` · 🇪🇪 Эстония `2` · 🇬🇧 Великобритания `2`

### Динамика узлов и скорости

```mermaid
xychart-beta
    title "Узлы (столбцы) и средняя скорость Mbps (линия)"
    x-axis ["11.12 18:49", "11.12 22:02", "12.12 01:16", "12.12 04:39", "12.12 08:24", "12.12 11:51", "12.12 15:08", "12.12 18:22", "12.12 21:39", "13.12 00:55", "13.12 04:17", "13.12 08:08", "13.12 10:26", "13.12 10:34"]
    y-axis "Узлы / Mbps" 0 --> 241
    bar [30, 27, 68, 189, 81, 77, 61, 42, 50, 90, 134, 141, 141, 141]
    line [29.2, 26.1, 44.4, 42.4, 41.5, 37.1, 30.3, 34.2, 36.1, 42.4, 36.9, 36.1, 36.1, 36.1]
```

</details>

---

## Обновления и обратная связь

- [История обновлений](https://github.com/splatedk-web/vless-splate-configs-country/commits/main/subscriptions/vless.txt)
- [Сообщить о проблеме](https://github.com/splatedk-web/vless-splate-configs-country/issues) — укажите клиент, регион и провайдера.

В названиях `XX` означает, что страна не определилась. Доступность и скорость зависят от оператора, региона и нагрузки.

<details>
<summary><b>Star History</b></summary>
<br/>
<a href="https://star-history.com/#splatedk-web/vless-splate-configs-country&Date">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=splatedk-web/vless-splate-configs-country&type=Date&theme=dark" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=splatedk-web/vless-splate-configs-country&type=Date" />
   <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=splatedk-web/vless-splate-configs-country&type=Date" />
 </picture>
</a>
</details>

---

## English

Public VLESS, Reality, Shadowsocks, VMess, Trojan, and Hysteria2 subscriptions tested from Siberia, Russia every 3 hours (latency, speedtest, stability, Gemini/ChatGPT, and ad-free RU-geo YouTube). Copy any subscription URL using the copy button in the code block above or use the one-click import links for SplateVPN, Happ, Hiddify, v2rayNG, or Clash/Karing.
