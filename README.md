# DualSense Game Hub — PS5 Studio (v1.0 Beta)

> **PS5 Console UI & Adaptive Triggers over Bluetooth for PC — DualSenseX Alternative**

[![Windows 10/11](https://img.shields.io/badge/OS-Windows%2010%20%2F%2011%20(x64)-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/d4003702-tech/DualSense-Game-Hub/releases/latest)
[![Connection](https://img.shields.io/badge/DualSense-Bluetooth%20%2B%20USB--C-0070D1?style=for-the-badge&logo=playstation&logoColor=white)](https://github.com/d4003702-tech/DualSense-Game-Hub/releases/latest)
[![Release](https://img.shields.io/github/v/release/d4003702-tech/DualSense-Game-Hub?style=for-the-badge&color=2ea043&label=Release)](https://github.com/d4003702-tech/DualSense-Game-Hub/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/d4003702-tech/DualSense-Game-Hub/total?style=for-the-badge&color=8957e5&label=Downloads)](https://github.com/d4003702-tech/DualSense-Game-Hub/releases/latest)

![PS5 Main Carousel](screenshots/carousel_1080p.png)

| 3D-заставка DualSense при запуске | 3D-тест курков L2/R2, гироскопа и дрифта |
| :---: | :---: |
| ![3D Boot](screenshots/boot_3d.png) | ![3D Playground](screenshots/astro_test.png) |

---

Всем привет! Сделал для себя и для всех владельцев DualSense удобный аналог **DualSenseX (DSX)** — не в виде сухой утилиты с кучей непонятных ползунков, а как **полноценный консольный интерфейс PS5 на ПК**.

Главная идея была простая: включил джойстик с дивана — и сразу видишь все свои игры (Steam, Epic, GOG, Ubisoft, EA и локальные `.exe`) в одном месте, с нормальными адаптивными курками L2/R2 **даже по Bluetooth**, без танцев с бубном.

---

## Что умеет v1.0
- **Полноэкранное меню в стиле PS5** — листаешь игры, меняешь профили и настройки прямо с геймпада. Если случайно нажал запуск игры — есть 1.8 секунды отменить кнопкой `○` или `✕`.
- **Адаптивные триггеры L2/R2 по Bluetooth и USB-C** — подхватывает жанр сам (гонки с ABS-тормозом, шутеры со щелчком спуска, лук/RPG), плюс жанр и силу курков можно переключить в пару кликов с геймпада (`Options` → Центр PS5). Пощупать курки можно прямо в меню кнопкой `L3`.
- **Поддержка старых игр и игр вообще без геймпада** — авто-эмуляция Xbox 360 (чинит оси в Trackmania, Barotrauma, старых NFS/GTA), режим «геймпад → клава/мышь», гиро-прицел на L2, установка ViGEmBus / HidHide в 1 клик.
- **Игровой Бустер + Save Guard** — при запуске игры переключает питание в высокую производительность и чистит лишнюю ОЗУ (Discord и звонки с друзьями не трогает!), а для не-Steam / инди игр тихо делает бэкап сохранений в `%LOCALAPPDATA%\DualSenseHub\SavesBackup`.
- **3D-тест геймпада + Паспорт б/у DualSense (PNG)** — можно проверить дрифт стиков, наклон гироскопа, курки и сохранить красивую карточку-паспорт (удобно, если проверяешь или продаёшь геймпад на Авито).

---

## 5 бесплатных ключей для первых тестов (v1.0 Beta)

Сейчас проект в открытой бете `v1.0` — очень нужна обратная связь с **разных систем, версий Windows и Bluetooth-адаптеров**.

Выложил **5 вечных ключей бесплатно** для первых тестеров:

```text
PS5-VF8W-VQ48-4WDE-WPTG
PS5-P9ZQ-A9MV-PFKE-ZZAH
PS5-LTNW-ZF7P-N6WH-5Y24
PS5-Z2F2-SFC3-SN75-2RHU
PS5-SUVL-526C-GE8P-LWD6
```

*(Если все 5 ключей уже разобрали — скачать и пощупать курки в 3D-тесте можно бесплатно и без ключа.)*

---

## Как установить и проверить файл

1. Скачай **`DualSenseHub_Setup.exe`** (`39.85 MB`) из раздела **[Releases](https://github.com/d4003702-tech/DualSense-Game-Hub/releases/latest)**.
2. Запусти установщик — Python и ничего лишнего ставить не нужно, ярлык появится на Рабочем столе сам.
3. Открой приложение, нажми **«У меня уже есть ключ»** (или зайди в бесплатный 3D-тест) и проверяй!

### 🛡️ Проверка целостности (SHA-256 & VirusTotal)
- **Файл:** `DualSenseHub_Setup.exe` (`v1.0`)
- **SHA-256:** `73a4674c23c99b718b0e6dd25c7a5ccf184fa1cde3a946fc83b600918a818cea`
- **VirusTotal:** [Открыть отчёт VirusTotal](https://www.virustotal.com/gui/file/73a4674c23c99b718b0e6dd25c7a5ccf184fa1cde3a946fc83b600918a818cea)

### Требования
- Windows 10 / 11 (x64)
- DualSense (PS5) или DualSense Edge (DualShock 4 поддерживается для подсветки и вибрации)
- Bluetooth 4.0/5.0+ или кабель USB-C

---

## 💬 Нашли баг или хотите предложить идею?

Напишите в **[Issues](https://github.com/d4003702-tech/DualSense-Game-Hub/issues)** (укажите версию Windows, способ подключения USB/BT и что случилось) — всё читаю лично и правлю быстро!

⭐ **Если проект зашёл — поставьте Star в правом верхнем углу**, это реально помогает развитию и мотивирует пилить `v1.1`!
