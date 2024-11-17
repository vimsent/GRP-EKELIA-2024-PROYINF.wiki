![image](https://github.com/user-attachments/assets/78135ef4-5d0c-4faa-b3c7-07e111351b63)

**Análisis de los Resultados de la Prueba de Carga**

Al observar el gráfico de tiempos de respuesta por iteración se observa que en la primera de estas, el tiempo es mucho más alto en comparación con las siguientes iteraciones. Esto puede deberse a que, al inicio, el servidor necesita "prepararse" para manejar las solicitudes, tal vez porque está haciendo conexiones iniciales, cargando datos en caché, o simplemente está arrancando (lo que llaman cold start).

Después de esta primera petición, los tiempos de respuesta bajan y se estabilizan. Esto es una buena señal porque significa que, bajo condiciones normales, la página es capaz de responder rápida y consistentemente al enfrentarse a una gran cantidad de solicitudes. Básicamente, después de "calentarse", parece que el sistema funciona de manera más eficiente. Además, El tiempo más alto en la primera iteración podría ser un problema si nuestro objetivo es tener tiempos de respuesta bajos en todo momento, incluso en las primeras solicitudes. Podríamos evaluar opciones para mantener el servidor "activo" (como con mecanismos de keep-alive o precargando ciertos recursos). También podría ser útil investigar si hay conexiones a bases de datos o servicios externos que están generando esa latencia inicial y ver cómo optimizarlas.

**Conclusión**

 En general, los resultados muestran que la aplicación funciona bien bajo carga una vez que pasa la etapa inicial. Si la primera respuesta no es un problema crítico para los usuarios, entonces el sistema parece bastante sólido en términos de desempeño. Si sí es un problema, hay margen para hacer ajustes y mejorar esa parte.

Los resultados finales de las pruebas se encuentran en [loadtest](https://github.com/vimsent/GRP-EKELIA-2024-PROYINF/tree/main/loadtests)

