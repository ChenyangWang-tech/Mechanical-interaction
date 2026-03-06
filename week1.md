# Week-1
## Level 1: Dual LED Control

```
  const int led1=9;
  const int led2=10;
// the setup function runs once when you press reset or power the board
void setup() {
  // initialize digital pin LED_BUILTIN as an output.
  pinMode(led1, OUTPUT);
  pinMode(led2, OUTPUT);
}

// the loop function runs over and over again forever
void loop() {
  
  digitalWrite(led1, HIGH);  // turn the LED on (HIGH is the voltage level)
  delay(500);                      // wait for a second
  digitalWrite(led1, LOW);   // turn the LED off by making the voltage LOW
  delay(500);

  digitalWrite(led2, HIGH); // Turn on LED
  delay(1500); // Wait 1 second
  digitalWrite(led2, LOW);  // Turn off LED
  delay(1500);
}
```
![bb3047b85ecd2f5122e4ff388847c9c](https://git.arts.ac.uk/24001444/Week-1/assets/1324/537892ac-3025-41bf-9307-36d6979895b4)

![fb61150c7b998c93811ca7820dc249c](https://git.arts.ac.uk/24001444/Week-1/assets/1324/8870b0cf-a19e-4726-a7ab-169f3f4a2838)

## Level 2: Advanced LED Control
```
 const int led1=9; //LED1连接到数字引脚9
  const int led2=10; //LED1连接到数字引脚10
  const int led3=11; //LED1连接到数字引脚11

void setup() { // 按复位键或给电路板供电时，设置功能运行一次
  
  pinMode(led1, OUTPUT); //设置LED1为输出模式
  pinMode(led2, OUTPUT); //设置LED2为输出模式
  pinMode(led3, OUTPUT); //设置LED3为输出模式
}


void loop() { //持续循环
  

  digitalWrite(led1, HIGH); // 点亮LED1
  delay(1000); // LED1点亮500毫秒
  digitalWrite(led1, LOW); // 熄灭LED1
  delay(1000); // LED1熄灭500毫秒

  for (int brightness = 0; brightness <= 255; brightness++) { //逐渐亮起
    analogWrite(led1, brightness);//设置LED亮度
    delay(10);//等待10毫秒
  }
  for (int brightness = 255; brightness <= 0; brightness--) { //逐渐熄灭
    analogWrite(led1, brightness);
    delay(10);//等待10毫秒
  }


  digitalWrite(led2, HIGH);
  delay(1000);
  digitalWrite(led2, LOW);
  delay(1000);

  for (int brightness = 0; brightness <= 255; brightness++) {
    analogWrite(led2, brightness);
    delay(10);
  }
  for (int brightness = 255; brightness <= 0; brightness--) {
    analogWrite(led2, brightness);
    delay(10);
  }


  digitalWrite(led3, HIGH);
  delay(1000);
  digitalWrite(led3, LOW);
  delay(1000);

  for (int brightness = 0; brightness <= 255; brightness++) {
    analogWrite(led3, brightness);
    delay(10);
  }
  for (int brightness = 255; brightness <= 0; brightness--) {
    analogWrite(led3, brightness);
    delay(10);
  }

}

```
![33baa9e568478b963320555f8f96034](https://git.arts.ac.uk/24001444/Week-1/assets/1324/0f9a24fb-a530-45d3-a7e4-03486bd0abe9)

## Level 3: RGB LED
```
// 显示特定光
// 定义引脚
int redPin = 9;    // 红色引脚
int greenPin = 10; // 绿色引脚
int bluePin = 11;  // 蓝色引脚

void setup() {
  pinMode(redPin, OUTPUT);
  pinMode(greenPin, OUTPUT);
  pinMode(bluePin, OUTPUT);
}

void loop() {
  // 显示红色
  setColor(255, 0, 0); // 红色
  delay(1000); // 显示1秒

  // 显示绿色
  setColor(0, 255, 0); // 绿色
  delay(1000); // 显示1秒

  // 显示蓝色
  setColor(0, 0, 255); // 蓝色
  delay(1000); // 显示1秒

  // 显示白色
  setColor(255, 255, 255); // 白色
  delay(1000); // 显示1秒

  // 显示黑色（关闭所有颜色）
  setColor(0, 0, 0); // 关闭
  delay(1000); // 显示1秒
}

// 设置颜色的函数
void setColor(int red, int green, int blue) {
  analogWrite(redPin, red);
  analogWrite(greenPin, green);
  analogWrite(bluePin, blue);
}
```

```
// 显示渐变光
//观察到RGB灯的颜色在渐渐变化，可以组合出多种颜色
/*
   需求：
   ①红灯变亮，绿灯变暗，蓝灯常亮
   ②蓝灯变亮，红灯变暗，绿灯常亮
   ③绿灯变亮，蓝灯变暗，红灯常亮
*/
int RedPin = 9;
int GreenPin = 10;
int BluePin = 11;    //定义LED接口
int redval = 0;
int blueval = 0;
int greenval = 0;   //定义LED变量
int value;
 
static void color(int red, int blue, int green);  //给LED接口相关模拟值
 
void setup() 
{
   pinMode(RedPin, OUTPUT);
   pinMode(BluePin, OUTPUT);
   pinMode(GreenPin, OUTPUT);//设置LED接口为输出接口
}
 
void loop() {
  value++;
  if (value < 200)
  {
    redval++;         //0-200       红色最亮变暗
    greenval--;       //0-（-200）  绿色瞬间熄灭后变亮
    blueval = 1;      //1           蓝色一直很亮         红+蓝=紫-->蓝+绿=青
  }
  else if (value < 400)
  {
    blueval++;        //1-200      蓝色最亮变暗
    redval--;         //200-0      红色变亮
    greenval = 1;     //1          绿色一直很亮          蓝+绿=青-->红+绿=黄
  }
  else if (value < 600)
  {
    greenval++;       //1-200       绿色最亮变暗   
    blueval--;        //1-（-199）  蓝色瞬间熄灭后变亮
    redval = 1;       //1           红色一直很亮          红+绿=黄-->红+蓝=紫
  }
  else
  {
    value = 0;       //重新给val赋值进行新循环
  }
  color(redval, blueval, greenval);  //执行color()函数
  delay(20);
}
 
static void color(int red, int blue, int green)  //给LED接口相关模拟值
{
  analogWrite(RedPin, red);
  analogWrite(BluePin, blue);
  analogWrite(GreenPin, green);
}
```
![6091d82793c93c828e1a65182655ebd](https://git.arts.ac.uk/24001444/Week-1/assets/1324/b94e3701-16a1-4312-9a68-7f6c76e4640d)

![dc5783e5c23f41e1120f6e6867161d3](https://git.arts.ac.uk/24001444/Week-1/assets/1324/01016630-24c5-4e57-9b30-aac0937a2d0e)


Leve 4: Push-button control
```
#define pin_led 7 //控制led的亮灭
#define pin_button 6  //用于读取按钮状态

bool flag = false;  //切换LED状态的标志位（每次按下取反）
bool button_down_flag = false;  //用于消抖，表按钮按下

void setup() {
  Serial.begin(9600);
  pinMode(pin_led, OUTPUT);  //led引脚设为输出模式
  pinMode(pin_button, INPUT_PULLUP); //把控制开关引脚设为上拉状态(高电平)
}

void loop() {
  if(digitalRead(pin_button) == LOW){
    button_down_flag = true;  //表示按钮已经按下（没弹起）
    Serial.println("按钮按下");
    delay(50);  //延迟50ms
    // 再次检测，如果pin_button为高电平，表示已经弹起
    if(digitalRead(pin_button) == HIGH && button_down_flag){
      Serial.println("按钮弹起");
      flag = !flag;  //切换状态
      digitalWrite(pin_led, flag == true ? HIGH : LOW);  //写入 
      button_down_flag = false;  //重新赋值
    }
  }
}
```
![ad79993b2b724e3bf83c3268eb39964](https://git.arts.ac.uk/24001444/Week-1/assets/1324/78803be6-602b-4cbd-83cb-e05baaa4f751)

```
int switchState = 0;

void setup() {

  Serial.begin(9600); // 初始化串口通信
  Serial.println(switchState); // 打印开关状态到串口监视器

  // put your setup code here, to run once:
  pinMode(3, OUTPUT);
  pinMode(4, OUTPUT);
  pinMode(5, OUTPUT);
  pinMode(2, INPUT);

  Serial.println("Setup completed");// 提示初始化已完成
  
}

void loop() {
  // put your main code here, to run repeatedly:
  switchState = digitalRead(2);
  // 打印开关状态
  Serial.print("Switch state: ");
  Serial.println(switchState);

  if(switchState == LOW){

    digitalWrite(3, HIGH);//green
    digitalWrite(4, LOW);//red
    digitalWrite(5, LOW);//red
    Serial.println("Switch not pressed");
  }
  else{
    digitalWrite(3, LOW);//green
    digitalWrite(4, LOW);//red
    digitalWrite(5, HIGH);//red

    delay(250);

    digitalWrite(4, HIGH);//red
    digitalWrite(5, LOW);//red
    delay(250);
    Serial.println("Switch pressed");
  }
  
}
```
![9790a5ab88095bc67bc2519f7168106](https://git.arts.ac.uk/24001444/Week-1/assets/1324/2f2daa54-7f94-431b-9939-ca22dfd14929)
![d44ff24cadea784550a15c11c67089c](https://git.arts.ac.uk/24001444/Week-1/assets/1324/1933d88d-3b3e-4046-a709-7bc53ac88e28)
