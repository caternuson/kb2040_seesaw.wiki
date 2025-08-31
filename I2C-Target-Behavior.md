With hello world I2C target example running on KB2040, connected to it using a CircuitPython board.

# I2C Scan
Works as expected:
```python
Adafruit CircuitPython 9.2.8 on 2025-05-28; Adafruit QT Py RP2040 with rp2040
>>> import board
>>> i2c = board.STEMMA_I2C()
>>> i2c.try_lock()
True
>>> i2c.scan()
[73]
>>> i2c.scan()
[73]
>>> i2c.scan()
[73]
>>>
```
Serial output:
```
sample target stop callback
```

# I2C Write
```python
>>> buf = bytearray(3)
>>> buf[0]=1
>>> buf[1]=2
>>> buf[2]=3
>>> i2c.writeto(73, buf)
>>> buf
bytearray(b'\x01\x02\x03')
>>> 
```
serial output:
```
sample target write requested
sample target write received: 0x01
sample target write received: 0x02
sample target write received: 0x03
sample target stop callback
```

# I2C Read
```python
>>> buf = bytearray(3)
>>> i2c.readfrom_into(73, buf)
>>> buf
bytearray(b'BBB')
>>> [hex(b) for b in buf]
['0x42', '0x42', '0x42']
>>> 
```
serial output:
```
sample target read request: 0x1f
sample target read processed: 0x42
sample target read request: 0x43
sample target read processed: 0x42
sample target read request: 0x43
sample target read processed: 0x42
sample target stop callback
```
why is `read_request` being called multiple times?
also, all returned values are `0x42` (aka `B`)?