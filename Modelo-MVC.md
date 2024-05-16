# Modelo MVC: 

Para el diseño del software encargado del procesamiento de imágenes médicas, se nos pide seguir el patrón de diseño MVC, el cual se puede plantear de la siguiente manera: 

# Modelo: 

El modelo de nuestro proyecto son los elementos que permiten manipular y gestionar la información almacenada por el software, que correspondería a la base de datos de nuestro sistema. Es por esto que resulta fundamental tener un modelo que sea capaz de tanto acceder como interactuar de forma correcta con el directorio donde se almacenan los datos. 

![modelo](https://github.com/vimsent/GRP-EKELIA-2024-PROYINF/assets/166526948/29e4408e-4fe6-457e-bf33-426fe01d8902)


# Vista: 

Para la vista necesitamos separar todo lo relacionado con la interacción de la base de datos(modelo) y enfocarlo únicamente al servicio de interfaz y atención del usuario. Esto corresponde al desarrollo ‘front end’ de nuestro software. 
![image](https://github.com/vimsent/GRP-EKELIA-2024-PROYINF/assets/166526948/9b72a12e-f183-4f42-a47e-c7ac4390a7ae)

# Controlador: 

Nuestro controlador tendrá que recibir los datos solicitados por el usuario, que fueron enviados desde la vista y entregarlos al modelo para que sean procesados como instrucciones de modificación o gestión de nuestra base de datos. 
![controlador](https://github.com/vimsent/GRP-EKELIA-2024-PROYINF/assets/166526948/1cd0774e-9bde-4b59-8835-83f880301d0f)



# Diagrama de diseño MVC: 

![MVC diagrama](https://github.com/vimsent/GRP-EKELIA-2024-PROYINF/assets/166526948/bf65c45e-b28e-4ea0-a9d1-0e1ac9517a8c)
