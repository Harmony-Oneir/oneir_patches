**mesa_x86_64_no_neon.patch**:
исправляет сборку Mesa из дерева OpenHarmony под x86_64. В `src/util/u_mm.c` функция `memcpy_neon()` и подключение заголовка `arm_neon.h` включаются по условию `DETECT_OS_OHOS` без проверки архитектуры, поэтому под x86_64 компилятор получает ARM NEON-интринсики и сборка падает. Патч добавляет к условию проверку `defined(__aarch64__) || defined(__ARM_NEON)` в двух местах. На ARM поведение не меняется, а на x86_64 используется ветка `#else` с обычным `memcpy`.
Применить (из корня дерева OpenHarmony):
* `P=/mnt/ohos/OpenHarmony7/oneir_patches/mesa_x86_64_no_neon.patch`
* `git -C third_party/mesa3d apply --check "$P"`
* `git -C third_party/mesa3d apply "$P"`

Откатить:
* `git -C third_party/mesa3d restore -- src/util/u_mm.c`


---

**mesa_libcxx_algorithm.patch**:
исправляет сборку компилятора шейдеров Intel из Mesa с библиотекой libc++ из OpenHarmony clang. В `src/intel/compiler/brw_compile_fs.cpp` используется `std::min`, но заголовок `<algorithm>`, в котором он объявлен, явно не подключается. С `libstdc++` он приходит транзитивно через другие заголовки, а `libc++` так не делает, поэтому сборка падает с ошибкой `no member named 'min' in namespace 'std'`. Патч добавляет в начало файла явный `#include <algorithm>`. На поведение кода это не влияет и сборку с другими библиотеками C++ не ломает.
Применить (из корня дерева OpenHarmony):
* `P=/mnt/ohos/OpenHarmony7/oneir_patches/mesa_libcxx_algorithm.patch`
* `git -C third_party/mesa3d apply --check "$P"`
* `git -C third_party/mesa3d apply "$P"`

Откатить:
* `git -C third_party/mesa3d restore -- src/intel/compiler/brw_compile_fs.cpp`

---

**mesa_ohos_no_wsi_display.patch**:
исключает из сборки Mesa под OpenHarmony поддержку `VK_KHR_display`, то есть вывода изображения из Vulkan напрямую через KMS, минуя оконную систему. Реализация в `src/vulkan/wsi/wsi_common_display.c` использует `pthread_cancel` и `pthread_setcanceltype`, которых нет в musl OpenHarmony, поэтому линковка `libvulkan_intel.so` падает с неопределёнными символами. В OpenHarmony это расширение не нужно: изображение выводит композитор, а поверхности Vulkan создаются через `VK_OHOS_*`. Патч дополняет условие `not with_platform_android` проверкой `not with_platform_ohos` в двух местах: в `src/vulkan/wsi/meson.build` (сборка файла) и в `src/vulkan/meson.build` (`define VK_USE_PLATFORM_DISPLAY_KHR`). Так OpenHarmony обрабатывается так же, как Android, а сборки под другие платформы не меняются.
Применить (из корня дерева OpenHarmony):
* `P=/mnt/ohos/OpenHarmony7/oneir_patches/mesa_ohos_no_wsi_display.patch`
* `git -C third_party/mesa3d apply --check "$P"`
* `git -C third_party/mesa3d apply "$P"`

Откатить:
* `git -C third_party/mesa3d restore -- src/vulkan/wsi/meson.build src/vulkan/meson.build`

---

**mesa_ohos_vulkan_kms.patch**:
возвращает поддержку DRM/KMS для сборок Mesa под OpenHarmony, в которых собираются Vulkan-драйверы. В верхнем `meson.build` при включённой платформе OHOS (-`Dplatforms=ohos`) Mesa безусловно выставляет `system_has_kms_drm = false`: это рассчитано на штатную EGL-сборку OpenHarmony поверх Zink, где прямая работа с DRM не нужна. Из-за этого anv теряет `libdrm` и не собирается (`xf86drm.h` не найден). Патч оставляет отключение DRM только для сборок без Vulkan-драйверов (`_vulkan_drivers` пуст), так что штатная EGL-сборка работает как раньше, а anv получает `libdrm`. Define `VK_USE_PLATFORM_OHOS=1` сохраняется в обоих случаях. Патч применяется вместе с `mesa_ohos_no_wsi_display.patch`: при возвращённом DRM тот исключает из сборки `wsi_common_display.c`, несовместимый с musl OpenHarmony.

Применить (из корня дерева OpenHarmony):
* `P=/mnt/ohos/OpenHarmony7/oneir_patches/graphics/mesa_ohos_vulkan_kms.patch`
* `git -C third_party/mesa3d apply --check "$P"`
* `git -C third_party/mesa3d apply "$P"`
Откатить:
* `git -C third_party/mesa3d restore -- meson.build`

---

**mesa_ohos_vk_registry.patch**:
добавляет в Mesa описание расширений VK_OHOS_native_buffer и VK_OHOS_external_memory, необходимых Render Service в Vulkan-режиме. В реестре Mesa (src/vulkan/registry/vk.xml) из OpenHarmony было только VK_OHOS_surface, поэтому генераторы Mesa не знали этих расширений, и драйвер не мог объявить их поддержку. Патч переносит из third_party/vulkan-headers описания структур, команд и обоих расширений. Значения VkStructureType (1000453001…, 1000452000…) и биты типа внешней памяти (0x2000, 0x8000) приведены в соответствие с вручную заданными значениями в vulkan_core.h, с которым собраны RS и слой swapchain. Структура VkPhysicalDevicePresentationPropertiesOHOS отвязана от VkPhysicalDeviceProperties2, чтобы не конфликтовать с Android-аналогом в генераторе свойств. Также обновлены заголовки include/vulkan/vulkan_core.h и vulkan_ohos.h, и добавлен vk_ohos_native_buffer.h. Сама реализация расширений в драйвере в этот патч не входит.

Применить (из корня дерева OpenHarmony):
* `P=/mnt/ohos/OpenHarmony7/oneir_patches/graphics/mesa_ohos_vk_registry.patch`
* `git -C third_party/mesa3d apply --check "$P"`
* `git -C third_party/mesa3d apply "$P"`

Откатить:
* `git -C third_party/mesa3d restore -- src/vulkan/registry/vk.xml include/vulkan/vulkan_core.h include/vulkan/vulkan_ohos.h`
* `rm -f third_party/mesa3d/include/vulkan/vk_ohos_native_buffer.h`

---

**mesa_ohos_vk_runtime.patch**:
добавляет в общий Vulkan-код Mesa (`src/vulkan/runtime`) не зависящую от драйвера часть расширения `VK_OHOS_native_buffer`. Новый файл `vk_ohos.c` реализует три функции: `vkAcquireImageOHOS` импортирует sync-fd «буфер освободился» во временный `VkSemaphore` и/или `VkFence`, `vkQueueSignalReleaseImageOHOS` возвращает sync-fd «рендер в буфер завершён» для передачи потребителю (композитору или окну), а `vkGetSwapchainGrallocUsageOHOS` переводит флаги использования изображения Vulkan во флаги буфера OpenHarmony. Это перенос соответствующих функций `vk_android.c`. Для экспорта используется семафор, создаваемый на каждый вызов, поэтому общую структуру `vk_queue` менять не нужно. Файл подключается в `src/vulkan/runtime/meson.build` только при `with_platform_ohos`. Требует применённого `mesa_ohos_vk_registry.patch`. Подходит для любого Vulkan-драйвера Mesa, поддерживающего `VK_KHR_external_semaphore_fd` и `VK_KHR_external_fence_fd`.
Применить (из корня дерева OpenHarmony):
* `P=/mnt/ohos/OpenHarmony7/oneir_patches/graphics/mesa_ohos_vk_runtime.patch`
* `git -C third_party/mesa3d apply --check "$P"`
* `git -C third_party/mesa3d apply "$P"`

Откатить:
* `git -C third_party/mesa3d restore -- src/vulkan/runtime/meson.build`
* `git -C third_party/mesa3d reset -q -- src/vulkan/runtime/vk_ohos.c`
* `rm -f third_party/mesa3d/src/vulkan/runtime/vk_ohos.c`

---

**mesa_ohos_anv.patch**: 
добавляет в Vulkan-драйвер Intel (anv) поддержку расширений `VK_OHOS_native_buffer` и `VK_OHOS_external_memory`, которые Render Service требует в Vulkan-режиме. Новые файлы `anv_ohos.c` и `anv_ohos.h` работают с буферами OpenHarmony: получают `BufferHandle` из `OH_NativeBuffer` через `OH_NativeBuffer_GetBufferHandle` (`libsurface.z.so`), импортируют его dma-buf в anv, переводят формат пикселей OpenHarmony в VkFormat и создают изображения с линейным тайлингом, пересчитывая шаг строки из байтов в пиксели. Реализованы `vkGetNativeBufferPropertiesOHOS`, создание и привязка изображений поверх `VkNativeBufferOHOS` (путь слоя swapchain) и импорт памяти через `VkImportNativeBufferInfoOHOS` с отложенной раскладкой изображения до `vkBindImageMemory`, как для `AHardwareBuffer` (путь RS). Встраивание сделано в тех же местах, где обрабатывается Android, и помечено комментарием `/* oneir: OHOS */`: `anv_physical_device.c`, `anv_private.h`, `anv_image.c`, `anv_device.c`, `meson.build`. Экспорт памяти в `OH_NativeBuffer` и внешние YUV-форматы пока не реализованы. Требует применённых `mesa_ohos_vk_registry.patch` и `mesa_ohos_vk_runtime.patch`.

Применить (из корня дерева OpenHarmony):

* `P=/mnt/ohos/OpenHarmony7/oneir_patches/graphics/mesa_ohos_anv.patch`
* `git -C third_party/mesa3d apply --check "$P"`
* `git -C third_party/mesa3d apply "$P"`

Откатить:

* `git -C third_party/mesa3d restore -- src/intel/vulkan/anv_physical_device.c src/intel/vulkan/anv_private.h src/intel/vulkan/anv_image.c src/intel/vulkan/anv_device.c src/intel/vulkan/meson.build`
* `git -C third_party/mesa3d reset -q -- src/intel/vulkan/anv_ohos.c src/intel/vulkan/anv_ohos.h`
* `rm -f third_party/mesa3d/src/intel/vulkan/anv_ohos.c third_party/mesa3d/src/intel/vulkan/anv_ohos.h`

---
**0001-rs-oneway-calling-pid-from-connection.patch**:
Открытое ядро OHOS (linux-5.10/6.6) не передаёт PID отправителя для асинхронных
(oneway) вызовов binder: `GetCallingPid() = 0`. Проверки владельца в
RSClientToRenderConnectionStub (IsValidCallingPid) поэтому отклоняют все
асинхронные команды внешних клиентов, например `SET_HARDWARE_ENABLED`:
  "The SetHardwareEnabled isn't legal ... callingPid:0"

Патч: если вызов асинхронный и `callingPid == 0`, берётся `remotePid_` соединения.
Соединение создаётся синхронным `CreateRenderConnection()`, где PID достоверен,
и вызвать его методы может только процесс, у которого есть его прокси.
Синхронные вызовы не меняются.

Репозиторий: `foundation/graphic/graphic_2d`
Файлы: `rs_client_to_render_connection_stub.{h,cpp}`, `rs_client_to_render_connection.h`

Применить / откатить
```bash
P=$PWD/oneir/oneir_patches/graphic/0001-rs-oneway-calling-pid-from-connection.patch
git -C foundation/graphic/graphic_2d apply $P

git -C foundation/graphic/graphic_2d apply --reverse $P
```

## Что пересобрать
librender_service (цель render_service:librender_service).


---

# 0003-vulkan-check-ohos-extension-functions.patch

Исправляет падение Render Service, когда Vulkan-драйвер не поддерживает расширения OpenHarmony
для нативных буферов (`VK_OHOS_native_buffer` / `VK_OHOS_external_memory`).

RS загружает функции этих расширений через `vkGetDeviceProcAddr` (`SetupDeviceProcAddresses()`
в `rs_vulkan_context.cpp`). Если драйвер их не поддерживает, указатели остаются `NULL`, а код
вызывает их без проверки. В результате поток `RSUniRenderThread` переходит по адресу 0 и падает
с SIGSEGV, а из-за `critical` у `render_service` init останавливает `composer_host`, `allocator_host`
и `foundation` и уходит в `reboot panic`.

Патч добавляет проверку указателя в двух местах `librender_service_base`:

- `native_buffer_utils.cpp`, `GetNativeBufferFormatProperties()`: без `vkGetNativeBufferPropertiesOHOS`
  функция пишет ошибку в лог и возвращает `false`. Вызывающая `MakeFromNativeWindowBuffer()`
  уже обрабатывает `false`;
- `rs_vulkan_context.cpp`, `HookedVkQueueSignalReleaseImageOHOS()`: без `vkQueueSignalReleaseImageOHOS`
  функция пишет ошибку и возвращает `VK_ERROR_EXTENSION_NOT_PRESENT`.

С патчем RS не падает, а в `hilog` появляется `... is not available`. Буфер окна при этом в Vulkan
не импортируется, то есть такая поверхность не отрисуется. Для реальной отрисовки нужен драйвер
с этими расширениями или GLES-бэкенд RS.

Затрагивает `librender_service_base.z.so` (её используют RS и клиенты, рисующие через RS).
При поддерживаемых расширениях поведение не меняется.

Issue на gitcode: https://gitcode.com/openharmony/graphic_graphic_2d/issues/27024

## Применить

```bash
cd foundation/graphic/graphic_2d
git apply --check ../../../oneir_patches/graphic_graphic_2d/0003-vulkan-check-ohos-extension-functions.patch
git apply ../../../oneir_patches/graphic_graphic_2d/0003-vulkan-check-ohos-extension-functions.patch
```

После применения пересобрать графику:

```bash
prebuilts/build-tools/linux-x86/bin/ninja -C out/oneir -w dupbuild=warn oneir:oneir_graphics
```

## Откатить

```bash
cd foundation/graphic/graphic_2d
git apply -R ../../../oneir_patches/graphic_graphic_2d/0003-vulkan-check-ohos-extension-functions.patch
```

## Проверить, применён ли патч

```bash
cd foundation/graphic/graphic_2d
git apply -R --check ../../../oneir_patches/graphic_graphic_2d/0003-vulkan-check-ohos-extension-functions.patch \
  && echo "применён" || echo "не применён"
```

## Статус в апстриме

Ошибка есть в ветке `OpenHarmony-7.0-Release`. В `master` её уже исправили, но другим способом:
в ходе рефакторинга Vulkan-контекста («迁移vulkanContext») код переехал в
`rosen/modules/render_service_base/src/vulkan_context/`.

В `master` функция `RsVulkanInterface::SetupDeviceProcAddresses()` (`vulkan_context/rs_vulkan_interface.cpp`)
после загрузки всех функций устройства проверяет их разом и при отсутствии хотя бы одной,
включая `vkGetNativeBufferPropertiesOHOS` и `vkQueueSignalReleaseImageOHOS`, возвращает `false`:

```cpp
bool isProcNotValid = !vkAllocateMemory || ... || !vkGetNativeBufferPropertiesOHOS || ...
    || !vkQueueSignalReleaseImageOHOS || !vkQueueSubmit;
if (isProcNotValid) {
    ROSEN_LOGE("Could not acquire device proc addresses");
    return false;
}
```

Устройство Vulkan считается неработоспособным, и до вызовов расширений дело не доходит.

В 7.0 та же функция (`rs_vulkan_context.cpp`) всегда возвращает `true`, и RS работает с частично
загруженным устройством, а потом падает на первом вызове расширения. Перенести подход из `master`
напрямую рискованно: в 7.0 `Init()` продолжает работу и после неудачного `CreateDevice()`, так что
RS, скорее всего, упадёт в другом месте. Поэтому патч проверяет указатели в местах вызова.

Патч нужен, пока стенд собирается из ветки 7.0. При переходе на `master` его можно удалить.

Учти: в `master` на драйвере без расширений OpenHarmony RS вообще не создаст Vulkan-устройство.
Для отрисовки там понадобится драйвер с `VK_OHOS_native_buffer`/`VK_OHOS_external_memory`
или GLES-бэкенд RS.
