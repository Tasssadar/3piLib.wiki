Použití:

    buzzer.funkce();

takže pokud chci zapnout bzučák zavolám:

    buzzer.start();

## Funkce
    void start();

Sputí bzučák, ve výchozím nastavení píska nepřerušovaně.

    void stop();

Vypne bzučák.

    void set(uint16_t time_on = 0, uint16_t time_off = 0, bool run = true);

Nastaví bzučák. _time_on_ je čas písknutí v ms, _time_off_ je prodleva mezi písknutími v ms. Pokud nastavíte jeden nebo oba z těchto parametrů na 0, bzučák bude pískat nepřerušovaně. Pokud je _run_ true, spustí se bzučák ihned po zavolání této funkce.

    bool isStarted();

Vrátí _true_ pokud je bzučák spuštěný

