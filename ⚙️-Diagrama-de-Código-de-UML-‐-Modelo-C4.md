# 📌 Introducción

En esta sección se documentan los **diagramas UML de código** del backend del sistema **OrderFlow**.  
Estos diagramas complementan el modelo C4 y permiten describir con mayor detalle la **estructura interna de cada componente**, mostrando las clases principales, sus responsabilidades y relaciones.

Los diagramas UML se han elaborado siguiendo un **enfoque académico estándar**, manteniendo un nivel de detalle adecuado y coherente con la arquitectura monolítica del backend.

---

# 🧩 Criterios Generales de los Diagramas UML

* Cada diagrama UML corresponde a **un componente definido en el diagrama de componentes C4**
* No se representan detalles de implementación técnica (frameworks, anotaciones, SQL, etc.)
* Los atributos se describen de forma genérica como *Atributos de EntidadX*
* No se incluyen DTOs, clases de configuración ni clases de prueba
* Los diagramas están orientados a facilitar la comprensión del diseño del sistema

---

## 👤 UML – Usuarios y Sesión

Este diagrama representa el componente responsable de la **gestión de usuarios, roles y sesiones** del sistema.

Se incluyen:
* Entidades de usuario (Cliente, Empleado, Dueño)
* Gestión de roles mediante la entidad Tipo_Empleado
* Servicios de autenticación y modificación de datos
* Repositorios asociados a los usuarios

<img width="1504" height="397" alt="usuarios_sesion" src="https://github.com/user-attachments/assets/8e1e8cc8-adc4-413b-8481-1469327396c2" />


---

## 🍴 UML – Gestión de Mesas

Este diagrama describe la estructura del componente encargado de la **gestión de mesas del establecimiento**.

Se incluyen:
* La entidad Mesa
* El estado de la mesa mediante el enumerado EstadoMesa
* El servicio encargado de asignar y actualizar mesas
* El repositorio correspondiente

<img width="365" height="478" alt="mesa" src="https://github.com/user-attachments/assets/d59e3fcf-83a9-4d10-8a29-497fed38df18" />


---

## 📦 UML – Gestión de Pedidos

Este diagrama modela el componente encargado de la **creación y seguimiento de los pedidos** del sistema.

Se incluyen:
* La entidad Pedido
* La entidad Detalle_Pedido
* El estado del pedido mediante el enumerado PedidoEstado
* El servicio de gestión de pedidos
* Los repositorios asociados

<img width="967" height="511" alt="pedidos" src="https://github.com/user-attachments/assets/beb215cd-8e4a-4910-9f23-d05172cac123" />


---

## 🏢 UML – Empresa

Este diagrama representa el componente responsable de la **gestión de la información del negocio y su propietario**.

Se incluyen:
* La entidad Empresa
* La entidad Dueño
* Servicios de consulta y modificación de datos
* Repositorios asociados

<img width="596" height="413" alt="empresa" src="https://github.com/user-attachments/assets/3706f78d-c3cc-47cd-9a0b-fab74cb1ce9a" />


---

## 🛒 UML – Carrito y Checkout

Este diagrama describe el componente encargado de la **gestión del carrito de compra** y del **proceso de checkout**.

Se incluyen:
* La entidad Carrito
* La entidad LineaCarrito
* Servicios de gestión del carrito
* Servicio de checkout
* Dependencias con los componentes de Pedidos y Pagos

<img width="1145" height="429" alt="carrito" src="https://github.com/user-attachments/assets/7dd498ec-9703-4025-a8cb-aa17cab29f3f" />


---

## 💳 UML – Pagos

Este diagrama modela el componente encargado del **procesamiento de pagos** y su integración con sistemas externos.

Se incluyen:
* El servicio de pagos
* La abstracción PaymentProvider
* Implementaciones concretas de proveedores de pago
* Objetos de solicitud y resultado del pago
* La API de pago externa como sistema externo

<img width="995" height="620" alt="pago" src="https://github.com/user-attachments/assets/708f950c-3ebf-40d5-8e54-2b8479a5990b" />


---

## 📊 UML – Estadísticas

Este diagrama representa el componente encargado de la **obtención y configuración de estadísticas** del sistema.

Se incluyen:
* Servicios de consulta y configuración de estadísticas
* Objetos de consulta y resultados
* Dependencias con repositorios de otros dominios

<img width="1054" height="238" alt="estadisticas" src="https://github.com/user-attachments/assets/1298aaca-3274-4f43-af41-0d748ebfc6d7" />

---

## 🍽️ UML – Catálogo

Este diagrama describe el componente responsable de la **gestión del catálogo del negocio**.

Se incluyen:
* Entidades Menu, Producto, Ingrediente y Oferta
* Servicios de gestión del catálogo
* Repositorios asociados a cada entidad

<img width="816" height="587" alt="catalogo" src="https://github.com/user-attachments/assets/377942d1-014c-4baa-b51b-096df7cf72e8" />

---

## 🗄️ UML – Persistencia

Este diagrama representa la **capa de persistencia** del sistema.

Se incluyen:
* Todos los repositorios del backend
* Su relación directa con las entidades de dominio
* La persistencia como capa desacoplada de la lógica de negocio

<img width="1625" height="271" alt="PERST1" src="https://github.com/user-attachments/assets/e61e9f3c-432b-41ac-a4b0-ceae251b1b16" />

<img width="1296" height="274" alt="PERST2" src="https://github.com/user-attachments/assets/04a5d0ce-597d-45b3-934c-cc55b4fa3e6f" />

<img width="1254" height="290" alt="PERST3" src="https://github.com/user-attachments/assets/615bf354-1d5d-4cb9-b8cf-c7b3c35ade7b" />


---

## 📎 Conclusión
Los diagramas UML presentados en esta documentación permiten describir de forma detallada y estructurada la **arquitectura interna del backend** del sistema **OrderFlow**, complementando los niveles de abstracción definidos previamente mediante el modelo C4.

A través de la elaboración de **diagramas UML por componente**, se ha logrado representar de manera clara las **entidades principales del dominio**, los **servicios responsables de la lógica de negocio** y la **capa de persistencia**, manteniendo una separación adecuada de responsabilidades y evitando un nivel de detalle excesivo.

El uso de un **enfoque académico estándar** ha permitido centrarse en los aspectos más relevantes del diseño, sin entrar en detalles de implementación específicos de tecnologías o frameworks. Esto facilita la comprensión del sistema tanto a nivel técnico como conceptual, y permite que los diagramas sean fácilmente reutilizables y mantenibles.

La organización del backend en componentes como **Usuarios y Sesión**, **Gestión de Pedidos**, **Carrito y Checkout**, **Pagos**, **Catálogo**, **Mesas**, **Empresa**, **Estadísticas** y **Persistencia** refleja una estructura coherente con el dominio del problema y alineada con los requisitos funcionales del sistema. Cada componente encapsula responsabilidades bien definidas, reduciendo el acoplamiento y favoreciendo la escalabilidad del diseño.

En conjunto, los modelos UML proporcionan una visión completa y consistente del sistema, sirviendo como una **herramienta de apoyo para el desarrollo, mantenimiento y comprensión del software**, y constituyendo una base sólida para futuras ampliaciones o refactorizaciones del proyecto.
