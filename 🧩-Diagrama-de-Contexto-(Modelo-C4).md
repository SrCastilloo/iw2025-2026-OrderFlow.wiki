# **📊​ Contexto del diagrama**
Como primer paso en el diseño del sistema, se ha elaborado un diagrama de contexto siguiendo el modelo C4, el cual representa el sistema como una caja negra y muestra las personas que interactúan con él, así como sus principales responsabilidades, sin entrar en detalles técnicos o de implementación.

Este diagrama permite:

* Comprender el alcance general del sistema

* Identificar los distintos roles involucrados
 
* Visualizar las interacciones principales con el sistema

<img width="1463" height="633" alt="Diagrama de contexto OrderFlow" src="https://github.com/user-attachments/assets/34cf3278-08a0-4053-8652-7b4dd7585247" />

# **👥 Actores del Sistema**

Los actores identificados en el diagrama de contexto son los siguientes:

## 🧑 Cliente

* Crea pedidos de comida

* Consulta el estado de sus pedidos

* Gestiona sus datos personales

## 👨‍🍳 Cocinero

* Actualiza el estado de preparación de los pedidos

* Gestiona sus datos personales## Gestiona sus datos personales

## 🛵 Repartidor

* Se asigna pedidos activos

* Actualiza el estado de entrega

* Gestiona sus datos personales

## 🧾 Recepcionista

* Asigna mesas

* Actualiza el estado de las mesas

* Gestiona sus datos personales

## 👑 Dueño

* Crea y gestiona empleados

* Gestiona los datos de la empresa

* Consulta estadísticas del negocio

* Consulta datos de otros dueños y empleados

* Gestiona sus datos personales

_📎 Nota: Todos los usuarios del sistema pueden consultar y modificar sus propios datos personales, independientemente del rol que desempeñen._

# **🎯 Alcance del Sistema**

El sistema está diseñado para cubrir los siguientes aspectos clave:

* Gestión de pedidos

* Coordinación entre cocina y reparto

* Gestión de mesas

* Administración de empleados

* Gestión de datos del negocio

* Consulta de estadísticas para la toma de decisiones

# **🔜 Próximos Pasos**

A partir de este diagrama de contexto, el proyecto evolucionará hacia los siguientes niveles del modelo C4, donde se describirá con mayor detalle la estructura interna del sistema, incluyendo sus contenedores y componentes principales.