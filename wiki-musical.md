 Musical Note - Wiki Oficial

Bienvenido a la Wiki de "Musical Note", un videojuego híbrido de plataformas 2D que combina la exploración de un "Metroidvania" con la Rejugabilidad y progresión por pisos de un "Rogue-lite". 

Proyecto desarrollado por Agustín D’albenzio y Juan Segundo Rossi para la "Escuela Técnica N° 35 D.E. 18 Ing. Eduardo Latzina".

 Visión General e Idea del Juego

En "Musical Note", el jugador debe ascender por una misteriosa "Torre Musical" dividida en varios pisos. Cada zona de la torre está tematizada según diferentes géneros musicales (Rock, Pop, Trap, entre otros), albergando enemigos únicos, salas de tienda y minijefes. 

Al final de cada sección espera un enfrentamiento contra un "jefe principal inspirado en un artista musical", cuya derrota desbloquea el acceso a nuevas áreas.

 Ficha Técnica
Género: Rogue-like / Metroidvania Action-Platformer 2D
Lenguaje: Java 17[cite: 1]
Motor / Framework: LibGDX
Lanzador principal:* LWJGL3 (Desktop Launcher)
Diseño de Mapas: Tiled Map Editor (`.tmx`)


 Mecánicas de Juego y Sistema de Combate

El combate está fuertemente enfocado en el combate cuerpo a cuerpo ágil, la movilidad aérea y el tiempo de reacción:

Arma Principal (Bufanda-Látigo): Ataque cuerpo a cuerpo de alcance medio/corto.
Física de Knockback & Pogo: Impactar a un enemigo o jefe genera una fuerza de empuje inversa. Atacar hacia abajo permite rebotar sobre enemigos o estructuras en el aire ("pogo").
Mecánica de Parry: Accionar la defensa en el frame exacto antes de recibir daño anula el golpe, vulnera al enemigo y ejecuta una respuesta sonora/visual.
 Doble Salto: Ejecutado creando una plataforma temporal con la bufanda en el aire (se recarga al tocar suelo o hacer un pogo).
 Dash: Desplazamiento horizontal rápido que congela temporalmente la gravedad y otorga cuadros de invulnerabilidad.

 Bucle de Juego y Progresión (Rogue-lite)

Progreso Temporal: Durante el ascenso por los pisos de la torre se obtienen objetos pasivos, activos y monedas para la tienda. Al morir o finalizar la partida, estos consumibles e ítems se pierden por completo (estilo "The Binding of Isaac" o "Dead Cells").
* **Mejoras Permanentes (Árbol de Habilidades): Los puntos ganados permiten desbloquear ventajas pasivas sutiles entre partida y partida (+10% de daño con vida baja, etc.), ayudando a mitigar la curva de dificultad alta sin romper el balance del juego.

---

 Controles

 Acción  Tecla (Teclado) 

 Moverse Izquierda / Derecha** | 'A' / 'D' 
 Salto (Corto / Largo) | 'Espacio' (según tiempo de pulsación)
 Ataque (Bufanda)| 'J' 
 Parry / Acción | 'K' / 'Z' 
 Usar Objeto Activo | 'L' 


 Requisitos e Instalación Local

 Pre-requisitos
java 17 o superior instalado
Git

 Comandos de Ejecución

Clonar el repositorio:
   bash
   git clone https://github.com/agusdal/musical-note.git