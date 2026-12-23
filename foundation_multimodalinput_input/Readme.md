# foundation/multimodalinput/input

Патчи службы ввода (MMI) для oneir (x86_64, реальное железо). Применять к `foundation/multimodalinput/input` по порядку номеров.

```bash
git -C foundation/multimodalinput/input apply ../../../oneir/oneir_patches/foundation_multimodalinput_input/0001-pointer-drawing-on-x86.patch
git -C foundation/multimodalinput/input apply ../../../oneir/oneir_patches/foundation_multimodalinput_input/0002-cursor-without-vsync.patch
```
Откат — `apply --reverse` в обратном порядке.

---

## 0001-pointer-drawing-on-x86

`multimodalinput_mini.gni`: на x86_64 сборка считается эмулятором (`is_emulator`), и `input_feature_pointer_drawing` выключается. Тогда `libcursor_drawing_adapter.z.so` собирается из пустой `i_pointer_drawing_manager.cpp`: адаптер грузится, но курсор не рисуется, `hidumper -s 3101 -a '-c'` отвечает `Pointer device does not support`, в RS нет узла курсора. Патч комментирует это условие.

После применения: `./oneir/make.sh --reload multimodalinput` и пересборка группы. Define `OHOS_BUILD_ENABLE_POINTER_DRAWING` меняет раскладку классов **во всех** модулях MMI — заливать на стенд весь набор (`libmmi-server`, `libmmi-client`, `libcursor_drawing_adapter`, `libmmi_mouse_event_normalizer`, `libmmi_touch_gesture_manager`, `libmmi_joystick_event_normalization` и др.), сверяя `md5`. Иначе SIGSEGV в `InputWindowsManager::UpdateTargetPointer` при первом движении мыши.

---

## 0002-cursor-without-vsync

`service/window_manager/src/pointer_drawing_manager.cpp`:

- `GetCursorBlurEnabled()` читает параметр `rosen.multimodalinput.pc.support_blur_cursor` (по умолчанию `true`). В режиме размытия стрелка рисуется и двигается только по VSync, а VSync до MMI на стенде не доходит. Поле, которое возвращалось раньше, обновляется лишь после удачного перемещения — замкнутый круг, параметр не читался никогда.
- `RenderThreadLoop()`: при неудачной подписке на VSync поток не выходит, а запускает цикл задач без неё (иначе курсор не двигается).

Работает вместе с параметром в `oneir/rootfs/vendor/etc/param/oneir.para`:
```
rosen.multimodalinput.pc.support_blur_cursor=false
```

Пересобрать: `libcursor_drawing_adapter.z.so` (группа `multimodalinput`).

---

## 0003-touchpad-client-fd.patch

Окна приложений закрываются примерно через 3 секунды работы с тачпадом ноутбука. Мышью ошибка не воспроизводится, а если ничего не трогать, приложение работает.

В журнале:

```
SCBSceneSession: on sessionException errorReason: NotifyWindowStateErrorFromMMI
AppMS: kill pid ..., Kill Reason:ClearSession
UDSServer: Session not found. fd:-1
```

**Причина**

Тачпад посылает служебные события `POINTER_ACTION_TOUCHPAD_ACTIVE` с источником `SOURCE_TYPE_TOUCHPAD`. Функция `UpdateMouseTarget` назначает им настоящее окно под курсором, то есть окно приложения и его `pid`.

Функция `EventDispatchHandler::GetClientFd` ищет разъём получателя по `pid` только для `SOURCE_TYPE_TOUCHSCREEN` и `SOURCE_TYPE_MOUSE`. Событие тачпада уходит в запасную ветку `WIN_MGR->GetClientFd(point)`. Эта ветка ищет устройство в списке касаний, а у тачпада такого списка нет. Ветка возвращает `fd = -1 (get deviceId failed:4)`.

Дальше в `EventDispatchHandler` (около строки 415) выполняются все условия тревоги:

`GetCancelEventFlag` для тачпада означает «кнопка не нажата», поэтому почти всегда истинно;
сеанса с `fd = -1` нет;
номер окна и `pid` настоящие.

Если такие события идут дольше `ERROR_TIME` (3 с), `MMI` вызывает `SendWindowStateError`. SceneBoard получает `NotifyWindowStateErrorFromMMI` и удаляет сеанс, а AMS завершает процесс приложения.

**Исправление**

Файл: `service/event_dispatch/src/event_dispatch_handler.cpp`, функция `GetClientFd`.

Источник `SOURCE_TYPE_TOUCHPAD` добавлен в быструю ветку. Цель событий тачпада вычисляет тот же `UpdateMouseTarget`, что и для мыши, поэтому разъём для них тоже ищется по `pid` через `udsServer->GetClientFd(pid)`.

Условие тревоги с `GetCancelEventFlag` не меняется. Если у приложения был разъём и он пропал, служба ввода по-прежнему объявит окно зависшим.

Ранее пробовали другую правку: пропускать тревогу при `fd == -1`. От неё отказались, потому что она скрывает настоящие обрывы связи, а не устраняет причину.

**Применить**:

```bash
P=$PWD/oneir/oneir_patches/foundation_multimodalinput_input/0003-touchpad-client-fd.patch
cd foundation/multimodalinput/input
git apply --check "$P"
git apply "$P"
grep -n "SOURCE_TYPE_TOUCHPAD) && (pid > 0)" service/event_dispatch/src/event_dispatch_handler.cpp
```


**Откатить**:

```bash
P=$PWD/oneir/oneir_patches/foundation_multimodalinput_input/0003-touchpad-client-fd.patch
cd foundation/multimodalinput/input
git apply -R --check "$P"
git apply -R "$P"
```
**Пересборка после изменений**:


```bash
./make.sh oneir:multimodalinput
```


---

# 0004-pointer-change-areas-group-map.patch

**Проблема**

Если навести курсор на край окна, курсор не меняется на стрелку изменения размера. Само изменение размера при этом работает: окно тянется за край.

**Причина**

Зоны смены курсора у краёв окна (`pointerChangeAreas`) служба окон передаёт в MMI правильно. Это видно в `hidumper -s MultimodalInput -a -w`: например, `pointerChangeAreas: 16 | 5 | 16 | 5 | ...`.

`InputWindowsManager::UpdatePointerChangeAreas` строит по ним прямоугольники и записывает их в `windowsHotAreasMap_[groupId]`, отдельно для каждой группы дисплеев. Но обе функции `SelectPointerChangeArea` читают старое поле `windowsHotAreas_`, которое после перехода на группы дисплеев никто не заполняет. Окно там не находится, стиль курсора остаётся обычной стрелкой (`pointerStyle is :0`).

**Исправление**

Файл: `service/window_manager/src/input_windows_manager.cpp`.

Обе функции `SelectPointerChangeArea` теперь читают зоны из `windowsHotAreasMap_`:

* вариант с `WindowInfo` берёт группу окна (`windowInfo.groupId`);
* вариант с номером окна берёт основную группу (`MAIN_GROUPID`), как и `UpdatePointerChangeAreas()` без аргументов.

**Применение**

Из корня дерева:

```bash
P=$PWD/oneir/oneir_patches/foundation_multimodalinput_input/0004-pointer-change-areas-group-map.patch
cd foundation/multimodalinput/input
git apply --check "$P"
git apply "$P"
grep -n "windowsHotAreasMap_\[windowInfo.groupId\]" service/window_manager/src/input_windows_manager.cpp
```

**Откат**

Из корня дерева:
```bash
P=$PWD/oneir/oneir_patches/foundation_multimodalinput_input/0004-pointer-change-areas-group-map.patch
cd foundation/multimodalinput/input
git apply -R --check "$P"
git apply -R "$P"
```

**Сборка и установка на стенд**

```bash
./make.sh multimodalinput
```
