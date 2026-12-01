#      SRS – BusTrack

## **1. Introducción**

Este documento de especificación de requerimientos de software (SRS) describe el sistema BusTrack, una aplicación que permite consultar en un mapa la ubicación de los autobuses en tiempo real y las rutas disponibles. Su objetivo es servir como referencia común para el equipo de desarrollo y para quienes evaluarán el sistema.

BusTrack mostrará al usuario la ubicación actual de los autobuses en un mapa, actualizará esa ubicación automáticamente a partir de los datos GPS recibidos y permitirá consultar las rutas disponibles dentro de la aplicación.El sistema no incluye la venta de boletos, el cobro de pasajes ni la administración de horarios o del personal de la empresa de transporte.

## Definiciones, acrónimos y abreviaturas

**Término** |	**Significado**
--- | ---
SRS |	Software Requirements Specification
RF |	Requerimiento funcional
RNF	| Requerimiento no funcional
GPS	| Sistema de posicionamiento global, usado para conocer la ubicación de cada autobús
Tiempo real	| Información mostrada con el menor retraso posible respecto a la posición actual del autobús
Ruta |	Recorrido predefinido que sigue un autobús
Usuario |	Persona que consulta la aplicación para conocer la ubicación de los autobuses y las rutas

## **2. Descripción general**

BusTrack es una aplicación independiente que se apoya en los datos de ubicación GPS enviados por los autobuses. Esos datos se procesan y se muestran al usuario sobre un mapa, junto con las rutas disponibles.

**2.1 Funciones del producto**

  - Mostrar en un mapa la ubicación actual de los autobuses en tiempo real.
  - Actualizar automáticamente la ubicación mostrada cuando se reciban nuevos datos GPS.
  - Mostrar las rutas disponibles de los autobuses y permitir consultarlas dentro de la aplicación.

**2.2 Restricciones**

  - La precisión y la actualización de la ubicación dependen de que los autobuses envíen datos GPS de forma continua.
  - El usuario necesita conexión a internet para ver el mapa y las ubicaciones.
  - La información mostrada se limita a los autobuses y rutas registrados en el sistema.
    
**2.3 Suposiciones y dependencias**
    
  - Cada autobús cuenta con un dispositivo GPS que envía su posición al sistema.
  - Existe un servicio de mapas que permite mostrar la ubicación y las rutas.
  - Las rutas disponibles están registradas y actualizadas en el sistema.

## 3. Requerimientos del sistema

## Requerimientos funcionales

**RF-01. Visualización de ubicación del autobús**

- **ID:** RF-01
- **Descripción:** El sistema deberá mostrar en un mapa la ubicación actual del autobús en tiempo real.
- **Prioridad:** Alta.
- **Criterio de aceptación:** El usuario podrá visualizar la posición del autobús en el mapa.

**RF-02. Actualización de ubicación**

- **ID:** RF-02
- **Descripción:** El sistema deberá actualizar automáticamente la ubicación de los autobuses.
- **Prioridad:** Alta.
- **Criterio de aceptación:** La posición mostrada deberá actualizarse cuando el autobús cambie de ubicación y se reciban nuevos datos GPS.

**RF-03. Visualización de rutas**

- **ID:** RF-03
- **Descripción:** El sistema deberá mostrar las rutas disponibles de los autobuses.
- **Prioridad:** Alta.
- **Criterio de aceptación:** El usuario podrá consultar las rutas disponibles dentro de la aplicación.

**RF-04. Identificación de autobuses**

- **ID:** RF-04
- **Descripción:** El sistema deberá identificar cada autobús mediante un código o número asignado.
- **Prioridad:** Media.
- **Criterio de aceptación:** El usuario podrá distinguir los autobuses mostrados en el mapa mediante su identificador.

**RF-05. Consulta de transporte cercano**

- **ID:** RF-05
- **Descripción:** El sistema deberá permitir al usuario consultar los autobuses cercanos a una ubicación seleccionada.
- **Prioridad:** Alta.
- **Criterio de aceptación:** Al seleccionar una ubicación, el sistema mostrará los autobuses cercanos cuando exista información disponible.

##  Requerimientos no funcionales

**RNF-01. Seguridad y privacidad**

- **ID:** RNF-01
- **Descripción:** El sistema no deberá solicitar datos personales de los usuarios para consultar las ubicaciones de los autobuses.
- **Prioridad:** Alta.
- **Criterio de aceptación:** El usuario podrá consultar el mapa y las rutas sin registrarse ni proporcionar información personal.

**RNF-02. Rendimiento**

- **ID:** RNF-02
- **Descripción:** La aplicación deberá cargar el mapa y mostrar la información de ubicación de manera rápida.
- **Prioridad:** Alta.
- **Criterio de aceptación:** El mapa deberá mostrarse en un máximo de 5 segundos bajo condiciones normales de conexión.

**RNF-03. Disponibilidad**

- **ID:** RNF-03
- **Descripción:** El sistema deberá estar disponible para los usuarios durante el funcionamiento del servicio de transporte.
- **Prioridad:** Alta.
- **Criterio de aceptación:** El usuario podrá acceder a la aplicación siempre que el servicio y la conexión estén disponibles.
