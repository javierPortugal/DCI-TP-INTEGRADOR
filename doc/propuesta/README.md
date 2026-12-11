## Propuesta 13





La propuesta de trabajo es una tarjeta de evaluación de microcontrolador STM32F2103



La idea original se encuentra en el repositorio STM32 Development board en https://github.com/devnithw/stm32-devboard



La función principal es contar con una tarjeta que provea acceso a los puertos del microcontrolador, el autor en el repositorio Devnithw lo limita al USUART

y el I2C, en mi caso propongo contar con acceso a todo el Port B y Port A (además del USUART y el I2C) mediante puentes (jumpers) con los que se podrá configurar

la tarjeta de desarrollo.

Por lo tanto el proyecto es una replica modificada con mis necesidades de uso.

Los acuerdos con el profesor son los siguientes indicados en la plantilla de trabajo de Excel.

"Se pre-aprueba la propuesta pero acordando lo siguiente:
* El diseño ya tiene archivos en KiCad, por lo tanto es importante realizar algunos de los agregados planteados (no es necesario aplicar todos). 
* Unificar a 0805 para mejorar manufactura a escala prototipo. 
* Agregar fiduciales.
* Escribir al autor para pedirle que agregue al repo información de la licencia (una que permita replicarlo y trabajar sobre el mismo).
* Deberá agregar en el esquemático a todos lo componentes (menos resitores y capacitores) información de catálogo (por ejemplo Digikey)
* Deberá agregar al repo todas las hojas de datos de los componentes, menos resistores y capacitores, y poner el enlace relativo en un campo del esquemático."

Las imágenes de la idea original de proyecto son:


![image alt](https://github.com/javierPortugal/DCI-TP-INTEGRADOR/blob/69dabfeed35cc9b2b5bc4e4ea8f67cc424bcd9fc/pcb_img.png)

![image alt](https://github.com/javierPortugal/DCI-TP-INTEGRADOR/blob/3bc8b18ba27768cb8dcd5e812d9a9ca8b8106ff8/doc/propuesta/sch_img.png)

![image alt](https://github.com/javierPortugal/DCI-TP-INTEGRADOR/blob/3bc8b18ba27768cb8dcd5e812d9a9ca8b8106ff8/stm32DevBoarF103.png)