# Caso de Uso: Crear Producto

<img width="1117" height="724" alt="image" src="https://github.com/user-attachments/assets/cf9f04a1-1cc9-4c95-9aa9-b340f5351fd6" />


## Escenarios

### Escenario Principal
El dueño rellena los campos del producto y crea un nuevo producto en la carta.

### Escenario de Excepción
El dueño selecciona la opción **Volver**.

### Escenario de Error
No se rellenan todos los campos obligatorios del producto.

## Precondiciones
- El dueño está registrado en el sistema.

## Postcondiciones
- Se crea un nuevo producto en el sistema.

## Flujo Principal
1. El sistema muestra el formulario de creación de producto.
2. El dueño rellena los campos del formulario.
3. El sistema valida los campos.
4. El sistema crea el nuevo producto.

## Flujos Alternativos
- **1.a)** El dueño pulsa **Volver** y regresa a la página anterior.
- **3.a)** No se completan todos los campos del formulario; el sistema muestra un mensaje de error y no permite crear el producto.

---

# Caso de Uso: Crear Trabajador

## Escenarios

### Escenario Principal
El dueño rellena los campos del trabajador y crea un nuevo trabajador en el sistema.

### Escenario de Excepción
El dueño selecciona la opción **Volver**.

### Escenario de Error
No se rellenan todos los campos obligatorios del trabajador.

## Precondiciones
- El dueño está registrado en el sistema.

## Postcondiciones
- Se crea un nuevo trabajador en el sistema.

## Flujo Principal
1. El sistema muestra el formulario de creación de trabajador.
2. El dueño rellena los campos del formulario.
3. El sistema valida los campos.
4. El sistema crea el nuevo trabajador y redirige al registro de trabajadores.

## Flujos Alternativos
- **1.a)** El dueño pulsa **Volver** y regresa a la página anterior.
- **3.a)** No se completan todos los campos del formulario; el sistema muestra un mensaje de error y no permite crear el trabajador.

---

# Caso de Uso: Mostrar Productos

## Escenarios

### Escenario Principal
El sistema muestra la lista de productos al dueño.

### Escenario de Éxito
- El dueño selecciona **Modificar producto**.
- El dueño selecciona **Borrar producto**.
- El dueño accede al **Histórico del producto**.

## Precondiciones
- El dueño está registrado en el sistema.

## Postcondiciones
- Se muestran los productos del sistema.

## Flujo Principal
1. El sistema muestra al dueño la lista de productos del sistema.

## Flujos Alternativos
- **1.a)** El dueño selecciona **Modificar producto** (*extend*).
- **1.b)** El dueño selecciona **Borrar producto** (*extend*).
- **1.c)** El dueño accede al **Histórico del producto** (*extend*).

---

# Caso de Uso: Modificar Producto

## Escenarios

### Escenario Principal
El dueño modifica los datos de un producto existente.

### Escenario de Excepción
El dueño selecciona la opción **Volver**.

### Escenario de Error
No se rellenan todos los campos obligatorios del producto.

## Precondiciones
- El dueño está registrado en el sistema.

## Postcondiciones
- El producto se modifica correctamente.

## Flujo Principal
1. El sistema muestra el formulario de modificación del producto.
2. El dueño modifica los campos deseados.
3. El sistema valida los campos.
4. El sistema actualiza el producto.

## Flujos Alternativos
- **1.a)** El dueño pulsa **Volver** y regresa a la página anterior.
- **3.a)** No se completan todos los campos obligatorios; el sistema muestra un mensaje de error y no permite modificar el producto.

---

# Caso de Uso: Borrar Producto

## Escenarios

### Escenario Principal
El dueño elimina un producto del sistema.

### Escenario de Excepción
El dueño cancela la eliminación del producto.

## Precondiciones
- El dueño está registrado en el sistema.

## Postcondiciones
- El producto se elimina del sistema.

## Flujo Principal
1. El dueño selecciona la opción **Borrar producto**.
2. El sistema solicita confirmación.
3. El sistema elimina el producto.

## Flujos Alternativos
- **3.a)** El dueño no confirma la eliminación y el producto no se elimina.

---

# Caso de Uso: Histórico del Producto

## Escenarios

### Escenario Principal
El sistema muestra al dueño el histórico de cambios de un producto.

## Precondiciones
- El dueño está registrado en el sistema.

## Postcondiciones
- Se muestra el histórico del producto.

## Flujo Principal
1. El sistema muestra al dueño el histórico del producto seleccionado.

---

# Caso de Uso: Mostrar Estadísticas

## Escenarios

### Escenario Principal
El dueño accede a las estadísticas del sistema.

### Escenario de Excepción
El dueño no tiene adquirida la funcionalidad y se le muestra una página para realizar el pago.

## Precondiciones
- El dueño está registrado en el sistema.

## Postcondiciones
- Se muestran las estadísticas del sistema.

## Flujo Principal
1. El dueño selecciona la opción **Ver estadísticas**.
2. El sistema muestra las estadísticas de su empresa.

## Flujo Alternativo
- **2.a)** El dueño no tiene comprada la funcionalidad; el sistema muestra la página para adquirir la extensión.

---

# Caso de Uso: Mostrar Perfil

## Escenarios

### Escenario Principal
El usuario visualiza los datos de su perfil.

### Escenario de Éxito
El usuario accede a la opción de modificar sus datos personales.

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
El usuario deja campos obligatorios sin rellenar (nombre, apellido o correo).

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
