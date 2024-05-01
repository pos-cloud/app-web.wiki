# Tienda nube


Iniciar session en https://partners.tiendanube.com/

E-mail: androettofranco@gmail.com
Contraseña: nuveFA2703!

Nos vamos en el menú aplicaciones luego crear aplicación y le ponemos para tus clientes de todas maneras despues de puede editar pero deberia quedar asi 

![image](https://github.com/pos-cloud/system/assets/13305254/a7acefb7-f2d5-4fa7-86d4-0ffef779a4b4)

Despues necesitamos habilitar los permisos y para eso vamos a la aplicacion y luego editar datos 

![image](https://github.com/pos-cloud/system/assets/13305254/378c34d3-1bb4-4d04-a9ca-2baa7f0a6cb7)

Necesitamos agregar la URL de la tienda del cliente 

![image](https://github.com/pos-cloud/system/assets/13305254/dfed1e63-3090-4fdb-982d-a1e7e38a743d)


Luego integrar la aplicacion 

![image](https://github.com/pos-cloud/system/assets/13305254/8fa0b01b-eddb-411e-aec0-22cfbfbeb7ed)


Y luego el permiso necesario es editar ordenes 

![image](https://github.com/pos-cloud/system/assets/13305254/622c5bba-1d1e-4cd5-b59c-bafccc871b86)

Luego necesitamos la privacidad por ahora le ponemos cualquier cosa 

![image](https://github.com/pos-cloud/system/assets/13305254/8deeecbb-49d5-4abc-b5ba-f34b32d31be4)



Necesitamos conectar la API y generar el token para eso en la misma aplicacion conectamos con la API para eso necesitamos obtener una URL que es la URL del cliente + el link de instalación 


![image](https://github.com/pos-cloud/system/assets/13305254/8177efda-9915-4605-a555-a4abc8bcaac1)

En este caso la url quedaria

https://quierosersanto2.mitiendanube.com/admin/apps/10233/authorize/

Luego aceptamos y empezamos a usar y nos va a dar esto 

![image](https://github.com/pos-cloud/system/assets/13305254/1efd5776-1934-4072-b8d3-07fb0b9f2fe9)

copiamos el CURL y generamos el token copiando el CURL esperamos y unos segundos y deberiamos ver esto 

![image](https://github.com/pos-cloud/system/assets/13305254/31d21a8c-07db-4b6d-ad71-1d891f757a0f)

Y por ultimo verificamos en el cliente que este instalada 

![image](https://github.com/pos-cloud/system/assets/13305254/291f57ad-5899-4e77-b25c-f19fb49cb79b)



En el sistema tenemos que guardar esta info en configuracion -> generales al final de todo con los datos obtenidos anteriormente 

![image](https://github.com/pos-cloud/system/assets/13305254/5be23e8b-4ab2-40ae-91b9-e70d7052ff7b)

Ademas debemos configurar en el sistema
+ metodo de pago
+ metodo de entrega
+ tipo de transacción (asignar cliente default, consumidor final)


Necesitamos crear los webhook para eso vamos al postman y en la carpeta tienda nube.
Primero cargamos las credenciales tanto token como appId y luego hacemos los post necesarios 

`
{
   "event": "order/created",
   "url": "https://api-tiendanube.poscloud.ar/orders/post-webhook"
}
`

`
{
   "event": "order/updated",
   "url": "https://api-tiendanube.poscloud.ar/orders/post-webhook"
}
`

# Componentes 

Organización de componentes 

Cada modelo va a tener una carpeta y dentro de la misma tenemos la siguiente estructura 

model 

/ crud

/ list

/ actions

.model.ts

.service.ts

.module

.interface.ts

point

Listado de pendientes que tiene la acción crear una transacción.

reports

Todos aquellos informes específicos 

create-transaction
menu