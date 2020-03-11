Qué es patrón de arquitectura y MVC (Model view controller)?

Los patrones de diseño son aplicados en la fase de diseño, pero antes de eso se hace un patrón de arquitectura, esto lo hacen los arquitectos de software, los arquitectos definen los componentes del sistema. la arquitectura está a un nivel más alto  que el diseño, así que los patrones de diseño no están considerados en esta fase.

Model View Controller (MVC):

Divide el programa en tres partes.

Controller: Envía comandos al model para para actualizar el estado del model, también envía comandos al view para actualizar la representación del model, contiene la lógica principal de la aplicación y la corriente de la interacción del usuario.

Model: Es el que almacena toda la información que es recibida por el controller y displayed en el view, cuando un cambio en los datos ocurre el controller actualiza el model.

View: El view pide la información del model que va a utilizar para poder mostrarle las salidas del programa al usuario

Abstract Data Types (ADTs)
Las clases nos permiten esconder los detalles de la app, hacer operaciones con ADTs es como llamar metodos de clases, es como una interfaz de clase con ciertas características.
Operaciones: opción del diseño del programador, cuidar no exponer los detalles de la implementación.

Arrays: son objetos con un tamaño limitado, no existe una palabra reservada para declarar arreglos.