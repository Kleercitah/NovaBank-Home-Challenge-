# NovaBank — Home Challenge 🏦
**LevelUp Code Bootcamp · Misión 13 · M4L1**

##  Detalles de la Entrega

* **Estudiante:** [Kleersita]

###  ¿Qué fue lo más difícil de implementar?
lo mas desafiante fue la manipulación del DOM al actualizar el historial de transacciones. Al principio, limpiar el contenedor con `innerHTML = ""` borraba accidentalmente el elemento del "estado vacio" (`#empty-state`), lo que provocaba un error de JavaScript (*"Cannot read properties of null"*) al intentar registrar una segunda transacción. Lo solucione cambiando la lógica para seleccionar unicamente las tarjetas de transacción existentes usando `querySelectorAll('.transaction-card')` y borrándolas con `.remove()`, protegiendo así la estructura original del HTML.

