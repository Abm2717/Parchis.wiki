# Diseño del Modelo Arquitectónico

## a. Diagrama de clases UML (mínimo: Jugador, Ficha, Tablero, Dado, Partida, Turno)
![Diagrama de Clases](https://github.com/user-attachments/assets/70c95a53-4547-4edf-918b-5bfded9de192)

El diagrama de clases muestra la estructura completa del sistema Parchís Royale siguiendo el patrón MVC. En el Modelo, la clase Jugador compone 4 Fichas y utiliza el enum ColorJugador (ROJO, AZUL, VERDE, AMARILLO). Ficha asocia con Casilla (su posición actual) y usa EstadoFicha (EN_CASA, EN_TABLERO, EN_META). Tablero compone 96 Casillas que utilizan los enums TipoCasilla (NORMAL, SEGURA, INICIO, META, CASA) y ColorCasilla. Partida compone Tablero y MotorJuego, agrega 2-4 Jugadores, y usa EstadoPartida (ESPERANDO, EN_PROGRESO, FINALIZADA). MotorJuego compone 2 Dados y gestiona las reglas del juego mediante clases internas ResultadoDados, ResultadoSacar y ResultadoMovimiento. Los Servicios Singleton incluyen PersistenciaServicio (almacenamiento), SalaServicio (gestión de salas) y GestorMotores (pool de motores). En el Controlador, ServidorCentral compone múltiples ClienteHandler (threads), cada uno con un Dispatcher que compone CtrlUnirse, CtrlTirarDado y CtrlMoverFicha. ClienteControlador gestiona comunicación cliente y compone ClientePeer (P2P). ReglasValidador es clase utilitaria estática. En la Vista, VentanaJuego compone TableroVista, que compone FichaVisual (extiende Ficha) y MapaCasillas (mapea coordenadas visuales). El diagrama evidencia separación clara de responsabilidades, bajo acoplamiento entre capas y cohesión dentro de cada módulo, facilitando mantenimiento y extensibilidad del sistema.

## d. Reglas de negocio implementadas
---

## 1. Reglas de Inicio de Partida

### **RN-001: Número de Jugadores**
- **Descripción**: Una partida requiere mínimo 2 jugadores y máximo 4 jugadores.
- **Implementación**: `Partida.maxJugadores` (rango: 2-4)

### **RN-002: Estado Listo**
- **Descripción**: Todos los jugadores deben marcar "Listo" para iniciar la partida.
- **Implementación**: `Partida.todosJugadoresListos()`

### **RN-003: Asignación de Colores**
- **Descripción**: Cada jugador recibe un color único (ROJO, AZUL, VERDE, AMARILLO).
- **Implementación**: `SalaServicio.unirJugadorAPartida()` - asignación automática

### **RN-004: Fichas Iniciales**
- **Descripción**: Cada jugador inicia con 4 fichas en casa.
- **Implementación**: `Jugador.inicializarFichas()`

---

## 2. Reglas de Dados

### **RN-005: Número de Dados**
- **Descripción**: Se lanzan 2 dados en cada turno.
- **Implementación**: `MotorJuego.tirarDados()` - crea 2 instancias de `Dado`

### **RN-006: Regla del 5**
- **Descripción**: Si la suma de los dados es exactamente 5, se pierde el turno automáticamente.
- **Implementación**: 
```java
  if (dado1 + dado2 == 5) {
      partida.avanzarTurno();
      return new ResultadoDados(..., turnoTerminado: true);
  }
```

### **RN-007: Uso Flexible de Dados**
- **Descripción**: Los dados pueden usarse en cualquier orden.
- **Implementación**: Sistema de selección manual en `TableroVista` y `ClienteControlador`


### **RN-008: Dobles**
- **Descripción**: Si salen dobles (mismo valor en ambos dados), se gana un turno adicional.
- **Implementación**: 
```java
  if (dado1 == dado2) {
      contadorDobles.put(jugadorId, contador + 1);
  }
```

### **RN-009: Castigo por 3 Dobles Consecutivos**
- **Descripción**: Después de 3 dobles consecutivos, la ficha más adelantada vuelve a casa.
- **Implementación**: `MotorJuego.contadorDobles` - al llegar a 3, ejecuta castigo

---

## 3. Reglas de Movimiento - Salir de Casa

### **RN-010: Condición para Salir**
- **Descripción**: Una ficha solo puede salir de casa si se obtiene un 5 en al menos un dado.
- **Implementación**: 
```java
  if (dado != 5) {
      return new ResultadoSacar(movimientoExitoso: false);
  }
```

### **RN-011: Bloqueo en Salida Propia**
- **Descripción**: No se puede sacar ficha si la casilla de salida está bloqueada por 2 fichas propias.
- **Implementación**: `Tablero.salidaBloqueadaPorPropias()`

---

## 4. Reglas de Movimiento - En Tablero

### **RN-014: Movimiento Exacto**
- **Descripción**: Una ficha se mueve el número exacto de casillas indicado por el dado.
- **Implementación**: `Tablero.calcularDestino(posicionActual, valorDado)`

### **RN-015: Recorrido Circular**
- **Descripción**: El movimiento es circular por las 68 casillas del pasillo principal.
- **Implementación**: Cálculo modular `(posicionActual + avance) % 68`

### **RN-016: Restricción por Barreras**
- **Descripción**: Una ficha no puede moverse si hay una barrera (bloqueo) en su camino.
- **Implementación**: `Tablero.rutaContieneBarrera(origen, destino, jugadorId)`

### **RN-017: Capturas**
- **Descripción**: Una ficha puede capturar a una rival si cae en su misma casilla (excepto seguras).
- **Implementación**: Verificación en `MotorJuego.moverFicha()` después de mover

### **RN-018: Consecuencia de Captura**
- **Descripción**: Las fichas capturadas regresan a casa del jugador propietario.
- **Implementación**: 
```java
  fichaCapturada.moverA(casillaCasa);
  fichaCapturada.setEstado(EstadoFicha.EN_CASA);
```

## 5. Reglas de Barreras (Bloqueos)

### **RN-019: Formación de Barrera**
- **Descripción**: Una barrera se forma cuando 2 fichas del mismo color ocupan la misma casilla.
- **Implementación**: 
```java
  public boolean esBarrera() {
      return fichas.size() == 2 && 
             fichas.get(0).getColor() == fichas.get(1).getColor();
  }
```

### **RN-023: Capacidad de Casilla**
- **Descripción**: Una casilla tiene capacidad máxima de 2 fichas.
- **Implementación**: `Casilla.capacidad = 2`

---

## 6. Reglas de Casillas Especiales

### **RN-024: Casillas Seguras**
- **Descripción**: Las casillas seguras protegen a las fichas de ser capturadas.
- **Implementación**: 
```java
  if (casilla.tipo == TipoCasilla.SEGURA) {
      // No ejecutar captura
  }
```

### **RN-025: Casillas de Salida**
- **Descripción**: Las casillas de salida son específicas para cada color.
- **Implementación**: `Tablero.getCasillaSalidaParaJugador(ColorJugador color)`

### **RN-026: Pasillo de Meta**
- **Descripción**: Cada jugador tiene un pasillo de meta de 7 casillas de su color.
- **Implementación**: Casillas con `tipo = TipoCasilla.META` y `color` específico

### **RN-027: Restricción de Acceso a Meta**
- **Descripción**: Solo fichas del color correspondiente pueden entrar a su pasillo de meta.
- **Implementación**: 
```java
  public boolean esMeta(int indice, ColorJugador color) {
      Casilla casilla = casillas.get(indice);
      return casilla.getTipo() == TipoCasilla.META && 
             casilla.getColor() == color;
  }
```

---
## 7. Reglas de Meta

### **RN-028: Entrada Exacta**
- **Descripción**: Una ficha entra a meta con el valor exacto del dado.
- **Implementación**: Validación en `MotorJuego.moverFicha()` - rechaza si sobrepasa

### **RN-030: Inmunidad en Meta**
- **Descripción**: Una ficha en meta no puede moverse ni ser capturada.
- **Implementación**: 
```java
  if (ficha.getEstado() == EstadoFicha.EN_META) {
      return false; // No puede moverse
  }
```

## 8. Reglas de Sistema de Bonus

### **RN-032: Bonus por Captura**
- **Descripción**: Capturar una ficha rival otorga 20 movimientos de bonus.
- **Implementación**: 
```java
  bonusMoves.put(jugadorId, bonusActual + 20);
```
---

## 9. Reglas de Turnos

### **RN-036: Orden de Turnos**
- **Descripción**: Los turnos rotan en orden: Rojo → Azul → Verde → Amarillo.
- **Implementación**: 
```java
  public void avanzarTurno() {
      int indiceActual = jugadores.indexOf(turnoActual.getJugadorActual());
      int siguienteIndice = (indiceActual + 1) % jugadores.size();
      turnoActual.setJugadorActual(jugadores.get(siguienteIndice));
  }
```

### **RN-037: Restricción de Turno**
- **Descripción**: Un jugador solo puede mover durante su turno.
- **Implementación**: `Partida.esTurnoDeJugador(jugadorId)`

### **RN-038: Pase Automático**
- **Descripción**: Si no se puede realizar ningún movimiento válido, el turno pasa automáticamente.
- **Implementación**: Validación en `ReglasValidador` y `MotorJuego`

### **RN-039: Uso Completo de Dados**
- **Descripción**: Ambos dados deben usarse antes de pasar turno.
- **Implementación**: Sistema de marcado de dados usados en `Turno`




---

[[Home]] | [[Patrones de Diseño Aplicados]] | [[Arquitectura del Sistema]] →