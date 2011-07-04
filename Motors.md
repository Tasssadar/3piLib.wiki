By default, motor speed is set dynamically, eg. if you set it from 0 to 255, its not at 255 immediately, but after some time (current setting is 1ms/1 speed point, so after 255 ms). You can turn off this mode by calling this function with "false":

    inline void setSoftAccel(bool enabled);

You can use these 3 functions to set motors power:

    setLeftMotor(int16_t speed);
    setRightMotor(int16_t speed);
    setMotorPower(int16_t left, int16_t right);

These are pretty much self-explanatory. Speed must be between -255 and 255.

    void setMotorPowerID(uint8_t motor, int16_t speed);

Helper - motor is motor id, 0 for left and 1 for right. It sets speed directly (as if setSoftAccel(false)).