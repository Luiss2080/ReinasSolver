<div align="center">
  <img src="docs/assets/logo.svg" width="96" alt="Logo de ReinasSolver" />
  <h1>ReinasSolver</h1>
  <p><b>Resuelve el problema de las N reinas (N de 1 a 100) con Backtracking y Min-Conflicts en una interfaz Java Swing.</b></p>
  <img src="https://img.shields.io/badge/estado-funcional-2ea44f?style=for-the-badge" alt="Estado: funcional" />
  <img src="https://img.shields.io/badge/Java-17%2B-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 17+" />
  <img src="https://img.shields.io/badge/tests-64%20OK-2ea44f?style=for-the-badge" alt="64 tests" />
  <img src="https://github.com/Luiss2080/ReinasSolver/actions/workflows/ci.yml/badge.svg" alt="CI" />
  <p>
    <a href="#-inicio-rápido">Inicio rápido</a> ·
    <a href="#-características">Características</a> ·
    <a href="#️-arquitectura">Arquitectura</a> ·
    <a href="#-pruebas">Pruebas</a> ·
    <a href="#-lo-que-todavía-no-existe">Limitaciones</a> ·
    <a href="#-contribuir">Contribuir</a>
  </p>
</div>

ReinasSolver permite ver en el mismo problema la diferencia entre **búsqueda exhaustiva** (Backtracking, para tableros pequeños) y **búsqueda heurística** (Min-Conflicts con reinicios, para tableros grandes). Es una herramienta didáctica de escritorio: no compara benchmarks ni resuelve otras variantes del problema.

## 🎬 Vista rápida

Capturas reales de la aplicación en ejecución, tomadas en una pantalla virtual de Linux (Xvfb). El marco de la ventana y las fuentes pueden variar en Windows o macOS.

<table>
  <tr>
    <td align="center" valign="top" width="100%"><a href="docs/screenshots/solucion-n8.png"><img src="docs/screenshots/solucion-n8.png" width="100%" alt="Tablero 8x8 resuelto con el aviso ¡Solución encontrada! y las estadísticas 8/8 reinas, 0 conflictos" /></a><br /><sub>N=8: aviso y celebración al encontrar la solución con Backtracking</sub></td>
  </tr>
</table>

<table>
  <tr>
    <td align="center" valign="top" width="50%"><a href="docs/screenshots/tablero-n8.png"><img src="docs/screenshots/tablero-n8.png" width="100%" alt="Tablero de 8x8 con ocho reinas colocadas sin atacarse y estado Valida" /></a><br /><sub>N=8: solución completa, 8/8 reinas y 0 conflictos</sub></td>
    <td align="center" valign="top" width="50%"><a href="docs/screenshots/solucion-n20.png"><img src="docs/screenshots/solucion-n20.png" width="100%" alt="Tablero de 20x20 resuelto con Min-Conflicts, 20 de 20 reinas" /></a><br /><sub>N=20: el panel indica que se usó Min-Conflicts</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top" width="50%"><a href="docs/screenshots/sin-solucion-n3.png"><img src="docs/screenshots/sin-solucion-n3.png" width="100%" alt="Tablero 3x3 vacío con un aviso rojo que explica que no existe solución para N=3" /></a><br /><sub>N=3: aviso de que matemáticamente no hay solución</sub></td>
    <td align="center" valign="top" width="50%"><a href="docs/screenshots/ayuda.png"><img src="docs/screenshots/ayuda.png" width="100%" alt="Ventana de ayuda con objetivo, controles, algoritmos y reglas" /></a><br /><sub>Ayuda (F1): controles, algoritmos y reglas</sub></td>
  </tr>
</table>

Flujo real de uso (las imágenes están en [Capturas](#-vista-rápida)):

```text
Elegir N (control numérico, 1-100)
        │
        ▼
   [Resolver]  ── N ≤ 8 ──► Backtracking  ┐
        │                                  ├─► tablero + estadísticas (reinas, conflictos, validez)
        └───── N > 8 ──► Min-Conflicts ────┘
   [Reiniciar] limpia el tablero · F1 abre la ayuda · Ctrl+R / Ctrl+N / Ctrl+Q
```

## ✨ Características

| Característica | Detalle |
|---|---|
| Backtracking (N ≤ 8) | Una reina por columna, comprobando fila y diagonales con `Tablero.esSeguro()`; informa que N=2 y N=3 no tienen solución |
| Min-Conflicts (N > 8) | Parte de una colocación aleatoria y mueve reinas en conflicto a la fila con menos conflictos; hasta 30 reinicios de 1000 intentos cada uno |
| Selector de tamaño | `JSpinner` de 1 a 100 (por defecto 8) |
| Estadísticas | Reinas colocadas, conflictos totales y validez de la solución |
| UI sin bloqueos | La resolución corre en un `SwingWorker` |
| Efectos visuales y atajos | Animaciones, mensajes de éxito/error y atajos Ctrl+R, Ctrl+N, Ctrl+Q y F1 |

## 🏗️ Arquitectura

```mermaid
flowchart LR
    M["main.Main"] --> V["presentacion.VentanaPrincipal"]
    V --> PC["PanelControles"]
    V --> PT["PanelTablero"]
    V --> EV["EfectosVisuales"]
    V --> H["logica.HeuristicaIA"]
    H --> T["logica.Tablero"]
    PT --> T
```

<details>
<summary>Estructura de carpetas</summary>

```text
src/logica/         Tablero, HeuristicaIA
src/presentacion/   VentanaPrincipal, PanelControles, PanelTablero, EfectosVisuales
src/main/           Main
test/logica/        TableroTest, HeuristicaIATest (JUnit 5)
pom.xml             Maven (release 17)
nbproject/, .project, .classpath   metadatos de NetBeans y Eclipse
```

</details>

## 🚀 Inicio rápido

| Requisito | Versión |
|---|---|
| JDK | 17 o superior |
| Maven | Opcional (recomendado) |

```bash
# Con Maven: compila, prueba y empaqueta
mvn package
java -jar target/reinassolver-1.0.0.jar

# Sin Maven
javac -d bin src/logica/*.java src/main/*.java src/presentacion/*.java
java -cp bin main.Main
```

Usa el control de tamaño, pulsa **Resolver** y luego **Reiniciar** para empezar de nuevo.

## 🧪 Pruebas

```bash
mvn test
```

Resultado verificado: **64 pruebas, todas OK** (52 en `HeuristicaIATest` y 12 en `TableroTest`, JUnit 5.10.2). Cubren `Tablero` (colocar/quitar, `esSeguro`, conflictos, validez) y `HeuristicaIA` de extremo a extremo, revalidando cada solución de forma independiente: N=1, N=2 y N=3 sin solución, Backtracking de N=4 a 8 y Min-Conflicts para N=40 y N=100 bajo `@Timeout`. La CI (`.github/workflows/ci.yml`) ejecuta `mvn test` y `mvn package` con JDK 17. No hay pruebas de la interfaz Swing.

## 🔒 Seguridad

- Programa de escritorio sin cuentas, sin base de datos y sin conexión a internet.
- No guarda datos personales.

## 🚧 Lo que todavía no existe

- Sin demostración grabada en vídeo (sí hay [capturas](#-vista-rápida) de la ventana).
- Sin pruebas automatizadas de la interfaz gráfica.
- Min-Conflicts no garantiza convergencia: si agota los 30 reinicios informa que no encontró solución.
- No se pueden colocar reinas a mano ni elegir el algoritmo: el umbral N ≤ 8 está fijo en `HeuristicaIA.resolver()`.

## 🤝 Contribuir

¡Las contribuciones son bienvenidas! Para errores o ideas, abre un [issue](../../issues/new). Para cambios de código, haz un fork, crea una rama y envía un pull request explicando qué cambia y cómo lo probaste.

## 📄 Licencia

MIT, ver [LICENSE](LICENSE).

<div align="center"><sub>Hecho por Luiss2080 · N reinas en Java Swing</sub></div>
