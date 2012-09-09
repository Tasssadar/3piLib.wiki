Tato část knihovny je povětšinou naportovaná z Yunimin knihovny.

### Senzory odrazivosti povrchu
    inline int16_t getSensorValue(uint8_t index);

Vrátí hodnotu na senzoru v rozmezí -512 až 511, kde 511 je materiál nejvíce pohlcující světlo. _index_ je id senzoru od 0 do 4. [Rozmístění senzorů](http://valhalla-team.com/sensors_id.jpg)

    inline void calibrate_sensors();

Kalibrace hodnot senzorů - použít pokud jsou všechny senzory na stejném povrchu.

    void cal_round();

Každých 20ms volá calibrate_sensors() a otočí se doleva, doprava a skončí ve výchozí poloze. Určeno ke kalibraci na čáru. **Zastaví program na 1600ms!**

    void store_sensor_cal(uint16_t address);

Tahle funkce uloží kalibrační data senzorů do EEPROM na zadanou adresu. Tyto data jsou 14 bytů dlouhá. **Zastaví program až na 60ms!**.

    void load_sensor_cal(uint16_t address);

Načta kalibrační data ze zadané adresy z EEPROM. Kalibrační data ukládejte pomocí `store_sensor_cal()`.

###Napětí baterie
    inline uint16_t getBatteryVoltage();

Vrací napětí baterie v milivoltech.