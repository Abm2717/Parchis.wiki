# Patrones de Diseño Aplicados

## a. Patrón MVC

### i. Diagrama UML simple (clases: Modelo, Vista, Controlador)
![Diagrama MVC](https://github.com/user-attachments/assets/6ce9f919-9741-44ee-b581-27a801c4e716)
Aquí se presenta un diagrama del modelo MVC, en este se aprecia principalmente las clases contenidas y como estas están divididas en lo que es el Modelo, la Vista y el Controlador. Esto ayuda a poder llevar un mejor control, poder editar o corregir el proyecto de manera mas sencilla y rápida.

### ii. ¿Qué clase(s) pertenecen al Modelo?

El **Modelo** contiene todas las clases que representan la lógica de negocio, las reglas del juego y los datos del sistema. En nuestro proyecto de Parchís, las clases del modelo son:

**modelo.partida:**
- `Partida.java` - Representa una partida completa del juego
- `MotorJuego.java` - Implementa todas las reglas y lógica del Parchís
- `Turno.java` - Gestiona el sistema de turnos
- `Dado.java` - Representa los dados del juego
- `EstadoPartida.java` - Enum con los estados posibles de una partida
- `GestorMotores.java` - Administra las instancias de MotorJuego

**modelo.Tablero:**
- `Tablero.java` - Representa el tablero del juego
- `Casilla.java` - Representa cada casilla del tablero
- `TipoCasilla.java` - Enum con los tipos de casillas (normal, segura, meta, etc.)
- `ColorCasilla.java` - Enum con los colores de las casillas

**modelo.Jugador:**
- `Jugador.java` - Representa un jugador
- `ColorJugador.java` - Enum con los colores disponibles para jugadores

**modelo.Ficha:**
- `Ficha.java` - Representa una ficha del juego
- `EstadoFicha.java` - Enum con los estados de las fichas (en casa, en tablero, en meta, bloqueada)

**modelo.cache:**
- `CachePartida.java` - Almacena estado local de la partida para actualizaciones rápidas
- `EstadoLocal.java` - Representa el estado optimista del juego en el peer

### iii. ¿Qué clase(s) pertenecen a la Vista?

La **Vista** contiene todas las clases que manejan la interfaz gráfica y la interacción visual con el usuario. En nuestro proyecto con interfaz Swing, las clases de vista son:

- `PantallaInicio.java` - Pantalla inicial del juego
- `CrearPartida.java` - Interfaz para crear una nueva partida
- `PantallaUnirse.java` - Interfaz para unirse a una partida existente
- `Avatares.java` - Interfaz para seleccionar avatar del jugador
- `PantallaCarga.java` - Sala de espera antes de iniciar la partida y para confirmar estar listo
- `TableroVista.java` - Interfaz principal del juego con el tablero interactivo


### iv. ¿Qué clase(s) pertenecen al Controlador?

El **Controlador** contiene las clases que gestionan la comunicación entre el Modelo y la Vista, procesan las acciones del usuario y coordinan la lógica de la aplicación. En nuestro proyecto, los controladores son:

**controlador.servidor:**
- `ServidorCentral.java` - Controlador principal del servidor
- `ClienteHandler.java` - Maneja la conexión y comunicación con cada cliente
- `Dispatcher.java` - Enruta los mensajes JSON a los controladores específicos

**controlador.servidor.juego:**
- `CtrlTirarDado.java` - Controla la acción de tirar los dados
- `CtrlMoverFicha.java` - Controla el movimiento de fichas
- `CtrlUnirse.java` - Controla la unión de jugadores a partidas

**controlador.peer:**
- `ClientePeer.java` - Controlador principal del cliente, maneja dispatch y procesamiento de mensajes P2P
- `ConexionPeer.java` - Gestiona conexiones individuales con otros peers
- `SincronizadorEstado.java` - Reconcilia el estado local con el estado oficial del servidor

### v. Justificación: ¿Cómo ayuda MVC a mantener bajo acoplamiento?

El patrón MVC ayuda a mantener bajo acoplamiento en nuestro proyecto de Parchís de las siguientes maneras:

**1. Separación de Responsabilidades:**
Cada capa tiene una responsabilidad única y bien definida. El Modelo se encarga exclusivamente de la lógica del juego y los datos, la Vista solo maneja la presentación visual, y el Controlador coordina la interacción entre ambas. Esto significa que un cambio en la interfaz gráfica no afecta las reglas del juego, y viceversa.

**2. Independencia de la Interfaz:**
Nuestro proyecto inicialmente tenía una interfaz de consola y posteriormente migramos a una interfaz gráfica Swing. Esta migración fue posible sin modificar ninguna clase del Modelo (MotorJuego, Partida, Tablero, etc.) porque el Modelo no depende de cómo se visualiza la información. Solo se crearon nuevas clases de Vista y se ajustaron los Controladores para conectarlas.

**3. Reutilización del Modelo:**
El MotorJuego y todas las clases del modelo pueden ser reutilizadas en diferentes contextos: en el servidor para validación oficial, en el cliente para simulación optimista, o incluso en pruebas unitarias. El modelo es completamente independiente de si está siendo usado por un servidor, un peer, o una interfaz gráfica.

**4. Facilidad de Mantenimiento:**
Cuando necesitamos corregir una regla del Parchís (por ejemplo, ajustar la lógica de las barreras o las bonificaciones), solo modificamos las clases del Modelo. Los controladores y vistas continúan funcionando sin cambios. Del mismo modo, mejoras visuales en la Vista no requieren tocar la lógica del juego.

**5. Testeo Independiente:**
Podemos probar la lógica del juego (Modelo) sin necesidad de tener una interfaz gráfica funcionando. De igual manera, podemos diseñar y probar la interfaz visual con datos simulados sin necesitar el modelo completo.

---

## b. Patrón Dispatcher

### i. Diagrama de secuencia o flujo (opcional)
![CU_EjercerTurno_FB](https://github.com/user-attachments/assets/5660c589-787b-4dde-b924-8b410da593a9)
El diagrama modela la interacción entre objetos durante un turno de juego en Parchís Royale, desde que el jugador tira los dados hasta la ejecución del movimiento. En el se puede ver como inicia la ejecución desde el usuario en la capa de presentación o interfaz, pasando por la capa de control hasta llegar a la capa de lógica de negocios en el modelo. En este se hacen diversas validaciones para comprobar si se puede sacar ficha, o si no hay barreras que interrumpan el movimiento de la ficha. Con este podemos entender mejor el proceso de ejecución entre el Dispatcher y el MVC.


### ii. Descripción del componente Dispatcher

El **Dispatcher** es un componente centralizado que actúa como enrutador de mensajes en nuestro sistema. Su función principal es recibir todos los mensajes JSON que llegan al servidor desde los clientes y distribuirlos al controlador específico correspondiente según el tipo de acción solicitada.

En nuestro proyecto, la clase `Dispatcher.java` analiza el campo "accion" del mensaje JSON recibido y delega la ejecución al controlador apropiado:
- Si la acción es "TIRAR_DADO", el Dispatcher invoca a `CtrlTirarDado`
- Si la acción es "MOVER_FICHA", el Dispatcher invoca a `CtrlMoverFicha`
- Si la acción es "UNIRSE", el Dispatcher invoca a `CtrlUnirse`

El Dispatcher conoce todos los controladores disponibles y mantiene referencias a ellos, pero no implementa ninguna lógica de negocio. Su única responsabilidad es direccionar correctamente cada solicitud.

### iii. Ejemplo de uso: "Cuando un jugador hace clic en Lanzar Dado..."

**Proceso simplificado desde clic en "Lanzar Dado" hasta pasar turno:**

1. **Vista captura evento:** El jugador hace clic en "Lanzar Dado" en `VistaTablero.java`, que notifica al `ClientePeer`.

2. **Comunicación P2P (10ms):** El `ClientePeer` envía mensaje JSON "TIRAR_DADO" a otros peers para notificación rápida y actualiza su cache local optimistamente.

3. **Envío al servidor (100ms):** Simultáneamente, el cliente envía el mismo mensaje al servidor central para validación oficial.

4. **Dispatcher enruta:** El servidor recibe el mensaje en `ClienteHandler`, lo pasa al `Dispatcher`, que identifica la acción "TIRAR_DADO" y la enruta a `CtrlTirarDado`.

5. **Controlador procesa:** `CtrlTirarDado` valida el turno del jugador, invoca `MotorJuego.tirarDados()` que genera los valores de los dados, y verifica reglas (dobles, salida automática con 5, etc.).

6. **Servidor responde:** El resultado oficial se envía a todos los clientes. El `SincronizadorEstado` reconcilia el cache local con el estado del servidor.

7. **Movimiento de ficha:** El jugador selecciona una ficha para mover. El proceso se repite: mensaje P2P, envío al servidor, `Dispatcher` enruta a `CtrlMoverFicha`.

8. **Validación y ejecución:** `CtrlMoverFicha` valida dados disponibles, legalidad del movimiento, barreras. Si es válido, ejecuta `MotorJuego.moverFicha()` que actualiza el tablero y verifica capturas/bonificaciones.

9. **Cambio de turno:** El `MotorJuego` verifica si el jugador tiene más dados, sacó dobles, o debe pasar turno. Si corresponde, ejecuta `MotorJuego.avanzarTurno()`.

10. **Actualización final:** Se notifica a los peers que el cambio de turno se valida el siguiente jugador en turno y se notifica al servidor para que mantenga el estado.

### iv. Beneficios: En términos de Centralización, Seguridad, Trazabilidad

**Centralización:**
El Dispatcher concentra todo el enrutamiento de mensajes en un único punto. Esto elimina código condicional disperso, facilita agregar nuevos controladores (solo registrarlos en el Dispatcher), y hace el flujo de mensajes predecible y fácil de mantener.

**Seguridad:**
Al ser un punto de control centralizado, el Dispatcher valida todos los mensajes antes de ejecutarlos: verifica formato JSON correcto, valida que la acción sea legítima y protege los controladores de datos maliciosos o malformados.

**Trazabilidad:**
El Dispatcher es ideal para monitoreo: registra cada acción solicitada con timestamp y jugador, facilita debugging al interceptar todos los mensajes en un punto, permite generar estadísticas de uso, y simplifica auditorías del sistema.

---

[[Home]] | [[Arquitectura del Sistema]] | [[Diseño del Modelo Arquitectónico]] →