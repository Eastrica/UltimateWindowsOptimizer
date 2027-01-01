<div align="center">
<img width="1024" height="575" alt="EastricaUltimateWindowsOptimizer" src="https://github.com/user-attachments/assets/c2aa5ef3-9c5d-4015-a8ca-17d73ac20754" />

# ⚡ Eastrica Ultimate Windows Optimizer

**Комплексная интеллектуальная платформа для оптимизации Windows 10/11, минимизации системных задержек (DPC/ISR и Input Lag), настройки аппаратной топологии и развёртывания среды ИИ/разработки.**

![Version](https://img.shields.io/badge/version-1.0.7-3b82f6?style=for-the-badge)
![Platform](https://img.shields.io/badge/Windows-10%20%7C%2011%20(22H2--26H2)-0078d4?style=for-the-badge&logo=windows)
![PowerShell](https://img.shields.io/badge/PowerShell-5.1%2B-5391fe?style=for-the-badge&logo=powershell)
![Arch](https://img.shields.io/badge/Arch-x64%20%7C%20ARM64-10b981?style=for-the-badge)
![Safety](https://img.shields.io/badge/Rollback-Full%20%26%20Selective-f59e0b?style=for-the-badge)

[Возможности](#-ключевые-возможности) •
[Отличия от аналогов](#-чем-отличается-от-других-скриптов-и-твикеров) •
[Быстрый старт](#-быстрый-старт) •
[Опции GUI и пресеты](#-графический-интерфейс-пресеты-и-по) •
[Утилиты ПКМ и Thread Director](#-набор-утилит-и-eastrica-thread-director) •
[CLI и автоматизация](#-параметры-командной-строки-cli) •
[Откат системы](#-полный-и-выборочный-откат)

</div>

---

## 🎯 Зачем нужен этот проект и какую пользу он даёт

Стандартная конфигурация Windows 10 и особенно Windows 11 (включая ветки **24H2 / 25H2 / 26H2**) оптимизирована под универсальную совместимость и фоновые облачные сервисы Microsoft, а не под стабильный фреймтайм (`0.1% / 1% Low FPS`), низкий инпут-лаг или локальные нейросети. Из-за этого даже мощные системы сталкиваются с:

- **Скачками DPC/ISR-задержек** — из-за разделения линий прерываний GPU/USB/Wi-Fi/SATA, агрессивного энергосбережения шины PCIe ASPM, USB Selective Suspend и фоновых ETW-логгеров.
- **Просадками `1% Low FPS` и микростаттерами** — из-за некорректной парковки ядер (особенно на гибридных Intel P/E-Cores и двухчиплетных AMD Ryzen X3D), дрейфа системного таймера на Win 11 `22H2+` и фоновых задач индексации/обновлений/телеметрии.
- **Новыми фоновыми процессами Windows 11 25H2/26H2** — Recall, Click to Do, Copilot / Copilot Cowork, Settings AI Agent, PITR-снимками, облачным Windows Backup и скрытой предзагрузкой Проводника.
- **Последствиями чужих «твик-паков»** — многие скрипты из сети вносят опасные или выдуманные ключи вроде `EnablePolling=1` (BSOD `0x133`), `DisableDynamicPstate` (перегрев VRAM), `NetworkThrottlingIndex=0` или `CpuPriorityClass=4` (`RealTime` на системные процессы).

**Eastrica Ultimate Windows Optimizer** за один прогон (81 шаг) приводит систему в эталонное состояние, адаптируя каждый параметр под конкретное железо, мониторы, античиты, тип накопителей и задачи пользователя — **с полным резервным копированием «до» и объективным замером результата «после»**.

---

## 🆚 Чем отличается от других скриптов и твикеров

Большинство популярных оптимизаторов (`.bat` / `.reg`-сборники и простые деблоатеры) применяют одинаковые статичные правки реестра ко всем компьютерам подряд. **Eastrica** спроектирован как инженерный инструмент с защитой от человеческого фактора и ошибок ОС:

| Критерий | Обычные `.bat` / `.reg` твикеры | **Eastrica Ultimate Windows Optimizer** |
| :--- | :--- | :--- |
| **Резервное копирование и откат** | В лучшем случае одна точка восстановления | **Многоуровневая система прокси-перехватчиков**: каждое изменение реестра, служб, задач, переменных среды, прав LSA, правил Defender, ярлыков и конфигов (`.lnk`, `user.js`, `.wslconfig`, `prolasso.ini`), команд `netsh`/`bcdedit`/`fsutil`/`powercfg`, а также **240+ веток реестра, драйверы (DISM), BCD и службы (CSV)** сохраняются до применения. Доступен полный и **выборочный откат по 5 категориям** (`-RollbackCategory`) |
| **Определение железа** | Хардкод масок ядер и одинаковые настройки для ПК и ноутбуков | Нативный запрос топологии ядра через WinAPI **`GetSystemCpuSetInformation`** (`EfficiencyClass` + `LastLevelCacheIndex`), точный детект ноутбуков (игнорирует ИБП на ПК), **ARM64**, **Modern Standby S0**, **Dual-CCD X3D**, типа диска (`NVMe`/`SSD`/`HDD`) и **PCIe-устройств** |
| **Распределение прерываний (IRQ & RSS)** | Ставит `MSI` наугад или вешает всё на Core 0 | Определяет контроллер USB xHCI с мышью и проверяет наличие **USB Audio** на том же контроллере. Разводит **мышь (1 физическое P-ядро)**, **GPU (P-Cores/CCD0 без Core 0 и ядра мыши)**, **NIC RSS (нижние свободные P-ядра)** и **вторичные xHCI** в непересекающиеся диапазоны без захвата `Core 0` и `BackgroundEcoMask` |
| **Совместимость с античитами** | Ломает запуск FACEIT AC / Riot Vanguard | Автоматический детект `vgc`/`vgk`, `FACEITService`, `EasyAntiCheat`, `BEService` с блокировкой опасных опций в GUI + отдельный **Eastrica Anti-Cheat Guard** в Thread Director |
| **Защита от плохих твиков** | Наслаивает новые твики поверх старых ошибок | Встроенный **Модуль авто-репарации** (`Invoke-BrokenTweaksAudit`) заранее находит и лечит сломанные ключи реестра, оставшиеся от сторонних программ |
| **Реальная проверка эффекта** | Нет замеров — только список «Успешно» | Замер **«ДО → ПОСЛЕ»** (DPC `%`, очередь DPC/с, свободная ОЗУ, число служб, разрешение таймера ядра), аудит **WHEA за 7 дней**, проверка **XMP/JEDEC**, **Resizable BAR**, скорости/ширины линий **PCIe**, **DirectStorage BypassIO**, **Win11 ACM** и экспорт в **HTML-отчёт** |
| **Режимы без изменений системы** | Отсутствуют | Встроенные CLI-режимы **`-WhatIf`** (пробный прогон) и **`-AuditOnly`** (сухой аудит дрейфа настроек и политик 26H2 после обновлений Windows) |
| **Актуальность под Win 11 25H2/26H2** | Устаревшие ключи Win7/10 | Поддержка `DisableOverlays=1` для MPO на 25H2+, опциональный нативный стек **`nvmedisk.sys`** (с защитой BitLocker и SafeBoot), блокировка `Recall`, `Click to Do`, `Copilot Cowork`, `PITR`, `EnableWindowsBackup=0` и защита `WSAIFabricSvc` (`Manual`) |

---

## 📋 Системные требования

- **ОС:** Windows 10 (билд `10240+`) или Windows 11 (включая `24H2`, `25H2`, `26H2`, билд `26200+`).
- **Среда:** Windows PowerShell `5.1` *(при запуске из PowerShell 7/Core, PowerShell ISE, 32-bit x86 или без MTA/STA и прав Администратора скрипт автоматически перезапустится в 64-битной Windows PowerShell `5.1` в режиме `-STA` от имени Администратора)*.
- **Права:** Администратор.

> [!TIP]
> **Перед запуском рекомендуется:**
> 1. Если вы хотите применить твики отключения фоновой инспекции Защитника Windows (`Defender`), заранее вручную выключите **«Защиту от подделки» (Tamper Protection)** в *Безопасность Windows → Защита от вирусов и угроз → Управление настройками* (при активном Tamper Protection эти пункты будут безопасно пропущены со статусом `[ПРОПУСК]`).
> 2. При включении **Native NVMe (`nvmedisk.sys`)** на диске с **BitLocker** убедитесь, что у вас сохранён 48-значный ключ восстановления (скрипт предупредит и временно приостановит защиту на 1 перезагрузку).
> 3. Если Windows ожидает перезагрузки после установки обновлений (`Pending Reboot`), скрипт автоматически обнаружит это и предупредит перед правкой BCD/реестра.

---

## 🚀 Быстрый старт

1. Скачайте файл `EastricaUltimateWindowsOptimizer.ps1` в удобную папку.
2. Запустите **PowerShell от имени Администратора** и выполните:

```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force
.\EastricaUltimateWindowsOptimizer.ps1
```

Либо в одну строку из командной строки (`cmd.exe` от имени Администратора):

```cmd
powershell.exe -NoProfile -STA -ExecutionPolicy Bypass -File "C:\Путь\к\EastricaUltimateWindowsOptimizer.ps1"
```

3. В открывшемся тёмном окне выберите нужный **быстрый пресет** или отметьте опции вручную, затем нажмите **«Применить и начать»**.
4. В окне **выбора дополнительного ПО** отметьте нужные утилиты (по умолчанию все сняты) или нажмите **«Пропустить»**.
5. После завершения работы **перезагрузите ПК**, чтобы вступили в силу изменения ядра, HAGS/MPO, MSI Mode и загрузчика BCD.

---

## 🖥 Графический интерфейс, пресеты и ПО

Скрипт построен на собственном кастомном GDI+ движке поверх Windows Forms с поддержкой **High-DPI**, тёмной рамкой DWM Windows 11, всплывающими подсказками, кнопкой встроенной справки **`?`** и живыми бейджами текущего состояния каждого параметра в системе (**`Активно`** / **`По умолч.`**).

### Быстрые пресеты

| Пресет | Назначение | Что включает | Особая логика защиты |
| :--- | :--- | :--- | :--- |
| **Киберспорт** (`eSports`) | Онлайн-шутеры с минимальной задержкой | `AntiCheat`, `TCP`, `Defender`, `Bloatware`, `Services`, `UAC`, `Spectre`, `HwSleep`* | **Сохраняет VBS/HVCI**, чтобы не вызывать блокировки или баны в FACEIT AC / Riot Vanguard |
| **Стример** (`Streamer`) | Запись и трансляции (OBS / Discord) | `AntiCheat`, `Bloatware`, `UAC`, `Spectre`, `SharedAudio`, `HwSleep`* | Включает **Совместный режим аудио**, не отключает системные службы захвата |
| **Ноутбук** (`Laptop`) | Игры на лэптопах без перегрева и разряда АКБ | `AntiCheat`, `Defender`, `Bloatware`, `Services`, `UAC`, `Spectre` | **Оставляет `HwSleep` выключенным** для сохранности батареи и охлаждения |
| **ИИ / Dev** (`AI / Dev`) | PyTorch, ComfyUI, Ollama, Docker, WSL2 | `Defender`, `Bloatware`, `UAC`, `Spectre`, `AIOpt`, `HwSleep`* | **Отменяет отключение VBS/Hyper-V**, отключает Thread Director, настраивает `.wslconfig` |
| **Выбрать всё / Снять всё** | Массовое переключение | Все доступные пункты (кроме `NativeNVMe`) | Заблокированный античит не снимается; `NativeNVMe` включается только вручную |

*\* `HwSleep` в пресетах автоматически активируется только на настольных ПК и не включается на ноутбуках.*

### Все 17 опций главного меню

<details>
<summary><b>Развернуть подробный список всех 17 опций и их автоматических предохранителей</b></summary>

1. **`IntegrityScan`** — Глубокая проверка системы (`DISM /ScanHealth` + `/RestoreHealth` при повреждениях + `sfc /scannow`). Включена по умолчанию в интерактивном запуске; автоматически пропускается в `-Unattended`.
2. **`AntiCheat`** — Режим совместимости с античитами (**FACEIT AC**, **Riot Vanguard**, **Easy Anti-Cheat**, **BattlEye**). При обнаружении установленных служб/драйверов античитов в системе **галочка фиксируется принудительно** и блокирует отключение `VBS`/`HVCI`/`ELAM`/`PCA`, `CFG` и `DSOAL`.
3. **`TCP`** — Экстремальная сеть (`TcpAckFrequency=1`, `TcpDelAckTicks=0`, отключение `LSO`/`RSC`/`URO` и модерации прерываний NDIS при 6+ потоках, `Do not use NLA=1` для домашнего QoS).
4. **`VBS`** — Отключение VBS, Изоляции ядра (HVCI), Credential Guard, System Guard, `RunAsPPL`, `hypervisorlaunchtype Off`, компонентов Hyper-V/WSL и `VMQ` (с поддержкой сброса UEFI Lock через `SecConfig.efi`). *Принудительно отменяется, если включены `AIOpt` или `AntiCheat`.*
5. **`Defender`** — Отключение фоновой инспекции Защитника Windows (`DisableBehaviorMonitoring`, `DisableIOAVProtection`, `DisableArchiveScanning`, `WdNisSvc`, `WdNisDrv`, низкий приоритет `MsMpEng.exe`, скрытие щита в трее). *Не меняет `DisableScriptScanning` в режиме античита; требует отключённого Tamper Protection.*
6. **`Bloatware`** — Интерактивный выбор и удаление встроенных UWP-приложений (включая provisioned-пакеты) + установка фонового блокировщика `Eastrica_Persistence_BloatBlocker` и аудита обновлений `Eastrica_PostUpdate_Audit`. *На Dual-CCD AMD X3D (`7900X3D/7950X3D/9900X3D/9950X3D`) автоматически защищает Xbox Game Bar и GamingApp!*
7. **`Services`** — Отключение `WSearch`, `SSDPSRV`, `upnphost`, `FDResPub`, `wisvc` (если нет Insider Preview), перевод `Spooler`, `GameInputSvc` и `XboxGipSvc` в `Manual` (Print-to-PDF и подключённые геймпады продолжают работать).
8. **`IPv6`** — Отключение IPv6 на интерфейсах (`DisabledComponents=17` с сохранением `::1` loopback), Teredo, ISATAP, 6to4 и отвязка `ms_tcpip6`. *Ломает игры Xbox Game Pass (Forza, Sea of Thieves).*
9. **`UAC`** — Отключение запросов UAC (`ConsentPromptBehaviorAdmin=0`, `PromptOnSecureDesktop=0`, `TypeOfAdminApprovalMode=1` на 26H2, `EnableVirtualization=0`, `luafv=4`), отключение SmartScreen. *Сохраняет `EnableLUA=1` ради полной работоспособности UWP, Калькулятора и Microsoft Store.*
10. **`HwSleep`** — Отключение аппаратного сна шин (`ASPM=0`, NVMe NOPPME/timeout `0`, GPU `D3Cold=0`, USB U1/U2/Hub Selective Suspend, `StorPort EnableIdlePowerManagement=0`). *Только для ПК! На ноутбуках подсвечивается янтарным цветом и защищается от опасного применения; отключается на ARM64 и Modern Standby S0.*
11. **`Spectre`** — Снятие программных заплаток Spectre/Meltdown (`FeatureSettings=1`, `FeatureSettingsOverride=3`), `EnableCfg=0`, `DisableTsx=0`. *Применяется ТОЛЬКО на современных CPU с аппаратной защитой (Intel 10th Gen+ / AMD Ryzen 5000+) и выключенном `AntiCheat`.*
12. **`NativeNVMe`** — Включение нативного драйвера `nvmedisk.sys` на Windows 11 `25H2/26H2` (Build `26200+`) через `FeatureManagement\Overrides` + регистрация `SafeBoot` (`Minimal`/`Network`). *Автоматически проверяет наличие `nvmedisk.sys`, системного NVMe-диска, блокирует установку при Intel VMD/RST/RAID и запрашивает/приостанавливает BitLocker.*
13. **`SharedAudio`** — Совместный режим аудио (снимает монопольный захват для совместимости с Discord и OBS). *Если снято — активирует монопольный режим (кроме HDMI/AVR-ресиверов ради Dolby Atmos).*
14. **`DSOAL`** — Разрешает загрузку локального `dsound.dll` через `HKCU\...\CLSID` для аппаратного 3D-звука (EAX) в классических играх 2000-х. *Автоматически блокируется при активном `AntiCheat`.*
15. **`AutoLogon`** — Безопасный автоматический вход в Windows: пароль шифруется и сохраняется через WinAPI `LsaStorePrivateData` в **LSA Secrets** без открытого пароля в реестре. *Пропускается в `-Unattended` / `SYSTEM`.*
16. **`WingetUpgrade`** — Фоновое обновление всех установленных приложений через `winget upgrade --all` (таймаут 5 минут).
17. **`AIOpt`** — Полная перенастройка системы под нейросети, LLM, PyTorch, ComfyUI, Ollama, Docker и WSL2 (см. ниже).

</details>

### Окно выбора дополнительного ПО (13 утилит) + Офлайн-кэш и Авто-NPI

После подтверждения настроек (вне `-Unattended`) открывается отдельное окно выбора утилит с живыми статусами (**`Установлено`**, **`В кэше`**, **`Онлайн`**, **`Winget`**, **`Обновить`** или причинами блокировки). По умолчанию **все галочки сняты**, есть быстрая кнопка **`Рекомендуемые (DX + VC++)`**:

- **DirectX End-User Runtime** *(d3dx9 / xinput / d3dcompiler — CDN Microsoft / Кэш / winget)*
- **Visual C++ Redistributable AIO** *(x86/x64 2005–2022 от abbodi1406 — Кэш / GitHub с проверкой SHA-256)*
- **Process Lasso** *(автонастройка `prolasso.ini`: `OocOn=false` и `GamingMode=false` во избежание конфликтов с Thread Director + опциональные CPU Sets)*
- **LatencyMon** *(тихая установка анализатора DPC/ISR задержек драйверов)*
- **GoInterruptPolicy** *(портативный инспектор MSI/IRQ в `C:\EastricaTools\Tools\GoInterruptPolicy.exe`)*
- **CapFrameX** *(анализатор `1% / 0.1% Low FPS` и графиков фреймтайма)*
- **MSI Afterburner + RTSS** *(зеркала MSI / Guru3D / winget)*
- **NVCleanstall** *(только для GPU NVIDIA, через winget)*
- **Radeon Software Slimmer** *(только для GPU AMD, распаковка в `C:\EastricaTools\RadeonSoftwareSlimmer`)*
- **Display Driver Uninstaller (DDU)** *(через winget)*
- **HIDUSBF** *(распаковка в `C:\EastricaTools\HIDUSBF`; заблокировано в режиме Античита и ИИ)*
- **MSEdgeRedirect** *(перенаправление системного веб-поиска в браузер по умолчанию)*
- **Microsoft Gaming Services** *(через winget `msstore` для Xbox / Game Pass / Dual-CCD X3D)*

> [!NOTE]
> - Все скачанные дистрибутивы проверяются функцией `Test-DownloadedFileIntegrity` (сигнатуры `MZ`/`PE\0\0`, проверка структуры **7z-SFX** и таблиц **ZIP**, опциональный **SHA-256** и проверка **Authenticode**) и сохраняются в `C:\EastricaTools\Cache` для повторного офлайн-развёртывания.
> - **NVIDIA Profile Inspector (NPI)** на видеокартах NVIDIA устанавливается в `C:\EastricaTools\NPI` и настраивается **автоматически** (даже если нажать «Пропустить» в окне ПО или запустить `-Unattended`): делает бэкап текущих профилей (`-exportCustomized`), сливает ваши пользовательские настройки `Base Profile` через XML (сохраняя G-Sync, лимит FPS и т.д.), применяет `.nip`-профиль (`Gaming` или `AI`) и через нативный `nvapi64.dll` (`EastricaNvDrsHelper`) выставляет *Prefer Maximum Performance* для выбранных вручную игр.

### Builder Mode (`Создать Autounattend.xml`)

Кнопка **«Создать Autounattend.xml»** генерирует на Рабочем столе файл автоматической установки Windows 10/11 (`amd64` или `arm64`):
- В фазе `windowsPE` добавляет ключи `LabConfig` для обхода проверок **TPM 2.0, Secure Boot, RAM, Storage и CPU**.
- Сжимает скрипт вместе со всеми выбранными вами галочками в **GZip + Base64** внутри узла `<Extensions>` (не нарушая ограничение Windows Setup в 259 символов на строку команды), распаковывает на этапе `specialize` (с `BypassNRO=1`) и запускает с `-Unattended` на этапе `oobeSystem` (`FirstLogonCommands`).

---

## ⚙️ Подробная архитектура оптимизаций

<details>
<summary><b>1. Аппаратная топология CPU, Электропитание и 0.5 мс таймер (Разделы 8, 8.1, 12, 46)</b></summary>

- **Нативный анализ CPU (`CpuTopologyHelper`):** использует `GetSystemCpuSetInformation` для точного определения гибридных ядер (`EfficiencyClass`), доменов кэша L3 / чиплетов (`LastLevelCacheIndex`) и SMT/HT без неточного парсинга названий моделей.
- **Схема питания:** активирует **Ultimate Performance** (и удаляет накопившиеся дубликаты схем). На платформах с **Modern Standby (`S0`)** автоматически использует `Balanced` + `PowerSetActiveOverlayScheme` (`Best Performance Overlay` `ded574b5-...`).
- **Ноутбуки:** регистрирует задачу `Eastrica_AutoPowerSwitch` (срабатывает при входе и событии `Kernel-Power EventID=105`), переключающую план между `Ultimate` (от сети) и `Balanced` (от батареи), но **блокирующую переключение во время игры** (`GameActive=1`). Настраивает защиту от перегрева в рюкзаке (отключение сети в Standby от батареи и гибернацию через 20 минут сна).
- **Умная парковка и C-States:**
  - Для одночиплетных ПК и гибридных Intel CPU: распарковка Class 0 / Class 1 на `100%`, `EPP = 0`, `IDLESTATEMAX = 0` (глубокие C-States разрешены для пикового Turbo/PBO, пороги `100%/100%`), `PERFAUTONOMOUS = 1`, `PERFAUTONOMOUSWINDOW = 0 мкс`, мгновенная реакция на ввод (`LATENCYHINTPERF`, `LATENCYHINTUNPARK`, `LATENCYHINTEPP = 0`), отмена 30-секундной ротации привилегированных ядер (`HeteroFavoredCoreRotationTimeoutMs = 0`).
  - Для **Dual-CCD AMD X3D (`7900X3D/7950X3D/9900X3D/9950X3D`)**: сохраняет Core Parking (`0%`) со сглаженным гистерезисом (`CPDECREASETIME = 50`, `CPCONCURRENCY = 20%`) и глубоким сном C6 (`70%/30%`), чтобы второй чиплет CCD1 реально парковался драйвером `amd3dvcacheSvc`!
- **Системный таймер 0.507 мс:** на настольных ПК вне режима ИИ включает `GlobalTimerResolutionRequests = 1`, компилирует лёгкий нативный WinExe **`EastricaTimerHolder.exe`** (`0% CPU`, отключает игнорирование фонового таймера Win11 `22H2+` через `PROCESS_POWER_THROTTLING_STATE` `ControlMask=5`) и регистрирует автозапуск через `Eastrica_AutoTimerResolution`.

</details>

<details>
<summary><b>2. Видеоподсистема, GPU, WDDM, HAGS, MPO и DirectX (Разделы 11, 15, 16, 18, 19, 79)</b></summary>

- **Адаптивный HAGS (`HwSchMode`):** `2` (Включено) для современных GPU (NVIDIA RTX 2000+, AMD RX 7000+, Intel Arc A/B) и `1` (Отключено) для старых видеокарт и **AMD RX 9000** (защита от чёрных экранов на RDNA 4).
- **Адаптивный MPO (Multi-Plane Overlay):**
  - На одиночном мониторе (кроме RX 9000): оставляет MPO активным для аппаратного **DirectFlip** и минимального инпут-лага, очищая `OverlayMinFPS` и `MpoDisable` (защита от мерцания при запуске игр).
  - На мультимониторе или AMD RX 9000: отключает MPO через `GraphicsDrivers\DisableOverlays = 1` на Windows 11 `25H2+` (билд `26200+`) или `Dwm\OverlayTestMode = 5` на более ранних сборках + `AMD DisableMultiPlaneOverlay = 1`.
- **DirectX & Flip Model:** сохраняет Fullscreen Optimizations (`GameDVR_FSEBehaviorMode=0`), отключает фоновую запись (`GameDVR_Enabled=0`) и Auto Color Management (`EnableACM=0`), настраивает `DirectXUserGlobalSettings` (`VRROptimizeEnable=1;SwapEffectUpgradeEnable=1;AutoHDREnable=0`) с сохранением `HighPerfAdapter`, инспектирует мониторный `MonitorDataStore` на активный Win11 ACM.
- **Твики драйверов:**
  - **NVIDIA:** отключает `RmDisableGpuASPMFlags=1` на ПК, убирает `DisableDynamicPstate` и `DisableWriteCombining`, отключает Ansel, NGX OTA обновления DLSS, телеметрию FTS/NvTelemetryContainer, расширяет OpenGL кэш до 10 ГБ, освобождает датчики мониторинга (`RmProfilingAdminOnly=0`).
  - **AMD:** отключает `ULPS` и `ASPM L0s/L1` на ПК, включает UMD `ShaderCache` (`32 00`), `StutterMode=0`, `KMD_EnableGfxMidCmdPreemption=1`, многопоточность `DXX`/`DXC`, защищает RDNA 4 (`RX 9000`) от отключения Clock Stretching/Gating, сохраняет `AMD Crash Defender` и `AMD External Events` (FreeSync), отключает оверлейные слои Vulkan (`ImplicitLayers`) от Discord/Overwolf/ReShade/AMD-профайлеров.
- **Автооптимизация библиотек игр (Разделы 36–37):** сканирует **Steam, Epic Games, GOG Galaxy, Ubisoft Connect, EA App, Battle.net, Xbox App / Game Pass** (`XboxGames` и `.GamingRoot`), а также **Riot Games** (для Riot строго GPU-приоритет и отключение EcoQoS без правки IFEO/CFG ради совместимости с Vanguard). Выставляет дискретный GPU (`GpuPreference=2`), отключает `PowerThrottling` (`powercfg /powerthrottling disable`) и (вне режима Античита) `CFG`.
- **Диагностика ReBAR & PCIe (Раздел 79–80):** проверяет фактический размер BAR через WMI `Win32_DeviceMemoryAddress` и `nvidia-smi` (`bar1.total`), а также актуальную скорость и ширину линий PCIe (`DEVPKEY_PciDevice_*`, например `Gen4 x16`).

</details>

<details>
<summary><b>3. Прерывания (MSI Mode) и непересекающийся роутинг IRQ / RSS (Разделы 17, 21, 30, 34)</b></summary>

- Автоматически включает `MSISupported = 1` для GPU, NVMe, USB xHCI, Wi-Fi и GPU HDMI Audio.
- Определяет точный PCI-контроллер xHCI, к которому подключена мышь, и проверяет, не делит ли он контроллер с USB-аудиоустройством:
  - **Контроллер мыши** (если не делит шину с USB Audio и есть 2+ P-ядра): привязывается к **1 выделенному физическому P-ядру** (`MessageNumberLimit=1`, `DevicePolicy=4`, `DevicePriority=3`).
  - **Видеокарта NVIDIA:** получает многоядерную маску физических P-ядер / CCD0 **без Core 0 и без ядра мыши** (`DevicePolicy=4`, `DevicePriority=3`). Для AMD Radeon и Intel Arc оставляется штатная балансировка (`DevicePolicy=0`).
  - **Сетевая карта:** `RSS` привязывается к нижним свободным P-ядрам (`Set-NetAdapterRss -Profile Closest`, ниже ядра мыши и `BackgroundEcoMask`); Wi-Fi IRQ выводятся на свободные P-ядра (`DevicePriority=1`); вторичные xHCI контроллеры изолируются от ядра мыши.
  - **NVMe:** `DevicePolicy=5` (Spread по ядрам без жёсткой маски), `DevicePriority=2` (Normal).
  - **Софт охлаждения и RGB (Раздел 12):** помпы/вентиляторы (`FanControl`, `NZXT CAM`, `L-Connect`, `Corsair.Service` и др.) получают `Below Normal (5)` и маску вне Core 0 и ядра мыши; RGB-подсветка (`Armoury Crate`, `iCUE`, `Razer Synapse`, `LGHUB`, `SignalRGB` и др.) переводится в `Idle (1)`, `IoPriority=0`, `PagePriority=1` и выносится в `BackgroundEcoMask`.

</details>

<details>
<summary><b>4. Сетевой стек, DNS и корпоративный щит Брандмауэра (Разделы 20–24, 32, 44, 45)</b></summary>

- **Сетевые адаптеры:** отключение `EEE`, `Green Ethernet`, `GigaLite`, `ULPMode`, `FlowControl`, `PowerSavingMode`, `PacketCoalescing`, `WakeOnMagicPacket`/`Pattern`, `PnPCapabilities=24`; настройка буферов `512 Rx / 256 Tx`, `2/4` очереди RSS, условное отключение `LSO`/`RSC`/`USO`/модерации прерываний только при `OptTCP`.
- **TCP/IP & AFD:** алгоритм **CUBIC Low-Jitter**, `icw=32` (`Set-EastricaTcpInitialWindow`), `autotuninglevel=normal`, `ecncapability=disabled`, `timestamps=disabled`, `fastopen=enabled`, `pacingprofile=slowstart`, `rack=enabled`, `taillossprobe=enabled`, `neighborcachelimit=4096`, `FastSendDatagramThreshold=1500`, `DoNotHoldNICBuffers=1`.
- **Чистка протоколов:** отключение `LLMNR`, `mDNS`, `WPAD`, `NetBIOS/LMHOSTS`, `SMBv1`, включение `SMB Traffic Compression` (Win11), кэш DNS `MaxCacheTtl=86400` / `MaxNegativeCacheTtl=0`, метрика `5` для основного адаптера.
- **Брандмауэр-щит:**
  - Отключение уязвимых встроенных групп правил (WinRM, RDP, RRAS, Public File & Printer Sharing).
  - Блокировка входящих портов из внешнего интернета (WAN) — **SMB (139/445), RPC (135/593), IPsec/IKE (500/4500/1701), PPTP, Teredo, LLMNR/SSDP/mDNS/WSD, БД (1433/3306/5432/6379/27017), Memcached (11211), Docker/Kubernetes (2375/6443), RDP/VNC/TeamViewer/AnyDesk/RustDesk, локальных ИИ-движков (11434/8188/7860/1234/8888) и Dev-серверов (3000/5000/8000/8080)** — при **полном сохранении локальной сети (LAN) и игровых VPN (Hamachi `25/8`, Radmin VPN `26/8`, Tailscale/CGNAT `100.64/10`)**.
  - Блокировка исходящих соединений в интернет по порту `445` (**Anti-NTLM UNC Leak**) и отключение службы `WebClient` (WebDAV), активация **Stealth Mode** (игнор закрытых портов и входящего WAN Ping ICMP), блокировка выхода в сеть телеметрическим процессам (`CompatTelRunner`, `DeviceCensus`, `WerFault`, `SIHClient` и др.).

</details>

<details>
<summary><b>5. Ввод (Мышь/Клавиатура 4K–8K Hz), Аудиостек, Хранилище и ОЗУ (Разделы 25–31, 66–67, 70)</b></summary>

- **Мышь и клавиатура:** чистый ввод 1:1 (`MouseSpeed=0`, `MouseSensitivity=10`, немедленное WinAPI `SPI_SETMOUSESPEED` / `SPI_SETMOUSE`), `RawMouseThrottleEnabled=0`, кольцевой буфер `MouseDataQueueSize=200` (под 4K–8K Hz), `KeyboardDataQueueSize=150`, отключение FilterKeys/StickyKeys и Win11 Dynamic Lighting polling, `USERPostMessageLimit=65536`, расширение Desktop Heap (`SharedSection=1024,20480,2048`) и `MaxRequestThreads=64` в `csrss.exe`, очистка фантомных PnP-устройств периферии.
- **Аудиостек:** MMCSS `Audio` / `Capture` / `Games` / `Pro Audio` (`Latency Sensitive=True`), `audiodg.exe` на `High CPU/IO` + `PagePriority=5` + без EcoQoS, отключение улучшений звука (`SysFx=1`) и Audio Ducking, отключение таймеров простоя `PortCls` на стационарных ПК (с защитой ноутбуков, S0, SmartAmp и USB-аудио), сохранение поддержки Dolby Atmos на HDMI/AVR.
- **Накопители и память:**
  - Глобальное и **по-томное** отключение коротких имён NTFS `8.3`, отключение `LastAccessUpdate`, автоматическое компактирование раздувшегося журнала **NTFS USN (> 64 МБ)** на несистемных томах, отключение `storqosflt` (вне виртуализации), `IoLatencyCap=0`, включение `Write-Cache` на SSD/NVMe, проверка `BypassIO` на всех томах.
  - Освобождение **7 ГБ** `Reserved Storage` (с поддержкой отката), отключение `PageCombining` и `ApplicationPreLaunch`, адаптивное управление `MemoryCompression` (выкл. при `>=32 ГБ` ОЗУ), `SysMain` + автологгер `ReadyBoot` (выкл. на SSD/NVMe при `>=16 ГБ` ОЗУ), динамический расчёт `pagefile.sys`, отключение `SwapfileControl`, выдача привилегий `SeLockMemoryPrivilege` и `SeManageVolumePrivilege`.

</details>

<details>
<summary><b>6. Приватность, Политики Win 11 25H2/26H2, Браузеры и Режим ИИ (Разделы 33, 40–41, 47–54, 60–63, 68–69)</b></summary>

- **Windows 11 24H2–26H2 & Приватность:** политики отключения **Recall** (`DisableAIDataAnalysis=1`, `AllowRecallEnablement=0`, `AllowRecallExport=0`, удаление компонента DISM + отключение задач), **Click to Do**, **Copilot / Copilot Cowork**, **ИИ-функций Блокнота и Paint**, **CloudContent** (`DisableGetStarted`, `DisableCloudOptimizedContent`, `DisableSpotlightCollectionOnDesktop`), **DragTray**, **ShouldPrelaunchFileExplorer**, **Phone Link Companion**, скрытие страницы «Главная» в Параметрах (`SettingsPageVisibility=hide:home`), отключение облачного **Windows Backup (`EnableWindowsBackup=0`)** и **PITR-снимков**, запрет принудительной автомиграции в **New Outlook**, блокировка **UEFI WPBT** (`DisableWpbtExecution=1`) и скачивания драйверов через Windows Update.
- **Браузеры и лаунчеры:** политики Zero-Idle и запрет локальных GenAI-моделей для Chrome/Edge/Brave, очистка фоновых демонов Brave, внедрение ускоряющих флагов в ярлыки Chromium/Electron (без ломки ANGLE Vulkan/аудиомикшера), генерация `user.js` для Firefox (WebRender, GPU-процесс, отключение `accessibility` и телеметрии, лимит кэша RAM 512 МБ), аппаратное ускорение в Steam, Discord, Battle.net, Epic Games и Spotify.
- **Режим ИИ (`OptAI`):** `.wslconfig` (`80%` RAM, `8 GB` swap, `sparseVhd=true`, `dnsTunneling=true`, `autoMemoryReclaim=dropcache`), кэши `C:\AI_Cache` (защита PyTorch/Triton/CUDA от кириллицы и пробелов), установка **Ninja Build**, системные переменные для **PyTorch** (`PYTORCH_CUDA_ALLOC_CONF`, `CUDA_MODULE_LOADING=LAZY`, `CUBLAS_WORKSPACE_CONFIG`), **Ollama** (`OLLAMA_KV_CACHE_TYPE=q8_0`, `OLLAMA_FLASH_ATTENTION=1`), **HuggingFace** (`HF_HUB_ENABLE_HF_TRANSFER=1`), **ONNX TensorRT**, отключение телеметрии AI-библиотек, `LongPathsEnabled=1`, `Developer Mode`, `TdrDelay=60`, `nvidia-smi -pm 1`, Large Pages и снятие митигаций для нативных движков (с автоматической защитой Electron-оболочек вроде `Docker Desktop.exe`), плюс интерактивный выбор папок с моделями GGUF/Safetensors и нестандартных `.exe`.

</details>

---

## 🧰 Набор утилит и Eastrica Thread Director

Помимо системного тюнинга скрипт устанавливает в `C:\EastricaTools\Scripts` набор инструментов и интегрирует их в контекстное меню Windows (ПКМ):

### 1. Eastrica Thread Director (Динамический изолятор игр)
Работает в фоне с нулевой нагрузкой на процессор (`0% CPU`), реагируя на аппаратные события **`WinEventHook`**:
- **Двойной захват игр:** автоматически распознаёт как полноэкранные/borderless игры, так и **оконные игры** из списка `KnownGames` (собирается в Разделах 36–37 по 8 игровым лаунчерам + ручному выбору `.exe` + ПКМ запуска).
- **Умная изоляция:** выдаёт игре приоритет `Above Normal` и мягко закрепляет её на `P-Cores / CCD0` через **`SetProcessDefaultCpuSets`** (при этом на время матча поднимает `PROCTHROTTLEMIN` до `100%` от сети), а фоновые браузеры, мессенджеры и лаунчеры переводит в `EcoQoS` + `Below Normal` + `IoPriority=0` + `MemoryPriority=1` на E-ядра (кроме приложений из **Whitelist**: `discord`, `telegram`, `obs64`, `ts3client` и т.д.).
- **Eastrica Anti-Cheat Guard:** если при нажатии кнопки запуска активна служба античита (`vgc`, `FACEIT`, `EasyAntiCheat`, `BEService`), предлагает **Безопасный режим** (оптимизирует только фон, мониторы и Explorer без обращения `OpenProcess` к процессу игры).
- **Гибкие настройки и трей-меню:**
  - Временное скрытие Explorer (`SW_HIDE`) и отключение дополнительных мониторов (`DisplaySwitch`) с точным восстановлением топологии.
  - Изоляция `explorer.exe` на E-ядра и `dwm.exe` на P-Cores; безопасный отказ от ACPI-батареи на ноутбуках (с защитой ASUS/Lenovo/Razer/Alienware).
  - **Монитор таймера и джиттера** в трее (живой опрос `NtQueryTimerResolution` и фактического джиттера `Sleep(1)`).
  - **Менеджер правил игр и исключений** в трее (`ThreadDirector_UserRules.json`).
  - Автоматический **Smart RAM Flush** при свободном ОЗУ `< 1500 МБ` с кулдауном 60 сек (автоблокируется на ПК с `<= 16 ГБ` ОЗУ).
  - **Аварийное восстановление:** горячая клавиша **`Ctrl + Shift + F12`** + задача страховки `Eastrica_DirectorRecovery` при входе в систему (вернёт батарею, мониторы, Explorer и `PROCTHROTTLEMIN` даже после BSOD или краша).
  - Живая синхронизация квантов планировщика (`Win32PrioritySeparation = 38`) через `NtSetSystemInformation(39)` и on-demand SYSTEM-задачу `Eastrica_SyncPrioritySep`.

### 2. Контекстные меню Рабочего стола и файлов

- **Меню Рабочего стола `Eastrica Tools`:**
  - `Eastrica Thread Director` *(либо `Остановить ИИ и очистить память` в режиме ИИ, либо `Steam (Компактный режим)` в режиме Античита)*
  - `Очистка` → **Быстрая очистка RAM и VRAM** (`FastMem.dll`) | **Очистить мусор и кэши** (21-этапный GUI-очиститель `ClearJunk` с подсчётом освобождённых МБ/ГБ)
  - `Система` → **Перезапустить Explorer** | **Тумблер MPO** *(с живой индикацией ✔/❌)* | **Восстановить максимальную герцовку (Hz)** | **Тест частоты опроса мыши (Raw Input Hz до 8000Hz с замером Jitter)** | **Реанимация Центра обновлений**
  - `Режим звука (AVR)` *(появляется при наличии многоканальной/AVR/Atmos аудиоподсистемы)* → **Стерео 2.0** | **7.1 Surround (автодетект каналов)** | **Dolby Atmos for Home Theater**
- **Меню Рабочего стола `Eastrica Tools Extra`:**
  - `Режим питания` → **Максимальная производительность** | **Сбалансированный режим**
  - `Службы` → **Принтер (Вкл/Выкл полного стека и WSD/SSDP)** | **Bluetooth (Вкл/Выкл)** | **Перезапуск звука (Фикс багов + удаление мёртвых аудио-выходов)**
  - `Сеть и DNS` *(DoH + DoT шифрование)* → **Гибридный DNS** *(циклический перебор Control D / AdGuard / NextDNS / Mullvad в Chromium + Firefox и подбор самого быстрого DNS по пингу для сетевой карты)* | **Cloudflare (1.1.1.1)** | **AdGuard** | **Quad9** | **Сбросить на DHCP**
  - `Варианты перезагрузки` → **Перезагрузка в безопасный режим (одноразовый auto-clear)** | **Перезагрузка в BIOS (UEFI)**
- **Меню файлов `.EXE` и `.LNK`:**
  - `Запуск с Eastrica Thread Director` *(на `.exe` и `.lnk`)*
  - `Блокировать / Разрешить сеть (Брандмауэр)` *(на `.exe` — тумблер блокировки входящего и исходящего трафика в 1 клик)*

---

## 💻 Параметры командной строки (CLI)

Скрипт поддерживает полноценное управление из терминала, планировщика и систем развёртывания:

| Параметр | Тип | Описание |
| :--- | :--- | :--- |
| `-Unattended` | `Switch` | Тихий автономный режим без GUI-диалогов и пауз (пропускает выбор игр/папок, AutoLogon и окно 13 программ; NPI на NVIDIA выполняется автоматически). При ошибках завершается с `exit 1`. |
| `-ProfilePath <путь>` | `String` | Загрузка сохранённых опций из JSON-файла (экспортированного через GUI или `-ExportProfile`). |
| `-ExportProfile <путь>` | `String` | Экспортирует текущую/загруженную конфигурацию чекбоксов (с учётом авто-детекта античитов) в JSON-файл и сразу завершает работу без оптимизации. |
| `-WhatIf` | `Switch` | **Пробный прогон (Dry-Run)**: показывает все шаги (`[WHATIF]`) и итоговую сводку без создания бэкапа и без каких-либо изменений в системе. |
| `-AuditOnly` | `Switch` | **Режим сухого аудита**: проверяет состояние ОС и выводит `[OK]` / `[DRIFT]` (питание, живой WMI VBS/HVCI, HAGS, MPO + `dxdiag MaxPlanes`, `DirectXUserGlobalSettings`, MMCSS, SMB1/Compression, индексы питания CPU, политики Win11/26H2, `WSAIFabricSvc`, `ReadyBoot`, BCD, BitLocker). |
| `-Rollback` | `Switch` | Запускает откат по последнему бэкапу из `C:\EastricaTools\Backups` прямо из CLI. |
| `-RollbackCategory <имя>` | `String` | Категория выборочного отката при `-Rollback`: `All` *(по умолчанию)*, `Network`, `Services`, `NVMe`, `Policies`, `ContextMenu`. |
| `-DisableCplspcon` | `Switch` | Принудительное отключение службы `cplspcon` (Intel HDCP) даже при наличии активного Intel GPU. |

### Примеры использования CLI

```powershell
# 1. Проверить текущую систему после обновлений Windows (без изменений ОС)
.\EastricaUltimateWindowsOptimizer.ps1 -AuditOnly

# 2. Сделать пробный прогон (Dry-Run) с конкретным профилем
.\EastricaUltimateWindowsOptimizer.ps1 -ProfilePath ".\MyEsportsProfile.json" -WhatIf

# 3. Запустить полностью автономную оптимизацию по сохранённому профилю
.\EastricaUltimateWindowsOptimizer.ps1 -ProfilePath ".\MyEsportsProfile.json" -Unattended

# 4. Экспортировать текущую конфигурацию опций в JSON без запуска
.\EastricaUltimateWindowsOptimizer.ps1 -ExportProfile ".\ExportedProfile.json"

# 5. Выборочно откатить только сетевые настройки (или политики 26H2 / NVMe / службы / контекстное меню)
.\EastricaUltimateWindowsOptimizer.ps1 -Rollback -RollbackCategory Network -Unattended

# 6. Полный автоматический откат системы из командной строки
.\EastricaUltimateWindowsOptimizer.ps1 -Rollback -Unattended
```

---

## 📊 Диагностика, отчётность и артефакты

После выполнения скрипт формирует подробный технический отчёт в консоли и сохраняет структурированные файлы:

- **Сравнение метрик «ДО → ПОСЛЕ»:** нагрузка DPC (`%`), очередь DPC/сек, свободная ОЗУ (`MB`), количество активных служб и разрешение таймера ядра (`ms`).
- **Аппаратный аудит:** 7-дневный анализ ошибок `WHEA-Logger` (с выявлением сбойных APIC ID ядер, ошибок шины PCIe и памяти), проверка частоты ОЗУ (XMP/EXPO vs JEDEC), статус **Resizable BAR**, скорость/ширина линий **PCIe**, состояние **DirectStorage BypassIO**, предупреждение о **Win11 ACM** и живой **Post-Check**.
- **Создаваемые файлы:**
  - `C:\EastricaTools\Eastrica_LastReport.html` *(и копия `<BackupDir>\Eastrica_Report.html`)* — автономный HTML-отчёт.
  - `C:\EastricaTools\Eastrica_Log_<Timestamp>.txt` и `C:\EastricaTools\Eastrica_ErrorTrace.log` — полные логи шагов и трассировки ошибок.
  - `C:\EastricaTools\Cache\` — локальный кэш проверенных установщиков.
  - `C:\EastricaTools\Backups\Backup_<Timestamp>\` — полный снимок системы до оптимизации.
  - `%USERPROFILE%\Desktop\Eastrica_Manual_Guide.txt` — подробное руководство пользователя (на русском или английском языке в зависимости от локали системы), включая инструкции по BIOS, ОЗУ, дисплеям, ноутбукам, ИИ и устранению неполадок.

---

## 🔄 Полный и выборочный откат

Скрипт создаёт **4 независимых механизма возврата системы** в исходное состояние:

1. **В 1 клик через GUI (Деинсталляция):**
   Запустите скрипт, нажмите на иконку корзины **`🗑`** в правом верхнем углу окна. Утилита выполнит `Eastrica_Complete_Rollback.cmd`, остановит задачи и держатель таймера, удалит контекстные меню, ключи `Eastrica`, путь Ninja из `PATH` и полностью удалит папку `C:\EastricaTools`.
2. **Полный мастер-откат вручную:**
   Запустите от имени Администратора файл `C:\EastricaTools\Backups\Backup_<Дата>\Eastrica_Complete_Rollback.cmd` — выполнит 8-этапный возврат реестра, профиля NVIDIA, драйверов (DISM), загрузчика BCD, служб, сетевого стека (с сохранением статических IPv4/шлюзов/DNS), устройств и переменных среды.
3. **Точечный или выборочный откат реестра:**
   Запустите из CLI `.\EastricaUltimateWindowsOptimizer.ps1 -Rollback -RollbackCategory <All|Network|Services|NVMe|Policies|ContextMenu>` или напрямую `Eastrica_Registry_Rollback.ps1`.
4. **Точка восстановления Windows:**
   `Win + R` → `rstrui.exe` → выберите точку `Eastrica_Full_Backup_<Дата>`.

---

## ❓ Частые вопросы (FAQ)

<details>
<summary><b>У меня появились статтеры в первые 5 минут после оптимизации — это нормально?</b></summary>
  
Да. При первом запуске (или после обновления видеодрайвера) скрипт очищает старый кэш шейдеров DirectX/NVIDIA/AMD. В первые 5–10 минут игры драйвер заново компилирует чистый кэш под актуальную систему — затем фреймтайм стабилизируется. При повторных прогонах без смены версии видеодрайвера кэш шейдеров сохраняется автоматически.
  
</details>

<details>
<summary><b>Безопасен ли скрипт для Riot Vanguard (Valorant), FACEIT AC, EAC и BattlEye?</b></summary>
  
Да. Скрипт автоматически обнаруживает службы/драйверы этих античитов, принудительно блокирует режим совместимости в GUI, отменяет отключение VBS/HVCI/ELAM/PCA/Spectre/DSE, отключает `DSOAL` и `HIDUSBF`, сохраняет журналы событий античитов, а `Thread Director` предлагает безопасный режим без модификации процесса игры.
  
</details>

<details>
<summary><b>Нужно ли запускать ISLC или Process Lasso ProBalance вместе с Eastrica?</b></summary>
  
Нет. На стационарных ПК `GlobalTimerResolutionRequests = 1` + нативный `EastricaTimerHolder.exe` удерживают системный таймер `~0.5 мс` с нулевой нагрузкой, а `ProBalance` в Process Lasso отключается автоматически (`OocOn=false`), чтобы не конфликтовать с `Eastrica Thread Director`.
  
</details>

<details>
<summary><b>Почему на моём Dual-CCD AMD Ryzen X3D не удалился Xbox Game Bar и осталась парковка ядер?</b></summary>
  
На процессорах `7900X3D`, `7950X3D`, `9900X3D` и `9950X3D` драйвер `amd3dvcacheSvc` использует связку с Xbox Game Bar и механизм Core Parking для усыпления второго чиплета (CCD1) в C6. Скрипт автоматически защищает эти компоненты на Dual-CCD X3D, чтобы игры не вытекали на не-3D-кэш ядра.
  
</details>

<details>
<summary><b>Что делать, если после крупного обновления Windows (26H2 / 27H2) часть настроек сбросилась?</b></summary>
  
Задача `Eastrica_PostUpdate_Audit` автоматически проверяет смену номера сборки Windows Update и предупреждает о дрейфе политик, а `Eastrica_Persistence_BloatBlocker` восстанавливает ключевые HKLM-политики (Recall, Copilot, Edge, Windows Backup, Spotlight, Search) при каждом входе. Также можно в любой момент выполнить проверку командой `.\EastricaUltimateWindowsOptimizer.ps1 -AuditOnly`.

</details>

---

<div align="center">

Разработка: **[@eastrica_uz](https://t.me/eastrica_uz)**

</div>
