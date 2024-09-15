## HU001 - Carga de Imágenes DICOM desde ZIP

- **Descripción:** Como usuario, quiero poder cargar un archivo ZIP que contenga múltiples imágenes DICOM, para que pueda ver todas las imágenes de una vez y facilitar la visualización de series de imágenes.
- **Criterios de aceptación:**
 - 1. Dado que el usuario selecciona un archivo ZIP, cuando se sube el archivo, entonces el sistema debe extraer todas las imágenes DICOM y cargarlas en la interfaz.
 - 2. Dado que las imágenes DICOM están cargadas, cuando el usuario navega a través de ellas, entonces deben ser visibles en el visor y poder ser manipuladas.
- **Estimación:** 5 puntos escala de story point.

Justificación: Implementar la funcionalidad para descomprimir archivos ZIP y cargar múltiples imágenes DICOM requiere tanto el manejo de archivos como la integración de estas imágenes en la interfaz. Es moderadamente complejo debido a la necesidad de gestionar la extracción de archivos y la actualización de la vista.

## HU002 - Navegación entre Imágenes DICOM

- **Descripción:** Como usuario, quiero poder navegar entre diferentes imágenes DICOM dentro de una serie, para poder comparar y analizar imágenes fácilmente.
- **Criterios de aceptación:**
 - 1. Dado que el usuario tiene múltiples imágenes DICOM cargadas, cuando navega utilizando las flechas de navegación o un control deslizante, entonces debe cambiar la imagen mostrada en la vista principal.
 - 2. Dado que una imagen está activa, cuando el usuario la selecciona, entonces debe mostrarse en la vista principal y las imágenes anteriores y siguientes deben ser accesibles como miniaturas.
- **Estimación:** 4 puntos escala de story point.

Justificación: La navegación entre imágenes implica desarrollar controles de interfaz y lógica para cambiar las imágenes visibles. Es menos complejo que la carga de múltiples imágenes, pero requiere una implementación fluida y funcional.

## HU003 - Aplicación de Filtros y Herramientas de Medición

- **Descripción:** Como usuario, quiero aplicar filtros y herramientas de medición a las imágenes DICOM, para realizar un análisis más detallado y preciso.
- **Criterios de aceptación:**
 - 1. Dado que una imagen DICOM está cargada, cuando el usuario selecciona un filtro (e.g., ajuste de contraste, negativo), entonces el filtro debe aplicarse a la imagen mostrada.
 - 2. Dado que el usuario activa una herramienta de medición, cuando mide áreas o longitudes en la imagen, entonces las medidas deben ser mostradas y guardadas en la interfaz.
- **Estimación:** 6 puntos escala de story point.

Justificación: Implementar filtros y herramientas de medición implica trabajar con algoritmos de procesamiento de imágenes y ajustar la interfaz para que sea interactiva y precisa. Es relativamente complejo debido a la variedad de filtros y herramientas que se deben implementar.

## HU004 - Visualización de Información de la Cabecera del Archivo DICOM

- **Descripción:** Como cliente, quiero poder visualizar la información de la cabecera del archivo DICOM que he subido, para poder obtener detalles específicos sobre los datos médicos y el origen de las imágenes.
- **Criterios de aceptación:**
 - 1. Dado que el cliente ha subido un archivo DICOM, cuando el cliente selecciona la opción para ver la información de la cabecera, entonces el sistema debe mostrar un panel o ventana con todos los detalles relevantes de la cabecera del archivo.
 - 2. Dado que la información de la cabecera está visible, cuando el cliente navega por los distintos campos, entonces la información debe ser fácilmente legible y organizada en secciones como datos del paciente, datos del estudio, y parámetros de la imagen.
- **Estimación:** 4 puntos escala de story point.
Justificación: La navegación entre imágenes implica desarrollar controles de interfaz y lógica para cambiar las imágenes visibles. Es menos complejo que la carga de múltiples imágenes, pero requiere una implementación fluida y funcional.

## HU005 - Visualización en MPR 2D de Imágenes DICOM

- **Descripción:** Como usuario, quiero poder visualizar imágenes DICOM en un modelo 2D MPR (Multi-Planar Reconstruction), para obtener una vista detallada y específica de las secciones transversales de los datos médicos desde diferentes ángulos.
- **Criterios de aceptación:**
 - 1. Dado que las imágenes DICOM están cargadas, cuando el usuario selecciona la opción de visualización en MPR 2D, entonces el sistema debe generar y mostrar tres vistas transversales (axial, coronal y sagital) de las imágenes.
 - 2. Dado que las vistas en MPR 2D están visibles, cuando el usuario interactúa con ellas, entonces debe poder ajustar el rango de corte, cambiar la posición de las secciones y navegar entre las diferentes vistas para examinar las imágenes desde diferentes ángulos.
- **Estimación:** 7 puntos escala de story point.

Justificación: Implementar la visualización en MPR 2D es bastante complejo. Requiere la integración de un algoritmo para reconstrucción y visualización en múltiples planos (axial, coronal, sagital), así como la implementación de la interfaz para interactuar con estas vistas. La dificultad es alta debido a la necesidad de cálculos precisos y una interfaz interactiva.