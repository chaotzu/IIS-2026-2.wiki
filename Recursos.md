# Recursos del Curso - Introducción a la Ingeniería de Software

**Navegación:** [Inicio](index.md) | [Syllabus](index.md#temario-y-cronograma-general) | [Entregas](index.md#lineamientos-de-certificacion-modalidad-portafolio)

---

## Entorno de Desarrollo y Herramientas

Para trabajar en el curso se requiere un entorno tipo Linux con un compilador de C y herramientas de control de versiones.

### Compiladores y Terminal
* **GCC (GNU Compiler Collection):** Compilador estándar para C en entornos UNIX/Linux.
* **Make / CMake:** Herramientas de automatización de compilación para proyectos modulares.
* **Valgrind:** Herramienta para la detección de fugas de memoria (*memory leaks*) y depuración de gestión dinámica.

### Editores de Código e IDEs
* **Visual Studio Code:** Configuración recomendada con las extensiones de *C/C++* (IntelliSense) y *C/C++ Compile Run*.
* **Vim / Emacs:** Editores de texto en terminal recomendados para flujo de trabajo directo en Linux.

---

## Control de Versiones (Git y GitHub)

Uso transversal durante el semestre para la gestión de prácticas, tareas y el proyecto final.

* **Guía rápida de comandos Git:**
  * `git init` - Inicializar repositorio local.
  * `git add .` - Preparar cambios para commit.
  * `git commit -m "mensaje"` - Registrar avance significativo en el historial.
  * `git push origin main` - Subir cambios al repositorio remoto.
* **Documentación oficial:** [Git Documentation](https://git-scm.com/doc)
* **Plataformas de hospedaje:** GitHub, GitLab o Bitbucket.

---

## Plantillas y Documentos de Referencia

Formatos base para el cumplimiento de los estándares de entrega del curso:

1. **Tabla de Registro de Tiempos PSP:**
   * Plantilla en formato de tabla para control de interrupciones, tiempos estimados y reales.
   * [Descargar Plantilla PSP (Excel/CSV)]
2. **Estructura del Reporte de Prácticas:**
   * Guía para la redacción de Introducción, Desarrollo, Conclusiones y Pruebas.
   * [Descargar Plantilla de Reporte (Markdown/PDF)]
3. **Esquema Base del Repositorio:**
   * Estructura de carpetas requerida (`/practicas`, `/tareas`, `/proyecto`) y ejemplo de `README.md`.

---

## Documentación y Bibliografía de Apoyo

### Manuales y Referencias de C
* **cppreference.com (Sección C):** Referencia completa de la biblioteca estándar de C (`stdio.h`, `stdlib.h`, `string.h`).
* **Linux Man Pages:** Documentación de funciones de sistema mediante el comando `man` en terminal (ej. `man malloc`, `man fopen`).

### Libros del Curso
* **Proceso de Software Personal:** *Introducción al Proceso de Software Personal* - Watts S. Humphrey.
* **Programación en C:** *Programación en C: Metodología, Algoritmos y Estructura de Datos* - Luis Joyanes Aguilar.
* **Referencia Completa:** *C: The Complete Reference* - Herbert Schildt.