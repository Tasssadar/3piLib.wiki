This part is mostly ported from yunimin lib, which is written by Avakar.

You can use these functions:
### Surface sensors
    inline int16_t getSensorValue(uint8_t index);

Returns sensor value in range from 0 to 1023, where 1023 material with best absorption ability. Index is sensor id from 0 to 4. [Sensors ID map](http://valhalla-team.com/sensors_id.jpg)

    inline void calibrate_sensors();

Call this function when all sensors are on same material to calibrate their values.

    void cal_round();

This will periodically call calibrate_sensors() (every 20ms) while turning left, right and then into original position. It is to be used for calibration while folowing line. **Will block program execution for 1600ms!**

    void store_sensor_cal(uint16_t address);

This function stores calibration values to EEPROM at given address. Calibration data are 14 bytes long. **Blocking call. Saving data can take up to 60ms**.

    void load_sensor_cal(uint16_t address);

This function loads calibration values from EEPROM at given address. Data can be saved to EEPROM with `store_sensor_cal()`.

### Battery Voltage
    inline uint16_t getBatteryVoltage();

Returns battery voltage in millivolts.

### Low battery warning
When battery is under 4800 mV, the buzzer will start beeping.
