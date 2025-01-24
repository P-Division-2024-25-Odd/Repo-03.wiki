#include <LedControl.h>

LedControl lc = LedControl(12, 10, 11, 1); // Pins: DIN, CLK, CS, Number of max7219's

const int irSensorPin = 7; const int relay60MotorPinIN1 = 5; const int relay60MotorPinIN2 = 6; const int relay10MotorPinIN1 = 1; const int relay10MotorPinIN2 = 3;

const int pushMotorDuration = 1000; const int crushMotorDuration = 10000; const int delayDuration = 5000;

int crushedCanCount = 0;

void setup() { pinMode(irSensorPin, INPUT); pinMode(relay60MotorPinIN1, OUTPUT); pinMode(relay60MotorPinIN2, OUTPUT); pinMode(relay10MotorPinIN1, OUTPUT); pinMode(relay10MotorPinIN2, OUTPUT);

lc.shutdown(0, false); lc.setIntensity(0, 8); lc.clearDisplay(0); }

void loop() { if (digitalRead(irSensorPin) == HIGH) { // Display "ON" for 2 seconds displayText("ON", 2000);

// Move forward for 2 seconds (60rpm motor)
activateMotor(relay60MotorPinIN1, relay60MotorPinIN2, pushMotorDuration);

// Move in reverse for 2 seconds (60rpm motor)
activateMotorReverse(relay60MotorPinIN1, relay60MotorPinIN2, pushMotorDuration);

// Introduce 5-second delay
delay(delayDuration);

// Move forward for 20 seconds (10rpm motor)
activateMotor(relay10MotorPinIN1, relay10MotorPinIN2, crushMotorDuration);

// Move in reverse for 20 seconds (10rpm motor)
activateMotorReverse(relay10MotorPinIN1, relay10MotorPinIN2, crushMotorDuration);

// Update Display Count
crushedCanCount++;
displayCount();
} else { // Display "OFF" for 2 seconds displayText("OFF", 2000);

// Clear the display when in OFF state
lc.clearDisplay(0);

// Delay before next iteration
delay(delayDuration);

} }

void displayCount() { lc.clearDisplay(0); lc.setDigit(0, 0, crushedCanCount / 10, false); lc.setDigit(0, 1, crushedCanCount % 10, false); delay(2000); // Add a short delay to make the count visible for a moment }

void displayText(const char* text, int duration) { lc.clearDisplay(0);

int length = strlen(text);

for (int i = 0; i < length; ++i) { lc.setChar(0, i, text[i], false); }

delay(duration); }

void activateMotor(int relayPinIN1, int relayPinIN2, int duration) { digitalWrite(relayPinIN1, HIGH); digitalWrite(relayPinIN2, LOW); delay(duration); digitalWrite(relayPinIN1, LOW); digitalWrite(relayPinIN2, LOW); }

void activateMotorReverse(int relayPinIN1, int relayPinIN2, int duration) { digitalWrite(relayPinIN1, LOW); digitalWrite(relayPinIN2, HIGH); delay(duration); digitalWrite(relayPinIN1, LOW); digitalWrite(relayPinIN2, LOW); }