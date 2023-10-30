# Etapa 2. Automatización de analítica de textos

## Objetivos
- Automatizar un proceso replicable para aplicar la metodología de analítica de textos en la construcción de modelos analíticos.
- Desarrollar una aplicación que utilice un modelo analítico basado en aprendizaje automático y sea de interés para una organización, empresa o institución y en particular para un rol existente en alguna de ellas.
- Interactuar con un grupo interdisciplinario para validar y mejorar la calidad de la solución analítica planteada y del producto de software construido.

## Contexto
El desarrollo de soluciones analíticas basadas en modelos analíticos para una organización incluye la participación de diferentes roles. En particular, en ese proceso de desarrollo, haremos énfasis en los roles del científico de datos, ingeniero de datos e ingeniero de software.

El científico de datos tiene la responsabilidad de seguir un proceso replicable y de calidad, para entender los datos, prepararlos, construir el modelo analítico y evaluarlo, tanto a nivel cuantitativo como cualitativo. Este proceso fue realizado en gran medida en la etapa 1 de este proyecto. Por su parte, el ingeniero de datos tiene la responsabilidad de tomar el resultado entregado por el científico de datos, completarlo incluyendo elementos como pruebas, organización de código, validación de atributos de calidad (e.g., eficiencia), además de persistir el modelo generado en un repositorio específico para este fin. Adicionalmente, deben extender el código para incluir el registro o log, que permita en caso de falla, revisar las entradas al modelo, los datos utilizados para el entrenamiento y prueba del modelo y el resultado de la preparación. Finalmente, el ingeniero de software toma ese resultado como entrada de la aplicación web o móvil que debe diseñar y construir, la cual es utilizada por el usuario final para ingresar su solicitud al modelo, interactuar con el resultado y apoyar sus acciones o decisiones. Esta etapa 2 del proyecto se centra en este proceso de desarrollo de la solución analítica.

## Descripción de la entrega

A continuación, listan cada uno de los entregables.

### Documento
Lo podemos encontrar en el repositorio dentro de la carpeta de Etapa 2.

Link: https://github.com/ChusitooXDuwu/Agenda2030-G5/blob/main/Etapa%202/Agenda%202023%20Etapa%202.pdf

### Video
A continuación encontramos el link del video 

Link: https://youtu.be/opYHMpAcVi8

### Aplicación
Para correr el back ir a `Etapa 2/back` y correr el siguiente comando: 
*  `unicorn main:app --reload` este comando ejecuta el back desarrollado con el framework de FastAPI

Para correr el front ir a `Etapa 2/front` y correr los siguientes comandos:
* `npm install` este comando instala las dependencias necesarias para porder ejecutar la aplicación
* `npm start` este comando ejecuta la aplicación desarrollada con el framework de React
