# Sistema-tracking-transporte-urbano

Sistema integral para la gestión y monitoreo de unidades de transporte urbano en tiempo real.

El proyecto fue desarrollado como una plataforma compuesta por un backend centralizado, una aplicación web administrativa y dos aplicaciones Android destinadas a pasajeros y conductores.

---

## Descripción

La plataforma permite:

* Monitorear colectivos en tiempo real.
* Gestionar líneas, recorridos y unidades.
* Visualizar información geográfica sobre mapas.
* Detectar estados operativos de las unidades.
* Informar a los pasajeros la ubicación de los colectivos.
* Administrar el sistema desde una interfaz web.

---

## Arquitectura

```text
                   Angular 14
             Panel Administrativo
                      │
                      ▼
              Spring Boot 2.7
                    API REST
                      │
                      ▼
           PostgreSQL 13 + PostGIS
                Base Geoespacial
                 ▲            ▲
                 │            │
                 ▼            ▼

          App Pasajero    App Colectivo
           Android Java   Android Java
```

---

## Tecnologías Utilizadas

### Backend

* Java 17
* Spring Boot 2.7
* Maven
* REST API
* Spring Security

### Frontend Web

* Angular 14
* TypeScript
* HTML5
* CSS3
* Node.js
* npm

### Base de Datos

* PostgreSQL 13
* PostGIS 3

### Aplicaciones Mobile

* Java
* Android SDK
* Android Studio
* GPS / Geolocalización

### Herramientas

* Git
* Ubuntu 22.04
* Windows 10

---

## Aplicación Administrativa

Panel web para la administración completa del sistema.

### Funcionalidades

* Gestión de líneas.
* Gestión de recorridos.
* Gestión de unidades.
* Administración de usuarios.
* Monitoreo general del sistema.

---

## Aplicación para Conductores

Aplicación Android destinada a los choferes de las unidades.

### Funcionalidades

* Selección de línea y recorrido.
* Inicio de servicio.
* Envío de ubicación GPS en tiempo real.
* Detección de llegada a paradas.
* Detección de circulación.
* Detección de desvíos e inconvenientes.
* Comunicación con servidor central.

---

## Aplicación para Pasajeros

Aplicación Android para consulta de información del servicio.

### Funcionalidades

* Consulta de líneas.
* Consulta de recorridos.
* Visualización de colectivos.
* Seguimiento de unidades en tiempo real.

---

## Capturas de Pantalla

### App Colectivo

<img width="793" height="1120" alt="image" src="https://github.com/user-attachments/assets/d7958af9-f4dc-4836-b304-2b4b4e9010ca" />

<img width="793" height="810" alt="image" src="https://github.com/user-attachments/assets/8c4e6b73-fc1b-4a57-827f-26a5e258d728" />

<img width="791" height="763" alt="image" src="https://github.com/user-attachments/assets/38780d36-a23d-448a-ae25-5c365a042beb" />

<img width="794" height="741" alt="image" src="https://github.com/user-attachments/assets/1ebde198-f607-41ce-a3d0-37febf6c806d" />

<img width="792" height="724" alt="image" src="https://github.com/user-attachments/assets/b0208202-8b4d-4df9-87fb-5a3237b4dc69" />

<img width="794" height="740" alt="image" src="https://github.com/user-attachments/assets/8f8e2ece-415d-47ac-9f10-268fde45c4fb" />

<img width="794" height="778" alt="image" src="https://github.com/user-attachments/assets/36e171f1-8296-418c-8764-70e6437862f6" />


### App Pasajero

<img width="793" height="1122" alt="image" src="https://github.com/user-attachments/assets/63349b13-05c1-4e39-88a4-0eaecb36feea" />

<img width="792" height="838" alt="image" src="https://github.com/user-attachments/assets/d4e1db93-2cf6-4ccf-8adf-a80100a3ae7d" />

<img width="794" height="761" alt="image" src="https://github.com/user-attachments/assets/8b7022df-83e8-4277-b31d-221501944a69" />

<img width="792" height="725" alt="image" src="https://github.com/user-attachments/assets/202e709b-b523-4935-b1c6-48e2fa6d8765" />

<img width="791" height="777" alt="image" src="https://github.com/user-attachments/assets/9ff42eb0-b878-44a7-a34b-e544579f690a" />

<img width="794" height="758" alt="image" src="https://github.com/user-attachments/assets/d06112c6-d735-43aa-b157-054d6f3a717c" />

<img width="791" height="795" alt="image" src="https://github.com/user-attachments/assets/642cd814-b69b-4573-9018-e5ddd0b14533" />

<img width="793" height="743" alt="image" src="https://github.com/user-attachments/assets/cf31ea92-8e84-423d-b7a7-136a3caf8992" />

<img width="793" height="786" alt="image" src="https://github.com/user-attachments/assets/ecd7ce4a-1358-4920-9c6b-8a83242ea813" />

<img width="793" height="775" alt="image" src="https://github.com/user-attachments/assets/ef500db5-8152-48e6-b278-7a0e2ef08c2e" />

<img width="792" height="811" alt="image" src="https://github.com/user-attachments/assets/4d6a5863-c140-4d87-b261-b1a2113ab705" />

<img width="791" height="474" alt="image" src="https://github.com/user-attachments/assets/76ae0302-3ac9-42e7-ad27-db93295ad9d8" />

---

## Documentación

El proyecto incluye manuales funcionales y técnicos desarrollados durante su implementación:

* Manual de instalación del stack de desarrollo.
* Manual de usuario App Colectivo.
* Manual de usuario App Pasajero.
* Manual de usuario Administrador.

---

## Repositorios

### Backend + Administrador Web

https://github.com/lsepulveda96/SistemaTrackingColectivosUrbanos

### Aplicación Pasajero

https://github.com/lsepulveda96/AppPasajero

### Aplicación Colectivo

https://github.com/lsepulveda96/AppColectivo

---

## Mi Participación

* Desarrollo Android.
* Integración con APIs REST.
* Geolocalización y seguimiento de unidades.
* Testing funcional.
* Elaboración de documentación técnica y manuales de usuario.
* Mantenimiento evolutivo del sistema.
