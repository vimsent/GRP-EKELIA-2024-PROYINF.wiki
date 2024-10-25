### Evaluación de la Arquitectura

En esta fase, se realizó una evaluación de la arquitectura general de nuestra solución, centrada en tres de los concerns más relevantes de nuestro cliente, que impactan directamente los atributos de calidad del sistema.

##  **Concerns identificados:**
 1. **Rendimiento y capacidad de respuesta:** El cliente necesita que la aplicación cargue y renderice rápidamente grandes volúmenes de imágenes DICOM. Esto afecta decisiones sobre la estrategia de almacenamiento y la precarga de imágenes para evitar retrasos durante la navegación.

 2. **Escalabilidad:** A medida que se incrementa la cantidad de imágenes médicas en la plataforma, el sistema debe escalar eficientemente para manejar mayores volúmenes de datos. Esto impacta la arquitectura en términos de la administración de memoria y el acceso a datos en servidores.

 3. **Usabilidad y experiencia del usuario:** El cliente espera una interfaz que permita a los profesionales de la salud navegar fácilmente entre las imágenes, ajustar parámetros de visualización y manipularlas sin esfuerzo. Esto afecta decisiones sobre la disposición de la interfaz de usuario, los controles de navegación y las interacciones del usuario.

## **Impacto en las decisiones arquitectónicas:**
 1. **Rendimiento:** Se implementó un sistema de precarga de imágenes adyacentes para mejorar la velocidad de navegación, evitando que el usuario experimente retardos cuando cambia entre imágenes.

 2. **Escalabilidad:** Se optó por una arquitectura modular que permita escalar la cantidad de imágenes sin comprometer la estabilidad del sistema. Las imágenes se cargan de manera asíncrona, permitiendo al sistema mantener un rendimiento estable incluso con grandes volúmenes.

 3. **Usabilidad:** Se diseñó una interfaz simple pero potente, con barras de progreso que indican la posición dentro de la serie de imágenes, así como botones y controles deslizantes para una navegación intuitiva.

## - **Análisis de diseño:**

Nuestro diseño aborda de manera efectiva los requisitos derivados de los concerns identificados. Sin embargo, aún pueden existir áreas de mejora, especialmente en la optimización del rendimiento cuando se cargan series de imágenes muy grandes. Un cambio propuesto es ajustar la estrategia de caché para manejar mejor la precarga de imágenes.

## - **Trade-offs y riesgos:**

 1. **Rendimiento vs Uso de Memoria:** La precarga de imágenes mejora la capacidad de respuesta, pero también aumenta el uso de memoria. Existe el riesgo de que el sistema consuma demasiados recursos en dispositivos con memoria limitada, lo que podría ralentizar otras funciones o causar fallos en el sistema.

 2. **Escalabilidad vs Complejidad de la Arquitectura:** Implementar escalabilidad en el sistema requiere una mayor complejidad arquitectónica, lo que puede aumentar el tiempo de desarrollo y el riesgo de introducir errores en futuras actualizaciones.
