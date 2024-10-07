Se han desarrollado pruebas unitarias para dos endpoints de la API utilizando el framework unittest. A continuación, se presenta el detalle de los endpoints seleccionados y los casos de prueba implementados.

## [Endpoint 1: /upload (Subida de archivos ZIP)](https://github.com/vimsent/GRP-EKELIA-2024-PROYINF/tree/main/test)

- **Descripción:** Este endpoint permite al usuario subir archivos ZIP que contienen imágenes DICOM para ser cargadas en la interfaz.

- **Casos de Prueba:**
 - 1. Prueba 1: Subida de un archivo ZIP válido.
      - Input: Un archivo ZIP que contiene imágenes DICOM válidas.
      - Salida Esperada: Código de respuesta 200 OK y confirmación de que las imágenes fueron cargadas.
- 2. Prueba 2: Subida de un archivo no válido.
      - Input: Un archivo que no es ZIP o no contiene imágenes DICOM válidas.
      - Salida Esperada: Código de respuesta 400 Bad Request y mensaje de error.


## Diseño de Pruebas
Cada caso de prueba ha sido diseñado utilizando clases de equivalencia y valores frontera. A continuación, se presentan los detalles de cada prueba:

- **Prueba 1:** Subida de un archivo ZIP válido
    - Input: Archivo images.zip (contiene imágenes DICOM válidas).
    - Salida Esperada: Código de respuesta 200 OK, mensaje de éxito.

- **Prueba 2:** Subida de un archivo no válido
    - Input: Archivo not_a_zip.txt (no es un archivo ZIP).
    - Salida Esperada: Código de respuesta 400 Bad Request, mensaje de error.