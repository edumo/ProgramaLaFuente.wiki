
## Programa la fuente - 26/05/2017

### Acciones

- Vamos a estudiar el comportamiento de los niños y cómo interactúan con los chorros programados actualmente.
 
- Vamos a estudiar los chorros para ver si actualmente hay una serie de patrones prefijados o son secuencias aleatorias.
 
### Posibles desarrollos

* Fuente frustrante: Un sistema de visión artificial detecta dónde están los niños y apaga los chorros cercanos, evitando que los niños se mojen.
 
* Laberinto: Los chorros forman paredes que el participante no puede atravesar. Dependiendo de la configuración, pueden contar con la colaboración de otros participantes que están fuera del laberinto, indicándole instrucciones.
 
* Tres en raya: Un equipo de jugadores juega contra la fuente en un juego tipo “Tres en raya” o “Conecta-4”
 
* Interfaz MIDI: Utilizar un teclado MIDI para controlar los chorros de la fuente: escenas, iluminación, chorros individuales… se puede acompañar de sonidos y música. 

## Programa la fuente - 27/05/2017

### Acciones
Se desarrolla una versión inicial del simulador y del protocolo de comunicación. El protocolo está adaptado a la fuente (37 chorros, incluyendo difusores) y está basado en OSC (http://opensoundcontrol.org/introduction-osc) La simulación recibe las escenas y ajusta los chorros de acuerdo con la configuración recibida. Además del simulador, se han implementado dos programas adicionales: un generador de nuevas escenas y un reproductor de las escenas existentes, que hemos documentado a lo largo del día.
 
### El código está en
`https://github.com/edumo/ProgramaLaFuente`
 
### Posibles desarrollos (2)
* Fuente para todos: Modificar la fuente (programa, mensajes sonoros, iluminación) para animar al uso por parte de gente de 20 años o más. Han probado, se divierten, pero tienen la sensación de estar fuera de lugar.
* Comecocos: Utilizar las luces de colores para crear un juego tipo comecocos.
* Juegos de pelota: efecto niebla para jugar a una especie de tenis. Quien se queda con la pelota en su campo pierde, quien envíe la pelota fuera pierde. Juego de los regates. Las porterías móviles. La fuente pone obstáculos.
* Coreografías: conectar con midi y editar una secuencia sincronizada con música. Sería interesante hablar con algún bailarín o con los de street workout
Jukebox: selección de una canción de Spotify y la fuente reacciona a la música elegida.

## Programa la fuente - 28/05/2017
