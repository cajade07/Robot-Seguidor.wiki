
ROBOT SEGUIDOR DE LINEAS:


COMO FUNCIONA: 

Es un robot móvil sencillo que sigue una trayectoria de una línea marcada que debe diferenciarse del entorno, generalmente es de color negro sobre un fondo blanco o a la inversa. El robot más simple está compuesto de dos (2) sensores, ubicados en la parte inferior de la estructura, uno junto al otro. Al poner el robot en la superficie de fondo blanca y encenderlo, como los dos sensores están activos los motores permanecerán parados, al ponerlo sobre la línea de trayectoria negra uno de los sensores hará que el motor del lado contrario empiece a funcionar con lo que el robot entrara por si solo en la trayectoria, cuando tenga los dos sensores viendo negro los 2 motores estarán en marcha con lo que el robot avanzara en línea recta, cuando llegue a una curva y si el sensor izquierdo sale de la línea negra entonces provocara que el motor del lado contrario (motor derecho) se desactiva con lo cual el robot girara a derecha entrando de este modo en la línea negra otra vez. Lo mismo ocurrirá para el caso contrario pero con el motor y sensor opuesto. 

COMO SE MUEVE:

Todos los robots basan su funcionamiento en los sensores y en la complejidad del recorrido. Se puede considerar que la salida de estos sensores será "0" cuando vean "blanco" y "1" cuando vean "negro". Si tenemos 2 motores de corriente continua con un pequeño circuito digital de control. Cada motor es gobernado mediante 2 bits: el bit "P" (power) indica si el motor está encendido (1) o apagado (0), y el bit "S" que indicará el sentido de giro, "0" (derecha) y "1" (izquierda). El algoritmo para seguir la línea es muy sencillo. Si ambos sensores detectan "negro" el robot seguirá avanzando. Cuando el sensor de la derecha detecte "blanco" y el de la izquierda "negro", el robot girará a la izquierda, y cuando ocurra el caso contrario girará a la derecha. Si ambos sensores leen "blanco", el robot permanecerá parado.

LAS PARTES QUE LO COMPONEN: 

Sensores: el robot detecta la línea a seguir por medio de dos sensores. Los más comunes son los sensores infrarrojos (IR), que normalmente constan de un LED infrarrojo y un fototransistor. El primero emite una pequeña señal infrarroja que será "rebotada o absorbida" dependiendo de la base (fondo blanco o línea negra) y ésta será detectado por el fototransistor.
Motores: El robot se mueve utilizando motores. Dependiendo del tamaño, el peso, la precisión del motor, entre otros factores, éstos pueden ser de varias clases: motores de corriente continua, motores paso a paso o servomotores.
Ruedas: Las ruedas del robot son movidas por los motores. Normalmente se usan ruedas de materiales anti-deslizantes para evitar fallas de tracción. Su tamaño es otro factor a tener en cuenta a la hora de armar el robot.
Fuente de energía: El robot obtiene la energía que necesita para su funcionamiento de baterías o de una fuente de corriente alterna, siendo esta última menos utilizada debido a que le resta independencia al robot.
Tarjeta de control: La toma de decisiones y el control de los motores están generalmente a cargo de un microcontrolador. La tarjeta de control contiene dicho elemento, junto a otros componentes electrónicos básicos que requiere el microcontrolador para funcionar.


![diagrama](https://i0.wp.com/i.imgur.com/qpDSa4B.png)