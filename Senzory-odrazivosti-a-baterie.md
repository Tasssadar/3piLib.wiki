Tato část knihovny je povětšinou naportovaná z Yunimin knihovny.

### Senzory odrazivosti povrchu
    inline int16_t getSensorValue(uint8_t index);

Vrátí hodnotu na senzoru v rozmezí 0 až 1023, kde 1023 je materiál nejvíce pohlcující světlo. _index_ je id senzoru od 0 do 4. [Rozmístění senzorů](http://valhalla-team.com/sensors_id.jpg)

    int16_t getLinePos(bool white_line = false)

Vrací pozici čáry pod 3pi. Rozsah návratových hodnot je od 0 do 4096. Parametrem _white_line_ lze říct, že máte bílou čáru na černém podkladu. Výchozí hodnota tohoto parametru je "false", protože většinou je černá čára na bílém podkladu.   
**Přibližný** postup výpočtu polohy: `0*sensor0 + 1024*sensor1 + 2048*sensor2 + 3072*sensor2 + 4096*sensor4`   
Metoda si pamatuje jakou pozici měla čára při předchozím měření a proto při vyjetí z čáry dokáže určit místo vyjetí. Pokud 3pi určilo naposledy pozici čáry na levé straně, vrací hodnotu 0. Pokud byla naposledy čára detekována na pravé straně, vrací 4096. Z toho také vyplývá, že pokud metoda vrací 0 nebo 4096, tak 3pi není na čáře.

    inline void calibrate_sensors();

Kalibrace hodnot senzorů - použít pokud jsou všechny senzory na stejném povrchu.

    void cal_round();

Každých 20ms volá calibrate_sensors() a otočí se doleva, doprava a skončí ve výchozí poloze. Určeno ke kalibraci na čáru. **Zastaví program na 1600ms!**

    void store_sensor_cal(uint16_t address);

Tahle funkce uloží kalibrační data senzorů do EEPROM na zadanou adresu. Tato data jsou 14 bytů dlouhá. **Zastaví program až na 60ms!**.

    void load_sensor_cal(uint16_t address);

Načta kalibrační data ze zadané adresy z EEPROM. Kalibrační data ukládejte pomocí `store_sensor_cal()`.

### Napětí baterie
    inline uint16_t getBatteryVoltage();

Vrací napětí baterie v milivoltech.