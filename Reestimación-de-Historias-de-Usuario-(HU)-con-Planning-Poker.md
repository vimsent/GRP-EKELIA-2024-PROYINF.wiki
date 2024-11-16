Para este Hito, se realizó una reestimación de las Historias de Usuario (HU) usando el método de Planning Poker y estableciendo una nueva escala de puntos de historia (story points) basada en la experiencia acumulada en los Hitos anteriores. La nueva escala utilizada varía de 1 a 11 puntos de historia.

## Nueva Escala de Story Points
 - 1-3 puntos: Tareas simples o pequeñas, con baja complejidad y menor tiempo de implementación.
 - 4-6 puntos: Tareas de complejidad media, que requieren un análisis moderado y trabajo de integración.
 - 7-11 puntos: Tareas complejas, que incluyen desafíos técnicos o una mayor carga de implementación y pruebas.

### Reestimación de Historias de Usuario
## 1. **HU001 - Carga de Imágenes DICOM desde ZIP**

 - **Estimación Original (Hito 2):** 13 horas
 - **Nueva Estimación:** 8 puntos (mayor precisión basada en trabajo realizado en Hito 3)
 - **Justificación del Cambio:** La estimación inicial de 13 horas subestimó la complejidad de la integración de carga de ZIP en la interfaz, lo que demandó tiempo adicional en pruebas. Sin embargo, la tarea resultó ser de mediana dificultad, pues el framework utilizado simplificó la carga. La nueva estimación refleja mejor la carga real de trabajo.

## 2. **HU002 - Navegación entre Imágenes DICOM**

 - **Estimación Original (Hito 2):** 11.5 horas
 - **Nueva Estimación:** 5 puntos
 - **Justificación del Cambio:** La estimación inicial sobrestimó la complejidad de la navegación. En Hito 3, se implementaron componentes de navegación sin mayores contratiempos, y los ajustes realizados fueron menores. La nueva estimación refleja un ajuste a menor complejidad.

## 3. **HU003 - Aplicación de Filtros y Herramientas de Medición**

 - **Estimación Original (Hito 2):** 6 puntos
 - **Nueva Estimación:** 8 puntos
 - **Justificación del Cambio:** La implementación en Hito 4 demostró que los filtros y herramientas de medición requerían cálculos más precisos y ajustes de interfaz para una experiencia de usuario adecuada. Esta complejidad adicional justifica una estimación más alta, acorde a la carga de trabajo adicional.

## 4. **HU004 - Visualización de Información de la Cabecera del Archivo DICOM**

 - **Estimación Original (Hito 2):** 4 puntos
 - **Nueva Estimación:** 3 puntos
 - **Justificación del Cambio:** La tarea se simplificó al utilizar bibliotecas que facilitaron el acceso a la información de cabecera. Con el esfuerzo menor requerido para integrar y visualizar estos datos, se ajustó la estimación a la baja.

## 5. **HU005 - Visualización en MPR 2D de Imágenes DICOM**

 - **Estimación Original (Hito 2):** 7 puntos
 - **Nueva Estimación:** 10 puntos
 - **Justificación del Cambio:** La complejidad de la visualización en MPR 2D fue mayor a la anticipada debido a los cálculos necesarios para reconstrucción en múltiples planos y la carga adicional en la interfaz. La nueva estimación refleja esta alta complejidad y el esfuerzo registrado.


### **Análisis de Precisión de Estimación**
La precisión de las estimaciones iniciales varió, ya que el equipo subestimó o sobreestimó la complejidad de algunas tareas. En particular, HU003 y HU005 demandaron más esfuerzo del anticipado debido a la complejidad técnica y los requisitos de interfaz. Los ajustes realizados a las estimaciones reflejan una mejor comprensión de las tareas y de los recursos necesarios para completarlas. Estos cambios permitirán una planificación más precisa en futuros Hitos, especialmente en tareas de alta complejidad técnica.