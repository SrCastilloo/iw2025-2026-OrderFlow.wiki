# 📌 Introducción

Una vez definido el diagrama de contexto, el siguiente paso en el diseño del sistema es la elaboración del diagrama de contenedores, correspondiente al Nivel 2 del modelo C4.

Este diagrama permite ampliar los límites del sistema y mostrar cómo se estructura internamente a alto nivel, identificando las principales aplicaciones y almacenes de datos que lo componen, así como las relaciones entre ellos.

Es importante destacar que, en el modelo C4, un contenedor no hace referencia a un contenedor Docker, sino a una aplicación o sistema de almacenamiento que se despliega o ejecuta de manera independiente.

# 🧩 Diagrama de Contenedores

El siguiente diagrama representa la arquitectura del sistema OrderFlow a nivel de contenedores:

<img width="1045" height="648" alt="Captura de pantalla 2026-01-02 120242" src="https://github.com/user-attachments/assets/a1190ef1-7ccf-4b86-a13f-b3e43bfb59a2" />


# 📦 Contenedores del Sistema

A continuación, se describen brevemente los contenedores que forman parte del sistema:

### 🌐 Aplicación Web

Aplicación utilizada por los usuarios del sistema para interactuar con la plataforma, permitiendo la gestión de pedidos, mesas y datos personales en función del rol del usuario.

### ⚙️ Backend (Aplicación Servidor)

Aplicación del lado del servidor que implementa la lógica de negocio del sistema y expone una API para la comunicación con la aplicación web. Además, se encarga de comunicarse con la pasarela de pago para el procesamiento de transacciones económicas.

### 🗄️ Base de Datos

Sistema de almacenamiento encargado de persistir la información del sistema, incluyendo usuarios, pedidos, mesas, empleados y datos del negocio.

### 🏦 Pasarela de Pago (Sistema Externo)

Sistema externo que permite procesar pagos electrónicos de forma segura. El backend se comunica con este sistema para autorizar, validar y confirmar los pagos realizados por los clientes.

# 🔗 Relaciones entre los Contenedores

Las relaciones entre los contenedores del sistema son las siguientes:

# 🔗 Relaciones entre los Contenedores

Las relaciones entre los contenedores del sistema son bidireccionales, ya que cada interacción implica un intercambio de datos (petición-respuesta o eventos):

**Aplicación Web ↔️ Backend**  
La aplicación web se comunica con el backend mediante llamadas a la API para enviar acciones de los usuarios y obtener información del sistema. El backend responde con los datos necesarios o con el resultado de las operaciones.

**Backend ↔️ Base de Datos**  
El backend consulta y actualiza la base de datos de forma constante para leer y persistir información relevante del sistema.

**Backend ↔️ Pasarela de Pago**  
El backend se comunica con la pasarela de pago para iniciar, validar y confirmar transacciones. A su vez, la pasarela responde con el resultado del proceso de pago, y puede enviar notificaciones o callbacks para informar del estado de las operaciones.


# 👥 Relación de los Actores con el Sistema

Por motivos de claridad visual, las relaciones entre los actores y los contenedores no se detallan completamente en el diagrama, por lo que se describen a continuación.

## 🧑 Cliente

* Accede al sistema a través de la Aplicación Web
* Crea pedidos de comida
* Consulta el estado de sus pedidos
* Gestiona sus datos personales
* Realiza pagos de pedidos que son procesados mediante la Pasarela de Pago

## 👨‍🍳 Cocinero

* Accede al sistema a través de la Aplicación Web
* Actualiza el estado de preparación de los pedidos
* Gestiona sus datos personales

## 🛵 Repartidor

* Accede al sistema a través de la Aplicación Web
* Se asigna pedidos activos
* Actualiza el estado de entrega
* Gestiona sus datos personales

## 🧾 Recepcionista

* Accede al sistema a través de la Aplicación Web
* Asigna mesas
* Actualiza el estado de las mesas
* Gestiona pedidos
* Gestiona sus datos personales

## 👑 Dueño

* Accede al sistema a través de la Aplicación Web
* Gestiona empleados
* Administra los datos de la empresa
* Consulta estadísticas del negocio
* Consulta información de otros dueños y empleados
* Gestiona sus datos personales

# 📎 Notas Importantes

* Todos los actores interactúan con el sistema exclusivamente a través de la Aplicación Web.
* El Backend no es accedido directamente por los usuarios, ya que su función es centralizar la lógica de negocio.
* La Base de Datos solo es accesible por el backend y no interactúa directamente con los usuarios.
* La Pasarela de Pago es un sistema externo que se comunica únicamente con el backend, no con los usuarios finales directamente.

# 🔜 Siguientes Pasos

Este diagrama de contenedores sirve como base para la elaboración de niveles más detallLas relaciones entre los contenedores del sistema son las siguientes:

# 🔗 Relaciones entre los Contenedores

Las relaciones entre los contenedores del sistema son bidireccionales, ya que cada interacción implica un intercambio de datos (petición-respuesta o eventos):

**Aplicación Web ↔️ Backend**  
La aplicación web se comunica con el backend mediante llamadas a la API para enviar acciones de los usuarios y obtener información del sistema. El backend responde con los datos necesarios o con el resultado de las operaciones.

**Backend ↔️ Base de Datos**  
El backend consulta y actualiza la base de datos de forma constante para leer y persistir información relevante del sistema.

**Backend ↔️ Pasarela de Pago**  
El backend se comunica con la pasarela de pago para iniciar, validar y confirmar transacciones. A su vez, la pasarela responde con el resultado del proceso de pago, y puede enviar notificaciones o callbacks para informar del estado de las operaciones.


# 👥 Relación de los Actores con el Sistema

Por motivos de claridad visual, las relaciones entre los actores y los contenedores no se detallan completamente en el diagrama, por lo que se describen a continuación.

## 🧑 Cliente

* Accede al sistema a través de la Aplicación Web
* Crea pedidos de comida
* Consulta el estado de sus pedidos
* Gestiona sus datos personales
* Realiza pagos de pedidos que son procesados mediante la Pasarela de Pago

## 👨‍🍳 Cocinero

* Accede al sistema a través de la Aplicación Web
* Actualiza el estado de preparación de los pedidos
* Gestiona sus datos personales

## 🛵 Repartidor

* Accede al sistema a través de la Aplicación Web
* Se asigna pedidos activos
* Actualiza el estado de entrega
* Gestiona sus datos personales

## 🧾 Recepcionista

* Accede al sistema a través de la Aplicación Web
* Asigna mesas
* Actualiza el estado de las mesas
* Gestiona pedidos
* Gestiona sus datos personales

## 👑 Dueño

* Accede al sistema a través de la Aplicación Web
* Gestiona empleados
* Administra los datos de la empresa
* Consulta estadísticas del negocio
* Consulta información de otros dueños y empleados
* Gestiona sus datos personales

# 📎 Notas Importantes

* Todos los actores interactúan con el sistema exclusivamente a través de la Aplicación Web.
* El Backend no es accedido directamente por los usuarios, ya que su función es centralizar la lógica de negocio.
* La Base de Datos solo es accesible por el backend y no interactúa directamente con los usuarios.
* La Pasarela de Pago es un sistema externo que se comunica únicamente con el backend, no con los usuarios finales directamente.

# 🔜 Siguientes Pasos

Este diagrama de contenedores sirve como base para la elaboración de niveles más detallados del modelo C4, en los que se podrá profundizar en los componentes internos del backend y en la organización interna de la aplicación.
ados del modelo C4, en los que se podrá profundizar en los componentes internos del backend y en la organización interna de la aplicación.
