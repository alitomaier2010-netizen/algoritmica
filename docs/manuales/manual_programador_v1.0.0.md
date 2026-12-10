# **Manual Técnico del Programador — Pensar antes de programar (Algoritmica)**

**Proyecto:** Práctica en Papel "Pensar antes de programar" (Actividad 9)

**Institución:** E.E.S.T. N.º 1 «Eduardo Ader» — Vicente López

**Asignatura:** Laboratorio de Programación (LPR) — 5° Año

**Docente:** Mansilla Muñoz York Elías

**Autor / Grupo:** Maier, Alexis

**Fecha:** 29/11/2026 | **Versión:** v1.0.0

## **Control de versiones y changelog**

| Versión | Fecha | Autor | Descripción de cambios |
| **v1.0.0** | 29/11/2026 | Alexis Maier | Versión inicial: 4 ejercicios (condicional, while, struct, arreglo). |

## **1. Arquitectura del sistema y entorno de desarrollo**

### **Requisitos del entorno**
- **Compilador:** g++ (MinGW-w64) con estándar C++11.
- **IDE recomendado:** Visual Studio Code con extensión C/C++.
- **Shell:** Windows PowerShell.

### **Estructura de directorios del repositorio**
- `src/main.cpp` — código fuente con los 4 ejercicios.
- `docs/` — informe y manuales.
- `capturas/` — evidencia de ejecución.
- `.github/workflows/mirror-gitlab.yml` — espejo automático a GitLab.

## **2. Descripción de módulos (src/main.cpp)**

### **Ejercicio 1 — Sensor de aprobación (condicional)**
Usa `const int NOTA_MINIMA = 6`, lee dos notas, calcula promedio y decide APROBADO / A INTENSIFICACIÓN con `if/else`.

### **Ejercicio 2 — Contador de vidas (while)**
Inicializa `vidas = 3` y ejecuta `while (vidas > 0)` decrementando en cada iteración; al salir muestra "GAME OVER".

### **Ejercicio 3 — Registro de jugador (struct)**
Define `struct Jugador { string nickname; int nivel; bool esVIP; }`, carga datos y muestra mensaje según `esVIP`.

### **Ejercicio 4 — Inventario (arreglo + while)**
Define `stock[5] = {12, 0, 5, 30, 0}` y recorre con índice `i` alertando cuando `stock[i] == 0`.

## **3. Lógica y validación**
La lógica se diseñó previamente con diagramas de flujo y pruebas de escritorio (Dry Run) y se validó contra la ejecución en consola.

## **4. Instrucciones de compilación y depuración**

`g++ -std=c++11 src/main.cpp -o src/algoritmica.exe`
`.\src\algoritmica.exe`

**Diagnóstico de errores frecuentes:**
- `g++ no se reconoce`: agregar MinGW al PATH.
- Entrada inválida: respetar el tipo de dato solicitado (entero/bool).

## **5. Referencias**
- Stroustrup, B. (2013). The C++ programming language (4th ed.). Addison-Wesley.
- Maier, A. (2026). Actividad 9: Pensar antes de programar (v1.7.0) [Código fuente]. GitHub. https://github.com/alitomaier2010-netizen/algoritmica
- Maier, A. (2026). Actividad 9: Pensar antes de programar (v1.7.0) [Código fuente]. GitLab. https://gitlab.com/Alitopro/algoritmica
