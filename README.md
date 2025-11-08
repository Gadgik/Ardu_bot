# Ardu_bot
```
int sp = 90;
int tsp = 80;
int gr = 500;
#include <Servo.h>

Servo s;
Servo b;

volatile long rt = 0, lt = 0;

void lenc() {
  if (digitalRead(10)) lt++;
  else lt--;
}

void renc() {
  if (digitalRead(11)) rt--;
  else rt++;
}


int rmin = 3000, rmax = 0, lmax = 0, lmin = 3000;
void setup() {
  s.attach(8);
  b.attach(9);

  Serial.begin(9600);
  pinMode(4, OUTPUT);
  pinMode(5, OUTPUT);
  pinMode(6, OUTPUT);
  pinMode(7, OUTPUT);

  pinMode(A0, INPUT);
  pinMode(A1, INPUT);
  pinMode(A2, INPUT);

  pinMode(2, INPUT);
  pinMode(3, INPUT);
  pinMode(10, INPUT);
  pinMode(11, INPUT);

  attachInterrupt(digitalPinToInterrupt(2), lenc, RISING);
  attachInterrupt(digitalPinToInterrupt(3), renc, RISING);
  open();
  up();
  acb();
  delay(300);
  down();
}

void up() {
  delay(300);
  b.write(20);
  delay(300);
}

void down() {
  delay(300);
  b.write(110);
  delay(300);
}

void open() {
  delay(300);
  s.write(85);
  delay(300);
}

void close() {
  delay(300);
  s.write(175);
  delay(300);
}

void sm(int l, int r) {
  digitalWrite(4, l < 0);
  digitalWrite(7, r < 0);
  analogWrite(5, constrain(abs(l), 0, 120));
  analogWrite(6, constrain(abs(r), 0, 120));
}

void res() {
  lt = 0;
  rt = 0;
}

int readl() {
  return map(analogRead(A0), lmin, lmax, 100, 900);
}

int readr() {
  return map(analogRead(A1), rmin, rmax, 100, 900);
}

void stop() {
  res();
  long t = millis();
  while (millis() - t < 300) {
    sm(lt * -20, rt * -20);
  }
  sm(0, 0);
}

void goT(long t, int speed = sp) {
  res();
  if (t >= 0) {
    while (rt < t and lt < t) {
      int u = (lt - rt) * 10;
      sm(speed - u, speed + u);
    }
  } else {
    while (rt > t and lt > t) {
      int u = (lt - rt) * 10;
      sm(-speed - u, -speed + u);
    }
  }
  stop();
}

void acb() {
  res();
  int p1, p2;
  while (rt < 1800) {
    sm(-tsp, tsp);
    p1 = analogRead(A0);
    p2 = analogRead(A1);
    lmin = min(lmin, p1);
    rmin = min(rmin, p2);
    lmax = max(lmax, p1);
    rmax = max(rmax, p2);
  }
  while (readr() < gr) sm(-tsp, tsp);
  rnd();
}

void rnd() {
  long t = millis();
  while (millis() - t < 150) {
    float u = (readl() - readr()) * 0.15;
    sm(0 - u, 0 + u);
  }
  stop();
}

int lu = 0;
void lf(int speed = sp) {
  int u = readl() - readr();
  float err = u * 0.05 + (u - lu) * 0.15;
  sm(speed - err, speed + err);
  lu = u;
}

bool cross(int n, bool go = false, int cm = 40) {
  bool was = 0;
  int count = 0;
  bool flag = 0;

  while (n) {
    lf();
    if (readr() > gr and readl() > gr) {
      if (IR() < cm) {
        count++;
        if (count > 5) {
          flag = 1;
        }
      } else {
        count = 0;
      }
      if (!was) {
        n--;
        was = 1;
      }
    } else {
      was = 0;
    }
  }
  if (go) {
    res();
    while ((rt + lt) / 2 < 170) {
      lf();
      if (IR() < cm) {
        count++;
        if (count > 5) {
          flag = 1;
        }
      } else {
        count = 0;
      }
    }
    stop();

  } else stop();
  return flag;
}


void turnR() {
  res();
  while (lt < 130) sm(tsp, -tsp);
  while (readl() < gr) sm(tsp, -tsp);
  rnd();
}

void turnL() {
  res();
  while (rt < 130) sm(-tsp, tsp);
  while (readr() < gr) sm(-tsp, tsp);
  rnd();
}

void turn180() {
  res();
  while (rt < 350) sm(-tsp, tsp);
  while (readr() < gr) sm(-tsp, tsp);
  rnd();
}

void lineT(long t) {
  res();
  while ((lt + rt) / 2 < t) {
    lf();
  }
  stop();
}

float IR() {
  float s = 0;
  for (int i = 0; i < 10; i++) {
    s += 6554 / analogRead(A2) - 1;
  }
  return s / 10;
}

```
