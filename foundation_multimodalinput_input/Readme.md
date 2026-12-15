# foundation/multimodalinput/input

Патчи службы ввода (MMI) для oneir (x86_64, реальное железо). Применять к `foundation/multimodalinput/input` по порядку номеров.

```bash
git -C foundation/multimodalinput/input apply ../../../oneir/oneir_patches/foundation_multimodalinput_input/0001-pointer-drawing-on-x86.patch
git -C foundation/multimodalinput/input apply ../../../oneir/oneir_patches/foundation_multimodalinput_input/0002-cursor-without-vsync.patch
```
Откат — `apply --reverse` в обратном порядке.

## 0001-pointer-drawing-on-x86

`multimodalinput_mini.gni`: на x86_64 сборка считается эмулятором (`is_emulator`), и `input_feature_pointer_drawing` выключается. Тогда `libcursor_drawing_adapter.z.so` собирается из пустой `i_pointer_drawing_manager.cpp`: адаптер грузится, но курсор не рисуется, `hidumper -s 3101 -a '-c'` отвечает `Pointer device does not support`, в RS нет узла курсора. Патч комментирует это условие.

После применения: `./oneir/make.sh --reload multimodalinput` и пересборка группы. Define `OHOS_BUILD_ENABLE_POINTER_DRAWING` меняет раскладку классов **во всех** модулях MMI — заливать на стенд весь набор (`libmmi-server`, `libmmi-client`, `libcursor_drawing_adapter`, `libmmi_mouse_event_normalizer`, `libmmi_touch_gesture_manager`, `libmmi_joystick_event_normalization` и др.), сверяя `md5`. Иначе SIGSEGV в `InputWindowsManager::UpdateTargetPointer` при первом движении мыши.

## 0002-cursor-without-vsync

`service/window_manager/src/pointer_drawing_manager.cpp`:

- `GetCursorBlurEnabled()` читает параметр `rosen.multimodalinput.pc.support_blur_cursor` (по умолчанию `true`). В режиме размытия стрелка рисуется и двигается только по VSync, а VSync до MMI на стенде не доходит. Поле, которое возвращалось раньше, обновляется лишь после удачного перемещения — замкнутый круг, параметр не читался никогда.
- `RenderThreadLoop()`: при неудачной подписке на VSync поток не выходит, а запускает цикл задач без неё (иначе курсор не двигается).

Работает вместе с параметром в `oneir/rootfs/vendor/etc/param/oneir.para`:
```
rosen.multimodalinput.pc.support_blur_cursor=false
```

Пересобрать: `libcursor_drawing_adapter.z.so` (группа `multimodalinput`).
