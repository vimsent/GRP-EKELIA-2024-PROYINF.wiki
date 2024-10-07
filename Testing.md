Se han desarrollado pruebas unitarias para dos endpoints de la API utilizando el framework unittest. A continuación, se presenta el detalle de los endpoints seleccionados y los casos de prueba implementados.

Endpoints Seleccionados
Endpoint 1: /upload (Subida de archivos ZIP)

Descripción: Este endpoint permite al usuario subir archivos ZIP que contienen imágenes DICOM para ser cargadas en la interfaz.
Casos de Prueba:
Prueba 1: Subida de un archivo ZIP válido.
Input: Un archivo ZIP que contiene imágenes DICOM válidas.
Salida Esperada: Código de respuesta 200 OK y confirmación de que las imágenes fueron cargadas.
Prueba 2: Subida de un archivo no válido.
Input: Un archivo que no es ZIP o no contiene imágenes DICOM válidas.
Salida Esperada: Código de respuesta 400 Bad Request y mensaje de error.