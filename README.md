# Juego-8-escalones
Juego los 8 escalones, parte de la materia algoritmos 2

# Los 8 Escalones 🎮

## Descripción del Proyecto

**Los 8 Escalones** es un juego de preguntas y respuestas desarrollado en C que implementa los conceptos de Algoritmos y Estructuras de Datos II. El objetivo del juego es responder correctamente 8 preguntas consecutivas para llegar al octavo escalón y ganar.

## Características del Proyecto

### Estructuras de Datos Implementadas
- ✅ **Pila (LIFO)**: Para manejar las preguntas del juego
- ✅ **Archivos de texto**: Para persistencia de datos
- ✅ **Algoritmos de ordenamiento**: para ordenar preguntas por categoría

### Técnicas de Programación
- ✅ **Recursividad**: Implementada en la función `jugarEscalon()` para el progreso del juego
- ✅ **Corte de control**: Para ordenar preguntas por categoría
- ✅ **Algoritmos de búsqueda**: Búsqueda de preguntas por categoría
- ✅ **Archivos de texto**: Persistencia de preguntas y puntuaciones

### TADs (Tipos Abstractos de Datos)
1. **TAD Pregunta**: Maneja la estructura y operaciones de las preguntas
2. **TAD Pila**: Implementación de estructura LIFO para las preguntas del juego
3. **TAD Categoría**: Organización de preguntas por categorías

## Archivos del Proyecto

### Archivos de Código Fuente
- `pregunta.h` / `pregunta.c` - TAD Pregunta
- `pila.h` / `pila.c` - TAD Pila (LIFO)
- `archivo.h` / `archivo.c` - Operaciones de archivos y ordenamiento
- `gestor_preguntas.c` - Programa para crear y gestionar preguntas
- `juego.c` - Programa principal del juego
- `Makefile` - Archivo de compilación

### Archivos de Datos
- `biblioteca.txt` - Archivo con las preguntas del juego
- `puntuaciones.txt` - Archivo con las puntuaciones de los jugadores

## Compilación y Ejecución

### Requisitos
- Compilador GCC
- Sistema operativo compatible con C

### Compilación

# Compilar solo el gestor de preguntas
make gestor_preguntas

# Compilar solo el juego
make juego

### Ejecución

#### 1. Crear preguntas (Primera vez)
```bash
# Ejecutar gestor de preguntas
./gestor_preguntas

#### 2. Jugar
```bash
# Ejecutar el juego
./juego
#usando devC++


## Instrucciones de Uso

### Gestor de Preguntas
1. **Crear nueva pregunta**: Permite agregar preguntas con 4 opciones y categoría
2. **Mostrar todas las preguntas**: Visualiza todas las preguntas creadas
3. **Guardar preguntas**: Guarda las preguntas en `biblioteca.txt` ordenadas por categoría
4. **Cargar preguntas**: Carga preguntas desde el archivo
5. **Ordenar por categoría**: Ordena las preguntas usando bubble sort

### Juego Los 8 Escalones
1. **Ingresar nombre**: El jugador ingresa su nombre
2. **Jugar escalones**: El juego carga 8 preguntas aleatorias y las presenta una por una
3. **Progreso**: Cada respuesta correcta avanza al siguiente escalón
4. **Fallo**: 3 respuestas incorrectas en el mismo escalón terminan el juego
5. **Victoria**: Llegar al octavo escalón significa ganar
6. **Puntuación**: Se guarda la puntuación del jugador

## Reglas del Juego

- **Objetivo**: Responder correctamente 8 preguntas consecutivas
- **Progreso**: Cada respuesta correcta avanza al siguiente escalón
- **Fallo**: 3 respuestas incorrectas en el mismo escalón terminan el juego
- **Puntuación**: +10 puntos por respuesta correcta
- **Preguntas**: Se seleccionan aleatoriamente de la biblioteca

## Estructura de Datos

### Pregunta
```c
typedef struct {
    char pregunta[MAX_PREGUNTA];
    char opciones[4][MAX_OPCION];
    int correcta;  // índice de la opción correcta (0-3)
    int categoria;
} Pregunta;
```

### Pila
```c
typedef struct nodo {
    Pregunta* pregunta;
    struct nodo* siguiente;
} Nodo;

typedef struct {
    Nodo* tope;
    int cantidad;
} Pila;
```

## Algoritmos Implementados

### Búsqueda
- **Búsqueda lineal**: Para encontrar preguntas por categoría

### Recursividad
- **jugarEscalon()**: Función recursiva que maneja el progreso del juego
- **Caso base**: Llegar al octavo escalón (victoria) o 3 fallos (derrota)

## Gestión de Memoria

El proyecto implementa gestión adecuada de memoria:
- Asignación dinámica con `malloc()`
- Liberación de memoria con `free()`
- Verificación de errores de asignación
- Destrucción de estructuras completas

## Archivos de Persistencia

### biblioteca.txt
Formato:
```
cantidad_preguntas
pregunta1
opcion1_1
opcion1_2
opcion1_3
opcion1_4
respuesta_correcta1
categoria1
---
pregunta2
...
```

### puntuaciones.txt
Formato:
```
nombre_jugador,puntuacion
```

##

Este proyecto fue desarrollado como parte del Proyecto Integrador de Algoritmos y Estructuras de Datos II, implementando todos los requisitos técnicos obligatorios:

- ✅ Estructuras de datos dinámicas (Pila LIFO)
- ✅ Técnicas de programación avanzadas (Recursividad, Ordenamiento)
- ✅ TADs (Tipos Abstractos de Datos)
- ✅ Persistencia en archivos
- ✅ Complejidad adecuada para demostrar dominio de conceptos

## Licencia

Proyecto académico desarrollado para fines educativos.
