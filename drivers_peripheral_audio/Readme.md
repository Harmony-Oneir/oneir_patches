## 0001-alsa-vendor-capture-descPins.patch
Сборка HAL с `drivers_peripheral_audio_feature_alsa_lib = true` падает:
`vendor_capture.c: use of undeclared identifier 'descPins'` в `CaptureSelectSceneImpl`.
Тело функции из новой версии (где descPins — параметр), сигнатура — старая (handleData).
Исправлено по образцу `vendor_render.c`: берём `handleData->captureMode.hwInfo.deviceDescript.pins`.

- Ошибка есть в OpenHarmony-7.0-Release (141a70d85, 2026-12-03); в master исправлено сменой сигнатуры (e36926c4f).
- Применить:  `git -C drivers/peripheral apply ../../oneir/oneir_patches/drivers_peripheral_audio/0001-alsa-vendor-capture-descPins.patch`
- Откатить:   `git -C drivers/peripheral apply --reverse ../../oneir/oneir_patches/drivers_peripheral_audio/0001-alsa-vendor-capture-descPins.patch`
- Пересобрать: `ninja -C out/oneir oneir:audio` (цель `//drivers/peripheral/audio:hdi_audio`).
