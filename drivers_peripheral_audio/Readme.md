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
