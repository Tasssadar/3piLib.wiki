Tato část knihovny je povětšinou naportovaná z Yunimin knihovny.

### Senzory odrazivosti povrchu

#### getSensorValue()

    inline int16_t getSensorValue(uint8_t index);

Vrátí hodnotu na senzoru v rozmezí 0 až 1023, kde 1023 je materiál nejvíce pohlcující světlo (černá barva/páska). Parametr _index_ je označení senzoru (id) od 0 do 4. Nejlevější senzor ma id 0 a postupně se přičítá až k nejpravějšímu senzoru s id 4. Prostřední senzor - id 2.

    //priklad
    int sensor0 = 0;
    sensor0 = getSensorValue(0);

**WARNING:** Pokud neprovedete kalibraci senzorů (funkce *cal_round()*, *calibrate_sensors()*) nebo si nenačtete konfiguraci z EEPROM (funkce *load_sensor_cal()*), budete dostávat špatné hodnoty pro černý a bílý povrch.

**INFO:** [Přes komunikační linku RS-232 a metodu format() lze pěkně zjistit měřené hodnoty na senzorech.](https://github.com/Tasssadar/3piLib/wiki/RS-232#format)

#### getLinePos()

    int16_t getLinePos(bool white_line = false)

Vrací pozici čáry pod 3pi. Rozsah návratových hodnot je od 0 do 4096. Parametrem _white_line_ lze říct, že máte bílou čáru na černém podkladu. Výchozí hodnota tohoto parametru je "false", protože většinou je černá čára na bílém podkladu.   
**Přibližný** postup výpočtu polohy: `0*sensor0 + 1024*sensor1 + 2048*sensor2 + 3072*sensor2 + 4096*sensor4`   

Metoda si pamatuje jakou pozici měla čára při předchozím měření a proto při vyjetí z čáry dokáže určit místo vyjetí. Pokud 3pi určilo naposledy pozici čáry na levé straně, vrací hodnotu 0. Pokud byla naposledy čára detekována na pravé straně, vrací 4096. Z toho také vyplývá, že pokud metoda vrací 0 nebo 4096, tak 3pi není na čáře.

#### calibrate_sensors()

    inline void calibrate_sensors();

Kalibrace hodnot senzorů - použít pokud jsou všechny senzory na stejném povrchu.

#### cal_round()

    void cal_round();

Každých 20 ms volá calibrate_sensors() a otočí se doleva, doprava a skončí ve výchozí poloze. Určeno ke kalibraci na čáru. Robota 3pi položíte na herní plochy tak, aby černá páska/čára procházela středem 3pi a byla pod prostředním senzorem. Pak můžete spustit kalibraci.

    waitForButton(BUTTON_A);
    cal_round();
    delay(2000);
    
    // 3pi může vykonávat další program - např. jízdu po čáře

**WARNING:** Zastaví program na 1600 ms!

#### store_sensor_cal()

    void store_sensor_cal(uint16_t address);

Tahle funkce uloží kalibrační data senzorů do EEPROM na zadanou adresu. Tato data jsou 14 bytů dlouhá. **Zastaví program až na 60 ms!**.

#### load_sensor_cal()

    void load_sensor_cal(uint16_t address);

Načta kalibrační data ze zadané adresy z EEPROM. Kalibrační data ukládejte pomocí `store_sensor_cal()`.

### Napětí baterie
    inline uint16_t getBatteryVoltage();

Vrací napětí baterie v milivoltech.