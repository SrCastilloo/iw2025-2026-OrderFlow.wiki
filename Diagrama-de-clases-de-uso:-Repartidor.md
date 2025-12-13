# Caso de Uso: Actualizar Pedido a "En Reparto"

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
2. El usuario puede modificar cualquiera de los datos previamente registrados
