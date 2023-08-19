![](https://ticsw.github.io/mt1_practicas_guias_proyecto/assets/images/banner.png)

# Diagrama de clases

![EnForma](https://github.com/lfdiazv1/EnForma/assets/142317142/d5437b66-b62e-4902-a7b4-1c2f5b56a07b)

# Glosario de términos

| Concepto | Descripción | Observaciones |
|---|---|---|
| En Forma | Nombre de la aplicación. | |
| Entrenador | Persona responsable de entrenar a otras personas. | |
| Persona | Individuo que recibe entrenamiento y cuyos datos son gestionados por la aplicación. | Contiene información personal, medidas y entrenamientos. |
| Medidas | Valores en centímetros que representan diferentes partes del cuerpo de una persona. | Forma parte de la clase Persona. |
| Entrenamiento | Registro de un ejercicio realizado por una persona en una fecha específica. | Está vinculado a una Persona y a un Ejercicio. |
| Ejercicio | Actividad física que se realiza como parte del entrenamiento. | Contiene detalles como nombre, descripción y calorías por repetición. Puede estar vinculado a varios Entrenamientos. |
| Tiempo | Representación del tiempo que toma realizar un ejercicio en horas, minutos y segundos. | Puede estar compuesto por las tres unidades (horas, minutos, segundos). |
| Ejercicio Realizado | Registro de un ejercicio específico realizado por una persona, incluyendo detalles como repeticiones y tiempo. | Está relacionado con un Entrenamiento y un Ejercicio. |
| Fecha | Valor que indica la fecha en la que se realizó un entrenamiento o se dejó de entrenar a una persona. | Puede estar relacionada con Entrenamientos y con el fin del entrenamiento de una Persona. |
| IMC (Índice de Masa Corporal) | Medida que evalúa la relación entre el peso y la altura de una persona. | |
| Calorías Por Repetición | Cantidad aproximada de calorías quemadas por cada repetición de un ejercicio. | |
| YouTube | Plataforma de videos en línea donde se pueden compartir y ver videos. | |
| Entrenador - Persona |  El Entrenador puede gestionar múltiples Personas a través de su relación de composición.| 
| Persona - Entrenamiento |  Una Persona puede tener varios Entrenamientos, lo que crea una relación de composición.| 
| Persona - Medidas |  Las Medidas son un grupo de atributos dentro de la clase Persona.| 
| Entrenamiento - Ejercicio |  Un Entrenamiento está vinculado a un Ejercicio específico, creando una relación de asociación.| 
| Ejercicio - Ejercicio Realizado |  Varios Ejercicios Realizados están relacionados con un mismo Ejercicio, estableciendo una relación de asociación.| 
| Ejercicio Realizado - Entrenamiento |  Cada Ejercicio Realizado está asociado con un Entrenamiento específico.| 
| Fecha - Entrenamiento y Fin de Entrenamiento |  Tanto las fechas de Entrenamiento como las de Fin de Entrenamiento están relacionadas con otras clases para rastrear cuándo ocurrieron estos eventos. |