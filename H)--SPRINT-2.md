# SUB-SYSTEM:
## Storage unit

# FABRICATION PLAN

Existing vertical box of diameter=6 cm for storing snacks.

Existing conical box of diameter=2 cm for storing masalas.

Foam sheet as lid of boxes.

Servo motors to control opening and closing of lid.

# INTERACTION ASPECT DETAILS
Data interaction:user input is sent and received through serial monitor and micro-controller

Energy interaction: power is supplied to dispense snacks and masala using servo motor into the coating pan.

# PROGRAM
#include <Servo.h>

Servo myservo1;

Servo myservo2;

Servo myservo3;  

int pos = 0;   
 

void setup() {

myservo1.attach(6);

  myservo2.attach(7);

  myservo3.attach(8); 

}

void loop() {

  for (pos = 0; pos <=90; pos += 1)

  { 

    myservo1.write(pos); 

    delay(15);      
       
  }

for (pos = 90; pos >=0; pos -= 1)

  { 

    myservo1.write(pos);    
          
    delay(15); 

  }

  for (pos = 0; pos <=60; pos += 1)

  { 

    myservo2.write(pos);

    delay(10);      
        
  }

for (pos =60; pos >=0; pos -= 1)

  {
 
    myservo2.write(pos); 

    delay(10);
             
  }

  for (pos = 0; pos <=60; pos += 1)

  { 

    myservo3.write(pos); 

    delay(10);   
          
  }

for (pos = 60; pos >=0; pos -= 1)

  { 

    myservo3.write(pos);

    delay(10); 
             
  }

# sprint 2 photo

![sprint2 pic](https://github.com/f-division-2019-2020-odd/Repo-02/blob/master/WhatsApp%20Image%202019-12-09%20at%208.19.45%20PM.jpeg)
