# Caso de Uso: Actualizar Pedido a "En Reparto"

<img width="990" height="483" alt="Captura de pantalla 2025-12-13 174303" src="https://github.com/user-attachments/assets/25b40706-60f3-45e8-b5f2-bbd03c5c0a7b" />

## Escenarios

### Escenario Principal
El repartidor selecciona uno de los pedidos que se encuentran en estado **Listo para reparto** y lo pone en **En reparto**.

### Escenario Secundario
El repartidor visualiza los pedidos que tiene pendientes de entrega.

## Precondiciones
- El repartidor está registrado en el sistema.

## Postcondiciones
- El estado del pedido se actualiza a **En reparto**.

## Flujo Principal
1. El sistema muestra al repartidor los pedidos que están listos para pasar a reparto.
2. El repartidor selecciona uno de los pedidos.
3. El sistema actualiza el estado del pedido a **En reparto**.

## Flujo Secundario
- **2.a)** El repartidor pulsa la opción **Ver pedidos en reparto** (*extend*).

---

# Caso de Uso: Mostrar Perfil

## Escenarios

### Escenario Principal
El repartidor visualiza los datos de su perfil.

### Escenario de Éxito
El repartidor accede a la opción para modificar sus datos personales.

## Precondiciones
- El repartidor está registrado en el sistema.

## Postcondiciones
- El sistema muestra los datos del perfil del repartidor.

## Flujo Principal
1. El sistema muestra los datos del perfil del repartidor.

## Flujo Secundario
- **1.a)** El repartidor selecciona la opción **Cambiar perfil** (*extend*).

---

# Caso de Uso: Modificar Perfil

## Escenarios

### Escenario Principal
El usuario modifica sus datos personales.

### Escenario de Excepción
El usuario selecciona la opción **Volver**, saliendo de la página sin realizar cambios.

### Escenario de Error
El usuario deja campos obligatorios (nombre, apellido o correo) sin rellenar.

## Precondiciones
- El usuario está registrado en el sistema.

## Postcondiciones
- Los datos del usuario se modifican correctamente.

## Flujo Principal
1. El usuario pulsa el botón **Modificar datos**.
2. El usuario puede modificar cualquiera de los datos previamente registrados.
3. El usuario rellena los campos deseados y confirma la modificación.
4. El sistema valida que todos los campos obligatorios estén rellenados y realiza la modificación de forma exitosa.

## Flujos Alternativos
- **1.a)** El usuario pulsa **Volver**, saliendo de la página de modificación.
- **4.a)** El usuario elimina su nombre, apellido o correo.  
  El sistema no permite la acción y muestra un mensaje de error.

---

# Caso de Uso: Mostrar Sus Pedidos en Reparto

## Escenarios

### Escenario Principal
El sistema muestra al repartidor los pedidos que tiene actualmente en reparto.

## Precondiciones
- El repartidor está registrado en el sistema.

## Postcondiciones
- Se muestran los pedidos que el repartidor tiene asignados.

## Flujo Principal
1. El sistema muestra al repartidor los pedidos que tiene en reparto.
2. El repartidor selecciona un pedido para proceder a su entrega (*include*).

---

# Caso de Uso: Actualizar Pedido a "Entregado"

## Escenarios

### Escenario Principal
El repartidor selecciona uno de los pedidos en reparto y el sistema lo marca como **Entregado**.

## Precondiciones
- El repartidor está registrado en el sistema.

## Postcondiciones
- El estado del pedido se actualiza a **Entregado**.

## Flujo Principal
1. El repartidor selecciona uno de los pedidos que tiene en reparto.
2. El sistema actualiza el estado del pedido a **Entregado**.
