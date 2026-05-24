# Entregables Sprint 3 



## 1. Caso de Negocio (Tercera versión – Final)

Actualizar el documento en la Wiki con el **Esquema del Caso de Negocio** completo.

### Sección 6. Viabilidad del Proyecto

#### Análisis
- ¿El análisis demuestra si el proyecto es viable técnica y operativamente según la información presentada?

Se puede decir que sí. Técnicamente, el backend corre en un contenedor Docker sobre una máquina en Azure, lo que garantiza aislamiento, escalabilidad y disponibilidad. También teniendo en cuenta que el frontend opera de forma independiente y permite la instalación de la app móvil. Operativamente, la plataforma ya está en funcionamiento con dos roles diferenciados, formularios digitales y generación de PDFs. 

#### Conclusión
- ¿La conclusión del Caso de Negocio es coherente con el análisis de viabilidad y costo-beneficio del proyecto?

Sí. El uso de Azure con Docker optimiza costos al evitar infraestructura física propia. La arquitectura desacoplada (backend independiente del frontend) reduce riesgos operativos y facilita el mantenimiento. Destacando su objetivo clave, pasar del diligenciamiento físico al digital, para así garantizar una mejor gestión y reducir alguna pérdida de datos. Todos aquellos formularios se guardaran en nuestro docker.


## 2. Resultados de Pruebas de Usabilidad

### Ejecución de Pruebas de Usabilidad

#### Protocolo

- **¿Se aplicaron todas las tareas definidas en el protocolo tal como estaban planteadas?**
Sí. Se ejecutaron las dos tareas definidas en el protocolo de pruebas: la Prueba #1 (completar el formulario y adjuntar 2 imágenes) y la Prueba #2 (diligenciar completamente el formulario y guardarlo o enviarlo). Ambas se llevaron a cabo en el entorno real del proyecto Treebal (Calle 12 Sur #25-163, Los Balsos, Medellín), lo que permitió simular condiciones auténticas de uso de la aplicación.

<img width="1280" height="960" alt="image" src="https://github.com/user-attachments/assets/ab5e82ed-cbcc-4460-8fa6-03cf873265b7" />


- **¿Se reclutaron y utilizaron participantes que representen al público objetivo definido?**
Sí. Los participantes incluyeron 2 Supervisores (Nicolas Garcia y Manuela Garcia) y 1 Socio/Product Owner (Tatiana de la Rosa), perfiles directamente relacionados con los roles que utilizarán la aplicación en campo. Esto garantizó que los resultados reflejaran el comportamiento real del público objetivo. Adicionalmente, se utilizaron diferentes dispositivos móviles (iOS y Android, tablets y teléfonos celulares) para cubrir la diversidad tecnológica de los usuarios.

- **¿Se formularon correctamente las preguntas de seguimiento o entrevista posterior según el protocolo?**
Sí. Tras cada prueba se aplicó un cuestionario estructurado con preguntas de seguimiento pertinentes a cada tarea. Para la Prueba #1 se indagó sobre tiempo empleado, posibles cambios al proceso de adjuntar imágenes y momentos de confusión. Para la Prueba #2 se preguntó sobre completitud de la tarea, necesidad de ayuda, percepción del progreso dentro del formulario y sugerencias de mejora para agilizar tareas repetitivas. Las preguntas fueron abiertas y cerradas, permitiendo capturar tanto métricas cuantitativas como percepciones cualitativas.

<img width="956" height="696" alt="image" src="https://github.com/user-attachments/assets/fd37fd98-e726-418a-bdae-8ee606b58488" />



#### Resultado

- **¿Se recopilaron los datos esperados (tiempos, errores, satisfacción, observaciones)?**
Sí. En la Prueba #1 se recopilaron datos de tasa de éxito (2/2 usuarios completaron correctamente), tiempos de ejecución (todos en el rango de 3–5 minutos) y observaciones cualitativas sobre el proceso de adjuntar imágenes. En la Prueba #2 se midió la tasa de completitud (2/3 correctamente, 1/3 parcialmente), la necesidad de ayuda externa (0/3 usuarios la requirieron) y se recogieron respuestas abiertas sobre la percepción de la barra de progreso y sugerencias de mejora. Los datos fueron suficientes para trazar conclusiones tanto de usabilidad funcional como de experiencia de usuario.

- **¿Se hizo un correcto análisis de los resultados y se plantearon conclusiones congruentes?**
Sí. El análisis derivó en insights accionables y coherentes con los datos obtenidos. Para la Prueba #1 se identificó que la funcionalidad es clara y útil, y se propuso como mejora futura la opción de tomar fotos directamente desde la app, necesidad emergente del contexto de trabajo de campo. Para la Prueba #2 el análisis detectó que la barra de progreso fue determinante para la correcta navegación, y se formularon recomendaciones concretas: incorporar un índice o subsecciones para formularios extensos (+40 campos), optimizar los campos de selección y mejorar las unidades de medida disponibles. Las conclusiones son congruentes con las dificultades observadas y apuntan directamente a mejoras de la próxima iteración.

<img width="946" height="971" alt="image" src="https://github.com/user-attachments/assets/d15e3b49-d3c1-4406-80a1-f547f3953f66" />



## 3. Manual de Usuario

El manual de usuario de AutoCon documenta paso a paso el uso de todas 
las funciones principales de la aplicación, con lenguaje accesible para 
el público objetivo e incluye capturas de pantalla, ejemplos visuales y 
diagramas que facilitan la comprensión.

→ [Ver Manual de Usuario — AutoCon](https://lauraindabur.github.io/manual-autocon/)


## 4. Despliegue de la Aplicación

El despliegue de esta aplicación se ha realizado siguiendo el diagrama de arquitectura (cliente-servidor) y componentes planteados desde el Sprint 0, para esto se ha usado una *Máquina de Virtual Azure* con sistema operativo *Linux Ubuntu* versión 24.04, aqui se ha montado un contenedor de *docker* siguiendo una arquitectura tipo *monolito* con todo el backend de servidor y la base de datos. Para el cliente móvil se ha creado una landing page estática con manual de usuario y link de descarga para el *archivo compilado* .apk que nos provee *Expo*, una vez descargado e instalado en el dispositivo móvil es posible realizar el registro y/o inicio de sesión para realizar todas las peticiónes que llegan directamente a la ip pública de Azure. 

Link para descargar la app: [Autocon](https://expo.dev/accounts/usr9583/projects/autocon-mobile/builds/7bdc465f-03be-44d3-b8e1-984a2fa07d2b)

## 5. Desarrollo de Código – Sprint 3

**MVP funcional** con las funcionalidades planeadas para el Sprint 3 en el repositorio.

### Cumplimiento Funcional para este sprint

| HU | Historia de Usuario | Descripción | Issues relacionados | Complejidad |
|---|---|---|---|---|
| HU-05 | Visualizar usuarios registrados | Como socio, quiero ver la lista de usuarios registrados con nombre, rol y fecha de registro, para gestionar quiénes tienen acceso a la plataforma. | [#8](https://github.com/Figs0203/AutoCon/issues/8) | Media |
| HU-17 | Archivar formularios antiguos | Como socio, quiero archivar formularios antiguos para mantener organizado el sistema sin perder información histórica. Incluye opción de desarchivar y sección de formularios archivados. | [#18](https://github.com/Figs0203/AutoCon/issues/18) | Media |
| HU-21 | Barra de progreso en formulario guardado | Como usuario que retoma un formulario parcialmente diligenciado, quiero ver una barra de progreso que indique hasta dónde completé el formulario para continuar sin buscarlo manualmente. | [#64](https://github.com/Figs0203/AutoCon/issues/64) · Resuelve [BUG-02 #49](https://github.com/Figs0203/AutoCon/issues/49) · Relacionado con [HU-15 #16](https://github.com/Figs0203/AutoCon/issues/16) | Media |


---

### Pruebas automáticas para las HUs

### HU-05 Visualizar usuarios registrados

| Funcionalidad | Tipo de Prueba | Justificación |
|---|---|---|
| Visualización de lista de usuarios por un Socio | Escenarios (Happy Path) | Se valida que un usuario autenticado con el rol de Socio obtenga exitosamente (status 200) la lista de usuarios del sistema con los campos requeridos (nombre, rol, fecha de registro), asegurando la función principal. |
| Consulta de usuarios sin registros existentes | Escenarios (Flujo Alternativo) | Se verifica el comportamiento del sistema cuando no hay usuarios en la base de datos (además del consultante), garantizando que retorne un status 200 con una lista vacía o mensaje informativo sin producir errores en el backend. |
| Restricción de acceso para roles no permitidos | Integración / Seguridad (Flujo Alternativo) | Se prueba que un usuario con rol distinto (Supervisor Técnico) reciba un error de acceso denegado (status 403 Forbidden) al intentar acceder a esta lista, validando la integridad del control de acceso. |

[**Link a test en users**](https://github.com/Figs0203/AutoCon/blob/main/autocon-server/users/tests/test_visualizar_usuarios.py)

<img width="1505" height="383" alt="image" src="https://github.com/user-attachments/assets/ad6d0f1a-b886-4b30-bf94-49be4958afb0" />

<br>

### HU-17 Archivar formularios antiguos

| Funcionalidad | Tipo de Prueba | Justificación |
|---|---|---|
| Archivar exitosamente un formulario | Escenarios (Happy Path) | Se verifica que un Socio pueda archivar correctamente un registro, y que esto se refleje en los listados correspondientes: desapareciendo de la ruta general y mostrándose en el endpoint de archivados. |
| Intento de archivar por rol no autorizado | Integración / Seguridad (Flujo Alternativo) | Se valida que el sistema rechace peticiones de archivo (status 403) provenientes de perfiles que no sean Socio (ej: Supervisor Técnico), asegurando el principio de exclusividad de la funcionalidad. |
| Consulta de lista de archivados estando vacía | Escenarios (Flujo Alternativo) | Se comprueba que si la base de datos no cuenta con formularios archivados, la consulta al endpoint no falle y devuelva adecuadamente un status 200 con estructura vacía o informativa. |

[**Link a test en formats**](https://github.com/Figs0203/AutoCon/blob/main/autocon-server/formats/tests/test_archivar_formularios.py)

<img width="1505" height="355" alt="image" src="https://github.com/user-attachments/assets/7b81a8f6-6d5d-493c-91e6-e4aeefb57f4a" />

<br>

### HU-21 Barra de progreso en formulario guardado

| Funcionalidad | Tipo de Prueba | Justificación |
|---|---|---|
| Obtención de progreso parcial (resolución de bug) | Escenarios (Happy Path) | Se valida que al consultar un formulario parcialmente diligenciado, la API ahora envíe la llave `progreso` (corrigiendo el BUG-02) y que su valor sea coherente (entre 1 y 99). |
| Inicialización de progreso en formulario vacío | Escenarios (Flujo Alternativo) | Se asegura que al recuperar un formulario recién creado o sin ninguna respuesta diligenciada, el indicador de progreso inicie correctamente reportando el valor 0. |
| Progreso completo en formulario finalizado | Escenarios (Flujo Alternativo) | Se verifica que, al consultar un formulario donde se hayan completado todos los campos, el campo progreso arroje el límite superior indicando 100 exacto, garantizando los límites matemáticos del progreso. |

[**Link a test en formats**](https://github.com/Figs0203/AutoCon/blob/main/autocon-server/formats/tests/test_barra_progreso.py)

<img width="1579" height="383" alt="image" src="https://github.com/user-attachments/assets/87748083-8281-4184-95da-b6ee11239cfa" />

---

### Cobertura de pruebas por módulo

| Módulo | Sentencias | Faltantes | Cobertura |
|--------|-----------|-----------|----------|
| `formats/__init__.py` | 0 | 0 | 100% |
| `formats/admin.py` | 5 | 0 | 100% |
| `formats/apps.py` | 3 | 0 | 100% |
| `formats/models.py` | 35 | 3 | 91% |
| `formats/serializers.py` | 17 | 0 | 100% |
| `formats/urls.py` | 3 | 0 | 100% |
| `formats/views.py` | 365 | 78 | 79% |
| `formats/management/cargar_formatos.py` | 30 | 30 | 20% |
| `users/__init__.py` | 0 | 0 | 100% |
| `users/admin.py` | 3 | 0 | 100% |
| `users/apps.py` | 3 | 0 | 100% |
| `users/models.py` | 10 | 1 | 90% |
| `users/serializers.py` | 42 | 3 | 93% |

### Cobertura de archivos de prueba

| Archivo de prueba | Sentencias | Faltantes | Cobertura |
|-------------------|-----------|-----------|----------|
| `formats/test_archivar_formularios.py` | 69 | 4 | 94% |
| `formats/test_autoguardado.py` | 51 | 0 | 100% |
| `formats/test_barra_progreso.py` | 58 | 0 | 100% |
| `formats/test_busqueda_filtros.py` | 46 | 5 | 89% |
| `formats/test_diligenciamiento.py` | 36 | 0 | 100% |
| `formats/test_dummy.py` | 2 | 0 | 100% |
| `formats/test_finalizar_form.py` | 39 | 0 | 100% |
| `formats/test_form_no_usados.py` | 45 | 0 | 100% |
| `formats/test_imagenes.py` | 93 | 0 | 100% |
| `formats/test_nombre_formulario.py` | 55 | 1 | 98% |
| `formats/test_reporte_pdf.py` | 45 | 0 | 100% |
| `formats/test_ultimo_punto_guardado.py` | 40 | 0 | 100% |
| `formats/test_visualizar_form.py` | 32 | 0 | 100% |
| `users/test_inicio_sesion.py` | 44 | 0 | 100% |
| `users/test_registro.py` | 35 | 0 | 100% |
| `users/test_visualizar_usuarios.py` | 47 | 2 | 96% |

---

### Análisis de cobertura

Los módulos de configuración, serializadores, URLs y la mayoría de archivos de prueba alcanzaron el 100% de cobertura. Los módulos `formats/views.py` (79%) y `formats/management/cargar_formatos.py` (20%) presentan las brechas más significativas y representan oportunidades de mejora para próximas iteraciones.
### Gestión Técnica del Desarrollo
- Manejo del backlog: [backlog](https://github.com/users/Figs0203/projects/7)
- Github code: [code](https://github.com/Figs0203/AutoCon)




