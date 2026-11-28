ags10: Driver for the AGS10 TVOC sensor
=======================================

ESP-IDF driver for the AGS10 total volatile organic compounds (TVOC) sensor.

The AGS10 is a small metal-oxide gas sensor with a digital interface: it
measures the total concentration of volatile organic compounds and reports it
in parts per billion, together with the raw resistance of the sensing element.
It needs no calibration to start, only a short warm-up.

Features
--------

* TVOC in parts per billion, 24 bit.
* Raw gas resistance, 32 bit, for diagnostics of the sensing element.
* Zero-point calibration: overwrite the zero point with the current resistance
  or with the factory value.
* Firmware version of the sensor.
* Persistent I2C address change.
* CRC8 (polynomial ``0x31``, init ``0xFF``) on the frames the driver writes:
  the zero-point value and the address change.
* Thread-safe access through the ``i2cdev`` mutex.

Hardware
--------

+-------------+-----------+-----------------------------+
| AGS10 pin   | ESP32 pin | Description                 |
+=============+===========+=============================+
| ``VCC``     | 3.3 V     | power supply                |
+-------------+-----------+-----------------------------+
| ``GND``     | GND       | ground                      |
+-------------+-----------+-----------------------------+
| ``SDA``     | GPIO21    | I2C data, configurable      |
+-------------+-----------+-----------------------------+
| ``SCL``     | GPIO22    | I2C clock, configurable     |
+-------------+-----------+-----------------------------+

The sensor runs its I2C bus at 20 kHz, well below the 100 kHz the driver would
otherwise use. Only the standard two pull-up resistors are needed.

Configuration
-------------

* I2C address: ``AGS10_I2CADDR_DEFAULT`` (``0x1A``), changeable with
  ``ags10_set_i2c_address()``.
* I2C frequency: ``I2C_FREQ_HZ`` (``20 kHz``), fixed by the sensor.
* The address change survives a power cycle, so a board that has been
  re-addressed needs the new address in ``ags10_init_desc()`` afterwards.

Usage
-----

``ags10_init_desc()`` creates the device mutex; the bus itself is created by
``i2cdev`` on the first transfer. A TVOC or resistance read takes up to about
1.5 s while the sensor integrates; the version register answers in tens of
milliseconds.

``ags10_read_tvoc()`` returns the concentration in ppb,
``ags10_read_resistance()`` the raw resistance and ``ags10_read_version()``
the firmware version.

For calibration, ``ags10_set_zero_point_with_current_resistance()`` takes the
current resistance as the zero point and must be run in clean air;
``ags10_set_zero_point_with_factory_defaults()`` restores the factory value;
``ags10_set_zero_point_with()`` writes an explicit 16-bit value.

Limitations
-----------

* The bus must stay at 20 kHz: the sensor does not answer reliably above it.
* The address change is persistent. Recovering from a wrong address requires
  the same command through the old address, so keep a note of the new one.
* The zero point is the only calibration the sensor offers; the TVOC value is
  derived from it and from the current resistance.
* The frames read from the sensor are not CRC-checked: the CRC is computed for
  the commands only, so a corrupted reading is not detected.

Example
-------

``examples/example1`` reads TVOC in a loop, ``examples/example2`` also shows
the resistance and the firmware version, then runs both calibrations by
itself: the zero-point calibration after a few seconds and the factory reset
after the tenth reading. Both examples take SDA and SCL from
``idf.py menuconfig``; the port is ``I2C_NUM_0`` and the address is
``AGS10_I2CADDR_DEFAULT`` as compiled in.

 .. doxygenfile:: ags10.h
