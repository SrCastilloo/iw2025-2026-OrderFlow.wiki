# Caso de Uso: Actualizar Pedido a "Listo para Reparto"

<img width="884" height="484" alt="image" src="https://github.com/user-attachments/assets/371f6c25-d215-4cf2-b428-0641064b9c41" />


## Escenarios

### Escenario Principal
El cocinero visualiza los pedidos y cambia el estado de aquellos que están listos de **En preparación** a **Listo para reparto**.

## Precondiciones
- El cocinero está registrado en el sistema.

## Postcondiciones
- El estado del pedido se actualiza correctamente.

## Flujo Principal
1. El sistema muestra al cocinero la lista de pedidos.
2. El cocinero selecciona un pedido que esté listo.
3. El cocinero cambia el estado del pedido de **En preparación** a **Listo para reparto**.
4. El sistema actualiza el estado del pedido.

---

# Caso de Uso: Mostrar Perfil

## Escenarios

### Escenario Principal
El cocinero visualiza los datos de su perfil.

### Escenario de Éxito
El cocinero accede a la opción para modificar sus datos personales.

## Precondiciones
- El cocinero está registrado en el sistema.

## Postcondiciones
- El sistema muestra los datos del perfil del cocinero.

## Flujo Principal
1. El sistema muestra los datos del perfil del cocinero.

## Flujo Secundario
- **1.a)** El cocinero selecciona la opción **Cambiar perfil** (*extend*).

---

# Caso de Uso: Modificar Perfil

## Escenarios

### Escenario Principal
El cliente modifica sus datos personales.

### Escenario de Excepción
El cliente selecciona la opción **Volver**, saliendo de la página sin realizar cambios.

### Escenario de Error
El usuario deja campos obligatorios (nombre, apellido o correo) sin rellenar.

## Precondiciones
- El usuario está registrado en el sistema.

## Postcondiciones
- Los datos del cliente se modifican correctamente.

## Flujo Principal
1. El usuario pulsa el botón **Modificar datos**.
2. El usuario puede modificar cualquiera de los datos previamente registrados.
3. El usuario rellena los campos deseados y confirma la modificación.
4. El sistema valida que todos los campos obligatorios estén rellenados y realiza la modificación de forma exitosa.

## Flujos Alternativos
- **1.a)** El usuario pulsa **Volver**, saliendo de la página de modificación.
- **4.a)** El usuario elimina su nombre, apellido o correo.  
  El sistema no permite la acción y muestra un mensaje de error.
