## Propuesta

En este directorio debe ir OBLIGATORIAMENTE la información que se presentó al momento de acordar la propuesta de TP con el docente. Es decir:

* Fotos e imágenes de las placas de ambos lados si es una réplica.
* Fotos e imágenes de los prototipos cableados o pruebas si es un trabajo de tesis.
* Urls o info de origen.
* Circuito esquemático de referencia (si es una réplica) o borrador si es un trabajo de tesis.
* Resumen de la función u objetivo del circuito si es un trabajo de tesis.
* Cualquier otra nota que se haya usado para definir el TP en el formulario de propuesta.



La propuesta de trabajo es una tarjeta de evaluación de microcontrolador STM32F2103



La idea original se encuentra en el repositorio STM32 Development board en https://github.com/devnithw/stm32-devboard



La función principal es contar con una tarjeta que provea acceso a los puertos del microcontrolador, el autor en el repositorio Devnithw lo limita al USUART

y el I2C, en mi caso propongo contar con acceso a todo el Port B y Port A (además del USUART y el I2C) mediante puentes (jumpers) con los que se podrá configurar

la tarjeta de desarrollo.

Por lo tanto el proyecto es una replica modificada con mis necesidades de uso.

Las imágenes de la propuesta de proyecto son:


![image alt](https://github.com/javierPortugal/DCI-TP-INTEGRADOR/blob/69dabfeed35cc9b2b5bc4e4ea8f67cc424bcd9fc/pcb_img.png)

![image alt](https://github.com/javierPortugal/DCI-TP-INTEGRADOR/blob/3bc8b18ba27768cb8dcd5e812d9a9ca8b8106ff8/doc/propuesta/sch_img.png)

![image alt](https://github.com/javierPortugal/DCI-TP-INTEGRADOR/blob/3bc8b18ba27768cb8dcd5e812d9a9ca8b8106ff8/stm32DevBoarF103.png)