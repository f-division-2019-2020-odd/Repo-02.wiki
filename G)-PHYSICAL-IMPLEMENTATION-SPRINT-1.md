![](https://github.com/f-division-2019-2020-odd/Repo-02/blob/master/00-37-56-city-vs-village-3-638.jpg)
#  SUB-SYSTEM: 
## Coating and dispensing unit

# FABRICATION PLAN
Existing plastic box as coating pan

Nylon rod as rotating shaft

Acrylic sheet made froM laser cutting for paddles

# INTERACTION ASPECT DETAILS
Data interaction:user input is sent and received through serial monitor and micro-controller

Energy interaction: power is supplied to dc motor to rotate the paddles

# PROGRAM

void setup() {
  pinMode(9,OUTPUT);

  pinMode(10,OUTPUT);

  pinMode(11,OUTPUT);

  pinMode(12,OUTPUT);

void loop() {

 digitalWrite(9,HIGH);

  digitalWrite(10,LOW);

  delay(3000);

    digitalWrite(9,LOW);

  digitalWrite(10,HIGH);

  delay(3000);

    digitalWrite(9,LOW);


  digitalWrite(10,LOW);

    digitalWrite(11,HIGH);

  digitalWrite(12,LOW);

  delay(1500);

    digitalWrite(11,HIGH);

  digitalWrite(12,LOW);

  delay(3000);

    digitalWrite(11,LOW);

  digitalWrite(12,LOW);


  }


# SUB-SYSTEM PHOTO

![sprint1 pic](https://github.com/f-division-2019-2020-odd/Repo-02/blob/master/WhatsApp%20Image%202019-12-09%20at%207.15.28%20PM.jpeg)




