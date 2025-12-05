# Arquitectura del Sistema

## Diagrama de Componentes
![Diagrama de Componetes](https://github.com/user-attachments/assets/9eff55e0-b196-4e4e-a8db-7389554bfb38)

El diagrama de componentes representa la arquitectura modular del sistema Parchís Royale organizada en capas. La Capa de Presentación contiene la InterfazGrafica que interactúa directamente con el usuario. La Capa de Control Cliente incluye el ClienteControlador (orquestador principal), ReglasValidador (validación local) y ClientePeer (gestión P2P). La Capa de Control del servidor comprende ServidorCentral, ClienteHandler y Dispatcher que enruta mensajes a los ControladoresJuego específicos. La Capa de Servicios agrupa GestorMotores, SalaServicio y PersistenciaServicio para gestión de datos. La Capa Modelo-Lógica contiene MotorJuego (núcleo de reglas) y Componentes de Partida (entidades del dominio). Finalmente, la Capa de Red incluye Socket (TCP/IP), Red P2P y JSON para serialización. Las relaciones muestran dependencias entre capas (líneas punteadas) y el flujo de comunicación desde la interfaz hasta la lógica de negocio, evidenciando una arquitectura en capas bien estructurada que separa responsabilidades y facilita el mantenimiento.

## Diagrama de Despliegue
![Diagrama de Despligue](https://github.com/user-attachments/assets/2f562f84-d02e-4a77-9ef7-4172b056e843)

El diagrama de despliegue ilustra la infraestructura física y de red del sistema. Muestra múltiples nodos Cliente (1, 2, ..., n) ejecutando el artefacto Parchis.jar en sus computadoras, cada uno con conexión TCP/IP Socket y un puerto P2P (+6000). El Servidor Central ejecuta Servidor.Central en puerto configurable (5000-65535) y coordina todas las partidas. La comunicación sigue dos caminos: (1) Cliente-Servidor: mensajes JSON vía TCP/IP para validación autoritativa, donde el servidor escucha en puerto y responde mediante broadcast; (2) Red P2P: comunicación directa entre clientes con latencia de ~10ms para sincronización de movimientos en tiempo real. La red Internet/LAN utiliza protocolo TCP/IP con formato JSON para transporte de mensajes. Esta arquitectura híbrida permite combinar la autoridad centralizada del servidor (integridad del juego) con la baja latencia de P2P (experiencia fluida), donde los clientes se sincronizan directamente entre sí mientras el servidor mantiene el estado oficial del juego.

## Descripción del Estilo Arquitectónico

### Estilo Arquitectónico Asignado: **Peer-to-Peer (P2P)**

Peer-to-Peer (P2P es un estilo arquitectónico de red distribuida donde cada nodo participante (llamado "peer") actúa simultáneamente como cliente y servidor, permitiendo la comunicación directa entre participantes sin necesidad de pasar por un servidor central para cada interacción. A diferencia de la arquitectura cliente-servidor tradicional donde todos los clientes dependen de un servidor centralizado, en P2P los peers pueden intercambiar información directamente entre sí, lo que reduce la latencia, distribuye la carga de procesamiento y elimina puntos únicos de fallo. 


## Explicación del estilo arquitectónico asignado y como se aplica a proyecto

Existen diferentes variantes de P2P: el P2P puro es completamente descentralizado sin ningún servidor, el P2P híbrido combina comunicación directa entre peers con un servidor para coordinación o validación, y el P2P estructurado donde los peers se organizan siguiendo topologías específicas como anillos o tablas hash distribuidas.
En este caso se hizo la elección de trabajar con un P2P híbrido.

### ¿Por qué P2P Híbrido?

Este estilo arquitectónico fue elegido para el juego de Parchís porque:

1. **Experiencia de Usuario Fluida**: Las actualizaciones P2P permiten feedback visual instantáneo cuando un jugador realiza una acción (selecciona pieza, lanza dado)

2. **Seguridad y Fair Play**: El servidor centralizado previene trampas validando todas las acciones contra las reglas oficiales del juego

3. **Tolerancia a Latencia**: Mientras el servidor procesa la validación (~100ms), el jugador ya ve el resultado localmente (~10ms)

4. **Consistencia Garantizada**: En caso de desincronización, el estado del servidor reconcilia todas las versiones


## Componentes Principales y Responsabilidades

| Componente | Responsabilidad | Tecnología/Clase Principal |
|------------|-----------------|----------------------------|
| **Servidor Central** | Gestiona partidas, valida turnos y reglas, mantiene estado oficial | `ServidorCentral.java`, `ClienteHandler.java`, `Dispatcher.java` |
| **Controladores de Juego** | Procesan acciones específicas del juego (tirar dado, mover ficha, unirse) | `CtrlTirarDado.java`, `CtrlMoverFicha.java`, `CtrlUnirse.java` |
| **Cliente/Peer** | Interfaz de usuario, comunicación P2P, cache local, maneja conexiones | `ClientePeer.java`, `ConexionPeer.java` |
| **Motor de Juego** | Implementa lógica y reglas completas de Parchís | `MotorJuego.java`, `GestorMotores.java` |
| **Modelo de Partida** | Representa estado del juego, turnos, dados | `Partida.java`, `Turno.java`, `Dado.java`, `EstadoPartida.java` |
| **Modelo de Tablero** | Gestiona casillas, tipos y colores del tablero | `Tablero.java`, `Casilla.java`, `TipoCasilla.java`, `ColorCasilla.java` |
| **Modelo de Jugadores** | Representa jugadores y sus fichas | `Jugador.java`, `ColorJugador.java` |
| **Modelo de Fichas** | Representa fichas del juego y sus estados | `Ficha.java`, `EstadoFicha.java` |
| **Capa de Vista** | Interfaz gráfica Swing con 9 vistas interactivas | `VistaInicio.java`, `VistaCrearPartida.java`, `VistaSeleccionAvatar.java`, `VistaSalaEspera.java`, `VistaTablero.java`, y 4 vistas más |

---


[[Home]] | [[Patrones de Diseño Aplicados]] →