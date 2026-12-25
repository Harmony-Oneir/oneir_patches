# 0001-installd-database-dir-ddms-gid.patch

Проблема. Системные службы читают и пишут настройки (SettingsData) через `datashare` с `?Proxy=true` (silent proxy). 
Базу при этом открывает служба `distributeddata` (пользователь ddms, группа 3012) прямо в каталоге приложения `/data/app/el1/<user>/database/<bundle>/`. 
В 7.0 `installd` создаёт этот каталог с группой, равной uid приложения, и правами `0770`. У ddms нет доступа, в логе:

```
SqliteConnection: InnerOpen:db not exist errno is 13
PowerUtils: helper->Query return nullptr
DisplayBrightness: get setting brightness failed, ret=38
```

Из-за этого `powermgr` не мог прочитать и сохранить яркость, и клавиши яркости переключали её только между двумя значениями. 
Константа `ServiceConstants::DATABASE_DIR_GID = 3012` в `bundle_service_constants.h` осталась, но нигде не используется.

**Исправление**. В обоих местах, где `installd` создаёт каталог баз приложения (`CreateBundleDataDir` и второй вариант создания каталогов по EL), каталог создаётся с группой `DATABASE_DIR_GID` (`ddms`) и битом `setgid`. 
Владелец по-прежнему uid приложения, поэтому само приложение работает как раньше. Подкаталоги и файлы баз, которые потом создаёт приложение, наследуют группу `ddms` через `setgid`.

Изменённый файл: `services/bundlemgr/src/installd/installd_host_impl.cpp`.

**Применить**:
```bash
cd foundation/bundlemanager/bundle_framework
git apply -v ../../../oneir/oneir_patches/foundation_bundlemanager_bundle_framework/0001-installd-database-dir-ddms-gid.patch
grep -n "DATABASE_DIR_GID" services/bundlemgr/src/installd/installd_host_impl.cpp
```

grep должен найти 2 строки.

**Откатить**:
```bash
cd foundation/bundlemanager/bundle_framework
git apply -R -v ../../../oneir/oneir_patches/foundation_bundlemanager_bundle_framework/0001-installd-database-dir-ddms-gid.patch
```

Пересборка: 
```bash
./make.sh installs
```
