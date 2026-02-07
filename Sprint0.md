# Definición del Producto

## Sección 1. Generalidades del Proyecto

- **Descripción del Problema y su solución en software:**

- **Personas y roles del proyecto:**

- **Público objetivo y contexto:**

- **Descripción del proceso de interacción:**

- **Glosario del términos:**

## Sección 2. Determinación de necesidades

- **Requisitos funcionales:**

- **Análisis de competencias:**

## Sección 3. _User Story Mapping_ y _Backlog_ del Producto:

# Diseño de la Arquitectura

- **Alcance:**

- **Dimensiones del sistema y Requisitos no funcionales:**

- **Modelado del dominio:**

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



# Diseño de Interfaces

- **Prototipo:**

- **Prueba de Prototipo:**
