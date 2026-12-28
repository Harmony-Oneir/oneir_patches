# 0003-rs-register-application-agent-oneway-pid.patch

Применяется поверх `0001-rs-oneway-calling-pid-from-connection.patch`.

**Проблема**

Анимации SceneBoard и приложений завершаются с опозданием, не раньше чем через секунду. На экране блокировки после первой разблокировки поле ввода PIN пропадает: блок пользователя сжимается до `0×0`. PIN приходится вводить вслепую.

В журнале службы отрисовки:

```
RSMainThread: SendCommand no application agent registered as pid <pid>, this will cause memory leak!
```

В журнале приложения:

```
OHOS::RS: Animation finish callback is not executed in estimated time. params : type[0] duration[450.000000]
```

**Причина**

Каждое приложение при запуске регистрирует в службе отрисовки агента (`IApplicationAgent`). Через него служба отправляет приложению команды, в том числе сообщения о завершении анимаций. Регистрация идёт асинхронным вызовом `REGISTER_APPLICATION_AGENT` (`TF_ASYNC`).

Открытое ядро для асинхронных вызовов отдаёт `GetCallingPid() == 0`. Патч 0001 исправляет это в начале `RSClientToRenderConnectionStub::OnRemoteRequest`: переменная `callingPid` подменяется PID клиента соединения. Но обработчик `REGISTER_APPLICATION_AGENT` снова вызывал `GetCallingPid()`, и агент каждого приложения регистрировался под PID 0.

Команды служба отрисовки ищет по настоящему PID приложения, агента не находит и не отправляет их. Завершения анимаций приходят только от страховочного таймера в `rs_implicit_animator.cpp` (не раньше чем через удвоенную длительность анимации или 1 с). Экран блокировки, который восстанавливает блок пользователя по завершении анимации разблокировки, остаётся в свёрнутом состоянии.

**Исправление**

Файл: `rosen/modules/render_service/core/transaction/zidl/rs_client_to_render_connection_stub.cpp`.

В обработчике `REGISTER_APPLICATION_AGENT` вместо `GetCallingPid()` используется `callingPid`, уже исправленный в начале `OnRemoteRequest`.

**Применение**

```
P=$PWD/oneir/oneir_patches/foundation_graphic_graphic_2d/0003-rs-register-application-agent-oneway-pid.patch
cd foundation/graphic/graphic_2d

# проверить, что патч ложится без конфликтов
git apply --check "$P"

# применить
git apply "$P"

# убедиться, что правка внесена
grep -n "pid_t pid = callingPid;" rosen/modules/render_service/core/transaction/zidl/rs_client_to_render_connection_stub.cpp
```

После изменения пересобрать цель `./make.sh foundation/graphic/graphic_2d/rosen/modules/render_service:librender_service`.

**Откат**

```bash
P=$PWD/oneir/oneir_patches/foundation_graphic_graphic_2d/0003-rs-register-application-agent-oneway-pid.patch
cd foundation/graphic/graphic_2d

# проверить, что откат ложится
git apply -R --check "$P"

# откатить
git apply -R "$P"

# убедиться, что правки больше нет (команда ничего не должна вывести)
grep -n "pid_t pid = callingPid;" rosen/modules/render_service/core/transaction/zidl/rs_client_to_render_connection_stub.cpp
```

# 0004-opengl-wrapper-unittest-defines.patch

**Зачем**

Для OpenGL (Mesa zink поверх Vulkan) в `productdefine/common/products/oneir.json` у компонента `graphic_2d` включена фича:

```
"graphic_2d_feature_enable_opengl_to_vulkan = true"
```

С ней обёртка EGL/GLES OpenHarmony (`frameworks/opengl_wrapper`, цели `EGL`, `GLESv3`) умеет передавать вызовы в `libEGL_mesa.so` — процессам, у которых задано `NEED_OPENGL=1` и на устройстве стоит `const.graphic.gl_to_vk_support=true`.

Но при включённой фиче генерация gn обрывается ещё до сборки:

```
ERROR at //foundation/graphic/graphic_2d/frameworks/opengl_wrapper/test/unittest/BUILD.gn:53:5: Undefined identifier.
    defines += [ "OPENGL_WRAPPER_ENABLE_GL4" ]
```

В цели тестов `defines` раньше нигде не заведён, а в `gn +=` к незаведённой переменной — ошибка. С выключенной фичей (так по умолчанию) до этой строки дело не доходит, поэтому недосмотр незаметен. В самой обёртке (`opengl_wrapper/BUILD.gn`) перед `+=` стоит `defines = []` — там всё верно.

Патч заменяет `+=` на `=` в строке 53. Затрагивает один файл: `frameworks/opengl_wrapper/test/unittest/BUILD.gn`.

**Как применить**

```bash
cd /mnt/ohos/OpenHarmony7/foundation/graphic/graphic_2d
git apply --check -v ../../../oneir/oneir_patches/foundation_graphic_graphic_2d/0004-opengl-wrapper-unittest-defines.patch
git apply -v ../../../oneir/oneir_patches/foundation_graphic_graphic_2d/0004-opengl-wrapper-unittest-defines.patch
```

**Как проверить**

```bash
sed -n '53p' frameworks/opengl_wrapper/test/unittest/BUILD.gn
```
Применён — `defines = [ "OPENGL_WRAPPER_ENABLE_GL4" ]`. Не применён — `defines += [ ... ]`.

**Как откатить**

```bash
cd /mnt/ohos/OpenHarmony7/foundation/graphic/graphic_2d
git apply -R -v ../../../oneir/oneir_patches/foundation_graphic_graphic_2d/0004-opengl-wrapper-unittest-defines.patch
```
