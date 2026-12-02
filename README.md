# Modbus Slave

> Modbus slave 的简单实现。

## 编译

```bash
g++ -o bin/ModbusSlave src/main.cpp src/modbus_slave.cpp -Iinc/libmodbus -Iinc/libxlog -Iinc -Llib -Llib/libmodbus -Llib/libxlog -lmodbus -lxlog -pthread
```
