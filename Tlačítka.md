Ve svém programu můžete použít 3 tlačítka - A, B a C. Jejich masky na portu B jsou definovány jako BUTTON_A, BUTTON_B a BUTTON_C.

Tyto masky můžete použít v následujích funkcích:

    inline bool isPressed(uint8_t buttons);

Vrátí true pokud je/jsou tlačítko/a zmáčknuta.

    inline uint8_t waitForPress(uint8_t buttons);

Zastaví program dokud se tlačítko/a nezmáčkne.

    inline uint8_t waitForRelease(uint8_t buttons);

Zastaví program dokud se tlačítko/a nepustí.

    inline void waitForButton(uint8_t buttons)

Zastaví program dokud se tlačítko/a nezmáčkne a nepustí.