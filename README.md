# Simple-lock-using-arduino-

 * Bàn phím Matrix Keypad (4x4 hoặc 3x4): Để nhập mật khẩu.
 * Màn hình LCD 16x2 (kèm module I2C): Để hiển thị trạng thái.
 * Động cơ Servo (SG90): Đóng vai trò là chốt khóa.
 * Còi (Buzzer): Kêu "tít" khi bấm phím.
 * Arduino Uno R3 và dây cắm.
🔌 Sơ đồ đấu nối
   LCD 16x2 (I2C):
   * GND -> GND; VCC -> 5V; SDA -> A4; SCL -> A5.
 * Keypad 4x4:
   * Nối 8 chân của Keypad vào các chân từ D9 xuống D2 trên Arduino.
 * Servo SG90:
   * Dây Đỏ -> 5V; Dây Nâu -> GND; DCy Cam (Tín hiệu) -> D10.
 * Buzzer:
   * Cực dương vào D11, cực âm vào GND.

Trước khi nạp code, bạn cần cài đặt 2 thư viện là Keypad và LiquidCrystal_I2C trong Arduino IDE (vào Tools -> Manage Libraries).
#include <Wire.h>
#include <LiquidCrystal_I2C.h>
#include <Keypad.h>
#include <Servo.h>
```
// Cấu hình LCD
LiquidCrystal_I2C lcd(0x27, 16, 2); 

// Cấu hình Keypad
const byte ROWS = 4; 
const byte COLS = 4; 
char keys[ROWS][COLS] = {
  {'1','2','3','A'},
  {'4','5','6','B'},
  {'7','8','9','C'},
  {'*','0','#','D'}
};
byte rowPins[ROWS] = {9, 8, 7, 6}; 
byte colPins[COLS] = {5, 4, 3, 2}; 
Keypad keypad = Keypad(makeKeymap(keys), rowPins, colPins, ROWS, COLS);

// Cấu hình Servo và Mật khẩu
Servo myServo;
char password[] = "1234"; // MẬT KHẨU CỦA BẠN Ở ĐÂY
char input[5];
int count = 0;

void setup() {
  lcd.init();
  lcd.backlight();
  myServo.attach(10);
  myServo.write(0); // Trạng thái khóa (0 độ)
  lcd.print("Nhap MK:");
}

void loop() {
  char key = keypad.getKey();
  
  if (key) {
    tone(11, 1000, 100); // Kêu tít nhẹ khi bấm
    input[count] = key;
    lcd.setCursor(count, 1);
    lcd.print("*");
    count++;

    if (count == 4) { // Khi đã nhập đủ 4 số
      delay(200);
      if (strcmp(input, password) == 0) {
        lcd.clear();
        lcd.print("Chinh xac!");
        myServo.write(90); // Mở khóa (90 độ)
        delay(3000);       // Chờ 3 giây rồi đóng lại
        myServo.write(0);
      } else {
        lcd.clear();
        lcd.print("Sai mat khau!");
        delay(2000);
      }
      // Reset để nhập lại
      lcd.clear();
      lcd.print("Nhap MK:");
      count = 0;
    }
  }
}
```
