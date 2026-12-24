# Roles y Permisos

## 1. Roles

| Rol | Para qué existe |
| :--- | :--- |
| Administrador | Mantiene el sistema y las cuentas. Tiene todos los permisos. |
| Tesorero de Grupo | Administra cobros y pagos de todas las unidades. |
| Responsable de Grupo | Ve todas las unidades y define quién es Responsable de cada una. |
| Asistente de Grupo | Ve todas las unidades y apoya al Responsable de Grupo. |
| Responsable de Unidad | Está a cargo de su unidad y sabe quién debe y cuánto. |
| Asistente de Unidad | Apoya en su unidad. Solo ve si la credencial está pagada. |
| Apoderado | Ve a los beneficiarios a su cargo, sus deudas y sus pagos. |

Una persona puede tener varios roles, por ejemplo dirigente y apoderado. Arriba a la derecha elige con cuál trabaja y ve solo lo de ese rol. Al entrar, el sistema parte con el último que usó.

## 2. Tabla de permisos

| Acción | Admin. | Tesorero | Resp. y Asist. de Grupo | Resp. de Unidad | Asist. de Unidad | Apoderado |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Crear cuentas y entregar un segundo enlace | Sí | No | No | No | No | No |
| Ver el registro de cambios | Sí | No | No | No | No | No |
| Inscribir beneficiarios | Sí | No | Sí | Su unidad | Su unidad | No |
| Agregar o quitar al segundo apoderado | Sí | No | No | Su unidad | Su unidad | No |
| Cambiar valores y crear cobros | Sí | Sí | No | No | No | No |
| Cambiar el valor de la credencial fuera de abril | Sí | Sí | No | No | No | No |
| Ver la planilla y el reparto de las cuotas | Sí | Sí | No | No | No | No |
| Crear beneficios y anotar ventas | Sí | Sí | No | No | No | No |
| Ver el saldo de un beneficiario | Sí | Sí | No | No | No | Los de sus beneficiarios |
| Registrar y anular pagos | Sí | Sí | No | No | No | No |
| Ver deudas | Todas | Todas | Todas | Su unidad | Solo la credencial | Las de sus beneficiarios |
| Ver su propia credencial | Sí | Sí | Sí | Sí | Sí | Sí |
| Corregir y anular cobros extraordinarios | Sí | Sí | No | No | No | No |
| Ver RUT, dirección y fecha de nacimiento | Sí | No | Sí | Su unidad | Su unidad | Los de sus beneficiarios |
| Ver quién pagó | Sí | Sí | No | No | No | No |
| Leer noticias | Todas | Todas | Todas | Su unidad y el grupo | Su unidad y el grupo | Las del grupo y las de sus beneficiarios activos |
| Publicar noticias | Grupo o unidad | Grupo o unidad | Grupo o unidad | Su unidad | Su unidad | No |
| Corregir noticias | Las suyas | Las suyas | Las suyas | Las suyas | Las suyas | No |
| Quitar noticias | Todas | Las suyas | Las suyas | Las suyas | Las suyas | No |

## 3. Reglas de acceso

- Todo pide iniciar sesión, salvo entrar y crear la contraseña.
- El permiso se revisa en el servidor, en cada consulta. Esconder un botón en la pantalla no protege los datos.
- Un dirigente recibe la misma respuesta si el beneficiario no existe o si es de otra unidad. Así no puede averiguar datos ajenos.
- Cada consulta con datos de personas tiene una prueba que cambia el número de identificación e intenta ver datos ajenos.

## 4. Registro de cambios

Cada cambio guarda quién lo hizo, con qué rol, la fecha, la hora y qué cambió.

- No se edita ni se borra desde el sistema.
- Guarda números de identificación. No guarda nombres, RUT ni contraseñas.
- También registrará quién abre una ficha médica, incluido el administrador. Ver deudas no se registra, porque llenaría el historial y costaría encontrar lo importante.
