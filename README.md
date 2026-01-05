// smart-led-button without |R
//Arduino project: RGB LED changes color on button press 
// C++ code
int state = 0; 

void setup() {
  pinMode(2, INPUT_PULLUP); 
  pinMode(9, OUTPUT);       
  pinMode(10, OUTPUT);      
  pinMode(11, OUTPUT);      
}

void loop() {
  if (digitalRead(2) == LOW) {
    state++; 
    if (state > 3) state = 0; 
    
    delay(300); 
  }
  if (state == 0) { 
    digitalWrite(9, LOW); digitalWrite(10, LOW); digitalWrite(11, LOW);
  } else if (state == 1) {
    digitalWrite(9, HIGH); digitalWrite(10, LOW); digitalWrite(11, LOW);
  } else if (state == 2) { 
    digitalWrite(9, LOW); digitalWrite(10, HIGH); digitalWrite(11, LOW);
  } else if (state == 3) { 
    digitalWrite(9, LOW); digitalWrite(10, LOW); digitalWrite(11, HIGH);
  }
}
