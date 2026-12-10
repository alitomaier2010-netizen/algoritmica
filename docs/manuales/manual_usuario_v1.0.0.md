# **Manual del Usuario — Pensar antes de programar (Algoritmica)**

**Proyecto:** Práctica en Papel "Pensar antes de programar" (Actividad 9)

**Institución:** E.E.S.T. N.º 1 «Eduardo Ader» — Vicente López

**Asignatura:** Laboratorio de Programación (LPR) — 5° Año

**Autor:** Maier, Alexis

**Versión:** v1.0.0 | **Fecha:** 29/11/2026

## **Control de versiones**

| Versión | Fecha | Descripción |
| **v1.0.0** | 29/11/2026 | Emisión de la guía inicial del usuario para la versión ejecutable en consola. |

## **1. Requisitos mínimos del sistema**

- **Sistema Operativo:** Windows 10 o Windows 11 (64-bit).
- **Consola:** Windows PowerShell o Símbolo del sistema (CMD).
- **Compilador:** g++ (MinGW-w64) con soporte C++11.
- **Espacio en disco:** 10 MB disponibles.

## **2. Guía paso a paso de ejecución**

### **Paso 1: Apertura de la terminal**
Abra la carpeta del proyecto `algoritmica` y abra PowerShell en esa ubicación.

### **Paso 2: Compilación**
`g++ -std=c++11 src/main.cpp -o src/algoritmica.exe`

### **Paso 3: Ejecución**
`.\src\algoritmica.exe`

### **Paso 4: Interacción**
El programa ejecuta los 4 ejercicios en orden y solicita datos por consola:
- **Ejercicio 1 (Sensor de aprobación):** ingresar dos notas (ej. 4 y 8).
- **Ejercicio 2 (Contador de vidas):** muestra automáticamente la cuenta regresiva hasta "GAME OVER".
- **Ejercicio 3 (Registro de jugador):** ingresar nickname, nivel y si es VIP (1/0).
- **Ejercicio 4 (Inventario):** recorre un arreglo de stock y alerta posiciones en 0.

## **3. Datos de prueba sugeridos (consigna)**
- **Caso A:** nota1=4, nota2=8 → APROBADO. Jugador: Rothbard, nivel 5, VIP=1 → Servidor VIP.
- **Caso B:** nota1=3, nota2=5 → A INTENSIFICACIÓN. Jugador: Mises, nivel 2, VIP=0 → Servidor Estándar.

## **4. Resolución de problemas frecuentes (FAQ)**

### **1. "g++ no se reconoce como un comando".**
- **Causa:** MinGW no está en el PATH.
- **Solución:** Instale MSYS2/MinGW y agregue `bin` al PATH.

### **2. El programa espera datos y no avanza.**
- **Causa:** Está esperando entrada del usuario.
- **Solución:** Ingrese el valor solicitado y presione Enter.

## **5. Referencias**
- Stroustrup, B. (2013). The C++ programming language (4th ed.). Addison-Wesley.
- Maier, A. (2026). Actividad 9: Pensar antes de programar (v1.7.0) [Código fuente]. GitHub. https://github.com/alitomaier2010-netizen/algoritmica
- Maier, A. (2026). Actividad 9: Pensar antes de programar (v1.7.0) [Código fuente]. GitLab. https://gitlab.com/Alitopro/algoritmica
