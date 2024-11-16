Para este Hito, se implementaron mejoras en las Historias de Usuario basadas en los resultados de la inspección de código y el feedback recibido en hitos anteriores. Las principales correcciones realizadas fueron:

1. **Uso de Optional Chaining:** Se aplicó optional chaining (?.) en accesos a propiedades opcionales, haciendo el código más conciso y seguro.

2. **Corrección de Espaciado:** Se estandarizó el formato del código utilizando herramientas como Prettier y ESLint para asegurar consistencia y legibilidad.

3. **Uso de tabIndex en Elementos Interactivos:** Se retiró tabIndex={0} en <div> a menos que fuera necesario; cuando se requería navegabilidad, se optó por elementos interactivos como botones, mejorando la accesibilidad.

4. **Refactorización General:** Se modularizaron funciones de manejo de eventos y actualización de viewport, haciéndolas más reutilizables y fáciles de mantener.



Estas mejoras fueron implementadas en el repositorio y validadas a través de pruebas(documentadas en [inspections](https://github.com/vimsent/GRP-EKELIA-2024-PROYINF/tree/main/inspections)) para asegurar cumplimiento con los estándares de calidad.