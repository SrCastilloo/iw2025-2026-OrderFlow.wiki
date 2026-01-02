

# 📌 Introducción

En esta sección se describe la **arquitectura física del sistema OrderFlow**, mostrando cómo se **despliegan y ejecutan físicamente** los distintos elementos del sistema, así como la forma en que se comunican entre sí.

Este diagrama representa una **propuesta de despliegue académico simple en AWS**, alineada con la arquitectura lógica descrita previamente mediante los modelos **C4 y UML**.

---

# 🎯 Objetivo del Diagrama

El objetivo del diagrama de arquitectura física es:

* Representar los nodos físicos o lógicos donde se ejecuta el sistema
* Mostrar el despliegue del frontend, backend y base de datos
* Identificar los sistemas externos con los que se integra el sistema
* Facilitar la comprensión del entorno de ejecución del software

---

# ☁️ Entorno de Despliegue

El sistema se despliega en un entorno **AWS**, utilizando una arquitectura **académica simple**, adecuada para un proyecto de carácter formativo.

Las principales características del entorno son:

* Backend desarrollado en Java con Spring Boot
* Base de datos MySQL
* Acceso de los usuarios mediante navegador web
* Integración con una pasarela de pago externa
* Despliegue centralizado para simplificar la gestión

---

# 🧩 Diagrama de Arquitectura Física

El siguiente diagrama representa la arquitectura física del sistema y la distribución de sus elementos en el entorno de despliegue:

<img width="667" height="624" alt="ZPF1Ji9048Rl-nIJNeG3CV5eaD2M9TP0MzaQF70PsWrfBBkuNL1ZU2HFFe8lvjHA58FGNhQJ-UVVB_-q_TAYiUjbmMnk2mckULpdLgPsRH267szbdY9q83APDCD2Fq7BdOesOsTmzTz3FNyKy33XHrLCwKo2unUvL5REL2l4ZLnWfWrCvRpjm2i3IFLofHK9m1aQJJgLaT9T5OILvX_lgjQoxIaYmeacOGH4tuIAP1K04TIra6QJLsXKx6" src="https://github.com/user-attachments/assets/3d8849e0-5ef4-4199-b61e-d867f97dd4c2" />


---

# 💻 Cliente (Navegador Web)

El cliente accede al sistema mediante un **navegador web**, desde el cual se ejecuta la aplicación web (frontend).

Este componente es utilizado por todos los actores del sistema y se encarga de:

* Mostrar la información al usuario
* Recoger las acciones realizadas
* Enviar peticiones al backend mediante HTTP/HTTPS
* Representar las respuestas recibidas

El frontend no contiene lógica de negocio, delegando esta responsabilidad completamente en el backend.

---

# 🌐 Frontend (Aplicación Web)

El frontend se implementa como una **aplicación web**, accesible desde el navegador del cliente.

Sus principales responsabilidades son:

* Actuar como capa de presentación del sistema
* Facilitar la interacción de los usuarios con la plataforma
* Comunicarse exclusivamente con el backend a través de la API

---

# ⚙️ Backend (Servidor de Aplicaciones)

El backend del sistema se implementa como una **aplicación monolítica desarrollada en Java con Spring Boot**, desplegada en una instancia **EC2 de AWS**.

Este componente es el núcleo del sistema y se encarga de:

* Ejecutar la lógica de negocio
* Exponer la API utilizada por el frontend
* Gestionar el acceso a la base de datos MySQL
* Integrarse con la pasarela de pago externa

El backend se ejecuta como un único proceso y centraliza todas las funcionalidades del sistema.

---

# 🗄️ Base de Datos

La base de datos del sistema es una **MySQL**, desplegada en un nodo independiente.

Sus principales funciones son:

* Almacenar de forma persistente la información del sistema
* Proveer acceso a datos únicamente al backend
* Garantizar la integridad y consistencia de la información

Los usuarios y otros sistemas no acceden directamente a la base de datos.

---

# 💳 Pasarela de Pago Externa

La pasarela de pago es un **sistema externo de terceros** encargado de procesar las transacciones económicas del sistema.

Este componente:

* No forma parte del sistema OrderFlow
* Se comunica exclusivamente con el backend
* Devuelve el resultado de las operaciones de pago realizadas

---

# 🔗 Comunicaciones del Sistema

Las comunicaciones entre los distintos elementos de la arquitectura se realizan de la siguiente forma:

* **Frontend → Backend**  
  Comunicación mediante HTTP/HTTPS para el envío de peticiones y recepción de respuestas.

* **Backend → Base de Datos**  
  Comunicación directa para la lectura y escritura de información persistente.

* **Backend → Pasarela de Pago Externa**  
  Comunicación mediante API REST para la gestión de pagos.

---

# 📎 Notas Importantes

* El sistema se despliega como una aplicación monolítica
* Los usuarios no acceden directamente a la base de datos ni a la pasarela de pago
* La arquitectura está diseñada para ser simple, clara y fácilmente escalable
* El diagrama representa una propuesta de despliegue, no necesariamente una infraestructura final de producción
