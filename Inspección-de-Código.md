La inspección de código se llevó a cabo utilizando Sonarcloud, identificando dos issues de calidad en el proyecto. A continuación se detallan los resultados, severidades y recomendaciones para mejorar el código.

### Issues Detectados
 ## **Intentionality**
 - **Descripción:** Sonarqube sugiere utilizar una expresión de cadena opcional (optional chaining) en lugar de la estructura actual, que es menos concisa y legible. Este cambio mejora la claridad del código al reducir la cantidad de verificaciones.
 - **Etiquetas:** Ninguna.
 - **Tipo de Issue:** Code Smell
 - **Impacto en Mantenibilidad:** Menor
 - **Esfuerzo Estimado para Resolver:** 5 minutos
 - **Prioridad:** Baja
 - **Recomendación:** Este issue será abordado en la próxima iteración para mejorar la claridad y mantenibilidad del código, adoptando la sugerencia de la expresión de cadena opcional para simplificar la lógica. 

 ## **Consistency**

 - **Descripción:** El atributo tabIndex debería declararse solo en elementos interactivos, ya que su uso en elementos no interactivos puede causar problemas de accesibilidad y no es una buena práctica.
 - **Etiquetas:** accessibility, react
 - **Tipo de Issue:** Code Smell
 - **Impacto en Mantenibilidad y Confiabilidad:** Menor
 - **Esfuerzo Estimado para Resolver:** 5 minutos
 - **Prioridad:** Baja
 - **Recomendación:** Este issue se considera importante en términos de accesibilidad y será corregido para asegurar que tabIndex solo esté presente en elementos interactivos, mejorando la accesibilidad del proyecto.

### **Documentación y Recomendaciones:**
Los resultados de esta inspección, junto con capturas de pantalla de cada issue, se han guardado en la carpeta especial del repositorio denominada [inspections]{https://github.com/vimsent/GRP-EKELIA-2024-PROYINF/tree/main/inspections}. Además, se incluirán los cambios recomendados en la próxima versión de código para mejorar la mantenibilidad y accesibilidad, siguiendo las recomendaciones de Sonarqube.