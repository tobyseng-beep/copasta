// SineFunction.c
// Lab 10 – EE 30
// MSP432 LaunchPad
#include "msp.h"
#include <math.h>

#define PI 3.14159

float SineFunction(float angle_degrees) {
    float radians = angle_degrees * (PI / 180.0);
    return sinf(radians);
}

void main(void) {
    WDT_A->CTL = WDT_A_CTL_PW | WDT_A_CTL_HOLD;   // Stop watchdog timer

    float angle = 30.0;     // Example input
    float result = SineFunction(angle);

    // You can set a breakpoint here and view `result` in CCS debugger
    while(1);
}
