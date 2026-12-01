# 0001-js_accessibility_manager-build-without-web.patch

Исправляет сборку ArkUI (`ace_engine`) без поддержки веб-компонента (`WEB_SUPPORTED` не задан).

В `adapter/ohos/osal/js_accessibility_manager.cpp` (специальные возможности ArkUI) в начале файла
определены вспомогательные константы и функции для веб-компонента: `WEB_MAX_ELEMENT_ID`,
`WEB_TREE_MODE`, `MAX_DUMP_INFO_SIZE`, `SetWebFocusMoveSearchWithConditionFailResult`,
`IsWebFocusRuleTypeSupported`, `GetWebComponentSearchSurfaceIdType`, `IsWebDumpParamKey`,
`ParseWebAccIdParam`, `ParseWebFocusMoveDumpParam`, `ParseWebAccFunParam`, `ParseWebActionDumpParam`.
Вызываются они только внутри блоков `#ifdef WEB_SUPPORTED`, а сами определения этим условием не охранены.
Без webview макрос не задан, определения остаются неиспользуемыми, и с `-Werror` сборка падает на
`-Wunused-function` / `-Wunused-const-variable` (11 ошибок в одном файле).

На стенде webview отключён (компонент убран из `oneir.json`, у `appspawn` выставлен
`appspawn_support_nweb=false`), поэтому эта ошибка появляется при каждой сборке `ace_engine`.

Патч помечает эти 11 объявлений атрибутом `[[maybe_unused]]`. Логика кода не меняется, а при включённом
`WEB_SUPPORTED` поведение остаётся прежним. Обернуть их в `#ifdef WEB_SUPPORTED` сложнее: функции связаны
в цепочку (используют `BuildWebFocusMoveResult`, `IsWebFocusMoveDumpFun` и константы `WEB_ACC_*`),
и тогда неиспользуемыми становятся уже они. Для апстрима правильнее обернуть всю группу веб-хелперов
одним условием.

## Применить

```bash
cd foundation/arkui/ace_engine
git apply --check ../../../oneir_patches/arkui_ace_engine/0001-js_accessibility_manager-build-without-web.patch
git apply ../../../oneir_patches/arkui_ace_engine/0001-js_accessibility_manager-build-without-web.patch
```

## Откатить

```bash
cd foundation/arkui/ace_engine
git apply -R ../../../oneir_patches/arkui_ace_engine/0001-js_accessibility_manager-build-without-web.patch
```

или вернуть файл целиком:

```bash
git checkout -- adapter/ohos/osal/js_accessibility_manager.cpp
```

## Проверить, применён ли патч

```bash
cd foundation/arkui/ace_engine
git apply -R --check ../../../oneir_patches/arkui_ace_engine/0001-js_accessibility_manager-build-without-web.patch \
  && echo "применён" || echo "не применён"
```

# 0002-ace_translate_manager-build-without-web.patch

Исправляет компоновку `libace_compatible.z.so` без поддержки веб-компонента (`WEB_SUPPORTED` не задан).

В `adapter/ohos/entrance/ace_translate_manager.cpp` функция `UiTranslateManagerImpl::TraverseAddArkWebImages`
(сбор картинок из веб-компонентов для перевода интерфейса) вызывает `WebPattern::GetImagesByIDs` без проверки
`WEB_SUPPORTED`. Без webview реализация `WebPattern` не собирается, и компоновщик падает:
`ld.lld: error: undefined symbol: OHOS::Ace::NG::WebPattern::GetImagesByIDs(...)`.

Патч оборачивает вызов в `#ifdef WEB_SUPPORTED`. Без web функция отдаёт колбэку пустой результат с
`MultiImageQueryErrorCode::INVALID_WEBNODE`, так же, как код уже делает, когда веб-узел не найден.
При включённом `WEB_SUPPORTED` поведение не меняется.

## Применить / откатить

```bash
cd foundation/arkui/ace_engine
git apply ../../../oneir_patches/arkui_ace_engine/0002-ace_translate_manager-build-without-web.patch
git apply -R ../../../oneir_patches/arkui_ace_engine/0002-ace_translate_manager-build-without-web.patch
```
## Статус в апстриме

В `master` уже исправлено, шире: весь веб-код в `ace_translate_manager.cpp` (`TraverseAndMatchAllWeb`,
`GetWebInfoByRequest`, `TraverseAddArkWebImages`) обёрнут в `#ifdef WEB_SUPPORTED`. Без web в `master`
`TraverseAddArkWebImages` только пишет `LOGW` и не вызывает колбэк: запрос завершается по таймауту
`QUERY_IMAGES_TIMEOUT_TIME`. В этом патче колбэк сразу получает пустой результат с `INVALID_WEBNODE`.

Патч нужен только для ветки 7.0. Issue не создавался. При переходе на `master` патч удалить.
