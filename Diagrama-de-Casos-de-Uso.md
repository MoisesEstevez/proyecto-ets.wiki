Este es el diagrama de casos de uso sobre nuestra aplicación, en ella se encuentra una descripción de las posible acciones de los usuarios dentro de la aplicación 

![](https://github.com/MoisesEstevez/proyecto-ets/blob/main/img/Diagramarestaurante.png)

# Especificación de Actores

En el presente documento se realiza la especificación de los diferentes actores que intervienen en la solución propuesta.

## Cliente

| Actor | Cliente |
| --- | --- |
| Descripción | Cliente de la aplicación |
| Características |  |
| Relaciones |  |
| Referencias | Registrarse, Inicias Sesion, Editar perfil, Realizar pedido, Pagar online(Tarjeta de crédito, Bizum, Paypal), Pagar en restaurante |
| Notas |  |
| Autor | Pablo Rodríguez de la Sierra García |
| Fecha | 26/04/2022 |

## Camarero

| Actor | Camarero |
| --- | --- |
| Descripción | Encargado de realizar las comandas en el restaurante |
| Características |  |
| Relaciones |  |
| Referencias | Iniciar Sesion, Realizar pedido |
| Notas |  |
| Autor | Pablo Rodríguez de la Sierra García |
| Fecha | 26/04/2022 |

## Cocinero

| Actor | Cocinero |
| --- | --- |
| Descripción | Encargado de cocinar y recibir los pedidos |
| Características |  |
| Relaciones |  |
| Referencias | Recibir pedido |
| Notas |  |
| Autor | Pablo Rodríguez de la Sierra García |
| Fecha | 26/04/2022 |

## Administrador

| Actor | Administrador |
| --- | --- |
| Descripción | Administrador encargado de gestionar a los usuarios |
| Características |  |
| Relaciones |  |
| Referencias | Gestionar usuarios, Dar de alta, Dar de baja |
| Notas |  |
| Autor | Pablo Rodríguez de la Sierra García |
| Fecha | 26/04/2022 |

# Especificación de Casos de Usos

## Registrarse

| Caso de Uso CU | Registrarse |
| --- | --- |
| Actor | Cliente |
| Descripción | El cliente se podrá registrar en la aplicación |
| Flujo básico | El cliente se registra teniendo en cuenta de que no lo esté ya |
| Pre-condiciones | No estar registrado |
| Post-condiciones |  |
| Requerimientos |No estar registrado |
| Notas |  |
| Autor | Pablo Rodríguez de la Sierra García |
| Fecha | 26/04/2022 |

## Iniciar Sesion

| Caso de Uso CU | Iniciar Sesion |
| --- | --- |
| Actor | Cliente |
| Descripción | El cliente podrá iniciar sesión en la aplicación |
| Flujo básico | Tras haberse registrado anteriormente iniciará sesión en la aplicación |
| Pre-condiciones | Estar registrado |
| Post-condiciones |  |
| Requerimientos | Estar registrado |
| Notas |  |
| Autor | Pablo Rodríguez de la Sierra García |
| Fecha | 26/04/2022 |

## Editar perfil

| Caso de Uso CU | Editar perfil |
| --- | --- |
| Actor | Cliente |
| Descripción | El cliente podrá realizar cambios en los datos del perfil del usuario |
| Flujo básico | Tras haber iniciado sesión el cliente puede realizar cambios en los datos de su perfil|
| Pre-condiciones | Haber iniciado sesión |
| Post-condiciones |  |
| Requerimientos | Haber iniciado sesión |
| Notas |  |
| Autor | Pablo Rodríguez de la Sierra García |
| Fecha | 26/04/2022 |

## Realizar pedido

| Caso de Uso CU | Realizar pedido |
| --- | --- |
| Actor | Cliente |
| Descripción | Los cliente pueden realizar un pedido en el restaurante que el cliente quiera |
| Flujo básico | El cliente tras haber iniciado sesión puede realizar un pedido y luego deberá pagarlo |
| Pre-condiciones | Haber iniciado sesión |
| Post-condiciones | Realizar pago |
| Requerimientos | Haber iniciado sesión |
| Notas |  |
| Autor | Pablo Rodríguez de la Sierra García |
| Fecha | 26/04/2022 |

## Pagar online

| Caso de Uso CU | Pagar online |
| --- | --- |
| Actor | Cliente |
| Descripción | Tras haber realizado el pedido el cliente podrá realizar el pago de manera online |
| Flujo básico | Tras haber realizado el pedido se deberá seleccionar si se desea pagar online o en el restaurante  |
| Pre-condiciones | Haber realizado un pedido |
| Post-condiciones | Seleccionar método de pago  |
| Requerimientos | Haber realizado un pedido y haber iniciado sesión |
| Notas |  |
| Autor | Pablo Rodríguez de la Sierra García |
| Fecha | 26/04/2022 |

## Pagar en restaurante

| Caso de Uso CU | Pagar en restaurante |
| --- | --- |
| Actor | Cliente |
| Descripción | Tras haber realizado el pedido el cliente podrá realizar el pago en el propio restaurante |
| Flujo básico | Tras haber realizado el pedido se deberá seleccionar si se desea pagar online o en el restaurante |
| Pre-condiciones | Haber realizado un pedido |
| Post-condiciones |  |
| Requerimientos | Haber realizado un pedido y haber iniciado sesión |
| Notas |  |
| Autor | Pablo Rodríguez de la Sierra García |
| Fecha | 26/04/2022 |


## Iniciar Sesion

| Caso de Uso CU | Iniciar Sesion |
| --- | --- |
| Actor | Camarero |
| Descripción | El camarero podrá iniciar sesión en la aplicación |
| Flujo básico | Tras haber sido registrado anteriormente iniciará sesión en la aplicación |
| Pre-condiciones | Haber sido registrado |
| Post-condiciones |  |
| Requerimientos | Haber sido registrado |
| Notas |  |
| Autor | Pablo Rodríguez de la Sierra García |
| Fecha | 26/04/2022 |

## Realizar pedido

| Caso de Uso CU | Realizar Pedido |
| --- | --- |
| Actor | Camarero |
| Descripción | El camarero puede tomar una pedido en el restaurante que el cliente quiera |
| Flujo básico | El camarero tras haber iniciado sesión podrá realizar las comandas de sus clientes en el restaurante |
| Pre-condiciones | Haber iniciado sesión |
| Post-condiciones |  |
| Requerimientos | Haber iniciado sesión |
| Notas |  |
| Autor | Pablo Rodríguez de la Sierra García |
| Fecha | 26/04/2022 |

## Gestionar Usuarios

| Caso de Uso CU | Gestionar Usuarios |
| --- | --- |
| Actor | Administrador |
| Descripción | El administrador se encarga de gestionar tanto los usuarios nuevos como los que se quieren dar de baja |
| Flujo básico | El administrador registrará a los empleados del restaurante o les dará de baja |
| Pre-condiciones |  |
| Post-condiciones |  |
| Requerimientos |  |
| Notas |  |
| Autor | Pablo Rodríguez de la Sierra García |
| Fecha | 26/04/2022 |

## Dar de baja

| Caso de Uso CU | Dar de baja |
| --- | --- |
| Actor | Administrador |
| Descripción | Dará de baja a los usuarios |
| Flujo básico | Dará de baja a los usuarios |
| Pre-condiciones | El usuario deberá de haber estado registrado |
| Post-condiciones |  |
| Requerimientos | El usuario deberá de haber estado registrado |
| Notas | |
| Autor | Pablo Rodríguez de la Sierra García |
| Fecha | 26/04/2022 |


## Dar de alta

| Caso de Uso CU | Dar de alta |
| --- | --- |
| Actor | Administrador |
| Descripción | Dará de alta a los usuarios |
| Flujo básico | Dará de alta a los usuarios |
| Pre-condiciones |  |
| Post-condiciones |  |
| Requerimientos |  |
| Notas | |
| Autor | Pablo Rodríguez de la Sierra García |
| Fecha | 26/04/2022 |


## Recibir pedido

| Caso de Uso CU | Recibir pedido |
| --- | --- |
| Actor | Cocinero |
| Descripción | El cocinero recibirá las comandas tanto de los camareros como de los clientes vía online |
| Flujo básico | El cocinero recibirá las comandas |
| Pre-condiciones |  |
| Post-condiciones |  |
| Requerimientos |  |
| Notas | |
| Autor | Pablo Rodríguez de la Sierra García |
| Fecha | 26/04/2022 |







