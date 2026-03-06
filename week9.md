# Week 9
Today is demo day! 

充气放气
```
int relayPin = 7;  // 继电器模块连接到 Arduino 的数字引脚 7

void setup() {
  pinMode(relayPin, OUTPUT);  // 设置继电器控制引脚为输出模式
}

void loop() {
  // 启动吸气模式
  digitalWrite(relayPin, HIGH);  // 启动继电器，电磁阀通电
  delay(5000);                   // 吸气持续 5 秒钟
  digitalWrite(relayPin, LOW);   // 关闭继电器，电磁阀断电
  delay(1000);           a        // 等待 1 秒钟
  
  // 启动放气模式
  digitalWrite(relayPin, HIGH);  // 启动继电器，电磁阀通电
  delay(5000);                   // 放气持续 5 秒钟
  digitalWrite(relayPin, LOW);   // 关闭继电器，电磁阀断电
  delay(1000);                   // 等待 1 秒钟
}

```


舵机
```
#include <Servo.h>

// 定义引脚
const int trigPin = 9;  // 超声波触发引脚
const int echoPin = 10; // 超声波回响引脚
const int servoPin = 6; // 舵机控制引脚

Servo myServo; // 创建舵机对象

long duration;
int distance;
bool hasMoved = false; // 记录是否已转动过舵机

void setup() {
  Serial.begin(9600);  // 启动串口监视器
  
  // 设置超声波引脚
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
  
  // 初始化舵机
  myServo.attach(servoPin);
  myServo.write(0);  // 初始位置为 0 度
  delay(1000);       // 等待舵机稳定
}

void loop() {
  // 发送超声波触发信号
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  // 读取 Echo 信号的回响时间
  duration = pulseIn(echoPin, HIGH);
  
  // 计算距离 (单位：厘米)
  distance = duration * 0.0344 / 2;

  // 打印当前距离到串口监视器
  Serial.print("Distance: ");
  Serial.print(distance);
  Serial.println(" cm");

  // 判断距离是否在 0 到 30 cm 之间
  if (distance > 0 && distance <= 30) {
    // 如果距离小于 20 cm 并且舵机还未转动
    if (distance < 20 && !hasMoved) {
      // 生成一个 0 到 180 之间的随机角度
      int randomAngle = random(0, 180);  
      myServo.write(randomAngle);  // 设置舵机到随机角度
      
      // 打印舵机角度到串口监视器
      Serial.print("Servo moved to: ");
      Serial.println(randomAngle);

      // 标记舵机已转动
      hasMoved = true;
      
      // 等待舵机转动完成
      delay(1000);  // 等待 1 秒钟，避免舵机过快转动

    }
  } 
  // 如果距离大于 30 cm 或者已经转动过舵机，则检查是否需要重置
  else if (distance > 30) {
    // 超过 30 cm 后，不转动舵机，重置已转动标记
    hasMoved = false;  // 重置状态，准备下一次转动
  }

  // 小延时避免串口输出过于频繁
  delay(200);
}


```


气泵1持续充气放气，一旦按下开关，气泵2会吹起三秒
```
// 定义引脚
const int buttonPin = 2;       // 按钮连接到数字2号引脚
const int relay1Pin = 3;       // 继电器1控制电磁阀1（气泵1）

// 定义时间变量
unsigned long lastPump1Time = 0;  // 第一个气泵的时间记录
const unsigned long pump1Interval = 5000; // 第一个气泵充气放气周期时间（5秒）
const unsigned long pump2Duration = 3000; // 第二个气泵放气时间（3秒）

bool buttonState = false;   // 按钮当前状态
bool lastButtonState = false; // 上一次按钮状态
bool pump1Active = true;    // 第一个气泵是否激活
bool pump2Active = false;   // 第二个气泵是否激活
unsigned long lastPump2Time = 0; // 第二个气泵放气的时间记录

void setup() {
  pinMode(buttonPin, INPUT);   // 按钮输入
  pinMode(relay1Pin, OUTPUT);  // 继电器1输出
  digitalWrite(relay1Pin, LOW); // 初始状态关闭气泵1
}

void loop() {
  // 读取按钮状态
  buttonState = digitalRead(buttonPin);

  // 按钮按下时触发
  if (buttonState == HIGH && lastButtonState == LOW) {
    pump2Active = true; // 启动第二个气泵（只在程序中模拟行为）
    lastPump2Time = millis(); // 记录第二个气泵的开始时间
    pump1Active = false; // 停止第一个气泵
    digitalWrite(relay1Pin, LOW); // 关闭第一个气泵
  }

  // 按钮松开时停止第二个气泵，恢复第一个气泵的操作
  if (buttonState == LOW && lastButtonState == HIGH) {
    pump2Active = false; // 停止第二个气泵
    pump1Active = true; // 恢复第一个气泵的操作
  }

  // 持续控制第一个气泵的充气放气周期
  if (pump1Active) {
    unsigned long currentMillis = millis();
    if (currentMillis - lastPump1Time >= pump1Interval) {
      // 切换第一个气泵的状态：如果当前是充气状态，则放气，反之亦然
      static bool pump1On = false;
      pump1On = !pump1On;
      digitalWrite(relay1Pin, pump1On ? HIGH : LOW);
      lastPump1Time = currentMillis;
    }
  }

  // 控制第二个气泵放气3秒（在代码中模拟，不通过继电器控制）
  if (pump2Active && millis() - lastPump2Time >= pump2Duration) {
    pump2Active = false; // 模拟第二个气泵停止
  }

  // 保存按钮状态，用于下次循环判断
  lastButtonState = buttonState;
}
```

气泵1持续充气放气，一旦按下开关，气泵2会吹起三秒
```
// 定义引脚
const int buttonPin = 2;  // 按钮连接到 Arduino 的数字引脚 2
int relayPin1 = 7;        // 继电器1控制气泵1（吸气和放气）
int relayPin2 = 8;        // 继电器2控制气泵2（放气一次后恢复）

// 按钮状态和去抖动处理
int buttonState = 0;
int lastButtonState = 0;
unsigned long lastDebounceTime = 0;
unsigned long debounceDelay = 50;

// 控制气泵1的状态（持续吸气和放气）
bool pumpState1 = false;  // false: 停止，true: 启动
bool pumpState2 = false;  // false: 停止，true: 启动
bool pump2Once = false;   // 标志位，表示气泵2是否已执行过一次放气操作
unsigned long interval = 5000; // 吸气/放气时间间隔（5秒）

void setup() {
  pinMode(buttonPin, INPUT_PULLUP);  // 设置按钮引脚为输入，并启用内置上拉电阻
  pinMode(relayPin1, OUTPUT);        // 设置继电器1为输出模式
  pinMode(relayPin2, OUTPUT);        // 设置继电器2为输出模式
  digitalWrite(relayPin1, LOW);      // 默认气泵1关闭
  digitalWrite(relayPin2, LOW);      // 默认气泵2关闭
  Serial.begin(9600);                // 启动串口监视器，用于调试
}

void loop() {
  // 读取按钮状态
  int reading = digitalRead(buttonPin);

  // 检测按钮状态的变化（去抖动）
  if (reading != lastButtonState) {
    lastDebounceTime = millis();  // 记录当前时间
  }

  // 如果按钮状态稳定并且已超过去抖动延时
  if ((millis() - lastDebounceTime) > debounceDelay) {
    // 如果按钮状态发生变化
    if (reading == LOW && lastButtonState == HIGH) {
      // 按钮按下，执行气泵2的放气一次操作
      if (!pump2Once) {
        pumpState2 = true;  // 启动气泵2
        digitalWrite(relayPin2, HIGH);  // 启动气泵2的继电器
        Serial.println("Pump 2 releasing air...");
        delay(5000); // 放气持续5秒钟
        digitalWrite(relayPin2, LOW);  // 停止气泵2
        pumpState2 = false;  // 气泵2停止放气
        pump2Once = true;  // 标记气泵2已执行过放气操作
        Serial.println("Pump 2 stopped.");
      }
    }
  }

  // 控制气泵1的吸气和放气交替
  if (!pumpState2) {  // 如果气泵2没有在放气
    pumpState1 = !pumpState1;  // 切换气泵1的状态
    if (pumpState1) {
      digitalWrite(relayPin1, HIGH);  // 启动气泵1的继电器（充气）
      Serial.println("Pump 1 started (Inflating).");
    } else {
      digitalWrite(relayPin1, LOW);   // 关闭气泵1的继电器（放气）
      Serial.println("Pump 1 stopped (Deflating).");
    }
    delay(interval);  // 吸气和放气持续5秒
  }

  // 更新按钮的上一个状态
  lastButtonState = reading;

  // 如果气泵2已经执行过一次放气操作，则恢复为正常状态
  if (pump2Once) {
    // 继续运行气泵1的吸气和放气
    pump2Once = false;  // 复位气泵2的状态
    Serial.println("Pump 2 reset to normal mode.");
  }
}

```

按钮控制吸气放气（常态为持续吹气放气，按下按钮停止，松开持续吹气放气）
```
int relayPin = 7;    // 继电器模块连接到 Arduino 的数字引脚 7
int buttonPin = 2;   // 按钮连接到数字引脚 2
int buttonState = 0; // 按钮的当前状态

void setup() {
  pinMode(relayPin, OUTPUT); // 设置继电器控制引脚为输出模式
  pinMode(buttonPin, INPUT_PULLUP); // 设置按钮引脚为输入模式，并启用内部上拉电阻
  Serial.begin(9600); // 初始化串口监视器，便于调试
}

void loop() {
  buttonState = digitalRead(buttonPin); // 读取按钮的状态
  
  if (buttonState == LOW) { // 如果按钮被按下（接地）
    // 启动吸气和放气模式
    Serial.println("开关开启，启动吸气和放气模式");
    
    // 启动吸气模式
    digitalWrite(relayPin, HIGH);  // 启动继电器，电磁阀通电
    delay(3000);                   // 吸气持续 5 秒钟
    digitalWrite(relayPin, LOW);   // 关闭继电器，电磁阀断电
    delay(1000);                   // 等待 1 秒钟

    // 启动放气模式
    digitalWrite(relayPin, HIGH);  // 启动继电器，电磁阀通电
    delay(2000);                   // 放气持续 5 秒钟
    digitalWrite(relayPin, LOW);   // 关闭继电器，电磁阀断电
    delay(1000);                   // 等待 1 秒钟
  } else {
    // 如果按钮未按下（高电平）
    Serial.println("开关关闭，继电器停止工作");
    digitalWrite(relayPin, LOW);   // 关闭继电器，电磁阀断电
  }
}
```
按钮控制吹气（按下后立马吹起）
```
int relayPin = 7;    // 继电器模块连接到 Arduino 的数字引脚 7
int buttonPin = 2;   // 按钮连接到数字引脚 2
int buttonState = 0; // 按钮的当前状态

void setup() {
  pinMode(relayPin, OUTPUT); // 设置继电器控制引脚为输出模式
  pinMode(buttonPin, INPUT_PULLUP); // 设置按钮引脚为输入模式，并启用内部上拉电阻
  Serial.begin(9600); // 初始化串口监视器，便于调试
}

void loop() {
  buttonState = digitalRead(buttonPin); // 读取按钮的状态
  
  if (buttonState == LOW) { // 如果按钮被按下（接地）
    Serial.println("按钮按下，气泵启动");
    digitalWrite(relayPin, HIGH);  // 启动气泵（继电器通电）
    // delay(2000);
    // digitalWrite(relayPin, LOW);   // 关闭继电器，电磁阀断电
    // delay(1000);                   // 等待 1 秒钟
  } else {
    Serial.println("按钮松开，气泵停止");
    digitalWrite(relayPin, LOW);   // 关闭气泵（继电器断电）
  }
}

```

我改的相结合的代码
```
int relayPin7 = 7;    // 继电器模块1连接到 Arduino 的数字引脚 7
int relayPin8 = 8;    // 继电器模块2连接到 Arduino 的数字引脚 8
int buttonPin = 2;   // 按钮连接到数字引脚 2
int buttonState = 0; // 按钮的当前状态

void setup() {
  pinMode(relayPin7, OUTPUT); // 设置继电器控制引脚为输出模式
  pinMode(buttonPin, INPUT_PULLUP); // 设置按钮引脚为输入模式，并启用内部上拉电阻
  Serial.begin(9600); // 初始化串口监视器，便于调试
}

void loop() {
  buttonState = digitalRead(buttonPin); // 读取按钮的状态
  //气泵2
  if (buttonState == HIGH) { // 如果按钮没有被按下（接地）
    // 启动吸气和放气模式
    Serial.println("停止伸舌头，开始鼓腮");
    digitalWrite(relayPin8, LOW);  // 关闭气泵
    // delay(2000);
    // digitalWrite(relayPin8, LOW);   // 关闭继电器，电磁阀断电
    // delay(1000);                   // 等待 1 秒钟
  } else {
    Serial.println("开始伸舌头，停止鼓腮");
    digitalWrite(relayPin8, HIGH);   // 打开气泵
  }

//气泵1
  if (buttonState == LOW) { // 如果按钮被按下（接地）
    // 启动吸气和放气模式  开始伸舌头2，停止鼓腮1
    
    // 启动吸气模式
    digitalWrite(relayPin7, HIGH);  // 启动继电器，电磁阀通电
    delay(3000);                   // 吸气持续 5 秒钟
    digitalWrite(relayPin7, LOW);   // 关闭继电器，电磁阀断电
    delay(1000);                   // 等待 1 秒钟

    // 启动放气模式
    digitalWrite(relayPin7, HIGH);  // 启动继电器，电磁阀通电
    delay(2000);                   // 放气持续 5 秒钟
    digitalWrite(relayPin7, LOW);   // 关闭继电器，电磁阀断电
    delay(1000);                   // 等待 1 秒钟
  } else {
    // 如果按钮未按下（高电平） 开始伸舌头，停止鼓腮
    //Serial.println("开关关闭，继电器停止工作");
    digitalWrite(relayPin7, LOW);   // 关闭继电器，电磁阀断电
  }

}
```

CHATGPT 写的相结合的代码
```
int relayPin1 = 7;    // 继电器 1，控制气泵 1
int relayPin2 = 8;    // 继电器 2，控制气泵 2
int buttonPin = 2;    // 按钮连接到数字引脚 2
int buttonState = 0;  // 按钮的当前状态
int lastButtonState = HIGH; // 上一次按钮的状态，初始时按钮未按下
unsigned long lastDebounceTime = 0;  // 上一次去抖动的时间
unsigned long debounceDelay = 50;    // 去抖动延迟时间，单位毫秒

void setup() {
  pinMode(relayPin1, OUTPUT); // 设置气泵 1 继电器为输出模式
  pinMode(relayPin2, OUTPUT); // 设置气泵 2 继电器为输出模式
  pinMode(buttonPin, INPUT_PULLUP); // 设置按钮引脚为输入模式，并启用内部上拉电阻
  Serial.begin(9600); // 初始化串口监视器，便于调试
}

void loop() {
  int reading = digitalRead(buttonPin); // 读取按钮的状态

  // 如果按钮状态有变化并且去抖动延迟已经过去
  if (reading != lastButtonState) {
    lastDebounceTime = millis(); // 更新去抖动时间
  }

  if ((millis() - lastDebounceTime) > debounceDelay) {
    // 状态变化且稳定，处理按钮按下或松开的逻辑
    if (reading != buttonState) {
      buttonState = reading;

      // 如果按钮被按下，切换气泵状态
      if (buttonState == LOW) { // 按钮被按下
        Serial.println("按钮按下，切换气泵");

        // 停止气泵 1，启动气泵 2
        digitalWrite(relayPin1, LOW);  // 停止气泵 1
        digitalWrite(relayPin2, HIGH); // 启动气泵 2
      }
    }
  }

  // 保存当前按钮状态，以便下次进行比较
  lastButtonState = reading;

  // 如果按钮没有被按下，保持气泵 1 持续吸气和放气模式，气泵 2 停止
  if (buttonState == HIGH) {
    Serial.println("按钮松开，气泵 1 启动，气泵 2 停止");

    // 启动气泵 1，进行吸气放气操作
    digitalWrite(relayPin1, HIGH); // 启动气泵 1
    delay(3000);                   // 吸气持续 3 秒
    digitalWrite(relayPin1, LOW);  // 停止气泵 1
    delay(1000);                   // 等待 1 秒

    digitalWrite(relayPin1, HIGH); // 启动气泵 1
    delay(2000);                   // 放气持续 2 秒
    digitalWrite(relayPin1, LOW);  // 停止气泵 1
    delay(1000);                   // 等待 1 秒
  }
}

```
待试
```
int relayPin7 = 7;    // 继电器模块1连接到 Arduino 的数字引脚 7（气泵1）
int relayPin8 = 8;    // 继电器模块2连接到 Arduino 的数字引脚 8（气泵2）
int buttonPin = 2;    // 按钮连接到数字引脚 2
int buttonState = 0;  // 按钮的当前状态

void setup() {
  pinMode(relayPin7, OUTPUT);  // 设置继电器控制引脚为输出模式（气泵1）
  pinMode(relayPin8, OUTPUT);  // 设置继电器控制引脚为输出模式（气泵2）
  pinMode(buttonPin, INPUT_PULLUP); // 设置按钮引脚为输入模式，并启用内部上拉电阻
  Serial.begin(9600); // 初始化串口监视器，便于调试
}

void loop() {
  buttonState = digitalRead(buttonPin); // 读取按钮的状态

  // 当按钮未按下时（按钮为高电平）
  if (buttonState == HIGH) {  
    Serial.println("按钮未按下：气泵2关闭，气泵1执行吸气和放气");

    // 控制气泵2（气泵2关闭）
    digitalWrite(relayPin8, LOW);  // 关闭气泵2

    // 控制气泵1（气泵1进行吸气和放气模式）
    digitalWrite(relayPin7, HIGH);  // 启动气泵1吸气
    delay(3000);                    // 吸气持续 3 秒钟
    digitalWrite(relayPin7, LOW);   // 关闭气泵1
    delay(1000);                    // 等待 1 秒钟

    // 放气模式
    digitalWrite(relayPin7, HIGH);  // 启动气泵1放气
    delay(2000);                    // 放气持续 2 秒钟
    digitalWrite(relayPin7, LOW);   // 关闭气泵1
    delay(1000);                    // 等待 1 秒钟

  } else {  // 当按钮按下时（按钮为低电平）
    Serial.println("按钮按下：气泵2吹气，气泵1关闭");

    // 控制气泵2（气泵2开始吹气）
    digitalWrite(relayPin8, HIGH);  // 启动气泵2吹气

    // 控制气泵1（气泵1关闭）
    digitalWrite(relayPin7, LOW);   // 关闭气泵1
  }
}

```
合并代码
```
#include <Servo.h>

// 定义引脚
const int trigPin = 9;   // 超声波触发引脚
const int echoPin = 10;  // 超声波回响引脚
const int servoPin = 6;  // 舵机控制引脚

Servo myServo;  // 创建舵机对象

long duration;
int distance;
bool hasMoved = false; // 记录是否已转动过舵机

// 继电器控制引脚
int relayPin7 = 7;    // 继电器模块1连接到 Arduino 的数字引脚 7（气泵1）
int relayPin8 = 8;    // 继电器模块2连接到 Arduino 的数字引脚 8（气泵2）
int buttonPin = 2;    // 按钮连接到数字引脚 2
int buttonState = 0;  // 按钮的当前状态

unsigned long lastMeasurementTime = 0; // 跟踪测量时间，避免频繁测距
const long measurementInterval = 20; // 测距间隔 100ms

void setup() {
  // 初始化串口监视器
  Serial.begin(9600);
  
  // 设置超声波引脚
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);

  // 初始化舵机
  myServo.attach(servoPin);
  myServo.write(0);  // 初始位置为 0 度
  delay(100);       // 等待舵机稳定

  // 设置继电器控制引脚为输出模式
  pinMode(relayPin7, OUTPUT);
  pinMode(relayPin8, OUTPUT);
  pinMode(buttonPin, INPUT_PULLUP);  // 按钮引脚为输入模式，并启用内部上拉电阻
}

void loop() {
  // 超声波测距，每100毫秒测量一次
  unsigned long currentMillis = millis();
  if (currentMillis - lastMeasurementTime >= measurementInterval) {
    lastMeasurementTime = currentMillis; // 记录当前时间

    // 发送超声波触发信号
    digitalWrite(trigPin, LOW);
    delayMicroseconds(2);
    digitalWrite(trigPin, HIGH); // 发送 10 微秒的 HIGH 信号
    delayMicroseconds(5);
    digitalWrite(trigPin, LOW);

    // 读取 Echo 信号的回响时间
    duration = pulseIn(echoPin, HIGH);

    // 计算距离 (单位：厘米)
    distance = duration * 0.0344 / 2;

    // 打印当前距离到串口监视器
    Serial.print("Distance: ");
    Serial.print(distance);
    Serial.println(" cm");

      // 距离检测与舵机控制
    if (distance > 0 && distance <= 60) {  // 如果距离小于 300 cm
        int randomAngle = random(0, 180);  // 生成一个随机角度
        myServo.write(randomAngle);  // 设置舵机到随机角度

        // 打印舵机角度到串口监视器
        Serial.print("Servo moved to: ");
        Serial.println(randomAngle);

        // 标记舵机已转动
        hasMoved = true;

        // 等待舵机转动完成
        delay(10);  // 等待 500ms，避免舵机过快转动
      }
     else {  // 如果距离大于 300 cm 或者已经转动过舵机
      hasMoved = false;  // 重置舵机移动标记，准备下一次转动
    }
  }
  // 小延时避免串口输出过于频繁
  delay(500);


    // 判断按钮状态和气泵控制逻辑
    buttonState = digitalRead(buttonPin); // 读取按钮状态
    if (buttonState == HIGH) { // 如果按钮未按下（高电平）
      // 气泵2开启，气泵1关闭
      Serial.println("停止伸舌头，开始鼓腮");
      digitalWrite(relayPin7, LOW);  // 关闭气泵1
      digitalWrite(relayPin8, HIGH); // 打开气泵2（开始吹气）
    } else { // 如果按钮按下（低电平）
      // 气泵1开启，气泵2关闭
      Serial.println("开始伸舌头，停止鼓腮");
      digitalWrite(relayPin7, HIGH); // 打开气泵1（吸气和放气）
      digitalWrite(relayPin8, LOW);  // 关闭气泵2
      // 启动吸气和放气模式
      delay(3000);  // 吸气持续 3 秒
      digitalWrite(relayPin7, LOW); // 关闭气泵1
      delay(1000);  // 等待 1 秒
      digitalWrite(relayPin7, HIGH); // 启动气泵1进行放气
      delay(2000);  // 放气持续 2 秒
      digitalWrite(relayPin7, LOW);  // 关闭气泵1
      delay(1000);  // 等待 1 秒
    }
}

```

