Welcome to the Alvaro wiki!
int vector_leds[8]={0,1,2,3,4,5,6,7};//Creacion del vestor para 7 Leds
int i;
int j;
int l;
void setup() {
  // put your setup code here, to run once:
  for(;i<8;i++){
    pinMode(vector_leds[i],OUTPUT); //INPUT, OUTPUT
    }

}

void loop() {
  // put your main code here, to run repeatedly:
   juego3();
   juego6();
   juego5();
   juego4();
   juego2();
   juego1();
}

void juego1(){
 for(;l<=5;l++){ 
  for(;j<7;j++){ //Enciendo y apago 1 a 1 los LEDs del 1 al 7
    digitalWrite(vector_leds[j],HIGH);
    delay(50);
    digitalWrite(vector_leds[j],LOW);
    delay(50);
    } 
  for(;j>0;j--){ //Enciendo y apago 1 a 1 los LEDs del 7 al 1
   
    digitalWrite(vector_leds[j],HIGH);
    delay(50);
    digitalWrite(vector_leds[j],LOW);
    delay(50);
    }
 } 
 delay(50);
 
}

void juego2(){
 for(;l<=5;l++){
  for(; j<=8;j++){ //Prendo del 1 al 7
    digitalWrite(vector_leds[j], HIGH); 
    delay(50); 
    }
  for(; j>=0;j--){ // Al contrario de lo anterior
    digitalWrite(vector_leds[j], LOW);
    delay(50);
    }
    j=0;
    } 
 delay(50);
  l=0;
}

void juego3(){ // Queda el 1 prendido permanentemente
   for(;l<=5;l++){
  for (int j=2; j<=8; j++){ //Prende LEDs del 2 al 7
    digitalWrite(vector_leds[j], HIGH);  
    digitalWrite(vector_leds[j]-1,LOW);  
    delay(50); 
    }
  for (int j=7; j>=2; j--){ //Prende LEDs del 6 al 2
    digitalWrite(vector_leds[j], LOW); 
    digitalWrite(vector_leds[j]-1,HIGH);
    delay(50);
    }
     } 
 delay(50);
 l=0;
}

void juego4(){
 for(;l<=5;l++){
    int k=8; //Inicializo variable k
  for(; j<=4;j++){ 
    digitalWrite(vector_leds[j],HIGH); // Prende LEDs de 1 al 3
    digitalWrite(k-vector_leds[j],LOW); // Apaga LEDs del 4 al 7
    }
    delay(50);
    j=0; //Inicializo a 0 para continuar
  for(; j<=4;j++){ 
    digitalWrite(vector_leds[j],LOW); // Apaga LEDs del 1 al 3
    digitalWrite(k-vector_leds[j],HIGH); // Prende LEDs del 4 al 7 
    }
    delay(50);
    j=0; //Inicilizo a 0 para repetir
     } 
 delay(50);
l=0;
}

void juego5(){
 for(;l<=5;l++){
    int k=2; //Inicializo variable k
  for(j=0; j<=7;j++){ 
    digitalWrite(vector_leds[j],HIGH); // Prende LED 1
    digitalWrite(vector_leds[j]+2*k+2,HIGH); // Prende LEDs segun la operacion 1+2*2+2=7(en el primer caso) entonces prende los LEDs 1 y 7
    delay(50);
    digitalWrite(vector_leds[j],LOW); //Apaga LED 1
    digitalWrite(vector_leds[j]+2*k+2,LOW); // Apaga LEDs segun la operacion 1+2*2+2=7(en el primer caso)
    delay(50);
    k--; // Resta 1 a k para continuar el proceso asi comienza el segundo caso (2+2*1+2=6) entonces prende los LEDs 2 y 6
    }
     } 
 delay(50);
 l=0;
}

void juego6(){
 for(;l<=5;l++){
  int k=0; //Inicializo variable k
  digitalWrite(j=4,HIGH); // Prende LED 4
  delay(50);
  digitalWrite(j=4,LOW); //Apaga LED 4
  delay(50);
 for(j=3;j>=0;j--){ 
    digitalWrite(vector_leds[j],HIGH); // Prende LED 
    digitalWrite(vector_leds[j]+(2*k+2),HIGH); // Prende LEDs segun la operacion 
    delay(50);
    digitalWrite(vector_leds[j],LOW); //Apaga LED 
    digitalWrite(vector_leds[j]+2*k+2,LOW); // Apaga LEDs segun la operacion 
    delay(50);
    k++; // Suma 1 a k para continuar el proceso asi comienza el segundo caso 
    }
     } 
 delay(50);
 l=0;
}