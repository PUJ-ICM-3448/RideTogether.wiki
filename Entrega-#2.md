# RideTogether - Wiki del Proyecto

## 1. Descripción General

RideTogether es una aplicación de transporte escolar que permite a estudiantes, tutores y administradores gestionar rutas, monitorear viajes en tiempo real y reportar incidentes. El sistema integra geolocalización, sensores del dispositivo y notificaciones para mejorar la seguridad.

---

## 2. Actores del Sistema

* Tutor
* Conductor
* Administrador

---

# 3. Diagramas Nuevos o Actualizados

## 3.1 Diagrama de Casos de Uso (Actualizado)

### Descripción

Este diagrama refleja la versión más completa del sistema, incluyendo funcionalidades como monitoreo en tiempo real, uso de sensores y gestión de incidentes.

### Diagrama


<img width="801" height="1600" alt="WhatsApp Image 2026-04-29 at 2 23 18 PM" src="https://github.com/user-attachments/assets/b47b5822-16a6-4803-bb6a-ddb1b10b2a67" />

### Funcionalidades destacadas

* Monitoreo en tiempo real
* Integración con GPS
* Reporte de incidentes con evidencia
* Gestión de rutas por administrador
* Uso de sensores (acelerómetro y giroscopio)

---

## 3.2 Diagrama de Clases (Actualizado)

### Descripción

Incluye una arquitectura más completa con integración de APIs, sensores y componentes de la app móvil.

### Diagrama


<img width="1593" height="735" alt="WhatsApp Image 2026-04-29 at 2 23 02 PM" src="https://github.com/user-attachments/assets/f3ed5f99-21e3-4d0b-b747-77cda13f4b56" />

### Mejoras respecto a versiones anteriores

* Inclusión de APIBackend y APITrafico
* Integración de sensores (GestorSensores)
* Separación de responsabilidades (MapView, app móvil)
* Manejo de incidentes más completo

---

# 4. Diagramas Antiguos

## 4.1 Diagrama de Casos de Uso (Anterior)

### Descripción

Versión inicial del sistema con funcionalidades básicas de registro, rutas y gestión.

### Diagrama

<img width="1046" height="684" alt="WhatsApp Image 2026-04-29 at 2 22 47 PM" src="https://github.com/user-attachments/assets/1f2bb588-4061-4978-806d-71e5cf0a174c" />

### Características

* Funcionalidades básicas
* Menor detalle en sensores
* Sin integración completa de GPS en tiempo real
* Menor interacción entre actores

---

## 4.2 Diagrama de Clases (Anterior)

### Descripción

Modelo inicial con estructura más simple del sistema.

### Diagrama

<img width="1394" height="500" alt="WhatsApp Image 2026-04-29 at 2 16 03 PM" src="https://github.com/user-attachments/assets/e78fe80d-9460-4c99-b5f3-63b080a05199" />

### Características

* Menos clases
* Sin separación de APIs
* Menor nivel de abstracción
* Estructura más básica

---

# 5. Explicación General del Sistema

## 5.1 Componentes principales

* Usuarios (Tutor, Conductor, Administrador)
* Gestión de rutas
* Monitoreo en tiempo real
* Sistema de incidentes
* Integración con sensores y APIs externas

---

## 5.2 Flujo general

1. El usuario se registra e inicia sesión
2. El conductor inicia una ruta
3. El sistema obtiene ubicación en tiempo real
4. Los tutores monitorean el recorrido
5. Se pueden reportar incidentes durante el viaje
6. El administrador gestiona rutas y usuarios

---

# 6. Tecnologías Utilizadas

* Aplicación móvil
* Sensores del dispositivo
* Servicios de mapas

---

