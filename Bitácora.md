## Introducción
A la hora de pensar que proyecto final ibamos a realizar, tuvimos varias ideas que acabamos filtrando:
- **Drone**, que descartamos por practicidad, dado que estimamos que podía desencadenar muchos inconvenientes en la parte del control.
- **BB8**, nos pareció la mejor opción inicial, pero coincidimos en idea de proyecto con otro grupo, y creimos conveniente cambiar, dado que se trata de un proyecto creativo, y no nos gustaba la idea de hacer lo mismo que otras personas.
- **Casco Iron Man**, pensamos que a nivel electrónico era el más sencillo de todos, pero la parte de diseño podía llegar a ser bastante compleja.

De modo que al final la opción que escogimos fue hacer un **[BeerBot](https://github.com/csanrod/Mecatronica-Proyecto)**, que consiste en realizar un mecanismo capaz de servir cerveza de un botellín, en un vaso inclinado. Todo ello controlado a través de sensores y actuadores, que se gestionan mediante un microcontrolador del tipo arduino.

Nos pareció la opción más equilibrada en cuanto a complejidad y completitud, por eso la escogimos. 

## 1. Servomotores
Tras pensar que tipos de sensores y actuadores ibamos a necesitar, me dispuse a conocer el funcionamiento de los servomotores, cuya función en el mecanismo será **inclinar un determinado ángulo aquellos elementos que requieran un giro**. En este caso el vaso y el botellín.

Para ello, empleé una herramienta de simulación llamada [TikerCad](https://www.tinkercad.com), donde realicé el siguiente programa de prueba para comprobar el funcionamiento de este actuador:

```C++
#include <Servo.h>
const unsigned int PIN_SERVO = 7;
Servo myservo;
float pos;

void setup() 
{  
  myservo.attach(PIN_SERVO);
}

void loop() 
{  
  // Ajustar valor
  for (pos = 0; pos <= 90; pos += 0.5) {
    myservo.write(pos);              
    delay(5);                       
  }
  for (pos = 180; pos >= 0; pos -= 1) {
    myservo.write(pos);              
    delay(15);                       
  }
}
```
Y este fué el resultado:
<p align="center">
<img src="https://github.com/csanrod/Mecatronica-2022-2023/blob/main/res/servo.gif" alt="servo GIF" width="800"/>
</p>
<p align="center">
Fig 1. Funcionamiento del servo
</p>

Lo que sugiere una interfaz sencilla de uso, pero que habrá que calibrar para obtener los ángulos deseados.

Por otro lado, deberá tener la suficiente fuerza para poder girar los elementos del mecanismo. Esto lo vemos en las especificaciones del motor, con el par de torsión que se expresa en kg/cm, es decir, para un par motor de 5 kg/cm, implica que a 1 cm puede levantar 5 kg, a 0.5 cm 10 kg, a 2 cm 2.5 kg, y así sucesivamente.

En este caso, no nos importa el consumo porque será un mecanismo que siempre estará conectado, por tanto no es un parámetro relevante, sin embargo, debe funcionar a 5V para ser compatible con nuestro microcontrolador Arduino.

## 2. Diseños
Dentro del proyecto, diseñé la parte de los soportes para el vaso, así como ayudé en el diseño del vaso, junto con mi compañero Benjamín.

Para ello, empleé la herramienta **[FreeCad](https://www.freecadweb.org/)**, a través de la pestaña "Part Design", donde pude realizar sketches, con el fin de extruirlos y generar las piezas deseadas.

<p align="center">
<img src="https://github.com/csanrod/Mecatronica-2022-2023/blob/main/res/complex_sketch.png" alt="sketches" width="500"/>
</p>
<p align="center">
Fig 2.1 Sketch soporte del eje y soporte del servo
</p>

_*La figura de la derecha tiene 1 DoF porque quería que la altura del hueco para el servo, a efectos de diseño fuera visualizable de forma rápida._

Y tras la extrusión, quedó lo siguiente:

<p align="center">
<img src="https://github.com/csanrod/Mecatronica-2022-2023/blob/main/res/complex_3D.png" alt="3D" width="500"/>
</p>
<p align="center">
Fig 2.2 Extrusión soporte del eje y soporte del servo
</p>

Por último adapté el diseño a las medidas deseadas y agregué huecos para los enlaces de unas piezas con otras. 

Para ello, tuve que ajustarme al servo de la botella (que es mucho más potente, debido a que tiene que a acarrear el torque más fuerte del sistema), con dimensiones distintas a las del servo del vaso.

Para los huecos de los tornillos, me apoyé en el siguiente [material](https://proyectoscad.com/blog/tabla-diametro-broca-para-rosca-metrica/), donde medí el diametro y el paso de los tornillos (M2x1.0) para estimar un buen dimensionado.

Finalmente quedó así:

<p align="center">
<img src="https://github.com/csanrod/Mecatronica-2022-2023/blob/main/res/soporte_servo_botella.png" alt="Soporte final del servo de la botella" width="500"/>
</p>
<p align="center">
Fig 2.3 Soporte final del servo de la botella
</p>

Por último descargué los ficheros en STL para poder llevarlos a imprimir.

### Re-visitando el diseño (tras pruebas en real)
Avanzando en el proyecto y ya en las pruebas en real, nos topamos con el problema de que la botella temblaba en su movimiento, y pensamos que podía ser causado por forzar el mecanismo del servo que la controla, ya que la distribución del peso en la estructura no era adecuada.

<p align="center">
<img src="https://github.com/csanrod/Mecatronica-2022-2023/blob/main/res/temblor_botella.gif" alt="temblor gif" width="500"/>
</p>
<p align="center">
Fig 2.4 Temblor mecanismo
</p>

Por ello, creimos conveniente agregar un apoyo que centralizase la carga y aliviase el trabajo del servo motor. En mi caso, tuve que diseñar la cubierta que conectaba el soporte de la botella, con el pilar que sostiene al eje, resultando lo siguiente:

<p align="center">
<img src="https://github.com/csanrod/Mecatronica-2022-2023/blob/main/res/recipiente_eje_botella.png" alt="Cubierta eje-soporte" width="500"/>
</p>
<p align="center">
Fig 2.5 Diseño cubierta eje-soporte.
</p>

## 3. Explicación del código
En la parte del código, creí conveniente emplear una máquina de estados simple, donde según el estado, se desarrollasen unas u otras acciones. Para ello, definí el siguiente esquema, con la idea de poder extender la funcionalidad en posibles futuras mejoras:

<p align="center">
<img src="https://github.com/csanrod/Mecatronica-2022-2023/blob/main/res/state_machine.png" alt="State Machine" width="700"/>
</p>
<p align="center">
Fig 3.1 Máquina de estados
</p>

Esta primera aproximación, el esquema nos dice lo siguiente:

- **WAITING_BUTTON**, espera a que se pulse el botón que inicia el mecanismo.
- **INIT_TO_POURING_G**, gira el vaso hasta el ángulo de servir.
- **INIT_TO_POURING_B**, gira la botella hasta el ángulo de servir, sirviendo parte en el proceso.
- **POURING**, acaba de servir el líquido deseado mediante un control temporal.
- **GOING_HOME**, todos los elementos vuelven a la posición original.

¡Bebida lista!

_*Durante todo el proceso, el botón es robusto a pulsaciones accidentales que pudieran causar inconsistencias en el funcionamiento, por tanto, una vez se inicia el proceso, el botón es inútil._

En cuanto al código, las máquina de estados se refleja de la siguiente manera:

```C++
void loop() {
  
  button_value = digitalRead(PIN_BUTTON);
  check_button();    
  
  if (current_state != WAITING_BUTTON) {
    unsigned long progress = millis() - move_start_time;
    
    switch (current_state){
      case INIT_TO_POURING_G:
        move_glass_to_pouring_pose(progress);
        break;
        
      case INIT_TO_POURING_B:
        move_bottle_to_pouring_pose(progress);
        break;
        
      case POURING:
        pouring(progress);
        break;
        
      case GOING_HOME:
        set_all_to_default(progress);        
        break;      
    }
  }
}
```

De esta forma, el control de la posición de los servos se realiza sin usar delays, lo que nos permite obtener un comportamiento más reactivo, además de añadir la posibilidad de extender la funcionalidad, ejecutando código en cada vuelta del bucle.

<p align="center">
<img src="https://github.com/csanrod/Mecatronica-2022-2023/blob/main/res/leds_upgrade.gif" alt="leds GIF" width="500"/>
</p>
<p align="center">
Fig 3.2 Estados "pouring" y "going_home" con leds
</p>

### Primera mejora - Barra de progreso con leds

<p align="center">
<img src="https://github.com/csanrod/Mecatronica-2022-2023/blob/main/res/loading-bar.gif" alt="loading..." width="200"/>
</p>

La primera mejora implementada consta de 3 leds que se van encendiendo, conforme la bebida se va sirviendo. Esta funcionalidad se añade en el estado **POURING** con el siguiente código:

```C++
void pouring(unsigned long progress) {
  if (progress >= POURING_TIME) {
    current_state = GOING_HOME;
    move_start_time = millis();
  }

  if (progress < int(POURING_TIME/3)){
    digitalWrite(redLed, HIGH);
  } else if (progress < int(POURING_TIME*(2/3))) {
    digitalWrite(yellowLed , HIGH);
  } else {
    digitalWrite(greenLed , HIGH);
  }
}
```

Donde **POURING_TIME** es una constante ajustada para mantener la bebida en posición de servir. Añadir leds, nos proporciona un método visual de poder depurar el funcionamiento de nuestro sistema para los distintos estados.

<p align="center">
<img src="https://github.com/csanrod/Mecatronica-2022-2023/blob/main/res/leds_bar.gif" alt="Leds" width="400"/>
</p>
<p align="center">
Fig 3.3 Barra de progreso leds.
</p>

### Segunda mejora - Botón de emergencia
<p align="center">
<img src="https://github.com/csanrod/Mecatronica-2022-2023/blob/main/res/emergency_button.png" alt="Emergency button" width="200"/>
</p>

Con idea de prepararnos para la demostración en real, pensamos que una buena idea sería idear un mecanismo de emergencia, por si se nos descontrolaba el líquido.

Para ello implementé, mediante interrupciones en arduino, un botón que si se activa, deja de hacer cualquier acción para retornar rápidamente cada servo a su posición de inicio, en espera de resetear el programa para volver a iniciarlo.

```C++
enum secure_states {NORMAL,
                    EMERGENCY};

volatile int emergency_state;
```

Antes del setup, defino la variable **emergency_state**, que se encargará de verificar a cada vuelta del loop si ha sido pulsado el botón o no, y **secure_states**, que definen los estados posibles.

```C++
void setup() {
  // ...

  // Interrupt
  pinMode(PIN_INTERR, INPUT_PULLUP);
  attachInterrupt(digitalPinToInterrupt(PIN_INTERR), emergency_isr, CHANGE);
  emergency_state = NORMAL;
}
```

En el setup, inicializo la interrupción y establezco el estado como NORMAL.

```C++
void emergency_isr() {
  emergency_state = EMERGENCY;
}
```

La ISR, tan solo cambia el estado a EMERGENCY, si el botón es pulsado.

``` C++
void loop() {
  if (emergency_state == EMERGENCY)
    emergency();
  else {
    // ...
    }
  }
}

void emergency() {
  servo_bottle.write(bottle_init_angle);
  servo_glass.write(glass_init_angle);
}
```

Por último, en el loop si el botón se pulsa, se mantiene el estado EMERGENCY, llamando a la función emergency() que retorna los servos a su posición de inicio, a máxima velocidad.

A continuación una breve demostración:

[![IMAGE ALT TEXT](https://github.com/csanrod/Mecatronica-2022-2023/blob/main/res/beer_mini.png)](https://www.youtube.com/watch?v=du2LqOFzi6o "beerbot - emergency stop")