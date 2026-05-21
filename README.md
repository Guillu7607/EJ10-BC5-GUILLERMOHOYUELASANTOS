# Resumen
Este proyecto consiste en una aplicación de escritorio básica desarrollada en Java utilizando el framework JavaFX. El objetivo de este ejercicio es consolidar el aprendizaje sobre listas desplegables (ComboBox<String>), gestionando la lectura de sus valores de forma condicional mediante eventos disparados por un botón de confirmación.

## Características
Componente Desplegable Tipado: Utiliza ComboBox<String> para restringir las entradas del menú exclusivamente a cadenas de texto, garantizando la seguridad de tipos en el código.

Control de Nulos Estricto: Evalúa el estado del componente mediante .getValue() != null antes de realizar operaciones con la selección, lo que evita excepciones en tiempo de ejecución si el usuario interactúa con el botón de forma prematura.

Layout Vertical Directo: Acopla el botón, el desplegable y la etiqueta de mensajes en una sola columna ordenada a través del contenedor de distribución VBox.

Interfaz de Respuesta Dinámica: Reutiliza una única etiqueta (Label) para alternar entre mensajes de advertencia del sistema y la confirmación final de la opción escogida.
