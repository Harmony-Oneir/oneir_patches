# 0001-ohos-cross-file-x86_64.patch

**Зачем**

Mesa (zink — OpenGL ES поверх Vulkan) собирается в дереве OpenHarmony своим сценарием: `ohos/build_ohos64.py` вызывает `ohos/meson_cross_process64.py`, а тот пишет `out/<продукт>/thirdparty/mesa3d/cross_file` для meson.

В выпуске этот сценарий жёстко задаёт arm64:

* `--target=aarch64-linux-ohosmusl`;
* каталоги `lib/aarch64-linux-ohos` в путях поиска;
* `cpu_family = 'aarch64', cpu = 'armv8'`.

Продукт oneir — x86_64. С таким `cross_file` Mesa собирается под ARM, и на стенде библиотека не загрузится. Патч меняет всё это на x86_64: `--target=x86_64-linux-ohos`, каталоги `x86_64-linux-ohos`, `cpu_family = 'x86_64'`.

Затрагивает один файл: `ohos/meson_cross_process64.py`.

**Применить**

```bash
cd /mnt/ohos/OpenHarmony7/third_party/mesa3d

# проверить, что ляжет (ничего не меняет)
git apply --check -v ../../oneir/oneir_patches/third_party_mesa3d/0001-ohos-cross-file-x86_64.patch

# применить (коммита не создаётся)
git apply -v ../../oneir/oneir_patches/third_party_mesa3d/0001-ohos-cross-file-x86_64.patch
```

**Проверить**

```bash
grep -n -E "target=|linux-ohos|cpu_family|^cpu " ohos/meson_cross_process64.py
```

Применён — везде `x86_64`, ни одного `aarch64`. Не применён — везде `aarch64` и `armv8`.


**Откатить**

```bash
cd /mnt/ohos/OpenHarmony7/third_party/mesa3d
git apply -R -v ../../oneir/oneir_patches/third_party_mesa3d/0001-ohos-cross-file-x86_64.patch
```

# 0002-ohos-pkgconfig-expat-libqos-oneir.patch

**Зачем**

Mesa ищет `expat` и `libqos` через описания `pkg-config`, которые сценарий сборки порождает из шаблонов `ohos/pkgconfig_template/`. В дереве 7.0 оба шаблона не годятся для oneir, и связывание `libgallium-25.0.1.so` падает:

* **expat.pc** — в Libs голое имя файла `libexpat.z.so` вместо ключа. Сборщик ищет такой файл в текущем каталоге: `«clang-15: error: no such file or directory: 'libexpat.z.so'»`. 
* **libqos.pc** — `libdir` указывал на `prebuilts/ohos-sdk/linux/23/native/sysroot/usr/lib/aarch64-linux-ohos/`: такого каталога в дереве нет, и это `arm64`. Ставим `out/oneir/resourceschedule/qos_manager`, где сборка oneir кладёт `libqos.so`.

Пути заданы под продукт oneir напрямую. Для другого продукта их надо поменять.

Затрагивает: `ohos/pkgconfig_template/expat.pc`, `ohos/pkgconfig_template/libqos.pc`.

**Применить**

```bash
cd /mnt/ohos/OpenHarmony7/third_party/mesa3d
git apply --check -v ../../oneir/oneir_patches/third_party_mesa3d/0002-ohos-pkgconfig-expat-libqos-oneir.patch
git apply -v ../../oneir/oneir_patches/third_party_mesa3d/0002-ohos-pkgconfig-expat-libqos-oneir.patch
```

**Как проверить**

```bash
grep -n -E '^libdir|^Libs' ohos/pkgconfig_template/expat.pc ohos/pkgconfig_template/libqos.pc
```

Применён — `out/oneir/...` в обоих `libdir` и `-lexpat.z` в Libs.

**Откатить**

```bash
git apply -R -v ../../oneir/oneir_patches/third_party_mesa3d/0002-ohos-pkgconfig-expat-libqos-oneir.patch
```
