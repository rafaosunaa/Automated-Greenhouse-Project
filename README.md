# Smart Greenhouse · invernadero automatizado

![Arduino · C++ · DHT22](docs/images/tecnologias.svg)

El prototipo conecta tres mediciones ambientales con ventilación, iluminación y señalización de errores. La memoria documenta la construcción de la maqueta y el seguimiento de datos. El código disponible corresponde al controlador de la placa.

<p align="center">
<img src="docs/images/maqueta.jpg" alt="Maqueta terminada" width="48%"> <img src="docs/images/iluminacion.jpg" alt="Iluminación interior" width="48%">
</p>

_Fotografías de la maqueta incluidas en la página 70 de la memoria._

## Componentes y decisiones técnicas

| Componente | Responsabilidad y comportamiento |
|:---|:---|
| [Adquisición](arduinocode.ini) | El DHT22 usa el pin 2. A1 mide el suelo y A0 recibe la señal de la fotorresistencia. El bucle espera dos segundos y transforma 0–1023 en un porcentaje entero para el suelo. |
| [Ventilación y aviso](arduinocode.ini) | Desde 17 °C se activan 7 y 12. Por debajo se desactivan. Una lectura inválida del DHT activa el aviso en 3 y 9, apaga 10 y termina esa iteración. |
| [De la maqueta al registro](Documentaci%C3%B3n.pdf) | La memoria de 108 páginas muestra el montaje, los esquemas de conexión y la visualización. El repositorio conserva el sketch y la memoria, sin el servidor del panel. |

## Funcionamiento

```mermaid
flowchart LR
    A["DHT22 y entradas analógicas"] --> B["Muestreo"]
    B --> C["Decisiones de control"]
    C --> D["Salidas y puerto serie"]
    B --> E["Validación de lectura"]
    E --> F["Aviso de error"]
```

## Preparación y ejecución

En Arduino IDE, copia el contenido de `arduinocode.ini` a un sketch `.ino` fuera del repositorio. Instala la biblioteca DHT compatible con `DHT.h`, selecciona la placa del montaje y coteja los pines con la memoria antes de alimentar los actuadores. Abre el monitor serie a 9600 baudios.

### Ejemplo de uso

Una lectura válida envía humedad ambiental, temperatura y humedad del suelo, en ese orden y separadas por comas. La luminosidad no forma parte de esa línea. El cálculo de `middle` está comentado y su valor queda en cero, por lo que cualquier lectura normal de A0 mantiene encendido el LED 11.

### Respuesta a lecturas simuladas

El ensayo ejecutó las funciones originales de `arduinocode.ini` en el ordenador. Un programa externo suministró valores al DHT y a las entradas analógicas, registró las escrituras digitales y acumuló las esperas solicitadas. Las filas siguen el orden de ejecución porque el estado de las salidas se conserva entre ciclos.

| Caso | Temperatura | Humedad ambiental | Ventilador | Alarma al terminar | Espera solicitada |
|---:|---:|---:|---|---|---:|
| 1 | 16,9 °C | 55 % | Apagado | No | 2 s |
| 2 | 17 °C | 55 % | Encendido | No | 2 s |
| 3 | 23 °C | 55 % | Encendido | No | 2 s |
| 4 | Inválida | 55 % | Encendido | Sí | 3 s |
| 5 | 12 °C | 55 % | Apagado | No | 2 s |
| 6 | Inválida | 55 % | Apagado | Sí | 3 s |
| 7 | 20 °C | Inválida | Encendido | Sí | 3 s |
| 8 | 16 °C | 60 % | Apagado | No | 2 s |

En los casos 4 y 6, ninguna comparación con `NaN` actualiza la salida. En el caso 7, la temperatura válida enciende el ventilador antes de comprobar la humedad. El LED de luz se mantuvo encendido en los ocho casos. Para A1 igual a 0, 512 y 1023, la salida serie mostró 0, 50 y 100 respectivamente.

La prueba no mide tiempos reales ni acredita el funcionamiento eléctrico. La compilación directa del sketch requiere `DHT.h` y el entorno de Arduino.

## Compilación para Arduino Uno

Se añadió `Arduino.h` al compilar una copia de `arduinocode.ini` como C++ para ATmega328P a 16 MHz. Se usaron Arduino AVR Boards 1.8.6, AVR-GCC 7.3.0, DHT Sensor Library 1.4.6 y Adafruit Unified Sensor 1.1.15.

| Medida de `avr-size` | Resultado | Alcance |
|:---|---:|:---|
| Programa | 6.210 bytes | Imagen enlazada para la placa de referencia |
| Datos estáticos | 282 bytes | La pila y las reservas dinámicas durante la ejecución quedan fuera de esta medida |

Se generó la imagen HEX en el laboratorio sin grabar la placa. Los ensayos de lógica usan entradas controladas en el ordenador.

## Verificación y límites

Compilación y enlace AVR para Arduino Uno. Ocho casos de setup y loop con G++ y entradas simuladas. El ventilador cambia a 17 °C y conserva el estado anterior si la temperatura es inválida.

**Próximo paso.** Comprobar el montaje con sensores y actuadores reales, calibrar la luz y definir un estado seguro ante lecturas inválidas.

---

Rafael Osuna Ventura.
