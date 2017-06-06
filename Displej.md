Knihovna pro práci s displejem je většinou pouze port té z oficiální 3pi knihovny.

Používání příkazů displeje:

    display.funkce();

to znamená že pokud chci vypsat ahoj, napíšu

    display.print("ahoj");

## Funkce, které vás pravděpodobně budou zajímat

    inline void print(const char *str);

Vypíše text na současnou pozici kurzoru. 

    template <typename T>
    void printNumber(T n, uint8_t width = 0);

Vypíše číslo na současnou pozici kurzoru. Pokud změníte _width_ na jiné číslo než 0, výsledek bude alespoň _width_ pozic široký - pokud číslo samotné má méně pozic, bude před něj umístěno odpovídající množství mezer.

    inline void send_data(uint8_t data);

Vypíše jeden ASCII znak na pozici kurzoru.

    inline void clear();

Smaže vše na displeji.

    void showCursor(uint8_t cursorType);

Ukáže kurzor. _cursorType_ musí být LCD_SHOW_BLINK(blikání) nebo LCD_SHOW_SOLID(statická svislá čára).

    inline void hideCursor();

Schová kurzor.

    void moveCursor(uint8_t direction, uint8_t num);

Přesune kurzor ve směru _direction_ (musí být `LCD_LEFT` nebo `LCD_RIGHT`) o _num_ pozic.

    void scroll(uint8_t direction, uint8_t num, uint16_t delay_time);

Odroluje obsah displeje ve směru _direction_ (musí být `LCD_LEFT` nebo `LCD_RIGHT`) o _num_ pozic. Posunuje se poistupně po jednotlivých znacích, mezi každým posunem bude prodleva _delay_time_ ms. VAROVÁNÍ: pokud nastavíte delay_time a posunuje te o více než jednu pozici, je toto blokující funkce.

    void gotoXY(uint8_t x, uint8_t y)

Přesune kurzor na pozici _x_ _y_. X je sloupec a musí být v rozsahu 0 až 7, Y je sloupec a musí být 0 nebo 1.
    inline void printToXY(const char *str, uint8_t x, uint8_t y);

    template <typename T>
    inline void printNumToXY(T num, uint8_t x, uint8_t y);

Vypíše text/číslo na pozici _x_ _y_ a přesune kurzor.


## Příkazové funkce:

    inline void send_cmd(uint8_t cmd);
    inline void send_4bit_cmd(uint8_t cmd);


