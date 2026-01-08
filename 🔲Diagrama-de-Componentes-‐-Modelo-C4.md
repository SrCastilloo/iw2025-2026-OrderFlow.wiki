# 📌 Introducción

Una vez definido el **diagrama de contenedores**, el siguiente nivel del modelo C4 es el **diagrama de componentes**, cuyo objetivo es mostrar la **estructura interna del contenedor Backend** y cómo se organiza la lógica de negocio del sistema.

Este diagrama se centra exclusivamente en el **Backend (Aplicación Servidor)**, ya que es el contenedor que concentra la mayor parte de la funcionalidad del sistema.  
La aplicación backend sigue una **arquitectura monolítica**, por lo que todos los componentes se despliegan como una única aplicación.

---

# 🧩 Diagrama de Componentes

El siguiente diagrama representa la organización interna del backend del sistema **OrderFlow**, mostrando los principales componentes funcionales y sus relaciones:

<img width="843" height="445" alt="Captura de pantalla 2026-01-02 124331" src="https://github.com/user-attachments/assets/22ac6295-5d91-4cd0-a00f-54156de66e32" />



---

# 🧱 Componentes del Backend

## 👤 Usuarios y Sesión
Gestiona la autenticación, las sesiones de usuario y la administración de datos personales, incluyendo clientes, empleados y dueños.

---

## 📦 Gestión de Pedidos
Responsable de la creación, seguimiento y actualización del estado de los pedidos realizados en el sistema.

---

## 🛒 Carrito y Checkout
Gestiona el carrito de compra de los clientes y coordina el proceso de checkout previo a la confirmación del pedido.

---

## 💳 Pagos
Encargado de procesar los pagos y de la integración con una API de pago externa, encapsulando la comunicación con proveedores de terceros.

---

## 🍽️ Catálogo
Gestiona el menú del negocio, incluyendo productos, ingredientes y ofertas disponibles para los clientes.

---

## 🍴 Mesas
Gestiona la asignación y el estado de las mesas del establecimiento.

---

## 🏢 Empresa
Administra la información general del negocio y los datos asociados al dueño de la empresa.

---

## 📊 Estadísticas
Proporciona consultas y configuraciones relacionadas con estadísticas y métricas del negocio.

---

## 🗄️ Persistencia
Centraliza el acceso a la base de datos, permitiendo el almacenamiento y recuperación de la información del sistema.

---

# 🔗 Relaciones entre los Componentes

Las relaciones entre los componentes del backend son bidireccionales, ya que implican un intercambio de datos o coordinación entre responsabilidades:

* **Usuarios y Sesión ↔️ Persistencia**  
  El componente de usuarios accede a la base de datos para gestionar información de cuentas, sesiones y perfiles.

* **Gestión de Pedidos ↔️ Persistencia**  
  El componente de pedidos consulta y actualiza la información de los pedidos y su estado.

* **Carrito y Checkout ↔️ Gestión de Pedidos**  
  El proceso de checkout culmina con la creación y confirmación de un pedido en el sistema.

* **Carrito y Checkout ↔️ Pagos**  
  Durante el checkout, se solicita al componente de pagos el procesamiento de la transacción correspondiente.

* **Pagos ↔️ API de Pago Externa**  
  El componente de pagos se comunica con una API de pago externa para iniciar, validar y confirmar transacciones.  
  La API externa responde con el resultado del proceso de pago.

* **Catálogo ↔️ Persistencia** 
  El catálogo de productos consulta y actualiza información de productos.
 
* **Mesas ↔️ Persistencia**  
  El componente de mesas consulta y actualiza el estado y la asignación de mesas.

* **Empresa ↔️ Persistencia**  
  El componente de empresa accede a la base de datos para administrar la información general del negocio.

* **Estadísticas ↔️ Persistencia**  
  El componente de estadísticas consulta datos agregados para generar métricas e informes del sistema.

---

# 📎 Notas Importantes

* Todos los componentes forman parte de una **única aplicación backend monolítica**.
* La separación en componentes responde a una **organización lógica y funcional**, no a un despliegue independiente.
* El componente **Pagos** es el único responsable de la comunicación con la **API de pago externa**.
* El componente **Persistencia** abstrae el acceso a la base de datos y es utilizado por el resto de componentes del backend.

---

# 🔜 Siguientes Pasos

Este diagrama de componentes sirve como base para niveles más detallados del modelo C4.  
En caso de ser necesario, el siguiente paso sería la elaboración de **diagramas de clases** para describir la implementación interna de cada componente.
