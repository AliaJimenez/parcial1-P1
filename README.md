# Calculadora Matemática en Java 🧮

Este proyecto consiste en el desarrollo de un motor de cálculo aritmético basado en consola utilizando **Java SE**. Su arquitectura interna está diseñada para manejar de forma aislada las operaciones matemáticas de control y las rutinas complementarias de formateo o validación de datos a través de cadenas de texto.

El proyecto está estructurado nativamente para ser gestionado y compilado mediante el IDE **NetBeans** con soporte de **Apache Ant**.

---

## 📁 Estructura de Componentes

El código fuente del sistema reside dentro del paquete organizado `calculadoramatematica`:

*   **`CalculadoraMatematica.java`**: El orquestador principal del flujo del programa. Aloja los métodos condicionales y los bucles de interacción que capturan las entradas del usuario, ejecutan los cómputos solicitados y retornan las respuestas lógicas en la salida estándar.
*   **`string.java`**: Componente utilitario especializado en la manipulación, saneamiento y validación estructural de datos de texto antes de ser admitidos por los métodos aritméticos principales.

---

## ⚙️ Características Técnicas

*   **Tratamiento de Excepciones Lógicas:** Control de flujos numéricos inválidos y procesamiento seguro de cadenas.
*   **Arquitectura Desacoplada:** Modularidad básica dividiendo la computación numérica de las utilidades de texto secundarias.
*   **Estructura Ligera:** Compilación limpia optimizada para sistemas embebidos de consola nativos de Java.

---

## 🛠️ Stack Utilizado

*   **Lenguaje:** Java SE (Standard Edition)
*   **Entorno de Desarrollo:** NetBeans IDE
*   **Herramienta de Construcción:** Apache Ant (`build.xml`)

---

## 🚀 Despliegue Local

### Importar en el IDE:
1. Obtén una copia local del repositorio:
   ```bash
   git clone https://github.com/AliaJimenez/calculadora-matematica-poo
