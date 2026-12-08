![BRUCE: Robot que detecta obstáculos](https://raw.githubusercontent.com/zonfriq/zonfriq/d0674320baa77bd6dd269ae9efeffa39ccdb4d64/docs/portadas/bruce.webp)

# BRUCE

Un robot con forma de pollo de Minecraft, montado sobre **tres ruedas y dos patas**. Lo diseñamos para detectar obstáculos y elegir hacia dónde girar.

## Montaje

- **Arduino Uno:** coordina el sensor y los motores.
- **HC-SR04 y servo SG90:** el sensor mide distancias y el servo lo orienta a izquierda y derecha.
- **L298N y dos motorreductores:** accionan las dos patas articuladas de la maqueta.
- **Chasis de cartón reforzado:** sostiene la electrónica. En la versión final, tres ruedas dan apoyo a la estructura.

## Cómo detecta un obstáculo

En la secuencia de prueba, el sensor mide distancia al frente. Si detecta un obstáculo, el control intenta retroceder y compara las distancias de ambos lados antes de ordenar un giro.

## Qué se probó

En banco se revisaron las lecturas del sensor, el giro de los motores y el recorrido de las dos patas. Las tres ruedas daban apoyo, pero no se validó que el montaje completo pudiera moverse y esquivar obstáculos por sí solo.

## Pines del sketch

| Módulo | Pines del Arduino Uno |
| --- | --- |
| Servo SG90 | Señal en D3 |
| L298N | ENA D5, ENB D6; IN1 D7, IN2 D8, IN3 D11, IN4 D12 |
| HC-SR04 | TRIG D9 y ECHO D10 |

El umbral del sketch es de **25 cm**. El monitor serie a **9600 baudios** muestra la distancia frontal y, cuando se evalúa un giro, las dos lecturas laterales. Una medición sin eco se trata como 400 cm en esta versión de prueba; no significa que se haya comprobado que el camino esté libre.

Para abrir el sketch en Arduino IDE, guardalo como `bruce/bruce.ino`, elegí la placa **Arduino Uno** y verificá que esté instalada la biblioteca `Servo`. Revisá el cableado del informe antes de alimentar los motores y hacé las primeras pruebas con el chasis elevado.

## Documentación

[Ver la ficha técnica en PDF](documentacion.pdf)

## Sketch de Arduino

[bruce.ino](bruce.ino)

<!-- Créditos del montaje: Montaje en equipo. -->
