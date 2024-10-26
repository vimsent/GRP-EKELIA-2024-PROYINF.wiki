Durante los Hitos 2 y 3, desarrollamos y probamos varias HUs clave para nuestro sistema. En base a la evaluación de la arquitectura y a los resultados obtenidos de las pruebas ejecutadas, se realizaron las siguientes iteraciones:

## **Evaluación del código:**

Los resultados de las pruebas del Hito 3 revelaron áreas de mejora en cuanto a la estabilidad del sistema al manejar archivos ZIP grandes con múltiples imágenes DICOM, y la usabilidad del control de navegación entre imágenes. Además, la evaluación de la arquitectura sugirió optimizar la administración de la memoria para evitar ralentizaciones durante la navegación.

## **Modificaciones realizadas:**

- **Optimización de la precarga de imágenes:** Ajustamos la cantidad de imágenes precargadas para encontrar un equilibrio entre el rendimiento y el uso eficiente de la memoria. Esta modificación asegura que el sistema pueda manejar series de imágenes más grandes sin comprometer la velocidad de navegación.
- **Mejoras en la interfaz de usuario:** Se simplificó la barra de progreso para reflejar con mayor precisión la posición actual en la serie de imágenes, y se ajustaron los controles de navegación para facilitar su uso, especialmente en dispositivos con pantallas más pequeñas.
- **Gestión de archivos ZIP:** Se refactorizó el código para mejorar el manejo de archivos ZIP grandes, asegurando que todas las imágenes se carguen correctamente y puedan ser visualizadas de manera secuencial sin retrasos.


Estas modificaciones fueron incorporadas en nuevas versiones de las HUs afectadas, y se registraron en el repositorio con los comentarios correspondientes que explican el trabajo realizado y el tiempo empleado en cada tarea.

## **Rationale de las decisiones:**

La optimización de la precarga fue crucial para mejorar la experiencia del usuario, dado que la navegación entre imágenes es una de las funcionalidades más importantes de la aplicación.
Las mejoras en la interfaz de usuario responden a feedback directo de las pruebas del Hito 3, donde se observó que algunos usuarios tenían dificultades para entender el progreso en la serie de imágenes.
La refactorización del manejo de archivos ZIP se hizo para asegurar que la plataforma sea capaz de manejar grandes volúmenes de imágenes de manera eficiente, sin afectar el rendimiento general del sistema.
Conclusión
El trabajo realizado en este Hito nos permitió no solo mejorar la arquitectura de nuestro sistema para satisfacer mejor los concerns del cliente, sino también iterar y refinar las HUs desarrolladas previamente, incorporando feedback de pruebas reales y asegurando que el sistema sea escalable, usable y de alto rendimiento.