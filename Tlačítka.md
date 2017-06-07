Ve svém programu můžete použít 3 tlačítka - A, B a C. Jejich masky na portu B jsou definovány jako BUTTON_A, BUTTON_B a BUTTON_C.

Tyto masky můžete použít v následujících funkcích:

#### isPressed()

    inline bool isPressed(uint8_t buttons);

Vrátí true pokud je/jsou tlačítko/a zmáčknuta.

#### waitForPress()

    inline uint8_t waitForPress(uint8_t buttons);

Zastaví program dokud se tlačítko/a nezmáčkne.

#### waitForRelease()

    inline uint8_t waitForRelease(uint8_t buttons);

Zastaví program dokud se tlačítko/a nepustí.

#### waitForButton()

    inline void waitForButton(uint8_t buttons)

Zastaví program dokud se tlačítko/a nezmáčkne a nepustí.

### Příklad:

    waitForButton(BUTTON_B); // ceka nez se zmackne a pusti tlacitko
    setMotorPower(50, 50);   // potom se 3pi rozjede

Čekání na zmáčknutí tlačítka by mělo být na začátku každého vašeho programu, tak aby se 3pi po spuštění hned nerozjelo. Když to totiž někdo nečeká, může to skončit karambolem (např. pád ze stolu na zem). 
