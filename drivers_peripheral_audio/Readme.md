## 0001-alsa-vendor-capture-descPins-and-GetSceneDev.patch
Штатный ALSA vendor-адаптер (`audio/supportlibs/alsa_adapter/src/vendor_*.c`) не собирается
с `drivers_peripheral_audio_feature_alsa_lib = true`:

1. `vendor_capture.c`: `use of undeclared identifier 'descPins'` в `CaptureSelectSceneImpl`
   (тело из master, где descPins — параметр; сигнатура старая). Исправлено по образцу
   `vendor_render.c`: `handleData->captureMode.hwInfo.deviceDescript.pins`.
2. Линковка: `undefined symbol: CaptureGetSceneDev` (и `RenderGetSceneDev`). Объявлены в
   `alsa_snd_*.h`, вызываются в `alsa_snd_*.c`, но не определены нигде в drivers_peripheral —
   ожидаются от платы (пример: `device/board/revoview/wukong100/audio_alsa`). Добавлены
   реализации: все сцены → `-1` (первое подходящее PCM-устройство карты). Для ноутбуков
   отдельного PCM под звонки (модем) нет, VoIP идёт через то же устройство.

- Обе ошибки есть в OpenHarmony-7.0-Release (141a70d85, 2026-12-03); п.1 в master исправлен
  сменой сигнатуры (e36926c4f), п.2 в master тоже не определён.
- Применить:  `git -C drivers/peripheral apply ../../oneir/oneir_patches/drivers_peripheral_audio/0001-alsa-vendor-capture-descPins.patch`
- Откатить:   `git -C drivers/peripheral apply --reverse ../../oneir/oneir_patches/drivers_peripheral_audio/0001-alsa-vendor-capture-descPins.patch`
- Пересобрать: `ninja -C out/oneir oneir:audio` (цель `//drivers/peripheral/audio:hdi_audio`).

---

## 0002-alsa-render-low-latency-buffer.patch
Настройка (не исправление ошибки): буфер и период PCM вывода ALSA-адаптера под десктопный
движок `audio_server`.

`audio/supportlibs/alsa_adapter/src/alsa_snd_render.c`:
- `AUDIO_BUFFER_TIME_DEF` 500000 → **80000** мкс (буфер 80 мс);
- `AUDIO_PERIOD_TIME_DEF` 100000 → **20000** мкс (период 20 мс).

Почему: штатные значения рассчитаны на SoC, где HAL пишет крупными блоками. Движок HPAE
(`audio_server`) отдаёт HAL кадры по 1024 сэмпла (~23 мс при 44100 Гц). При периоде 100 мс
`avail_min` = период, и блокирующая запись каждый раз ждала освобождения 100 мс, а клала 23 мс:
`RenderFrame ... cost: [100]ms`, буфер пустел, срывы (`avail_max` > `buffer_size`), звук рваный.
С периодом 20 мс (< кадра движка) запись не блокируется дольше нужного, срывов нет
(`period_size: 882`, `buffer_size: 3528`, `avail_max: 0`), задержка вывода ~80 мс.

- Проверка: во время воспроизведения
  `cat /proc/asound/card0/pcm0p/sub0/hw_params` (period/buffer) и `.../status` (`avail_max`),
  в hilog не должно быть `AudioRenderSink::RenderFrame ... cost: [100]ms`.
- Захват (`alsa_snd_capture.c`) не менялся.
- Применить:   `git -C drivers/peripheral apply ../../oneir/oneir_patches/drivers_peripheral_audio/0002-alsa-render-low-latency-buffer.patch`
- Откатить:    `git -C drivers/peripheral apply --reverse <тот же путь>`
- Пересобрать: `ninja -C out/oneir oneir:audio_hal` (библиотека `/vendor/lib64/libaudio_render_adapter.z.so`).
- Патч независим от 0001 (другой файл), порядок применения не важен.
