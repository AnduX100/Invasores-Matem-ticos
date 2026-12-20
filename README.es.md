<p align="center">
  <img src="math-invaders-banner.png" alt="Invasores Matemáticos — videojuego educativo de AnduxTech" width="100%">
</p>

<h2 align="center">From Circuits to Code.</h2>

<p align="center">
  <a href="README.md">English</a> · <strong>Español</strong>
</p>

# Invasores Matemáticos

**Practica la aritmética contra el tiempo en un videojuego educativo de temática espacial.**

Invasores Matemáticos es un videojuego de escritorio desarrollado con Python y Pygame. El jugador resuelve expresiones matemáticas generadas aleatoriamente antes de que un invasor descendente alcance el límite inferior del área de juego. Combina práctica aritmética, retroalimentación inmediata y dificultad progresiva.

Desarrollado por [Alejandro Marín](https://github.com/AnduX100) como parte de [AnduxTech](https://github.com/AnduxTech).

> Estado del proyecto: prototipo educativo. El banner es arte promocional, no una captura del videojuego real. La interfaz actual del juego está en español.

## Mecánica de juego

- Escribe un nombre en el menú principal y presiona Enter para comenzar.
- Resuelve la expresión matemática que aparece junto al enemigo descendente.
- Introduce tu respuesta entera y presiona Enter antes de que el enemigo alcance el límite inferior.
- Cada respuesta correcta otorga 10 puntos, aumenta el nivel en uno e incrementa la velocidad de descenso del enemigo.
- Una respuesta entera incorrecta o una ronda cuyo tiempo se agota cuesta una vida.
- La partida termina cuando se pierden las tres vidas.

La versión actual genera ejercicios de **suma, resta y multiplicación**. Admite respuestas enteras negativas. La división todavía no está implementada.

## Características

| Característica | Descripción |
| --- | --- |
| Ejercicios aleatorios | Los operandos van de 1 a 10 + el nivel actual. |
| Dificultad progresiva | Aumentan la velocidad de descenso y el rango de operandos conforme avanza el nivel. |
| Interfaz de juego | Ventana de 800 × 600, objetivo de 60 FPS, puntaje, nivel y vidas restantes. |
| Retroalimentación sonora | Sonidos para aciertos, errores, tiempo agotado, fin de partida y determinadas teclas, cuando el audio está disponible. |
| Puntajes locales | Nombre, puntaje final y nivel se agregan al archivo `puntajes.txt`. |
| Opciones de reinicio | Permite reintentar, regresar al menú o salir desde la pantalla de fin de partida. |

## Controles

| Contexto | Tecla | Acción |
| --- | --- | --- |
| Menú principal | Letras y números | Introducir un nombre (máximo 15 caracteres). |
| Menú principal | Enter | Iniciar con un nombre no vacío. |
| Menú principal / juego | Retroceso | Eliminar el último carácter. |
| Menú principal / fin de partida | Esc | Salir del videojuego. |
| Durante la partida | Dígitos y signo menos inicial | Escribir una respuesta entera. |
| Durante la partida | Enter | Enviar la respuesta. |
| Fin de partida | R / M | Reintentar / regresar al menú principal. |

Durante la partida, utiliza el botón de cierre de la ventana para salir.

## Tecnologías

- Python (se recomienda 3.10 o superior; no se han comprobado aquí las versiones compatibles exactas).
- Pygame 2.5 o superior, según `requirements.txt`.
- Biblioteca estándar de Python: `random`, `sys`, `pathlib`.
- Recursos gráficos y sonidos WAV locales, sin necesidad de servidor.

## Instalación y ejecución

Requisitos: Python, pip y Git. El repositorio utiliza Git LFS para algunos recursos; instala Git LFS si es necesario recuperar los archivos multimedia originales.

```bash
git clone https://github.com/AnduX100/Invasores-Matem-ticos.git
cd Invasores-Matem-ticos
python -m venv .venv
```

Activa el entorno virtual.

**Windows (PowerShell):**

```powershell
.\.venv\Scripts\Activate.ps1
```

**Linux / macOS:**

```bash
source .venv/bin/activate
```

Instala las dependencias y ejecuta el juego:

```bash
python -m pip install -r requirements.txt
python main.py
```

Si los recursos de Git LFS no se descargaron, ejecuta `git lfs pull` desde el repositorio después de instalar Git LFS. Se requiere un entorno de escritorio gráfico. Si una imagen no existe o no se puede leer, el juego muestra una superficie de respaldo; si el audio no está disponible, omite los sonidos.

## Estructura del proyecto

```text
.
├── main.py                       # Bucle, preguntas, enemigo, interfaz y puntajes
├── requirements.txt              # pygame>=2.5
├── assets/
│   ├── img/                      # Fondos y sprites por operación
│   └── sfx/                      # Efectos de sonido
├── InvasoresMatematicos/          # Contenido adicional del repositorio
├── math-invaders-banner.png      # Arte promocional
├── README.md
├── README.es.md
└── LICENSE
```

El juego busca los recursos primero en su carpeta correspondiente y luego en la raíz de la aplicación. El archivo de puntajes se crea localmente al guardar una puntuación.

## Datos locales y limitaciones actuales

Los puntajes se escriben como texto plano en `puntajes.txt`, dentro del directorio de la aplicación, al finalizar la partida o cerrar la ventana durante el juego. Utiliza una carpeta con permisos de escritura y evita publicar nombres reales o registros de puntajes en el repositorio.

La implementación actual permite enviar una respuesta vacía o inválida y avanzar a otra pregunta sin perder vidas. Se trata de una limitación conocida, no de una característica pedagógica intencional. No existe una tabla de clasificación integrada, modo de división ni selector de idioma. La instalación y las mecánicas descritas se basan en la inspección del código; esta documentación no certifica una versión probada.

## Hoja de ruta

Posibles mejoras (no implementadas):

- Validar de manera consistente cada respuesta enviada.
- Incorporar división y dificultad configurable.
- Añadir un historial local de puntajes dentro del juego.
- Mejorar la accesibilidad e incorporar textos de juego en inglés.
- Agregar pruebas automatizadas y empaquetados documentados.

## Licencia

El repositorio incluye una [licencia MIT](LICENSE). Revisa las licencias y atribuciones de los recursos audiovisuales individuales antes de redistribuirlos.

## Autor

**Jorge Alejandro Marín Gallego** · Fundador de [AnduxTech](https://github.com/AnduxTech) · [GitHub](https://github.com/AnduX100) · Colombia

---

<p align="center"><sub>AnduxTech · Technology · Engineering · Innovation</sub></p>
