# Прошивка ESP32-C3 Super Mini — v1.1.0

Целевая плата: ESP32-C3 Super Mini, Flash 4 МиБ. Профиль S3 к этому комплекту не относится.

## Подготовка

Обесточьте PZEM и отсоедините его UART перед первым USB подключением. Распакуйте ZIP с прошивкой, откройте PowerShell в этой папке и установите esptool. Замените `COMx` в командах на порт своей платы. Если плата не отвечает, удерживайте BOOT, кратко нажмите RESET, отпустите BOOT и проверьте номер порта ещё раз.

```powershell
py -m pip install "esptool>=5,<6" pyserial
py -m esptool --chip esp32c3 --port COMx flash-id
py -m esptool --chip esp32c3 --port COMx read-flash 0 0x400000 flash-backup.bin
```

Продолжайте после подтверждения ESP32-C3 с Flash 4 МиБ и успешного создания резервной копии. В ней могут находиться настройки, данные сопряжения и измерения. Храните её локально.

## Установка и обновление

| Файл | Адрес |
| --- | ---: |
| `bootloader.bin` | `0x0000` |
| `partitions.bin` | `0x8000` |
| `firmware.bin` | `0x10000` |

При совпадающей разметке для обновления достаточно записать приложение. Это сохраняет NVS и LittleFS.

```powershell
py -m esptool --chip esp32c3 --port COMx write-flash 0x10000 firmware.bin
```

Для первой установки запишите три файла отдельно.

```powershell
py -m esptool --chip esp32c3 --port COMx write-flash --flash-mode dio --flash-size 4MB --flash-freq 80m 0x0000 bootloader.bin 0x8000 partitions.bin 0x10000 firmware.bin
```

Объединённый `merged-flash.bin` рассчитан на запись с `0x0000` на чистую плату. Он включает промежуток с NVS. Для обновления используйте отдельный `firmware.bin`.

## Электрическая безопасность

Подтвердите согласование уровней UART в обоих направлениях и гальваническую развязку PZEM. ESP32 использует GPIO 3,3 В. Если схема не подтверждена, оставьте PZEM обесточенным и отсоедините TX/RX на время USB-проверки. Не подключайте сетевое напряжение к GPIO или USB.

По умолчанию UART PZEM выключен. После подтверждения схемы включите его через USB. Закройте приложение, если оно держит COM-порт.

```powershell
py powerlab.py --port COMx sensor-enable --confirm
```

На новой плате инициализируйте LittleFS, только если готовы стереть существующие файлы в этом разделе.

```powershell
py powerlab.py --port COMx format --confirm
```

## Проверка файлов

Сверьте SHA-256 по файлу `SHA256SUMS.txt`. Таблица разделов — `partitions.csv`.
