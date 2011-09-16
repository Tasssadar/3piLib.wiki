Ve výchozím stavu je rychlost motoru nastavována s určitou prodlevou, aby nebyly převodovky tolik zatěžovány. Znamená to, že když stojíte na místě a nastavíte rychlost na 255, 3pi na tuto rychlost postupně zrychlí, nyní je nastaveno 1ms/1 bod rychlosti, to znamená že to 3pi bude trvat 255 ms. Tento mód můžete vypnout pomocí volání této funkce s argumentem "false", ale není to doporučováno:

    inline void setSoftAccel(bool enabled);

Pro nastavení rychlosti můžete použít tyto funkce:

    setLeftMotor(int16_t speed);
    setRightMotor(int16_t speed);
    setMotorPower(int16_t left, int16_t right);

Myslím že nepotřebují nějáké zvláštní vysvětlení. Rychlost může být od -255 do 255, 0 znamená zastavit a záporná rychlost znamená couvání.