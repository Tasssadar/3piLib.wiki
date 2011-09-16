### Prodlevy
Tyto funkce můžete použít pro pozastavení programu:

    inline void delayMicroseconds(uint16_t microseconds);

Zastaví program na _microseconds_ mikrosekund.

    inline void delay(uint16_t ms);

Zastaví program na _ms_ milisekund.

### Počítadlo ticků
    uint32_t getTicksCount()

Vrátí počet ms od startu programu nebo posledního volání funkce resetTicks().

    void resetTicks();

Vrátí počítadlo ticků na nulu.