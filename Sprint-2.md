# Segunda Versión del Caso de Negocio

## Sección 4 

### Presupuestos Pre-Operación

| RUBROS | UNIDAD | COSTO UNITARIO | CANTIDAD | SUBTOTAL |
| --- | --- | --- | --- | --- |
| PERSONAL | Desarrolladores: <br> Tester: <br> Project Manager: |Desarrolladores: <br> Tester: <br> Project Manager: | Desarrolladores: <br> Tester: <br> Project Manager: | |
| EQUIPOS | Portátiles/Computadores: $110.000 COP |
| LICENCIAS ACTIVOS DIGITALES | Show file differences that haven't been staged |
| REGISTRO DE PROPIEDAD INTELECTUAL| Show file differences that haven't been staged |
| TRANSPORTE | Show file differences that haven't been staged |

## Sección 6

###  Protocolo Pruebas de Usabilidad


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

---

## b) HU-14 - Guardar automáticamente progreso del formulario

| Funcionalidad | Tipo de Prueba | Justificación |
|--------------|---------------|--------------|
| Guardado automático del formulario [CP09](https://github.com/users/Figs0203/projects/7/views/1?pane=issue&itemId=167929308&issue=Figs0203%7CAutoCon%7C35) | Integración (Happy Path) | Se valida la interacción entre frontend y backend para guardar datos automáticamente sin intervención del usuario. |
| Recuperación del progreso guardado [CP17](https://github.com/users/Figs0203/projects/7/views/1?pane=issue&itemId=168653129&issue=Figs0203%7CAutoCon%7C45) | E2E (Happy Path) | Se valida el flujo completo donde el usuario vuelve a abrir el formulario y recupera la información previamente guardada. |
| Error en guardado automático | Integración (Flujo Alternativo) | Permite validar que el sistema maneje correctamente fallos del servidor o red. |
| Pérdida de conexión / cierre inesperado [CP19](https://github.com/users/Figs0203/projects/7/views/1?pane=issue&itemId=168404615&issue=Figs0203%7CAutoCon%7C42) | Escenarios (Flujo Alternativo) | Simula condiciones reales donde el usuario abandona el formulario y se valida que los datos no se pierdan. |


### Evidencia

---

## c) HU-07 - Renombrar formulario

| Funcionalidad | Tipo de Prueba | Justificación |
|--------------|---------------|--------------|
| Editar nombre antes de guardar [CP22](https://github.com/users/Figs0203/projects/7/views/1?pane=issue&itemId=180447615&issue=Figs0203%7CAutoCon%7C51)| Integración (Happy Path) | Se valida que el nombre pueda asignarse correctamente antes de persistir el formulario. |
| Editar nombre después de guardar | Integración (Happy Path) | Se verifica la actualización del nombre en la base de datos. |
| Validación de nombre inválido | Unitarias (Flujo Alternativo) | Permite validar reglas de negocio como longitud y caracteres. |
| Visualización en la lista de formularios [CP22](https://github.com/users/Figs0203/projects/7/views/1?pane=issue&itemId=180447615&issue=Figs0203%7CAutoCon%7C51)| E2E (Flujo Alternativo/Validación) | Se valida que el cambio se refleje correctamente en el sistema completo. |


### Evidencia

---