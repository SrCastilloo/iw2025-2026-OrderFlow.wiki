# Caso de Uso: Crear Carrito

<img width="1117" height="716" alt="image" src="https://github.com/user-attachments/assets/06c6e857-9feb-451c-9e0c-5ec895442118" />


## Escenarios

### Escenario Principal
El cliente selecciona una cantidad determinada de productos y se crea un carrito de compra.

### Escenario de Excepción
El cliente cancela el carrito.

## Precondiciones
- El cliente ha seleccionado al menos un producto para comprar.

## Postcondiciones
- Se crea un carrito asociado al cliente.

## Flujo Principal
1. El sistema muestra al cliente los productos añadidos al carrito.
2. El cliente revisa los productos del carrito.
3. El cliente confirma los datos de envío y procede al pago.
4. El sistema crea el pedido a partir del carrito.

## Flujos Alternativos
- **2.a)** El cliente elimina todos los productos del carrito; el carrito queda vacío y no se crea ningún pedido.
- **3.a)** El cliente no confirma los datos de envío; el sistema no permite crear el pedido.

---

# Caso de Uso: Crear Pedido

## Escenarios

### Escenario Principal
El cliente crea un pedido a partir de un carrito de compra previamente creado.

### Escenario de Éxito
El pago se realiza correctamente y el pedido queda registrado en el sistema.

### Escenario de Error
El pago no se realiza correctamente o faltan datos obligatorios.

## Precondiciones
- El cliente está registrado en el sistema.
- El cliente tiene un carrito con al menos un producto.
- El cliente ha introducido los datos de envío.

## Postcondiciones
- El pedido queda creado en el sistema con estado **Pendiente / En preparación**.
- El carrito queda asociado al pedido o se vacía.

## Flujo Principal
1. El cliente accede a su carrito de compra.
2. El sistema muestra el resumen del carrito (productos, cantidades y precio total).
3. El cliente confirma los datos de envío.
4. El cliente selecciona el método de pago.
5. El cliente confirma la creación del pedido.
6. El sistema procesa el pago.
7. El sistema crea el pedido y asigna el estado inicial.
8. El sistema muestra la confirmación del pedido al cliente.

## Flujos Alternativos
- **3.a)** El cliente no completa los datos de envío; el sistema muestra un mensaje de error y no permite continuar.
- **6.a)** El pago falla; el sistema informa al cliente y el pedido no se crea.
- **7.a)** El cliente cancela la operación antes de confirmar el pedido; el pedido no se crea y el carrito se mantiene.

---

# Caso de Uso: Mostrar Productos

## Escenarios

### Escenario Principal
El sistema muestra al usuario los productos disponibles en la tienda.

## Precondiciones
- El usuario está registrado como cliente.

## Postcondiciones
- Se muestran los productos disponibles.

## Flujo Principal
1. El sistema muestra al usuario los productos disponibles en la tienda.
2. El usuario selecciona un producto de los disponibles y se inicia la creación del carrito

---

# Caso de Uso: Mostrar Pedidos

## Escenarios

### Escenario Principal
El usuario visualiza los pedidos que ha realizado.

### Escenario de Éxito
- El usuario selecciona **Cancelar pedido**.
- El usuario selecciona **Modificar pedido**.

## Precondiciones
- El usuario está registrado en el sistema.

## Postcondiciones
- Se muestran los pedidos del usuario.

## Flujo Principal
1. El usuario selecciona la opción **Ver mis pedidos**.
2. El sistema muestra la lista de pedidos del usuario.

## Flujos Alternativos
- **2.a)** El usuario selecciona **Cancelar pedido** (*extend*).
- **2.b)** El usuario selecciona **Modificar pedido** (*extend*).

---

# Caso de Uso: Modificar Pedido

## Escenarios

### Escenario Principal
El cliente modifica los datos de un pedido.

### Escenario de Error
No se rellenan todos los campos obligatorios del pedido.

## Precondiciones
- El usuario está registrado en el sistema.

## Postcondiciones
- El pedido se modifica correctamente.

## Flujo Principal
1. El sistema muestra el formulario de modificación del pedido.
2. El usuario modifica los campos deseados.
3. El sistema valida los campos.
4. El sistema guarda los cambios del pedido.

## Flujos Alternativos
- **1.a)** El usuario pulsa **Volver** y regresa a la página anterior.
- **3.a)** No se completan todos los campos obligatorios; el sistema muestra un mensaje de error y no permite modificar el pedido.

---

# Caso de Uso: Cancelar Pedido

## Escenarios

### Escenario Principal
El usuario cancela un pedido que aún no ha sido entregado ni está en reparto.

### Escenario de Error
El pedido ya está en reparto o ha sido entregado y no puede cancelarse.

## Precondiciones
- El usuario está registrado en el sistema.
- El pedido no está en estado **En reparto** ni **Entregado**.

## Postcondiciones
- El pedido se cancela correctamente.

## Flujo Principal
1. El usuario selecciona la opción **Cancelar pedido**.
2. El sistema solicita confirmación.
3. El sistema cancela el pedido.

## Flujos Alternativos
- **3.a)** El usuario no confirma la cancelación y el pedido no se cancela.
- **3.b)** El pedido está en reparto o entregado; el sistema informa que no es posible cancelarlo.

---

# Caso de Uso: Mostrar Perfil

## Escenarios

### Escenario Principal
El usuario visualiza los datos de su perfil.

### Escenario de Éxito
El usuario accede a la opción para modificar sus datos personales.

## Precondiciones
- El usuario está registrado en el sistema.

## Postcondiciones
- Se muestran los datos del perfil del usuario.

## Flujo Principal
1. El sistema muestra los datos del perfil del usuario.

## Flujo Secundario
- **1.a)** El usuario selecciona la opción **Cambiar perfil** (*extend*).

---

# Caso de Uso: Modificar Perfil

## Escenarios

### Escenario Principal
El usuario modifica sus datos personales.

### Escenario de Excepción
El usuario selecciona la opción **Volver** sin guardar cambios.

### Escenario de Error
El usuario deja campos obligatorios sin rellenar (nombre de usuario o correo).

## Precondiciones
- El usuario está registrado en el sistema.

## Postcondiciones
- Los datos del usuario se modifican correctamente.

## Flujo Principal
1. El usuario pulsa el botón **Modificar datos**.
2. El usuario modifica los datos deseados.
3. El usuario confirma los cambios.
4. El sistema valida los campos y guarda la información correctamente.

## Flujos Alternativos
- **1.a)** El usuario pulsa **Volver** y sale de la página de modificación.
- **4.a)** El usuario elimina un campo obligatorio; el sistema muestra un mensaje de error y no permite guardar los cambios.