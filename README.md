# Centro de estudio de 2º DAW · demo

**[▶ Probar la demo](https://dario4bsanroque-cell.github.io/2daw-hub/menu.html)**: las páginas reales de la app, con los datos personales quitados.

![La pantalla de inicio con sus tres temas visuales](capturas/temas.jpg)

Mi aplicación para el ciclo de Desarrollo de Aplicaciones Web: una web en **PHP** que corre en XAMPP y una **app de escritorio en Python** (pywebview) que la envuelve. Reúne todo el curso en un sitio y se sincroniza con el aula virtual (Moodle) del instituto.

## Qué hace

- **Sincroniza con Moodle**: el alumno inicia sesión y la app descarga lo nuevo, lo coloca en la carpeta de su unidad y actualiza la agenda.
- **Prueba y revisa ejercicios** de PHP y Laravel con casos de prueba, sin dar la solución.
- **Agenda y plan de estudio**: clases, entregas, exámenes y un plan diario; tarjetas de repaso espaciado.
- **Biblioteca** con todos los apuntes, actividades y ejemplos clasificados por tipo, con buscador.
- **Panel en la barra de tareas de Windows** con la clase actual, un temporizador y lo próximo que vence.
- **Tres temas visuales** completos, cada uno con su modo claro y oscuro y sus animaciones.

## Capturas

| Inicio | Asignatura |
|---|---|
| ![Inicio](capturas/inicio.jpg) | ![Página de una asignatura](capturas/asignatura.jpg) |
| **Agenda** | **Biblioteca** |
| ![Agenda](capturas/agenda.jpg) | ![Biblioteca de apuntes](capturas/biblioteca.jpg) |

## Tecnologías

La diseñé yo y la programé con ayuda de **Claude**, la IA de Anthropic: yo decido qué hace y cómo se ve, la pruebo y la uso cada día.


PHP 8 sin frameworks · JavaScript y CSS sin librerías · Python + pywebview · Node.js · Git

## Sobre esta demo

Son las **páginas reales de la app**, guardadas como HTML estático para que se puedan ver sin instalar nada. Como aquí no hay servidor:

- lo que en la app guarda datos, abre archivos o lanza programas muestra un aviso explicando qué haría;
- los archivos del curso (PDF, ZIP, código de los profesores) no se incluyen;
- los datos personales (faltas y notas) se han quitado o cambiado por datos de ejemplo.

El código completo es privado porque trabaja con mis datos del instituto; lo enseño con gusto en una entrevista.

---
Darío García Gallego · [Portfolio](https://dario4bsanroque-cell.github.io/)
