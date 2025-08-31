# Hello World
  * zephyr example [here](https://github.com/zephyrproject-rtos/zephyr/tree/main/samples/drivers/i2c/custom_target)
  * implemented on KB2040 [here](https://github.com/caternuson/kb2040_i2c_target)

# Pin Configuration via Devicetree
Most of the work, like specifying pins, is done via devicetree. It is spread across several files.
  * [RP2040 common pins](https://github.com/zephyrproject-rtos/zephyr/blob/main/include/zephyr/dt-bindings/pinctrl/rpi-pico-pinctrl-common.h)
  * [KB2040 define default I2C pins](https://github.com/zephyrproject-rtos/zephyr/blob/bfd2ac78ad50dfa7391b122a410ea314b6e35a91/boards/adafruit/kb2040/adafruit_kb2040-pinctrl.dtsi#L20-L28)
  * [KB2040 modify i2c to used default](https://github.com/zephyrproject-rtos/zephyr/blob/bfd2ac78ad50dfa7391b122a410ea314b6e35a91/boards/adafruit/kb2040/adafruit_kb2040.dts#L73-L78)
# Specify I2C Bus
 The devicetree is then referenced in code:
```cpp
static const struct device *i2c_bus = DEVICE_DT_GET(DT_NODELABEL(i2c1));
```

# Specify I2C Callbacks
There are 5 callbacks that need to be implemented.
  * `write_requested`
  * `write_received`
  * `read_requested`
  * `read_processed`
  * `stop`

The implementations are then specified using a `i2c_target_callbacks` struct
```cpp
static struct i2c_target_callbacks i2c_target_cbs = {
  .write_requested = i2c_target_write_requested_cb,
  .write_received = i2c_target_write_received_cb,
  .read_requested = i2c_target_read_requested_cb,
  .read_processed = i2c_target_read_processed_cb,
  .stop = i2c_target_stop_cb,
};
```

# Setup I2C Target
That target struct then gets specified as part of the `i2c_target_config` struct:
```cpp
  struct i2c_target_config i2c_target_cfg = {
    .address = SEESAW_ADDRESS,
    .callbacks = &i2c_target_cbs,
  };
```
which gets passed to the i2c_target_register
```cpp
  if (i2c_target_register(i2c_bus, &i2c_target_cfg) < 0) {
    printk("Failed to register target\n");
    return -1;
  }
```
and now the I2C target is active.