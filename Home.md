# Welcome to the tl1_tp3_2023-josepro752 wiki!
## ¿Qué es una wiki?

En GitHub, una wiki es un espacio colaborativo para documentar, organizar y compartir información relacionada con un proyecto. Es similar a una enciclopedia en línea, donde los usuarios pueden crear, editar y eliminar páginas de contenido que describen el proyecto, su uso, su configuración, su historial, entre otros temas relacionados.

La wiki de un proyecto en GitHub está alojada en el mismo repositorio que el código fuente del proyecto y es accesible a través de una pestaña de navegación en la página principal del repositorio. Los colaboradores del proyecto pueden contribuir a la wiki, y los cambios realizados en la wiki están registrados en el historial del repositorio.

## ¿Para que suele usarse?

La wiki de GitHub se utiliza para documentar y colaborar en proyectos de código abierto alojados en GitHub. Es una herramienta de colaboración donde los desarrolladores pueden documentar aspectos importantes de su proyecto, como la arquitectura del software, las directrices de contribución, los problemas comunes y sus soluciones, y cualquier otra información relevante.

La wiki de GitHub también puede ser utilizada para mantener un registro de las decisiones de diseño tomadas durante el desarrollo del proyecto, lo que permite a los desarrolladores y contribuyentes mantenerse actualizados sobre el progreso del proyecto y comprender mejor cómo funciona el código.

En resumen, la wiki de GitHub es una herramienta muy útil para la colaboración y documentación de proyectos de código abierto, lo que puede ayudar a los desarrolladores a mantener un registro claro y organizado de todo lo relacionado con el proyecto.

## ¿Cuál es la diferencia entre memoria dinámica y estática?, ¿Cuáles son las características de cada una? ¿En qué casos se debe usar cada una?

La memoria estática se reserva en tiempo de compilación y permanece fija durante toda la ejecución del programa. La memoria estática se utiliza para almacenar datos que se requieren durante toda la vida útil del programa, como variables globales, constantes y estructuras de datos. Además, la memoria estática se reserva en el "Stack" y se libera cuando las funciones locales terminan de ejecutarse.

Por otro lado, la memoria dinámica se asigna en tiempo de ejecución y se libera cuando ya no se necesita. La asignación de memoria dinámica se realiza mediante el uso de funciones como malloc(), calloc(), realloc() en C/C++. Esta memoria se reserva en el "Heap" y se libera llamando a la funcion free().