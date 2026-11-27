# 0001-pip-abc-relative-source-path.patch
Делает переносимыми пути к PiP-ресурсам `window_manager` в `module_info`.

В `resources/abc/pip/interface/BUILD.gn` цели `file_pip_content_abc` и `file_web_pip_content_abc`
задавали `source` через `rebase_path(target_out_dir + "/...abc")`. `rebase_path()` с одним аргументом
возвращает абсолютный путь на момент генерации, поэтому в `module_info` попадал путь из контейнера
сборки (`/home/openharmony/out/...`). На хосте такого пути нет, и `ohos-image` не находил артефакты
`pip_content.abc` и `web_pip_content.abc`.

Патч передаёт `source` как GN-путь (`target_out_dir + "/...abc"`). Шаблон `ohos_prebuilt_etc` сам
приводит его к пути относительно `out/oneir`, как у остальных целей. Устанавливаемые файлы и их место
в образе (`system/etc/window/resources/`) не меняются.

Сами файлы — байткод ArkTS (`.abc`) с интерфейсом окна «картинка в картинке»: для обычного видео
и для видео из webview.

## Применить

```bash
cd foundation/window/window_manager
git apply --check ../../../oneir_patches/window_window_manager/0001-pip-abc-relative-source-path.patch
git apply ../../../oneir_patches/window_window_manager/0001-pip-abc-relative-source-path.patch
```

После применения пересоздать граф (`./oneir/make.sh --reload window_manager`) и пересобрать
`oneir:window_manager`, чтобы обновились `module_info`.

## Откатить

```bash
cd foundation/window/window_manager
git apply -R ../../../oneir_patches/window_window_manager/0001-pip-abc-relative-source-path.patch
```

или вернуть файл целиком:

```bash
git checkout -- resources/abc/pip/interface/BUILD.gn
```

## Проверить, применён ли патч

```bash
grep -h '"source"' out/oneir/obj/foundation/window/window_manager/resources/abc/pip/interface/file_*pip_content_abc_module_info.json
```

С патчем путь начинается с `obj/...`, без патча — с абсолютного `/home/...`.
