# 0001-appspawn_adapter-build-without-selinux.patch 
[Missing #ifdef WITH_SELINUX guards around SELinux declaration and helper functions](https://gitcode.com/openharmony/ability_ability_runtime/issues/16845)

Исправляет сборку `appspawn_common` при `build_selinux = false`.

В `modules/common/appspawn_adapter.cpp` три места используют типы и функции из
`hap_restorecon.h` вне `#ifdef WITH_SELINUX`: объявление и реализация `CheckSpecialSpawnMode`
и вызов `HapContextLoadConfig()` в `LoadSeLinuxConfig()`. Без SELinux заголовок не подключается,
и сборка падает на `unknown type name 'HapDomainInfo'`. Патч оборачивает эти места
в `#ifdef WITH_SELINUX`, а `LoadSeLinuxConfig()` без SELinux возвращает 0.

На поведение с включённым SELinux патч не влияет. Ошибка есть и в апстримовом `master`.

## Применить

```bash
cd base/startup/appspawn
git apply --check ../../../oneir_patches/base_startup_appspawn/0001-appspawn_adapter-build-without-selinux.patch
git apply ../../../oneir_patches/base_startup_appspawn/0001-appspawn_adapter-build-without-selinux.patch
```

## Откатить

```bash
cd base/startup/appspawn
git apply -R ../../../oneir_patches/base_startup_appspawn/0001-appspawn_adapter-build-without-selinux.patch
```

или вернуть файл целиком:

```bash
git checkout -- modules/common/appspawn_adapter.cpp
```

## Проверить, применён ли патч

```bash
cd base/startup/appspawn
git apply -R --check ../../../oneir_patches/base_startup_appspawn/0001-appspawn_adapter-build-without-selinux.patch \
  && echo "применён" || echo "не применён"
```
