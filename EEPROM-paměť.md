EEPROM (Electrically Erasable Programmable Read-Only Memory) je typ paměti ve které můžete uloži jakákoliv data (například výsledky nebo nastavení programu). Všechna data zůstanou zachována i po odpojení od elektřiny, avšak paměť je docela pomalá při zapisování (datasheet říká že jeden byte se zapíše za 4 ms). Velikost EEPROM v 3pi je 1024 bytu.

## Funkce
### Čtení dat
    template <typename T> T load_eeprom(uint16_t address);

Vrátí data z adresy _address_. _address_ musí být v rozmezí 0 až 1023.  
Příklad:
    uint16_t i = load_eeprom(0);

Tento příklad načte dva byty (adresy 0 a 1, dva protože velikost datového typu uint16 je 2 byty).

### Ukládání dat
    template <typename T> void store_eeprom(uint16_t address, T value);

Uloží _value_ na pozici _address_. _address_ musí být v rozmezí 0 až 1023. VAROVÁNÍ: pokud zapisujete více než jeden byte zaráz, tato funkce pozastaví program dokud je nezapíše, to znamená na _počet bytů - 1_ krát 4 ms.




