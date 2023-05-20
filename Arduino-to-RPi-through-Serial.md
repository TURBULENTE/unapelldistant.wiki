Arduino Code:

/* Este código envía un "0" por serial, cada vez que cae una gotita en el sensor de agua Fonduino
 *  Basado en el ejemplo de:  https://arduinogetstarted.com/tutorials/arduino-water-sensor
 */

// Mandaremos un número distinto por cada sensor

// Sensor 1
#define POWER_PIN  7
#define SIGNAL_PIN A5

int value = 0; // variable to store the sensor value
int umbral0= 150;

void setup() {
  Serial.begin(9600);
  pinMode(POWER_PIN, OUTPUT);   // configure D7 pin as an OUTPUT
  digitalWrite(POWER_PIN, LOW); // turn the sensor OFF
}

void loop() {
  digitalWrite(POWER_PIN, HIGH);  // turn the sensor ON
  delay(10);                      // wait 10 milliseconds
  value = analogRead(SIGNAL_PIN); // read the analog value from sensor
  digitalWrite(POWER_PIN, LOW);   // turn the sensor OFF

  /*Serial.print("Sensor value: ");
  Serial.println(value);*/

  delay(100);

  if (value >= umbral0){
Serial.println(0);
  }


RPi Code:


#!/usr/bin/env python3
import serial
if __name__ == '__main__':
    ser = serial.Serial('/dev/ttyACM0', 9600, timeout=1)
    ser.reset_input_buffer()
    while True:
        if ser.in_waiting > 0:
            line = ser.readline().decode('utf-8').rstrip()
            print(line)