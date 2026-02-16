# Definición del Producto

## Sección 1. Generalidades del Proyecto

### Descripción del Problema y su solución en software:

La empresa TIP Interventoría de Proyectos presenta ineficiencias en el proceso de supervisión técnica e interventoría técnica debido al diligenciamiento manual y no integrado de formatos, lo que genera reprocesos, demoras en la revisión de información, riesgos de pérdida documental y dificultades en la trazabilidad de los reportes. Como solución, se propone desarrollar una aplicación móvil a la medida que permita a los supervisores diligenciar en campo los formatos digitales, firmarlos electrónicamente y almacenarlos automáticamente en la nube, facilitando su consulta en tiempo real por parte de la dirección de la empresa y mejorando la eficiencia, el control documental y la integración de los procesos de supervisión e interventoría técnica.

### Personas y roles del proyecto:
<img width="1225" height="682" alt="image" src="https://github.com/user-attachments/assets/fdeefbab-c51d-4cda-bf4a-273250c07367" />

- **Sofía Gallo:** Scrum Master
- **Martin Valencia:** Arquitecto
- **Mariamny Ramírez:** Programador
- **Laura Indabour:** Programador
- **Agustin Figueroa:** Programador

<img width="423" height="537" alt="image" src="https://github.com/user-attachments/assets/b3404f04-ce4a-45d5-97ec-be50ae351107" />

**Product Owner:** Tatiana de la Rosa Santa

---

<img width="460" height="460" alt="image" src="https://github.com/user-attachments/assets/cd87fece-ff28-47c9-aae1-6ac76845de83" />
<img width="358" height="460" alt="image" src="https://github.com/user-attachments/assets/a47fa98f-68e8-4481-a506-eaf3f713a572" />


**Asesores Academicos:** Wilmer Alberto Gil Moreno y Liliana Ruiz Palacio

### Público objetivo y contexto:

![Contexto](https://github.com/user-attachments/assets/f0896952-75ea-454b-bc35-2ea67aa94374)


1. **Supervisores de campo**

* Profesionales encargados de realizar la supervisión e interventoría técnica en obra. Utilizarán la aplicación móvil desde teléfonos o tabletas para diligenciar los formatos, firmarlos digitalmente y enviarlos automáticamente al repositorio en la nube. Son los principales generadores de información dentro del sistema.

2. **Socias / Dirección de la empresa**

* Usuarios con rol administrativo que accederán al sistema para revisar, validar y consultar los formatos diligenciados por los supervisores. Utilizarán la aplicación para monitorear el avance de los proyectos y verificar la información registrada.

3. **Software**

* Aplicación móvil: sistema a desarrollar que permitirá diligenciar, firmar y enviar los formatos.

* Box (nube empresarial): repositorio donde se almacenarán los formatos y documentos generados.

4. **Hardware**

* Teléfonos inteligentes y tabletas: dispositivos utilizados por los supervisores para diligenciar los formatos en campo y para revisión por parte de las socias.

### Descripción del proceso de interacción:

El **usuario de campo** accede al sistema desde un dispositivo móvil, selecciona la obra correspondiente y diligencia los formatos técnicos exigidos por el proyecto en base a la supervisión estructural (NSR-10) . Luego adjunta evidencias fotográficas, guarda la información y la envía al sistema, el cual sincroniza automáticamente los documentos en la nube para su revisión.

**Las socias** ingresan al sistema para consultar los proyectos activos y revisar los formatos enviados desde obra. Analizan el cumplimiento técnico de la normativa estructural (NSR-10), generan observaciones que quedan almacenadas en el sistema y sincronizadas en la nube para trazabilidad.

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

### Requisitos funcionales:
- El aplicativo debe permitir a los usuarios crear una cuenta mediante un proceso de registro.
- El aplicativo debe guardar los datos de las personas en una base de datos.
- El aplicativo debe permitir a los usuarios autorizados crear formularios de inspección.
- El aplicativo debe almacenar los formularios y sus preguntas en una base de datos.
- El aplicativo debe permitir diligenciar un formulario hasta su finalización.
- El aplicativo debe permitir editar los formularios creados.
- El aplicativo debe eliminar los formularios que ya no sean necesarios.
- El aplicativo debe permitir buscar formularios específicos mediante filtros.
- El aplicativo debe guardar de forma automática la información diligenciada por el usuario, permitiendo continuar el formulario desde el último punto guardado.
- El aplicativo debe generar un documento pdf de los formularios diligenciados.
- El aplicativo debe permitir a los usuarios listar los formularios incompletos.
- El aplicativo debe permitir a los usuarios subir los formularios completos a la nube box. 



### Requisitos No Funcionales:
- El aplicativo debe responder en menos de 3 segundos al cargar algún formulario.
- El aplicativo debe ser accesible desde dispositivos móviles y tablets.
- El aplicativo debe tener una interfaz intuitiva, fácil de usar para los usuarios.
- El aplicativo debe requerir la autenticación para acceder a sus funcionalidades.
- El aplicativo debe permitir actualizaciones sin pérdida de información.
- El aplicativo debe estar documentado  para los usuarios o futuros desarrolladores.
- El aplicativo debe restringir el acceso según el rol del usuario.
- El aplicativo debe ejecutarse correctamente en sistemas operativos comunes (Android, iOS, etc).
- El aplicativo debe estar disponible el 99% del tiempo, evitando cualquier falla o caída del aplicativo.
- El aplicativo debe permitir el uso del idioma español.




### Análisis de competencias:
Para este caso, se han encontrado algunas aplicaciones que tienen funciones similares a nuestro proyecto. Entre la que más se destaca es: Creación y diligenciamiento de formularios digitales.

- **Google Forms:** permite la creación de formularios digitales, recolecta la información y exporta los datos. Actualmente, este aplicativo es gratuito para todo público.
_**Diferencia con nuestra propuesta de valor:**_ Google Forms es una herramienta genérica, no está enfocado en un sector específico. Por otra parte, AutoCon se dedicará a crear un aplicativo en el que su enfoque sea la construcción y la verificación de la seguridad de las edificaciones.

- **Jotform:** esta es otra aplicación en la que se puede crear formularios personalizados, se puede usar en dispositivos móviles y también generar reportes. Además, tiene un plan gratuito limitado y algunos planes de pagos.
_**Diferencia con nuestra propuesta de solución:**_ Esta app es parecida a Google Forms, ya que es una herramienta de uso general que no está diseñada para un contexto técnico específico, además, cuando se trata de muchos formularios, Jotform no es muy efectivo para este caso, ya que a veces suele ser un poco complejo en este sentido. En cambio AutoCon tiene un enfoque un poco más  especializado y adaptado a los procesos propios de una constructora, también gestionará la cantidad de formularios que se necesiten de una forma más práctica e intuitiva, para que los usuarios autorizados se sientan cómodos con ella y puedan manejar todo fácilmente.

- **Fulcrum:** esta app ofrece funcionalidades para la recolección de datos en campo, formularios de inspecciones y uso de conexión offline. Sin embargo, es una aplicación de pago.
_**Diferencia con nuestra propuesta de solución:**_ en este caso, Fulcrum es poco flexible, cerrada y costosa, lo cual esto puede limitar un poco al usuario. Por otra parte, AutoCon se encargará de crear una solución más flexible, fácil de usar y que se pueda adaptar a las necesidades de la constructora.

Básicamente, todas estas aplicaciones ofrecen el mismo servicio, crear y diligenciar formularios. Pero ninguna de ellas tiene un objetivo claro, no se especializa en ningún sector, dejándolos de este modo como unas apps muy generales y, en ocasiones, un poco complicados de aplicar y adaptar a organizaciones especializadas en alguna rama, especialmente cuando se necesita gestionar una gran cantidad de formularios.
Este no es el caso de Autocon, en la cual, se ofrecerá el mismo servicio pero para una empresa en particular, para que los usuarios puedan usarlo en aquellas ramas que realmente necesitan, y de este modo, facilitarles un poco más el trabajo y ahorrándoles tiempo. 
Y si esta app tiene éxito, se puede expandir para otras compañías constructoras de Colombia. 



## Sección 3. _User Story Mapping_ y _Backlog_ del Producto:

### Story Mapping:

<img src="images/storyMapping.jpg" alt="Story Mapping" width="1900">


[Descargar PDF del Story Mapping](https://drive.google.com/uc?export=download&id=1vDflGuPI6Q5TlCSBbB8lhIk9bRkFEreL)


### Backlog:
[Backlog del proyecto](https://github.com/users/Figs0203/projects/6/views/6?visibleFields=%5B%22Title%22%2C%22Assignees%22%2C%22Status%22%2C257432993%2C257436808%5D)

### Sprint 1 planning:


| ID    | Descripción                                   | Lista de Tareas | Criterios de Aceptación | Estimación de Esfuerzo | Responsable |
|-------|-----------------------------------------------|----------------|------------------------|-----------------------|-------------|
| HU-01 | Registro de usuario                           | • Diseñar interfaz de pantalla de registro<br>• Crear formulario con campos: nombre, apellido, email, contraseña<br>• Validar formato de email<br>• Conectar con base de datos para almacenar usuarios<br>• Manejar errores (email duplicado, campos vacíos) | 1. Registro funciona en Android y iOS<br>2. No permite emails duplicados<br>3. Muestra mensaje de confirmación tras registro exitoso<br>4. Datos se almacenan correctamente<br>5. Interfaz se adapta a diferentes tamaños de pantalla móvil | 5 | Martín Valencia |
| HU-02 | Inicio de sesión                              | • Diseñar interfaz de login<br>• Validar campos vacíos<br>• Autenticación con base de datos<br>• Redirigir a pantalla principal tras login exitoso<br>• Mostrar mensajes de error para credenciales incorrectas | 1. Permite ingresar email y contraseña<br>2. Valida que ambos campos estén completos<br>3. Mensaje de error si credenciales incorrectas<br>4. Mantiene sesión activa mientras no cierre<br>5. Muestra opción "Olvidé mi contraseña" | 3 | Mariamny Del Valle Ramirez |
| HU-06 | Crear Formularios de Inspección Personalizados | • Diseñar interfaz de creación de formularios<br>• Marcar preguntas como obligatorias<br>• Botón "Guardar formulario" con validaciones<br>• Almacenar formulario y preguntas en base de datos<br>• Crear mensajes de confirmación y error | 1. Cada pregunta puede definir: texto, tipo de respuesta, obligatoria<br>2. Validar que formulario tenga al menos un nombre y una pregunta<br>3. Mensaje de confirmación al guardar<br>4. Almacenar formulario y preguntas correctamente<br>5. Pantalla carga en menos de 3 segundos | 5 | Sofía Gallo |
| HU-13 | Diligenciar formularios de inspección        | • Diseñar listado de formularios disponibles<br>• Visualizar formularios para diligenciar<br>• Interfaz de diligenciamiento secuencial<br>• Validar campos obligatorios<br>• Almacenar respuestas en base de datos<br>• Crear indicador de progreso | 1. No permite finalizar si faltan campos obligatorios<br>2. Respuestas se guardan correctamente<br>3. Muestra mensaje de confirmación al completar<br>4. Interfaz responsive y funcional en móviles<br>5. Cambio entre preguntas ocurre instantáneamente | 5 | Laura Indabur |
| HU-19 | Generar reporte PDF                            | • Investigar e integrar librería para PDF<br>• Diseñar plantilla/layout del PDF<br>• Recuperar datos del formulario diligenciado<br>• Función de generación de PDF<br>• Manejar errores en la generación<br>• Probar con diferentes formularios | 1. Genera PDF solo de formularios finalizados<br>2. PDF incluye nombre del usuario<br>3. Mensaje claro si hay error<br>4. PDF generado en menos de 5 segundos<br>5. PDF se abre en Android y iOS | 5 | Agustin Figueroa |




# Diseño de la Arquitectura

- **Alcance:**

Nuestro proyecto desarrollará un **aplicativo móvil nativo** especializado para digitalizar el proceso de inspecciones en campo. Este MVP está diseñado para resolver el problema central identificado: la necesidad de una herramienta que permita gestionar y diligenciar **formularios de inspección técnica** de manera digital, generando documentación de cada intervención realizada.

El sistema contempla un ciclo completo que incluye gestión de usuarios, creación y administración de **formularios personalizados** para el sector construcción, diligenciamiento de inspecciones en campo desde dispositivos móviles y generación de reportes en PDF.

La aplicación será compatible con **Android e iOS**, con interfaz intuitiva y base de datos detallada.

Debido a las limitaciones académicas y al alcance de un MVP, la app se enfocará únicamente en las funcionalidades esenciales para resolver el problema central. No se incluirán características como soporte en inglés, aplicación de escritorio, gráficos de análisis completos, accesibilidad avanzada o gestión de adjuntos multimedia pesados.


### Dimensiones del sistema:

- **Cantidad de usuarios esperados:** hasta 30 usuarios simultáneos entre personal de campo y socios.  
- **Peticiones por segundo:** hasta 10 solicitudes concurrentes, incluyendo carga de formularios y generación de reportes.  
- **Tamaño de la base de datos:** crecimiento promedio de 100 formularios por mes, cada uno con un tamaño aproximado de 50 KB incluyendo texto o imágenes
- **Dispositivos de uso:** smartphones y tablets Android e iOS con versiones recientes.  
- **Tiempo de respuesta esperado:** acciones críticas como cargas de formulario, guardado de datos o generación de PDF, en menos de 5 segundos.  
- **Escenarios de uso:** trabajo en horario laboral con conectividad a internet estable, permitiendo generar formularios y reportes durante la jornada laboral.    
- **Seguridad y control de acceso:** Roles de usuario como administrador, inspector, cifrado de datos sensibles, acceso restringido según rol.  
- **Usabilidad y accesibilidad:** interfaz intuitiva y consistente, compatible con distintos tamaños de pantalla, accesible para usuarios con experiencia básica en tecnología.  
- **Disponibilidad:** 99% del tiempo, evitando fallas críticas.


### Requisitos no funcionales:
- El aplicativo debe responder en menos de 3 segundos al cargar algún formulario.  
- El aplicativo debe ser accesible desde dispositivos móviles y tablets.  
- El aplicativo debe tener una interfaz intuitiva, fácil de usar para los usuarios.  
- El aplicativo debe requerir autenticación para acceder a sus funcionalidades.  
- El aplicativo debe permitir actualizaciones sin pérdida de información.  
- El aplicativo debe estar documentado para los usuarios o futuros desarrolladores.  
- El aplicativo debe restringir el acceso según el rol del usuario.  
- El aplicativo debe ejecutarse correctamente en sistemas operativos comunes (Android, iOS, etc).  
- El aplicativo debe estar disponible el 99% del tiempo, evitando cualquier falla o caída del aplicativo.  
- El aplicativo debe permitir el uso del idioma español.

- **Modelado del dominio:**
## Principales entidades del dominio del negocio y de la solución

### Usuario
Representa a cualquier persona que interactúa con la aplicación. Incluye tanto a inspectores que diligencian formularios como a administradores que gestionan usuarios y formularios.

### Formulario de Inspección
Documento digital que define las preguntas y estructuras necesarias para registrar las inspecciones en campo.

### Pregunta
Cada ítem o campo dentro de un formulario que solicita información específica durante una inspección.

### Inspección
Instancia de un formulario que ha sido diligenciado en campo por un usuario, registrando todas las respuestas.

### Reporte
Documento generado a partir de una inspección finalizada, normalmente en formato PDF, que sirve como evidencia formal de la inspección realizada.

# Entidades del Dominio

A continuación se describen las principales entidades que componen el dominio del negocio y la solución propuesta para el sistema AutoCon. Estas entidades representan los conceptos centrales sobre los cuales se construye la lógica de la aplicación.

### Diagrama de clases 

<img src="images/clases.png" alt="Diagrama de clases" width="1200">

[Descargar archivo desde Google Drive](https://drive.google.com/uc?export=download&id=1-UAeS61MIfv1etknavpRSv5rN3ctFQJb)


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
Mock-up aprobado por la product owner  
  
  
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
