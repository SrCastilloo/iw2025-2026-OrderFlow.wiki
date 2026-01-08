# Caso de Uso: Crear Pedido

<img width="937" height="656" alt="image" src="https://github.com/user-attachments/assets/19418ef0-4ab3-48d8-bbb8-ee9531f25f9c" />


## Escenarios

### Escenario Principal
El recepcionista crea un pedido a un cliente concreto.

### Escenario de Éxito
El pago se realiza correctamente y el pedido queda registrado en el sistema.

### Escenario de Error
El pago no se realiza correctamente o faltan datos obligatorios.

## Precondiciones
- El cliente está registrado en el sistema.
- Recepcionista registrado

## Postcondiciones
- El pedido queda creado en el sistema con estado **Pendiente / En preparación**.

## Flujo Principal
1. Recepcionista inicia pedido
2. Sistema le muestra formulario con el pedido a realizar 
3. Recepcionista rellena los campos de este
4. Sistema comprueba que campos rellenos son correctos
5. Se crea Pedido al usuario

## Flujos Alternativos
- **a.)** Recepcionista Cancela la operacion
- **4.a)** Sistema ve que le falta datos por rellenar del formualario: Sistema le pediria que rellene los campos faltantes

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
2. El usuario selecciona un producto de los disponibles y se inicia la creación del pedido (*include*).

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

---
# Caso de Uso: Controlar Caja

## Escenarios

### Escenario Principal
El recepcionista abre la caja del dia

### Escenario de Éxito
El recepcionista cierra la caja del dia

## Precondiciones
- El recepcionista está registrado en el sistema.

## Postcondiciones
- Se abre la caja.

## Flujo Principal
1. El recepcionista entra en la caja
2. EL sistema le deja abrir la caja o cerrarla
3. El recepcionista abre la caja 

## Flujo Secundario
- **3.a)** El recepcionista cierra la caja: La caja se cerrara para ese dia

---

# Caso de Uso: Mostrar mesas

## Escenarios

### Escenario Principal
El sistema le muetsra las mesas al recepcionista

### Escenario de Éxito
Recepcionista desmarca una mesa que esta ocupada como libre

### Escenario de Éxito
Recepcionista marca una mesa que estaba libre a ocupada 

## Precondiciones
- El recepcionista está registrado en el sistema.

## Postcondiciones
- Sistema muestra las mesas

## Flujo Principal
1. Sistema le muestra al recepcionista las mesas libre y ocupadas 

## Flujo Secundario
- **1.a)** El recepcionista pone una mesa a ocupada (extend)
- **1.b)** El recepcionista pone una mesa a libre(extend)

--- 

# Caso de Uso: Liberar Mesa

## Escenarios

### Escenario Principal
El sistema marca una mesa ocupada como libre.

### Escenario de Excepcion
La mesa estaba ya libre

## Precondiciones
- El recepcionista está registrado en el sistema.
- La mesa se encuentra en estado **OCUPADA**.

## Postcondiciones
- La mesa queda marcada como **LIBRE** en el sistema.

## Flujo Principal
1. El recepcionista selecciona una mesa ocupada.
2. El sistema cambia el estado de la mesa a **LIBRE**.

## Flujo Secundario
- **2.a)** La mesa ya se encuentra en estado **LIBRE** (no se realiza ningún cambio).

---

# Caso de Uso: Ocupar Mesa

## Escenarios

### Escenario Principal
El sistema marca una mesa libre como ocupada.

### Escenario de Éxito
La mesa queda registrada con estado **OCUPADA**.

## Precondiciones
- El recepcionista está registrado en el sistema.
- La mesa se encuentra en estado **LIBRE**.

## Postcondiciones
- La mesa queda marcada como **OCUPADA** en el sistema.

## Flujo Principal
1. El recepcionista selecciona una mesa libre.
2. El sistema cambia el estado de la mesa a **OCUPADA**.

## Flujo Secundario
- **2.a)** La mesa ya se encuentra en estado **OCUPADA** (no se realiza ningún cambio).

