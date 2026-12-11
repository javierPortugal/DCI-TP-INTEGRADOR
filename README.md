Trabajo práctico final de la asignatura DCI

Este repositorio contiene el trabajo práctico final para la asignatura de Diseño de Circuitos Impresos de la carrera de posgrado de FIUBA.

Autor: Javier Portugal

Título corto del trabajo:  Tarjeta de Desarrollo para Microcontrolador

Descripción:  El objetivo es contar con una tarjeta de desarrollo simple para el microcontrolador STM32F103. La funcion de la PCB es contener los elementos mínimos para trabajar con el microcontrolador mencionado así como el acceso a los puertos (todos los terminales del Puerto A y Puerto B) con el fin de poder verificar los programas que se cargen al microcontrolador.

Cursada: OCT-NOV-DIC 2026



Licencia de este trabajo

MIT License



Copyright (c) 2026 Javier Portugal



Permission is hereby granted, free of charge, to any person obtaining a copy

of this software and associated documentation files (the "Software"), to deal

in the Software without restriction, including without limitation the rights

to use, copy, modify, merge, publish, distribute, sublicense, and/or sell

copies of the Software, and to permit persons to whom the Software is

furnished to do so, subject to the following conditions:



The above copyright notice and this permission notice shall be included in all

copies or substantial portions of the Software.



THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR

IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,

FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE

AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER

LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,

OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE

SOFTWARE.





Estructura del TP FINAL

Se propone y se pide utilizar la siguiente estructura.

doc: Toda la información sobre el circuito, principalmente de autoría o procesamiento propio. Por ejemplo:

Notas de ingeniería propias.

Notas de aplicación propias.

Estudios previos, estado del arte, resumen de las investigaciones.

Notas con cálculos.

Dibujos adicionales.

Fotos de los prototipos.

Presupuestos, cotizaciones.

info: Toda la iformación recolectada, principalmente de terceros, como por ejemplo:

Hojas de datos.

Notas de aplicación.

Info de productos comerciales.

Info en internet.

pcb: Archivos de diseño esquemático y pcb.

Dependiendo la magnitud del proyecto, tendremos más o menos información en estos directorios.
Revisar los README.md en cada directorio para conocer las pautas de cada uno para este TP.

NOTA: El alumno puede y debe borrar de este archivo todo lo que considere necesario, por ejemplo las aclaraciones del docente y esta misma nota.

Obligatorios para el TP Final

doc/propuesta/README.md (con textos y links, formato markdown, a imágenes que deben estar en el mismo repo. Las imágenes son las que se piden en las pautas de TP).

info/\*.pdf (Se piden solo las hojas de datos de los componentes relevantes como circuitos integrados, conectores particulares, módulos, etc. No es necesario poner hojas de pasivos, discretos comunes, conectores estándar.)

pcb/\* (Acá va el proyecto KiCad, modelos 3D, bibliotecas particulares y archivos generados como BOM, gerbers, etc.). EVITE subir al git archivos temporales de KiCad. Se recomienda usar un .gitignore adecuado.

El alumnos es libre de agregar otras cosas, pero siempre tenga en cuenta que el repositorio es público. Evitar colocar información personal o documentación confidencial.

