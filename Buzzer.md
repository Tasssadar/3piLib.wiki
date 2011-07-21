Usage

    buzzer.function();

eg. 

    buzzer.start();

## Functions
    void start();

Starts the buzzer. Default is continuous beep.

    void stop();

Stops the buzzer.

    void set(uint16_t time_on = 0, uint16_t time_off = 0, bool run = true);

Sets the buzzer. time_on is time of beep in ms, time_off is time of silence between beeps in ms. If you specify either one or both of these as 0, buzzer will beep continuously.

    bool isStarted();

Returns true if buzzer is running.

