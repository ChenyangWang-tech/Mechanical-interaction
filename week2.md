# Week-2
## Potentiometer
Level 2：Combine potentiometer with the neopixel circuits
```
#include <Adafruit_NeoPixel.h>

#define PIN            6     // Neopixel 数据引脚
#define NUMPIXELS      5     // Neopixel 数量
#define POT_PIN        A0    // 电位计引脚

Adafruit_NeoPixel pixels(NUMPIXELS, PIN, NEO_GRB + NEO_KHZ800);

void setup() {
  pixels.begin();
}

void loop() {
  int potValue = analogRead(POT_PIN);       // 读取电位计值
  int brightness = map(potValue, 0, 1023, 0, 255); // 映射到 0-255
  pixels.setPixelColor(0, pixels.Color(brightness, 255, 0)); // 设置绿色
  pixels.setPixelColor(2, pixels.Color(brightness, 0, 0)); // 设置红色
  pixels.setPixelColor(4, pixels.Color(brightness, 0, 255)); // 设置蓝色
  pixels.show();
  delay(50); // 延迟以减少闪烁
}

```


https://git.arts.ac.uk/24001444/Creative-Making/assets/1324/4e007f66-f3a8-46b3-9757-358ac23e5502



Level 1：Use the Potentiometer to dim an LED
```
const int potPin = A0;      // 电位计连接到模拟引脚A0
const int ledPin = 6;       // LED连接到数字引脚6

void setup() {
  pinMode(ledPin, OUTPUT);   // 设置LED引脚为输出模式
}

void loop() {
  int value = analogRead(potPin);     // 读取电位计的值
  delay (100);// 小延迟以提高稳定性
  int brightness = (255.0/1023.0) * value; //将电位计值 （0-1023） 转换为适合 LED 亮度 （0-255） 的范围
  //brightness = map(value, 0, 1023, 0, 255); //或者可以使用 Arduino 库中提供的直接 map（） 函数
  analogWrite(ledPin, brightness);              // 设置LED亮度                 
}

```


https://git.arts.ac.uk/24001444/Creative-Making/assets/1324/0e2adf25-c3e4-4adf-929d-be79920c2243



## Light Theremin
```
int sensorValue; //光敏感应器的值
int sensorLow = 1023; //最低值
int sensorHigh = 0; //最高值

const int ledPin = 13; //给校准器命名一个常数

void setup(){
  pinMode(ledPin, OUTPUT); // 输出校准器
  digitalWrite(ledPin, HIGH); //通电

  while(millis() < 5000){ // while 循环一个5秒 millis检查当下时间并报告上次通电和运行时间
    sensorValue = analogRead(A0); //在循环中，读取传感器的值，不论大于还是小于，都会更新变量
    if (sensorValue > sensorHigh){
      sensorHigh = sensorValue;
    }
    if (sensorValue < sensorLow){
      sensorLow = sensorValue;
    }

  }
  digitalWrite (ledPin, LOW);

}

void loop(){ 
  sensorValue = analogRead(A0); 
  int pitch = //创建pitch变量
  map (sensorValue, sensorLow, sensorHigh, 50, 4000); //pitch的值会从sensorValue映射，sensorLow和sensorHigh传入值的边界，50-4000是输出值的边界
  tone (8, pitch, 20); //在哪个引脚上放音乐，播放什么频率，播放多长的音符

  delay (10); //延迟
}

```


https://git.arts.ac.uk/24001444/Creative-Making/assets/1324/1ee3c129-e384-4973-86b2-04e4afd6ebb6




## Temperature Sensor
```
const int sesorPin = A0;
const float baselineTemp = 25.0;

void setup(){
  Serial.begin(9600);

for(int pinNumber = 2; pinNumber<5; pinNumber++){
  pinMode(pinNumber, OUTPUT);
  digitalWrite(pinNumber, LOW);

}
}

int sensorPin=A0;
void loop(){
  int sensorVal = analogRead(sensorPin);
  Serial. print("Sensor Value: ");
  Serial. print(sensorVal);

  float voltage = (sensorVal/1024.0) * 5.0;

  Serial. print(", Volts:");
  Serial. print(voltage);

  Serial .print(", degree C:");

  float temperature = (voltage - 0.5)*100;
  Serial .println(temperature);

  if (temperature < baselineTemp){
    digitalWrite(2, HIGH);
    digitalWrite(3, LOW);
    digitalWrite(4, LOW);
  } else if (temperature >= baselineTemp+2 && temperature < baselineTemp+4){
    digitalWrite(2, HIGH);
    digitalWrite(3, HIGH);
    digitalWrite(4, LOW);
  }else if (temperature > baselineTemp+6){
    digitalWrite(2, HIGH);
    digitalWrite(3, HIGH);
    digitalWrite(4, HIGH);
}

delay (1);
}
```

https://git.arts.ac.uk/24001444/Creative-Making/assets/1324/be5f0e1a-cd37-4b1c-92aa-06d542a8c396



## Neopixels
Level 1: Adafruit LED Strip （Change Color/ Change the Timings/ Interact with only the 4th LED）
```
// NeoPixel Ring simple sketch (c) 2013 Shae Erisson
// Released under the GPLv3 license to match the rest of the
// Adafruit NeoPixel library

#include <Adafruit_NeoPixel.h>
#ifdef __AVR__
 #include <avr/power.h> // Required for 16 MHz Adafruit Trinket
#endif

// Arduino 的引脚与 NeoPixels 相连
#define PIN        7 
// How many NeoPixels are attached to the Arduino?
#define NUMPIXELS 5 // LED灯灯泡数量

// When setting up the NeoPixel library, we tell it how many pixels,
// and which pin to use to send signals. Note that for older NeoPixel
// strips you might need to change the third parameter -- see the
// strandtest example for more information on possible values.
Adafruit_NeoPixel pixels(NUMPIXELS, PIN, NEO_GRB + NEO_KHZ800);

#define DELAYVAL 500 // Time (in milliseconds) to pause between pixels

void setup() {
  // These lines are specifically to support the Adafruit Trinket 5V 16 MHz.
  // Any other board, you can remove this part (but no harm leaving it):
#if defined(__AVR_ATtiny85__) && (F_CPU == 16000000)
  clock_prescale_set(clock_div_1);
#endif
  // END of Trinket-specific code.

  pixels.begin(); // INITIALIZE NeoPixel strip object (REQUIRED)
}

void loop() {
  pixels.clear(); // Set all pixel colors to 'off'

  // The first NeoPixel in a strand is #0, second is 1, all the way up
  // to the count of pixels minus one.
  for(int i=0; i<NUMPIXELS; i++) { // For each pixel...

    // pixels.Color() takes RGB values, from 0,0,0 up to 255,255,255
    pixels.setPixelColor(i, pixels.Color(150, 150, 0)); //循环灯
    pixels.setPixelColor(3, pixels.Color(255, 0, 0)); //仅改变第三个LED

    pixels.show();   // Send the updated pixel colors to the hardware.

    delay(300); // 下一次通过循环前暂停时间
  }
}
```

https://git.arts.ac.uk/24001444/Creative-Making/assets/1324/29fc438b-aa10-4d4c-aada-353b507d0cc1



Level 2: Own Patterns
```
// NeoPixel Ring simple sketch (c) 2013 Shae Erisson
// Released under the GPLv3 license to match the rest of the
// Adafruit NeoPixel library

#include <Adafruit_NeoPixel.h>
#ifdef __AVR__
 #include <avr/power.h> // Required for 16 MHz Adafruit Trinket
#endif

// Arduino 的引脚与 NeoPixels 相连
#define PIN        7 
// How many NeoPixels are attached to the Arduino?
#define NUMPIXELS 5 // LED灯灯泡数量

// When setting up the NeoPixel library, we tell it how many pixels,
// and which pin to use to send signals. Note that for older NeoPixel
// strips you might need to change the third parameter -- see the
// strandtest example for more information on possible values.
Adafruit_NeoPixel pixels(NUMPIXELS, PIN, NEO_GRB + NEO_KHZ800);

#define DELAYVAL 500 // Time (in milliseconds) to pause between pixels

void setup() {
  // These lines are specifically to support the Adafruit Trinket 5V 16 MHz.
  // Any other board, you can remove this part (but no harm leaving it):
#if defined(__AVR_ATtiny85__) && (F_CPU == 16000000)
  clock_prescale_set(clock_div_1);
#endif
  // END of Trinket-specific code.

  pixels.begin(); // INITIALIZE NeoPixel strip object (REQUIRED)
}

void loop() {
  pixels.clear(); // Set all pixel colors to 'off'

  // The first NeoPixel in a strand is #0, second is 1, all the way up
  // to the count of pixels minus one.
  for(int i=0; i<NUMPIXELS; i++) { // For each pixel...

    // pixels.Color() takes RGB values, from 0,0,0 up to 255,255,255
    pixels.setPixelColor(0, pixels.Color(0, 255, 0)); //仅改变第一个LED
    pixels.setPixelColor(2, pixels.Color(255, 0, 0)); //仅改变第三个LED
    pixels.setPixelColor(4, pixels.Color(0, 0, 255)); //仅改变第五个LED

    pixels.show();   // Send the updated pixel colors to the hardware.

    delay(300); // 下一次通过循环前暂停时间
  }
}
```
![82c3ee607d3c13823648a9aef52c445](https://git.arts.ac.uk/24001444/Creative-Making/assets/1324/5d85c318-a39b-48e7-a4a5-61fe8dce6608)

Level 3:
```
#include <Adafruit_NeoPixel.h>

#define PIN        6    // 数据引脚
#define NUMPIXELS  5   // LED 灯条上的 LED 数量

Adafruit_NeoPixel pixels(NUMPIXELS, PIN, NEO_GRB + NEO_KHZ800);

void setup() {
  pixels.begin(); // 初始化 Neopixel
}

void loop() {
  for (int i = 0; i < NUMPIXELS; i++) { // 遍历每个 LED
    pixels.clear(); // 清除之前的 LED 状态
    pixels.setPixelColor(i, pixels.Color(255, 0, 0)); // 设置当前 LED 为红色
    pixels.show(); // 更新 LED 状态
    delay(500); // 延迟 500 毫秒
  }
}

```

https://git.arts.ac.uk/24001444/Creative-Making/assets/1324/c3e5a0ce-bc6a-4248-9099-ceabb49f343f
