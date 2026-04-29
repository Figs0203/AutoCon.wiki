# Segunda Versión del Caso de Negocio

## Sección 4 

## Presupuesto Pre-Operación

**Duración:** 4 meses (16 semanas) 

### Dedicación mensual
- Desarrolladores: 16 h/mes c/u  
- Tester: 8 h/mes  
- Project Manager: 6 h/mes  

Se tomo en cuenta una inversión de **16 horas al mes por parte de los Desarrolladores**, **8 horas al mes por parte del Tester** y **6 horas al mes por parte del Project Manager**
* Valor Desarrollador Junior: $35.000 COP/hora **$560.000 COP/mes**
* Valor Tester (Automatización): 50.000/hora **$400.000 COP/mes**
* Valor Project Manager: 60.000/hora **$360.000 COP/mes**

Se tomo un valor promedio de un portátil en el mercado por $3.500.000 COP con una vida útil de 3 años, aprox. $97.500 COP/mes (730 horas). Teniendo en cuenta una inversión promedio de 20 horas mensuales se cobra $3.000 COP/mes

###  Presupuesto Pre-Operación

| RUBRO    | UNIDAD              | COSTO UNITARIO (COP) | CANTIDAD | SUBTOTAL (COP) | TOTAL 4 MESES (COP) |
|----------|--------------------|---------------------|----------|----------------|---------------|
| PERSONAL | Desarrollador      | $560.000 / mes      | 3        | $1.680.000     | $6.720.000   |
| PERSONAL | Tester (Automatización)             | $400.000 / mes      | 1        | $400.000       | $1.600.000    |
| PERSONAL | Project Manager    | $360.000 / mes      | 1        | $360.000       | $1.440.000    |
| EQUIPOS  | Computador         | $3.000 / mes       | 5        | $15.000       | $60.000    |
| LICENCIAS| Copilot Studio| $107.657 / mes         | 3        | $322.971              | $1.291.884 |
| LEGAL    | Propiedad intelectual | $0    | 1        | $0              | $0 |
|  |      |    |     |  TOTAL  |    $11.111.884 |

### Costos Fijos (mensuales)

Para estos costos fijos tomamos en cuenta que las cuentas de tienda para Apple developer es de aprox. $370.000 COP anuales ( aprox. $33.000 COP / mes ) para Google Play es pago único de $100.000 COP, diferido a 2 años ($4.200 COP / mes). Para el rubro de infraestructura tome en cuenta estos datos:

<img width="617" height="366" alt="image" src="https://github.com/user-attachments/assets/15e91de2-9f57-4aa2-bfaa-8d1f81795690" />


| Rubro                        | Valor mensual (COP) | Notas |
|-----------------------------|--------------------|------|
| Mantenimiento software      | $300.000           | Dev parcial (soporte + bugs básicos) |
| Infraestructura base        | $150.000           | Instancia bajo demanda AWS |
| Soporte / servicio cliente  | $50.000           | soporteautocon@gmail.com |
| Cuentas tiendas (prorrateo) | $37.200            | Apple + Google |
| **Total Costos Fijos**      | **$537.200**       | |

### Costos Variables (por usuario)

| Rubro                          | Valor por usuario (COP) | Notas |
|--------------------------------|------------------------|------|
| Uso de infraestructura         | $1.000                 | CPU + requests |
| Almacenamiento de imágenes     | $1.000                   | Depende de volumen |
| **Total variable / usuario**   | **$2.000**             | |

## Riesgos

###  Inventario de Riesgos

| ID  | Riesgo | Descripción | 
|-----|--------|-------------|
| R1  | Falta de experiencia del equipo con tecnologías mobile | El equipo no domina frameworks o buenas prácticas mobile, lo que puede generar errores frecuentes y baja calidad del producto. |
| R2  | Requisitos poco claros o cambiantes | La falta de definición o cambios constantes en los requerimientos generan retrabajo, retrasos y aumento de costos. |
| R3  | UI/UX deficiente | Una mala experiencia de usuario puede dificultar el uso de la aplicación y reducir la adopción por parte de los usuarios. |
| R4  | No considerar seguridad básica | No implementar medidas de seguridad mínimas puede exponer la aplicación a vulnerabilidades y riesgos de datos. |
| R5  | Caídas del servidor | Fallas en la infraestructura pueden provocar interrupciones del servicio, afectando la disponibilidad de la aplicación. |
| R6  | Mala gestión de imágenes (almacenamiento) | El almacenamiento desorganizado o sin control de imágenes puede generar uso excesivo de recursos y afectar el rendimiento. |
| R7  | Costos de infraestructura mayores a lo esperado | Un mal cálculo o crecimiento inesperado del uso puede aumentar los costos operativos, afectando la viabilidad financiera. |
| R8  | Bajo soporte al cliente | Una atención deficiente a los usuarios puede generar insatisfacción, quejas y pérdida de confianza en la aplicación. |
| R10 | Saturación del servidor al crecer usuarios | El aumento de usuarios puede sobrecargar el servidor, causando lentitud o caídas del sistema. |
| R12 | Problemas de compatibilidad mobile (iOS/Android) | Diferencias entre sistemas operativos pueden causar errores o mal funcionamiento en ciertos dispositivos. |
| R13 | Falta de pruebas suficientes | La ausencia de pruebas adecuadas puede permitir que errores lleguen a producción, afectando la calidad del software. |
| R14 | Falta de monitoreo/mantenimiento | No supervisar el sistema impide detectar fallas a tiempo, lo que puede agravar problemas operativos. |

### Matriz de Probabilidad e Impacto

<img width="1278" height="312" alt="image" src="https://github.com/user-attachments/assets/29963f53-57f0-407d-8dab-97d359791dd8" />

### Matriz RACI General del Proyecto

PM (Accountable) → Project Manger, responsable por el proyecto
DEV (Responsible) → Desarrollador, ejecuta la mayoría del trabajo técnico
QA → entra en validación y calidad
OPS → Desarrollador encargado de infraestructura
CL → cliente/usuario como fuente de feedback

| Actividad / Fase                         | R (Responsible) | A (Accountable) | C (Consulted)        | I (Informed)        |
|------------------------------------------|-----------------|-----------------|----------------------|---------------------|
| Definición de requisitos                 | PM              | PM              | CL, DEV              | QA                  |
| Diseño UX/UI                             | DEV             | PM              | CL, QA               | -                   |
| Arquitectura del sistema                 | DEV             | PM              | OPS                  | QA                  |
| Desarrollo backend                       | DEV             | PM              | -                    | QA                  |
| Desarrollo mobile (frontend)             | DEV             | PM              | QA                   | CL                  |
| Integración de funcionalidades           | DEV             | PM              | QA                   | CL                  |
| Gestión de base de datos (SQLite)        | DEV             | PM              | DEV                  | -                   |
| Gestión de almacenamiento (imágenes)     | DEV             | PM              | OPS                  | QA                  |
| Pruebas funcionales                      | QA              | PM              | DEV                  | CL                  |
| Pruebas de usabilidad                    | QA              | PM              | CL                   | DEV                 |
| Corrección de bugs                       | DEV             | PM              | QA                   | CL                  |
| Configuración de infraestructura         | OPS             | PM              | DEV                  | QA                  |
| Despliegue (deployment)                 | OPS             | PM              | DEV                  | CL                  |
| Publicación en tiendas (App Store/Play)  | PM              | PM              | DEV                  | CL                  |
| Monitoreo del sistema                    | OPS             | PM              | DEV                  | QA                  |
| Mantenimiento del software               | DEV             | PM              | OPS                  | CL                  |
| Soporte al cliente                       | PM              | PM              | DEV                  | CL                  |
| Gestión de costos e infraestructura      | PM              | PM              | OPS                  | CL                  |
| Evaluación de métricas y uso             | PM              | PM              | QA, DEV              | CL                  |

###  Mitigación de Riesgos

**R1 – Falta de experiencia del equipo con tecnologías mobile**

Para mitigar este riesgo, se realizará una fase inicial de capacitación en las tecnologías seleccionadas, complementada con pruebas de concepto (PoC) y revisiones técnicas periódicas que permitan detectar errores tempranos y mejorar la calidad del desarrollo.

**R2 – Requisitos poco claros o cambiantes**

Se establecerá un proceso formal de levantamiento de requerimientos mediante historias de usuario y criterios de aceptación claros, junto con reuniones periódicas de validación con Product Owner para asegurar alineación y reducir retrabajos

**R3 – UI/UX deficiente**

Se diseñarán prototipos y _mockups_ antes del desarrollo, los cuales serán validados con usuarios potenciales. Además, se realizarán pruebas de usabilidad para ajustar la experiencia antes de su implementación final.

**R4 – No considerar seguridad básica**

Se implementarán medidas de seguridad esenciales como validación de entradas, autenticación segura y control de accesos, con el fin de reducir vulnerabilidades en la aplicación.

**R5 – Caídas del servidor**

Se configurarán mecanismos básicos de monitoreo, reinicio automático del servicio y copias de seguridad periódicas, además de un plan de recuperación que permita restaurar el sistema rápidamente ante fallos.

**R6 – Mala gestión de imágenes (almacenamiento)**

Se definirá una estructura organizada para el almacenamiento de imágenes, incluyendo **límites de tamaño** para evitar el crecimiento descontrolado del almacenamiento.

**R7 – Costos de infraestructura mayores a lo esperado**

Se realizará un monitoreo constante del consumo de recursos y revisiones periódicas del uso, permitiendo ajustar la infraestructura antes de que los gastos se vuelvan críticos.

**R8 – Bajo soporte al cliente**

Se establecerán canales claros de atención al usuario y documentación básica (como preguntas frecuentes), con el fin de mejorar la experiencia del usuario y la percepción del servicio.

**R10 – Saturación del servidor al crecer usuarios**

Se realizará monitoreo del rendimiento del servidor y se definirá un plan de escalamiento que permita aumentar recursos solo si es necesario.

**R12 – Problemas de compatibilidad mobile (iOS/Android)**

Se llevarán a cabo pruebas en distintos dispositivos y versiones de sistemas operativos, asegurando que la aplicación funcione correctamente en los entornos más utilizados por los usuarios.

**R13 – Falta de pruebas suficientes**

Se definirá un plan de pruebas que incluya: pruebas unitarias, pruebas automatizadas, validaciones funcionales y pruebas antes de cada despliegue, reduciendo la probabilidad de errores en producción.

**R14 – Falta de monitoreo/mantenimiento**

Se establecerán rutinas periódicas de revisión del sistema y monitoreo básico que permitan detectar y corregir problemas antes de que afecten a los usuarios.





## Sección 6

## Pruebas de usabilidad | Protocolo de investigación de usuarios

**Nombre del proyecto:** Autocon

---

## 1. Objetivo principal

Evaluar la experiencia de usuario en la aplicación móvil AutoCon, analizando qué tan intuitiva resulta la interacción con los formularios de inspección y qué tan fácilmente los usuarios comprenden y ejecutan las funciones principales del sistema en un contexto de uso real de manera eficaz, eficiente y satisfactoria.

---

## 2. Metodología

La prueba se llevará a cabo mediante sesiones moderadas con usuarios finales, es decir supervisores técnicos y socios, iniciando con una fase de planeación donde se definirán tareas concretas que son críticas dentro de la aplicación. Posteriormente, se realizará el reclutamiento de entre 2 y 4 participantes que correspondan al perfil real de uso del sistema. Las sesiones se realizarán en un entorno controlado donde cada participante utilizará su propio dispositivo móvil. Antes de comenzar, se instalará el aplicativo en cada dispositivo, verificando permisos necesarios (almacenamiento, cámara, etc.) para garantizar que la interacción sea lo más cercana posible al contexto real de uso.

Durante la sesión, se le pedirá al usuario ejecutar tareas específicas sin recibir ayuda del evaluador, mientras se registran métricas como el tiempo que tarda en completar cada tarea, la cantidad de errores cometidos y los puntos donde presenta dudas o interrupciones. Se utilizará un cronómetro para medir el tiempo desde que el usuario inicia la tarea hasta que la completa correctamente. Al finalizar cada tarea, se realizarán preguntas puntuales sobre la experiencia (facilidad, confusión, confianza en el sistema). Finalmente, se recopilarán todos los datos obtenidos para analizarlos, identificando patrones de comportamiento, dificultades recurrentes y posibles mejoras en la usabilidad del sistema.

### Equipos y herramientas

- 1 computador
- 3 dispositivos móviles (Android/iOS)
- Cronómetro
- Software de grabación de pantalla

---

## 3. Logística de la prueba

| Campo | Detalle |
|---|---|
| **Lugar** | Zona de construcción (futuro edificio Treebal), Los Balsos n. 1, El Poblado, Medellín |
| **Fecha** | 15 de mayo de 2026 |
| **Hora** | 9:00 a.m. |

### Agenda

1. Preparación de la prueba
2. Inicio de la prueba con usuarios
3. Entrega de incentivo

### Roles y responsabilidades

| Rol | Responsabilidad |
|---|---|
| **Moderador de la prueba** | Dirige la sesión de usabilidad. Explica el objetivo, da las instrucciones de cada tarea y guía al usuario sin intervenir en sus decisiones. Se asegura de que la sesión fluya correctamente y que el usuario se sienta cómodo. |
| **Encargado de medir tiempos y métricas** | Mide el desempeño del usuario durante la prueba. Registra el tiempo de ejecución de cada tarea, la tasa de éxito, la cantidad de errores y si el usuario necesitó ayuda. |
| **Encargado del sistema** | Garantiza que la aplicación funcione correctamente durante la prueba. Prepara el entorno, configura cuentas de prueba y resuelve posibles fallos técnicos que puedan afectar la sesión. |
| **Encargado de documentar** | Recopila toda la información de la sesión: fotos, videos y notas sobre comentarios del usuario, percepciones, dificultades y nivel de satisfacción para su posterior análisis. |
| **Usuarios finales (4)** | Realizan las tareas dentro de la prueba. Interactúan con la aplicación de forma natural, siguiendo las instrucciones dadas y aportando retroalimentación sobre su experiencia. |

---

## 4. Muestra

**Socios:** Profesionales independientes del sector construcción que gestionan documentación técnica y requieren herramientas que les permitan organizar información y generar reportes claros para sus clientes.

**Supervisores técnicos:** Profesionales encargados de verificar en obra el cumplimiento normativo, con alta carga documental y necesidad de registrar información en campo de forma rápida y confiable.

---

## 5. Flujo de actividades de una sesión

### Introducción al usuario
- Contextualización del usuario
- Describir de forma general qué se busca evaluar
- Instrucciones generales sobre la prueba
- Aclarar que el evaluador no dará ayuda durante las tareas

### Preparación del entorno y revisión técnica
- Instalación de la aplicación en el dispositivo móvil del usuario
- Verificación de permisos necesarios (almacenamiento, cámara)
- Confirmación de acceso correcto al sistema
- Preparación de herramientas de medición
- Firma del consentimiento informado

### Ejecución de la sesión
- Presentación de cada tarea de forma individual
- Lectura del escenario e instrucción al usuario
- Inicio de medición de tiempo desde que el usuario comienza
- Observación y registro de métricas
- Aplicación de preguntas durante y después de la prueba (oral/forms) 
[link al formulario](https://forms.cloud.microsoft/r/chTLtk2iYw) 
<img width="150" alt="image" src="https://github.com/user-attachments/assets/e7bb6aa3-47ad-489a-8260-26d68400c201" />


### Cierre
- Entrega de incentivo
- Agradecimiento y cierre

---

## 6. Hipótesis

---

### Hipótesis 1

> Si se ubica la funcionalidad de anexar imágenes al final del formulario en lugar de integrarla en cada campo, entonces los usuarios podrán completar primero la información textual y luego adjuntar evidencia visual de forma más organizada, lo que resultará en una **reducción del tiempo de diligenciamiento en al menos un 20%** y menos interrupciones durante el proceso, para mejorar la fluidez y concentración del usuario en campo.

#### Preguntas previas

- ¿Cómo sueles registrar evidencia visual cuando realizas una inspección?
- ¿En qué momento del proceso acostumbras a tomar o adjuntar fotos?
- ¿Qué tan importante consideras incluir imágenes dentro de un formulario técnico?

#### Tarea 1

**Escenario:** Usted está realizando una inspección técnica y ya ha diligenciado toda la información del formulario. Ahora necesita adjuntar evidencia fotográfica del estado de la obra (por ejemplo, grietas, materiales o estructuras específicas) para complementar el reporte.

**Instrucción:** Complete el formulario y, al finalizar, adjunte dos imágenes desde su dispositivo que representen la evidencia de la inspección.

#### Preguntas posteriores

- ¿Si pudieras cambiar algo del proceso de agregar imágenes, qué sería?
- ¿Hubo algún momento en el que no supieras qué hacer?

#### Criterios de evaluación

| Criterio | Meta |
|---|---|
| Usuarios que completan la tarea correctamente | 3 de 4 |
| Usuarios que la completan en 3–5 minutos | 2 de 4 |

---

### Hipótesis 2

> Si se mejora la organización del formulario mediante una estructura clara en formularios largos a través de **barras de progreso** y se aumenta la visibilidad de los botones principales (como guardar y enviar) durante todo el proceso, entonces los usuarios podrán diligenciar y gestionar el formulario de manera más fluida sin perderse ni desplazarse innecesariamente, lo que resultará en una **reducción del tiempo total de diligenciamiento en al menos un 25%** y una **tasa de finalización ≥ 90%**, para mejorar la eficiencia y experiencia de uso en dispositivos móviles en campo.

#### Preguntas previas

- ¿Qué te ayuda a no perderte cuando estás usando una aplicación con varios pasos?
- ¿Qué te ayuda a entender cuánto te falta para terminar una tarea en una app?

#### Tarea 2

**Escenario:** Usted está realizando una inspección técnica y ya ha diligenciado toda la información del formulario. Ahora necesita adjuntar evidencia fotográfica del estado de la obra (por ejemplo, grietas, materiales o estructuras específicas) para complementar el reporte.

**Instrucción:** Diligencie el formulario asegurándose de completar todas las secciones y realice la acción necesaria para guardarlo o finalizarlo.

#### Preguntas posteriores

- ¿Cómo te diste cuenta de cuánto te faltaba por completar?
- Si tuvieras que hacer esta tarea varias veces en el día, ¿qué cambiarías para hacerla más ágil?

#### Criterios de evaluación

| Criterio | Meta |
|---|---|
| Usuarios que encuentran guardar/finalizar sin ayuda | 3 de 4 |
| Errores por usuario durante la tarea | Máximo 3 |
| Usuarios que completan la tarea sin solicitar ayuda | 3 de 4 |


## Sección 7

###  Pruebas Automáticas de Software

## a) HU 04 - Anexar imágenes a los formularios

| Funcionalidad | Tipo de Prueba | Justificación |
|--------------|---------------|--------------|
| Selección de imágenes desde la galería | E2E (Happy Path) | Se valida el flujo completo desde que el usuario selecciona imágenes hasta que estas se cargan correctamente en el formulario. |
| Previsualización de imágenes antes de enviar | Escenarios (Happy Path) | Permite validar el comportamiento desde la perspectiva del usuario, asegurando que las imágenes seleccionadas se visualizan correctamente antes de enviarlas. |
| Validación de formato de imagen (JPG, PNG) | Unitarias (Flujo Alternativo) | Se valida de forma aislada que el sistema rechace formatos no permitidos, garantizando la integridad de los datos. |
| Validación de tamaño máximo (5MB) | Unitarias (Flujo Alternativo) | Se prueba la lógica que controla el tamaño de archivos para evitar sobrecarga del sistema. |
| Eliminación de imágenes antes de enviar [CP07](https://github.com/users/Figs0203/projects/7/views/1?pane=issue&itemId=167823967&issue=Figs0203%7CAutoCon%7C30) | Integración (Happy Path) | Se valida la interacción entre frontend y backend para asegurar que la imagen se elimina correctamente del formulario. |
| Almacenamiento y asociación de imágenes al formulario  | Integración (Happy Path y Alternativo) | Se verifica que las imágenes se guarden correctamente y se manejen errores de carga como fallos del servidor o red. |


### Evidencia

Las pruebas implementadas se encuentran en el archivo [tests/test_imagenes.py](https://github.com/Figs0203/AutoCon/blob/feature/test_part/autocon-server/formats/tests/test_imagenes.py).

<img width="1578" height="315" alt="image" src="https://github.com/user-attachments/assets/90c1cf3e-9dd0-40b1-8140-c2547b059dbb" />

---
## b) HU-19 Generar reporte PDF

| Funcionalidad | Tipo de Prueba | Justificación |
|--------------|---------------|---------------|
| Generación de PDF de formulario finalizado | Escenarios (Happy Path) | Se valida que el sistema genere correctamente un archivo PDF a partir de un formulario en estado ENVIADO, verificando la estructura del archivo (firma %PDF), los encabezados HTTP y el tiempo de respuesta menor a 5 segundos, cumpliendo requisitos funcionales y de rendimiento. |
| Generación de PDF con datos imperfectos (firmas inválidas) | Integración (Happy Path) | Se verifica que el sistema tolere errores en datos opcionales como firmas en base64 inválido, generando el PDF sin fallar, lo que garantiza robustez ante inconsistencias en los datos. |
| Generación de PDF para instancia inexistente | Unitarias (Flujo Alternativo) | Se valida que el sistema maneje correctamente la solicitud de un recurso inexistente, retornando un error controlado (404) sin afectar la estabilidad del sistema. |
| Restricción de generación solo para formularios finalizados | Escenarios (Flujo Alternativo) | Se valida que el sistema permita generar PDF únicamente para formularios en estado ENVIADO, evitando la generación de documentos incompletos y garantizando consistencia en la información reportada. |
| Inclusión de datos del usuario en el PDF | Integración (Flujo Alternativo) | Se verifica que el PDF generado incluya información del usuario responsable de la inspección, validando que el contenido del documento cumpla con los requisitos funcionales establecidos. |


### Evidencia

Las pruebas implementadas se encuentran en el archivo [formats/tests/test_reporte_pdf.py](https://github.com/Figs0203/AutoCon/blob/feature/test_part_sprint/autocon-server/formats/tests/test_reporte_pdf.py).

<img width="1865" height="284" alt="image" src="https://github.com/user-attachments/assets/792f55b2-7a8f-4720-9967-df3d38be5973" />

Luego de correr las pruebas, se corrigen los errores y bugs para asegurar la calidad del software 
---


## b) HU-14 - Guardar automáticamente progreso del formulario

| Funcionalidad | Tipo de Prueba | Justificación |
|--------------|---------------|--------------|
| Guardado automático del formulario [CP09](https://github.com/users/Figs0203/projects/7/views/1?pane=issue&itemId=167929308&issue=Figs0203%7CAutoCon%7C35) | Integración (Happy Path) | Se valida la interacción entre frontend y backend para guardar datos automáticamente sin intervención del usuario. |
| Recuperación del progreso guardado [CP17](https://github.com/users/Figs0203/projects/7/views/1?pane=issue&itemId=168653129&issue=Figs0203%7CAutoCon%7C45) | E2E (Happy Path) | Se valida el flujo completo donde el usuario vuelve a abrir el formulario y recupera la información previamente guardada. |
| Error en guardado automático | Integración (Flujo Alternativo) | Permite validar que el sistema maneje correctamente fallos del servidor o red. |
| Pérdida de conexión / cierre inesperado [CP19](https://github.com/users/Figs0203/projects/7/views/1?pane=issue&itemId=168404615&issue=Figs0203%7CAutoCon%7C42) | Escenarios (Flujo Alternativo) | Simula condiciones reales donde el usuario abandona el formulario y se valida que los datos no se pierdan. |


### Evidencia

Las pruebas implementadas se encuentran en el archivo [tests/test_autoguardado.py](https://github.com/Figs0203/AutoCon/blob/feature/test_part/autocon-server/formats/tests/test_autoguardado.py).

<img width="1340" height="297" alt="image" src="https://github.com/user-attachments/assets/c9c72694-7874-41aa-8d17-596da231867e" />
---

## c) HU-07 - Renombrar formulario

| Funcionalidad | Tipo de Prueba | Justificación |
|--------------|---------------|--------------|
| Editar nombre antes de guardar [CP22](https://github.com/users/Figs0203/projects/7/views/1?pane=issue&itemId=180447615&issue=Figs0203%7CAutoCon%7C51)| Integración (Happy Path) | Se valida que el nombre pueda asignarse correctamente antes de persistir el formulario. |
| Editar nombre después de guardar | Integración (Happy Path) | Se verifica la actualización del nombre en la base de datos. |
| Validación de nombre inválido | Unitarias (Flujo Alternativo) | Permite validar reglas de negocio como longitud y caracteres. |
| Visualización en la lista de formularios [CP22](https://github.com/users/Figs0203/projects/7/views/1?pane=issue&itemId=180447615&issue=Figs0203%7CAutoCon%7C51)| E2E (Flujo Alternativo/Validación) | Se valida que el cambio se refleje correctamente en el sistema completo. |


### Evidencia

Las pruebas implementadas se encuentran en el archivo [formats/tests/test_nombre_formulario.py](https://github.com/Figs0203/AutoCon/blob/main/autocon-server/formats/tests/test_nombre_formulario.py).

<img width="1660" height="322" alt="image" src="https://github.com/user-attachments/assets/a4c56f91-b077-49fb-b0f1-f7b002c8f5d5" />


---
## d) HU-15 Continuar formulario desde el último punto guardado

| Funcionalidad | Tipo de Prueba | Justificación |
|--------------|---------------|--------------|
| Guardado de formulario como borrador  [CP09](https://github.com/Figs0203/AutoCon/issues/35)| Unitarias y Escenarios (Happy path) | Se valida la lógica de persistencia del estado del formulario en backend, asegurando que los datos parciales se almacenan correctamente con estado pending sin requerir completitud total |
| Validación de restricciones al guardar borrador [CP09](https://github.com/Figs0203/AutoCon/issues/35) | Unitarias (Flujo Alternativo) | Se valida que el sistema rechace intentos de guardado cuando los datos mínimos requeridos no están presentes, asegurando consistencia del modelo de datos |
| Recuperación de formulario en estado pendiente [CP17](https://github.com/users/Figs0203/projects/7/views/1?pane=issue&itemId=168653129&issue=Figs0203%7CAutoCon%7C45) | Integración (Happy path) | Se valida la interacción entre la capa de API y la base de datos para reconstruir el estado previo del formulario sin pérdida de información. |
| Reanudación de formulario con datos persistidos [CP17](https://github.com/users/Figs0203/projects/7/views/1?pane=issue&itemId=168653129&issue=Figs0203%7CAutoCon%7C45) | Escenarios (Happy Path) | Se valida que el usuario pueda continuar exactamente desde el último estado guardado sin reinicialización de campos. |


### Evidencia

Las pruebas implementadas se encuentran en el archivo [tests/test_ultimo_punto_guardado.py
.py](https://github.com/Figs0203/AutoCon/blob/feature/test_part/autocon-server/formats/tests/test_ultimo_punto_guardado.py).

<img width="1565" height="273" alt="image" src="https://github.com/user-attachments/assets/f4cdbfb0-cd16-4ef4-a76d-c92403d95c94" />

---

## e) HU-02 Inicio de sesión

| Funcionalidad | Tipo de Prueba | Justificación |
|--------------|---------------|---------------|
| Inicio de sesión exitoso [CP06](https://github.com/users/Figs0203/projects/7/views/1?pane=issue&itemId=167813592&issue=Figs0203%7CAutoCon%7C29) | Escenarios (Happy Path) | Se valida el flujo correcto de autenticación cuando el usuario ingresa credenciales válidas y el sistema permite acceso a la aplicación. |
| Mantenimiento de sesión activa | Integración (Happy Path) | Se valida que el sistema mantenga la autenticación del usuario durante la navegación sin cierre de sesión. |
| Validación de campos vacíos | Unitarias (Flujo Alternativo) | Se asegura que el sistema bloquee el login si el usuario no ingresa correo o contraseña. |
| Credenciales inválidas [CP16](https://github.com/users/Figs0203/projects/7/views/1?pane=issue&itemId=168647067&issue=Figs0203%7CAutoCon%7C44) | Escenarios (Flujo Alternativo) | Se valida que el sistema rechace accesos con credenciales incorrectas y muestre mensaje de error adecuado. |

### Evidencia

Las pruebas implementadas se encuentran en el archivo [users/tests/test_inicio_sesion.py](https://github.com/Figs0203/AutoCon/blob/feature/test_part/autocon-server/users/tests/test_inicio_sesion.py).

<img width="1628" height="300" alt="image" src="https://github.com/user-attachments/assets/b63bccc5-444a-46b3-a81e-85fff1d80b1a" />

---

## f) HU-01 Registro de usuario


| Funcionalidad | Tipo de Prueba | Justificación |
|--------------|---------------|---------------|
| Registro exitoso de usuario [CP01](https://github.com/users/Figs0203/projects/7?pane=issue&itemId=167601740&issue=Figs0203%7CAutoCon%7C24) | Escenarios (Happy Path) | Se valida el flujo completo de creación de usuario con datos válidos, incluyendo persistencia en base de datos y respuesta correcta del sistema. |
| Redirección al login tras registro exitoso | Integración (Happy Path) | Se valida que después de crear la cuenta, el sistema redirige correctamente al usuario a la pantalla de inicio de sesión. |
| Validación de formato de correo (dominio permitido) [CP02](https://github.com/users/Figs0203/projects/7?pane=issue&itemId=167605400&issue=Figs0203%7CAutoCon%7C25) | Unitarias (Flujo Alternativo) | Se asegura que solo se permitan correos con dominio tipinterventoria.com, evitando registros inválidos. |
| Validación de datos incorrectos o incompletos [CP02](https://github.com/users/Figs0203/projects/7?pane=issue&itemId=167605400&issue=Figs0203%7CAutoCon%7C25) | Unitarias (Flujo Alternativo) | Se valida que el sistema rechace contraseñas cortas, campos vacíos y correos duplicados para mantener la integridad de los datos. |

### Evidencia


Las pruebas implementadas se encuentran en el archivo [users/tests/test_registro.py](https://github.com/Figs0203/AutoCon/blob/feature/test_part/autocon-server/users/tests/test_registro.py).

<img width="1768" height="321" alt="image" src="https://github.com/user-attachments/assets/e53e60cb-3158-4b6b-b04e-9775f56f2f4f" />

---

## g) HU-08 Eliminar formularios no usados

| Funcionalidad | Tipo de Prueba | Justificación |
|--------------|---------------|---------------|
| Eliminación exitosa de formulario | Escenarios (Happy Path) | Se valida el flujo completo donde el usuario elimina un formulario existente y este se elimina correctamente de la base de datos. |
| Actualización del listado tras eliminación | Integración (Happy Path) | Se verifica que el listado de formularios refleje inmediatamente la eliminación realizada. |
| Intento de eliminar formulario inexistente | Unitarias (Flujo Alternativo) | Se valida que el sistema maneje correctamente errores cuando el recurso no existe. |
| Eliminación por usuario no autorizado | Integración (Flujo Alternativo) | Se valida que el sistema restrinja la operación de eliminación a usuarios con permisos adecuados, evitando accesos no autorizados y garantizando la seguridad y control de acceso sobre los recursos. |

### Evidencia

Las pruebas implementadas se encuentran en el archivo [formats/tests/test_form_no_usados.py](https://github.com/Figs0203/AutoCon/blob/feature/test_part_sprint/autocon-server/formats/tests/test_form_no_usados.py).

<img width="1878" height="422" alt="image" src="https://github.com/user-attachments/assets/8224a9bf-fa52-4c06-b175-782d139bc930" />

---

## h) HU-09 — Buscar formularios mediante filtros

| Funcionalidad | Tipo de Prueba | Justificación |
|--------------|---------------|---------------|
| Filtro de formularios por nombre [CP12](https://github.com/users/Figs0203/projects/7?pane=issue&itemId=167932942&issue=Figs0203%7CAutoCon%7C36) | Escenarios (Happy Path) | Se valida que el usuario pueda realizar búsquedas por texto sobre el nombre del formulario, verificando que el sistema filtre correctamente los resultados y retorne únicamente los registros que coinciden con el criterio ingresado. |
| Filtro de formularios por estado [CP13](https://github.com/users/Figs0203/projects/7?pane=issue&itemId=167935930&issue=Figs0203%7CAutoCon%7C37) | Integración (Happy Path) | Se verifica que el sistema permita aplicar filtros por estado (BORRADOR, ENVIADO), asegurando que los resultados devueltos correspondan únicamente al estado solicitado y manteniendo coherencia en los datos presentados. |
| Búsqueda sin resultados y tiempo de respuesta | Performance (Flujo Alternativo) | Se valida que el sistema maneje correctamente búsquedas sin coincidencias, retornando una respuesta estructurada y manteniendo un tiempo de respuesta menor a 3 segundos, garantizando una experiencia de usuario eficiente incluso en casos sin resultados. |

### Evidencia

Las pruebas implementadas se encuentran en el archivo [formats/tests/test_busqueda_filtros.py](https://github.com/Figs0203/AutoCon/blob/feature/test_part_sprint/autocon-server/formats/tests/test_busqueda_filtros.py).

<img width="1902" height="462" alt="image" src="https://github.com/user-attachments/assets/d5a90dfa-c4dc-4a38-a3de-2bb03be2b732" />

 Luego de realizar las prueba, se agregan mejoras para pasar el pull request y que se asegure la calidad del software

<img width="1658" height="422" alt="image" src="https://github.com/user-attachments/assets/7e043321-35ae-4b7f-8d60-642fdad8665e" />



---

## i) HU-16 — Finalizar formulario diligenciado

| Funcionalidad | Tipo de Prueba | Justificación |
|--------------|---------------|---------------|
| Finalización exitosa del formulario [CP20](https://github.com/users/Figs0203/projects/7?pane=issue&itemId=168661373&issue=Figs0203%7CAutoCon%7C46) | Escenarios (Happy Path) | Se valida el flujo completo donde un formulario correctamente diligenciado (incluyendo campos obligatorios y firmas) es enviado exitosamente, verificando la persistencia de datos y el cambio de estado a ENVIADO en la base de datos. |
| Persistencia y cambio de estado del formulario | Integración (Happy Path) | Se verifica que el backend almacene correctamente la información enviada y actualice el estado del formulario, asegurando coherencia entre los datos y su estado final. |
| Bloqueo de envío por campos incompletos [CP21](https://github.com/users/Figs0203/projects/7?pane=issue&itemId=168662118&issue=Figs0203%7CAutoCon%7C47) | Unitarias (Flujo Alternativo) | Se valida que el sistema detecte la ausencia de campos obligatorios y firmas requeridas, bloqueando el envío y retornando errores estructurados que garantizan la integridad de los datos. |
| Restricción de edición tras finalización | Integración (Flujo Alternativo) | Se valida que un formulario en estado ENVIADO no pueda ser modificado posteriormente, asegurando la inmutabilidad de la información registrada y evitando alteraciones indebidas. |

### Evidencia

Las pruebas implementadas se encuentran en el archivo [formats/tests/test_finalizar_form.py](https://github.com/Figs0203/AutoCon/blob/feature/test_part_sprint/autocon-server/formats/tests/test_finalizar_form.py).

<img width="1813" height="397" alt="image" src="https://github.com/user-attachments/assets/cc47bd38-f037-46f3-aee3-678966c654c6" />


---

## j) HU-13 — Diligenciar formularios de inspección

| Funcionalidad | Tipo de Prueba | Justificación |
|--------------|---------------|---------------|
| Selección de formato técnico [CP11](https://github.com/users/Figs0203/projects/7?pane=issue&itemId=167910167&issue=Figs0203%7CAutoCon%7C34) | Escenarios (Happy Path) | Se valida que el usuario pueda consultar la lista de formatos disponibles y acceder al detalle de un formato específico, garantizando que el sistema provee correctamente la información necesaria para iniciar el diligenciamiento. |
| Diligenciamiento y guardado como borrador [CP07](https://github.com/users/Figs0203/projects/7?pane=issue&itemId=167823967&issue=Figs0203%7CAutoCon%7C30) | Integración (Happy Path) | Se verifica que el sistema permita almacenar respuestas parciales en la base de datos en estado BORRADOR, asegurando la persistencia de datos y permitiendo al usuario continuar el proceso posteriormente sin pérdida de información. |
| Envío de formulario sin completar campos obligatorios [CP08](https://github.com/users/Figs0203/projects/7?pane=issue&itemId=167901955&issue=Figs0203%7CAutoCon%7C31) | Unitarias (Flujo Alternativo) | Se valida que el sistema bloquee el envío cuando faltan campos obligatorios definidos en el schema, retornando errores estructurados que garantizan la integridad y completitud de la información antes de su envío definitivo. |

### Evidencia

Las pruebas implementadas se encuentran en el archivo [formats/tests/test_diligenciamiento.py](https://github.com/Figs0203/AutoCon/blob/feature/test_part_sprint/autocon-server/formats/tests/test_diligenciamiento.py).

<img width="1807" height="392" alt="image" src="https://github.com/user-attachments/assets/9692b7d0-9cd0-4dc1-bfaa-1a29c3585f2d" />

---

## k) HU-06 — Visualización de formatos técnicos
| Funcionalidad | Tipo de Prueba | Justificación |
|--------------|---------------|---------------|
| Visualización de plantillas disponibles [CP10](https://github.com/users/Figs0203/projects/7?pane=issue&itemId=167908239&issue=Figs0203%7CAutoCon%7C33) | Escenarios (Happy Path) | Se valida que el sistema liste correctamente únicamente los formatos activos disponibles para el usuario, filtrando aquellos inactivos, lo cual garantiza que solo se presenten opciones válidas para su uso. |
| Visualización del detalle de un formato [CP15](https://github.com/users/Figs0203/projects/7?pane=issue&itemId=168638218&issue=Figs0203%7CAutoCon%7C43) | Integración (Happy Path) | Se verifica que el usuario pueda acceder al detalle de un formato activo, validando la correcta comunicación con el backend y la estructura de los datos retornados (como el schema del formulario). |
| Selección de formato no disponible (formato inactivo) | Unitarias (Flujo Alternativo) | Se valida que el sistema rechace el acceso a formatos inactivos o no disponibles, retornando un error controlado (404), lo que garantiza consistencia en la disponibilidad de recursos. |

### Evidencia

Las pruebas implementadas se encuentran en el archivo [formats/tests/test_visualizar_form.py](https://github.com/Figs0203/AutoCon/blob/feature/test_part_sprint/autocon-server/formats/tests/test_visualizar_form.py).
<img width="1779" height="429" alt="image" src="https://github.com/user-attachments/assets/d975580d-bc82-416f-abab-2d21021b607d" />



