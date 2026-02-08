# Definición del Producto

## Sección 1. Generalidades del Proyecto

### Descripción del Problema y su solución en software:

La empresa TIP Interventoría de Proyectos presenta ineficiencias en el proceso de supervisión técnica e interventoría técnica debido al diligenciamiento manual y no integrado de formatos, lo que genera reprocesos, demoras en la revisión de información, riesgos de pérdida documental y dificultades en la trazabilidad de los reportes. Como solución, se propone desarrollar una aplicación móvil a la medida que permita a los supervisores diligenciar en campo los formatos digitales, firmarlos electrónicamente y almacenarlos automáticamente en la nube, facilitando su consulta en tiempo real por parte de la dirección de la empresa y mejorando la eficiencia, el control documental y la integración de los procesos de supervisión e interventoría técnica.

### Personas y roles del proyecto:

### Público objetivo y contexto:

1. **Supervisores de campo**

* Profesionales encargados de realizar la supervisión técnica en obra. Utilizarán la aplicación móvil desde teléfonos o tabletas para diligenciar los formatos de supervisión técnica, firmarlos digitalmente y enviarlos automáticamente al repositorio en la nube. Son los principales generadores de información dentro del sistema.

2. **Socias / Dirección de la empresa**

* Usuarios con rol administrativo que accederán al sistema para revisar, validar y consultar los formatos diligenciados por los supervisores. Utilizarán la aplicación o el panel web para monitorear el avance de los proyectos y verificar la información registrada.

3. **Software**

* Aplicación móvil de supervisión técnica: sistema a desarrollar que permitirá diligenciar, firmar y enviar los formatos.

* Box (nube empresarial): repositorio donde se almacenarán automáticamente los formatos y documentos generados.

* Sistema de autenticación de usuarios: mecanismo de control de acceso al sistema (login).

4. **Hardware**

* Teléfonos inteligentes y tabletas: dispositivos utilizados por los supervisores para diligenciar los formatos en campo.

* Computadores de oficina: equipos utilizados por las socias para revisar la información registrada en el sistema.

### Descripción del proceso de interacción:

El **usuario de campo** accede al sistema desde un dispositivo móvil, selecciona la obra correspondiente y diligencia los formatos técnicos exigidos por el proyecto en base a la supervisión estructural (NSR-10) . Luego adjunta evidencias fotográficas, guarda la información y la envía al sistema, el cual sincroniza automáticamente los documentos en la nube para su revisión.

**Las socias** ingresan al sistema para consultar los proyectos activos y revisar los formatos enviados desde obra. Analizan el cumplimiento técnico de la normativa estructural (NSR-10), aprueban los registros o generan observaciones que quedan almacenadas en el sistema y sincronizadas en la nube para trazabilidad.

### Glosario del términos:

* Supervisión técnica:
Proceso mediante el cual se verifica en obra que la ejecución de la construcción cumpla con los diseños estructurales, especificaciones técnicas y la normativa vigente.

* Interventoría técnica:
Actividad de control y seguimiento contractual, técnico, administrativo y financiero de un proyecto de construcción, asegurando el cumplimiento de las obligaciones establecidas entre las partes.

* NSR-10:
Reglamento Colombiano de Construcción Sismo Resistente que establece los requisitos técnicos obligatorios para el diseño, construcción y supervisión de edificaciones en Colombia.

* Formato de inspección técnica:
Documento físico o digital utilizado para registrar verificaciones realizadas en obra, incluyendo mediciones, observaciones, cumplimiento normativo y evidencias fotográficas.


## Sección 2. Determinación de necesidades

- **Requisitos funcionales:**

- **Análisis de competencias:**

## Sección 3. _User Story Mapping_ y _Backlog_ del Producto:

# Diseño de la Arquitectura

- **Alcance:**

- **Dimensiones del sistema y Requisitos no funcionales:**

- **Modelado del dominio:**

# Entidades del Dominio

A continuación se describen las principales entidades que componen el dominio del negocio y la solución propuesta para el sistema AutoCon. Estas entidades representan los conceptos centrales sobre los cuales se construye la lógica de la aplicación.

---

## Usuario

Representa a la persona que utiliza la aplicación móvil para interactuar con el sistema.  
Generalmente corresponde a supervisores, técnicos o personal encargado de diligenciar información de obra.

**Responsabilidades dentro del dominio**
- Autenticarse en el sistema
- Diligenciar formularios de supervisión
- Consultar formularios previamente enviados
- Interactuar con la aplicación móvil

---

## Administrador

Representa al usuario con privilegios administrativos dentro del sistema.  
Es responsable de la gestión y configuración general de la aplicación.

**Responsabilidades dentro del dominio**
- Gestionar usuarios del sistema
- Crear, modificar y administrar formularios
- Supervisar la información almacenada
- Configurar parámetros generales del sistema

---

## Formulario

Entidad central del dominio que representa un formato de supervisión técnica.  
Define la estructura y el contenido que debe ser diligenciado por los usuarios.

**Responsabilidades dentro del dominio**
- Definir campos y tipos de datos
- Asociarse a procesos de supervisión
- Permitir versiones o modificaciones
- Servir como plantilla para el diligenciamiento

---

## Registro de Formulario

Representa una instancia diligenciada de un formulario por parte de un usuario.  
Contiene la información específica capturada durante una supervisión.

**Responsabilidades dentro del dominio**
- Almacenar respuestas ingresadas por el usuario
- Asociarse a un formulario específico
- Mantener trazabilidad (fecha, usuario, estado)
- Permitir consulta y análisis posterior

---

## Sesión

Entidad que representa el estado de autenticación de un usuario dentro del sistema.

**Responsabilidades dentro del dominio**
- Mantener la identidad del usuario autenticado
- Controlar el acceso a las funcionalidades
- Gestionar tokens o credenciales temporales

---

## Evento de Sistema

Representa sucesos relevantes dentro del sistema que pueden activar procesos automáticos.

**Ejemplos**
- Envío de un formulario
- Creación de un usuario
- Actualización de un formulario

**Responsabilidades dentro del dominio**
- Disparar flujos de automatización
- Integrarse con sistemas externos (por ejemplo, n8n)
- Facilitar notificaciones o procesos asincrónicos

---

## Persistencia de Datos

Entidad conceptual que representa el almacenamiento de la información del sistema en una base de datos relacional (PostgreSQL).

**Responsabilidades dentro del dominio**
- Almacenar información de usuarios y formularios
- Garantizar integridad y consistencia de los datos
- Permitir recuperación eficiente de la información


<img width="1340" height="410" alt="Autocon External Context" src="https://github.com/user-attachments/assets/fb8cceb9-4587-4f13-9381-673d870a1455" />


- **Descripción de los componentes:**

La aplicación **AutoCon** está diseñada bajo una arquitectura **cliente–servidor**, con una separación clara entre **Frontend (React Native)** y **Backend (Django)**.  

---

## Frontend (React Native)

El frontend se encarga de la interacción con el usuario, la presentación visual y la coordinación del flujo de la aplicación, manteniendo la lógica de negocio fuera de la capa de presentación.

### App Shell

El App Shell representa el núcleo lógico del frontend y actúa como punto de entrada de la aplicación.  
Coordina el ciclo de vida de la app y centraliza los elementos transversales del sistema.

**Responsabilidades**
- Inicialización de la aplicación
- Gestión del ciclo de vida
- Coordinación de la navegación
- Manejo de estado global
- Administración de almacenamiento local (tokens, sesión, preferencias)

---

### API Client

El API Client es el componente responsable de la comunicación entre el frontend y el backend mediante HTTP.  
Funciona como una capa de abstracción entre la aplicación y los servicios externos.

**Responsabilidades**
- Envío de peticiones REST
- Manejo de respuestas y errores
- Inclusión de headers de autenticación
- Configuración centralizada de red

---

### Renderer

El Renderer se encarga de la representación visual de la aplicación, traduciendo el estado de la app en componentes gráficos.

**Responsabilidades**
- Renderizar vistas y componentes
- Reflejar el estado de la aplicación en la interfaz
- Manejar actualizaciones visuales

---

## Backend (Django)

El backend centraliza la lógica de negocio, la seguridad, el procesamiento de datos y la persistencia, actuando como la autoridad del sistema.

### API Gateway

El API Gateway funciona como el punto único de entrada al backend y controla el acceso a los servicios internos.

**Responsabilidades**
- Exposición de endpoints REST
- Validación de solicitudes
- Autenticación y autorización
- Enrutamiento hacia los módulos internos

---

### App Core

El App Core contiene la lógica de negocio principal de la aplicación y coordina los procesos internos del sistema.

**Responsabilidades**
- Orquestación de procesos principales
- Aplicación de reglas de negocio
- Coordinación entre módulos
- Control del flujo general de la aplicación

---

### Users

El módulo Users gestiona todas las operaciones relacionadas con los usuarios del sistema.

**Responsabilidades**
- Registro de usuarios
- Autenticación (login)
- Gestión de sesiones
- Validación de credenciales

---

### Forms

El módulo Forms administra la lógica asociada a los formularios dinámicos de supervisión técnica.

**Responsabilidades**
- Creación de formularios
- Edición de formularios
- Validación de estructuras
- Procesamiento de la información diligenciada

---

### Persistence (PostgreSQL)

La capa Persistence gestiona el acceso a datos utilizando **PostgreSQL** como motor de base de datos.  
Actúa como intermediaria entre la lógica de negocio y el almacenamiento persistente.

**Responsabilidades**
- Almacenamiento persistente de información
- Gestión de modelos y relaciones
- Acceso a datos mediante ORM
- Garantía de integridad y consistencia

---

## Flujo de Comunicación

1. El Frontend se comunica exclusivamente con el API Gateway mediante HTTP/REST.
2. El API Gateway valida y enruta las solicitudes al App Core o a Servicios externos.
3. El App Core coordina los módulos Users y Forms.
4. Los módulos acceden a la base de datos a través de la capa Persistence.

---

## Características de la Arquitectura

- Separación clara de responsabilidades
- Comunicación controlada entre capas
- Escalabilidad y mantenibilidad
- Seguridad centralizada
- Facilidad de pruebas y evolución del sistema


- **Diagrama de componentes del sistema:**

<img width="1660" height="409" alt="Arquitectura AutoCon" src="https://github.com/user-attachments/assets/9355adac-99cd-4bb1-a9c2-fff8fac920c8" />
  
---
  
# Diseño de Interfaces
  
  
### Inicio de sesión:  
![1](https://github.com/user-attachments/assets/43ced116-bfbf-4b5c-ac9a-8637a7b96a23)
  
  
### Panel principal:  
![2](https://github.com/user-attachments/assets/57867e88-6717-4775-b841-10aad5bc041c)
  
  
### Formatos:  
![3](https://github.com/user-attachments/assets/3b4445ee-afc5-4e30-a822-c1e8768b46ee)
  
  
### Creación de formatos:  
![4](https://github.com/user-attachments/assets/b28aae95-9686-4766-9f98-d31521174ab0)
  
  
### Perfil:  
![5](https://github.com/user-attachments/assets/615163d4-8f7b-4b7b-b22b-8666e63c20b4)
