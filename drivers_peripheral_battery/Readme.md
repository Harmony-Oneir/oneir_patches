# 0001-battery-acpi-bat0-node.patch

**Проблема**. HDI батареи (`libbattery_interface_service_2.0`) ищет батарею только в `/sys/class/power_supply/battery` или `/sys/class/power_supply/Battery`. На x86-ноутбуке ядро (ACPI) называет батарею `BAT0`. Каталог не находится, и HDI включает заглушку: создаёт файлы в `/data/service/el0/battery` и всегда отдаёт заряд 11 %, «Charging».

**Исправление**. В `PowerSupplyProvider::InitBatteryPath()` добавлена ещё одна проверка перед заглушкой: если в `/sys/class/power_supply` есть любой узел, у которого в файле type записано Battery (например, `BAT0`), HDI читает настоящий `sysfs`. Дальше узлы обходит штатный `InitPowerSupplySysfs()`, он работает с любыми именами каталогов.

**Изменённый файл**: `interfaces/hdi_service/src/power_supply_provider.cpp`.

**Применить**: 
```bash
cd drivers/peripheral
git apply --check --directory=battery ../../oneir/oneir_patches/drivers_peripheral_battery/0001-battery-acpi-bat0-node.patch
git apply -v --directory=battery ../../oneir/oneir_patches/drivers_peripheral_battery/0001-battery-acpi-bat0-node.patch
grep -n hasBatteryNode battery/interfaces/hdi_service/src/power_supply_provider.cpp
```

**Откатить**:

```bash
cd drivers/peripheral
git apply -R -v --directory=battery ../../oneir/oneir_patches/drivers_peripheral_battery/0001-battery-acpi-bat0-node.patch
```

**Сборка**:
```bash
./make.sh drivers/peripheral/battery:battery_entry
```
