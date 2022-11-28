## Primeras semanas
ToDo...

## Semana 10/10/22
### Clase 1
Hemos introducido la herramienta de diseño 3D FreeCAD: 
- Configuración de la GUI.
- Movimiento sobre el entorno.
- Vista ortogonal (diseño) VS vista en perspectiva (documentar).
- Desentrañado de piezas.
- Dimensiones de referencia.

_*Ver directorio clases para los proyectos._

### Clase 2
En esta clase, aplicamos los principios básicos para hacer cróquis:
- Extrusiones y vaciados.
- Diseño de croquis.
- Piezas compuestas.

## Semana 17/10/22
### Clase 1
Abordamos el diseño de elementos tipo pinza. Una buena inspiración es buscar mecanismos naturales tales como una mano. Una vez diseñado, conviene pasarlo a 3D y generalizar el modelo (modelos alámbricos).

_*Matemáticamente un motor por GDL._

Una vez hecho el modelo alámbrico, lo siguiente es realizar una implementación mecánica. Recordar:
- Engranajes, transmiten movimiento a distancia y permiten mover mas o menos según el tamaño del engranaje.
- Diseño de eslabones, donde la geometría delimita el funcionamiento de la pinza, se debe tener en cuenta que cuanta más superficie de agarre haya, mejor.
- Los paralelogramos, permiten mantener la orientación sobre ciertos ejes, muy útil para diseños de agarre genéricos.

### Clase 2
Dedicada a tiempo de proyecto, donde realizamos los primeros diseños realistas de nuestro robot. Además, descubrimos los **plugins** para **FreeCad**, donde obtuvimos uno para diseñar piezas del tipo engranaje.

## Semana 24/10/22
### Clase 1
_Recordatorio: Simetría quita grados de libertad, lo que nos permite reducir el número de motores necesarios para controlar la pieza._

En esta clase repasamos el diseño del **MeArm**, un brazo robótico muy simple. Principios de diseño:
- Para reducir el peso del brazo, se ponen todos los motores en la base.
- Para reducir GDL, la pinza irá paralela al suelo.

Esto añade complejidad mecánica pero el mecanismo es más eficiente. Con paralelogramos transmitimos el movimiento.

Por otro lado, repasamos el modelo de **ruedas**:
- Estándar, con 2 GDL (pivotaje y rotación).
- Loca,típicamente como rueda de apoyo.
- Omnidireccionales, recientes, permite movimiento en todos los ejes sin maniobrar.
- Esférica.

Para que se cumpla la estabilidad estática, el centro de gravedad debe caer dentro del polígono generado por los puntos de apoyo. Lo que por definición, un robot monorueda es matemáticamente inestable de forma estática, pero **NO** tiene porque ser inestable dinámicamente (requiere de un sistema de control).

Tracción, mueve el patinete, dirección, orienta el patinete. Tracción diferencial, controla ambas cosas con la velocidad de giro de cada rueda.

Servo de rotación continua, servos normales pero que rotan ilimitadamente, lo malo es que son lentos.

### Clase 2
Introducimos las FPGAs, que son placas reprogramables. Básicamente permite modificar y crear circuitos lógicos en un chip integrado.

Pusimos en funcionamiento la FPGA alhambra II y probamos a encender algunos leds para depurar.

## Semana 31/10/22
### Clase 1
Continuamos con las FPGAs enfocado en el diseño digital de circuitos. Recordemos, las FPGAs contienen los siguientes recursos que dependen del modelo:
- Cables
- Biestables
- Puertas lógicas

Para poder describir los circuitos, se emplean lenguajes tipo HDL. Nosotros emplearemos el software Icestudio, que nos permite programar las FPGAs.

### Clase 2
Festivo...

## Semana 07/11/22
### Clase 1
Seguimos con el diseño digital de circuitos en FPGA's usando la herramienta icestudio. Empezaremos iniciando un botón que va a ir conectado a un led. Descubrimos que la equivalencia en software es el doble de lenta si escalamos el problema a encender 2 leds (mejor usar arrays de leds y parámetros).

Por eso, para ciertas aplicaciones donde la optimización y el tiempo son importantes, realizar soluciones por hardware puede ser lo mejor.

Cuando defines parámetros puedes hacerlo en diversos formatos como, binario, hexadecimal ...etc. También podemos jugar con puertas lógicas como el NOT.

Si trabajamos varios cables, podemos splitear para extraer la información de diseño, y podemos hacer un join, para juntar cables en un único bus. Físicamente, se dan todos los cables por separado.

Esto, nos permite generar aplicaciones simples (videojuegos), por ejemplo, moviendo un pixel por 8 leds, de diferentes formas (pulsadores, MRU, ...etc). 

Una buena forma de mejorar la precisión de la aplicación, es utilizar la técnica del subpixel, donde mapeamos en 8 bits las posiciones de un pixel, es decir, de 0 a 255.

### Clase 2
Repasamos una serie de sensores binarios del tipo, switch, pulsador, ...etc. Además, hemos repasado el efecto de la frecuencia de una señal cuadrada en un zumbador, junto con un sensor infrarojo.

En estos casos, hay que tener en cuenta cosas como los rebotes, que se solucionan de forma electrónica como con resistencias pull down, ademas de el tipo de lectura que nos interese, es decir, flancos, on/off, y problemas derivados que se solucionan con biestables y otro tipo de filtros que limpian la señal para evitar estados indeterminados.

## Semana 14/11/22
### Clase 1
En este caso, iniciamos con el concepto de tiempo para nuestras FPGAs, con la señal CLK o señal de reloj del sistema, que se define como un pulso constante cuadrado, donde empleamos los ticks para generar funcionalidad.

Esto nos permite, por ejemplo, crear contadores binarios (de eventos discretos) mediante bloques en IceStudio. Estos circuitos son generalmente usados con entradas como el RESET, que permite volver al estado inicial.

Existen otro tipo de contadores que se llaman **contadores del sistema**, que cuentan a máxima velocidad los ciclos, sin esperar eventos.

Con señales periódicas podemos cambiar el ciclo de trabajo, PWD, que se define dentro del ciclo como cuan rápido o lento dentro de su frecuencia se transmite la potencia.

### Clase 2
Clase de prácticas para avanzar con el proyecto.

## Semana 21/11/22
### Clase 1
En la clase de hoy, vemos el apartado de comunicaciones, para transmitir datos entre dispositivos. Es importante saber:
- Que dato se va a enviar.
- Cuando se va a transmitir (syncro, señales CLK).
- Hacia donde transmito.

Se usan registros para almacenar datos y permitir la transmisión. Para controlar la transmisión, se usan señales de validación.

Existen protocolos de comunicación múltiple, como los sistema master-slave. Hay otros sistemas como TX/RX, I2C, ...etc.

### Clase 2
Continuamos la semana con teoría sobre señales digitales, donde vemos conceptos como PWM, donde modificamos el ciclo de trabajo o el ancho de pulso, para generar ciertos comportamientos, simulando señales analógicas.

Si definimos T como el periodo, N el número de bits y W el ancho de pulsos, con P el ciclo de trabajo en %:

```
T = 12Mhz / 50Hz = 12_000_000 Hz / 50 Hz = 240_000 Ciclos
N = Bits del contador = math.ceil(math.log2(239_000)) = 18 bits
W (ciclos) = P * T
```

Usamos icestudio para programar la FPGA vía hardware, para aplicar estas operaciones, esto es extensible hasta a hacer funcionar servos o crear un siguelíneas.

## Semana 28/11/22
### Clase 1
La idea es conectar nuestro software con el hardware, a bajo nivel, con los mecanismos vistos para las FPGAs, en clases anteriores. Para ello, usaremos una aproximación de un RISC-V ultra básico, que nos permita realizar procesamiento de instrucciones sencillas.

_*SOC: System On Chip_

[Ver ejemplos clase](https://github.com/myTeachingURJC/Mecatronica/wiki/S7:-Procesadores-en-FPGA:-RISC-V)