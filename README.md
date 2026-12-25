# biometric-attendance-system
A beginner-friendly **Biometric Attendance System** using Arduino UNO, LCD display, pushbutton, and buzzer. This project simulates fingerprint-based attendance, displays attendance status and count in real time, and demonstrates embedded C programming, GPIO interfacing, and microcontroller-based automation.

#include <LiquidCrystal.h>

// LCD pins: RS, E, D4, D5, D6, D7
LiquidCrystal lcd(7, 6, 5, 4, 3, 2);

const int fingerprintButton = 8;
const int buzzer = 9;

int attendanceCount = 0;
bool previousState = LOW;

void setup() {
  pinMode(fingerprintButton, INPUT);
  pinMode(buzzer, OUTPUT);

  lcd.begin(16, 2);

  lcd.print("BIOMETRIC SYSTEM");
  lcd.setCursor(0, 1);
  lcd.print("Initializing...");
  delay(2000);

  lcd.clear();
  lcd.print("Place Finger");
}

void loop() {

  bool currentState = digitalRead(fingerprintButton);

  if (currentState == HIGH && previousState == LOW) {

    attendanceCount++;

    lcd.clear();
    lcd.print("Attendance OK");

    lcd.setCursor(0, 1);
    lcd.print("Total: ");
    lcd.print(attendanceCount);

    tone(buzzer, 1000, 300);

    delay(1000);

    lcd.clear();
    lcd.print("Place Finger");
  }

  previousState = currentState;
  delay(50);
}
