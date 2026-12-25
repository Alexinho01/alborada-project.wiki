# Guía de Desarrollo

## 1. Cómo está hecho

```mermaid
graph LR
    U[Navegador] --> F["Frontend<br/>React 19 y Astryx<br/>(en construcción)"]
    F -- "API /api" --> C[Controllers]
    subgraph Backend [Backend Spring Boot 4]
        C --> S[Services]
        S --> R[Repositories]
    end
    R --> DB[(PostgreSQL)]
    S -- "envía el enlace de la contraseña" --> M[Servicio de correo]
```

| Carpeta | Qué contiene |
| :--- | :--- |
| `controllers` | Reciben la petición, validan los datos y llaman al servicio. |
| `services` | Tienen las reglas del grupo y los permisos sobre cada persona o unidad. |
| `repositories` | Consultan la base de datos. |
| `domain/entities` | Representan las tablas. |
| `dto` | Definen qué entra y qué sale de la API. |
| `config` | Seguridad, datos iniciales y tareas automáticas. |

El código está en `src/main/java/com/test/alboradaproject/`.

## 2. Endpoints

| Método y ruta | Qué hace | Quién | HU |
| :--- | :--- | :--- | :--- |
| `POST /api/sesion` | Entrar | Todos | HU009 |
| `GET /api/sesion` | Ver la sesión actual | Con sesión | HU009 |
| `DELETE /api/sesion` | Salir | Con sesión | HU009 |
| `PUT /api/sesion/rol` | Cambiar de rol | Con sesión | HU010 |
| `POST /api/contrasena` | Crear la contraseña con el enlace | Todos | HU008 |
| `GET` y `POST /api/usuarios` | Ver y crear cuentas | Administrador | HU007 |
| `PUT /api/usuarios/{id}` | Corregir los datos, los roles y la unidad de una cuenta | Administrador | HU016 |
| `PUT` y `DELETE /api/usuarios/{id}/activa` | Activar o desactivar una cuenta | Administrador | HU016 |
| `POST /api/usuarios/{id}/enlace` | Entregar un enlace nuevo y enviarlo por correo | Administrador | HU008, HU012 |
| `GET /api/registro-cambios` | Ver el registro de cambios | Administrador | HU011 |
| `POST /api/beneficiarios/inscribir` | Inscribir con el nombre del beneficiario y los datos de su apoderado | Dirigentes y administrador | HU014, HU050 |
| `POST /api/beneficiarios/{id}/apoderados` | Agregar al segundo apoderado | Dirigentes de la unidad y administrador | HU015 |
| `DELETE /api/beneficiarios/{id}/apoderados/{apoderadoId}` | Quitar a un apoderado | Dirigentes de la unidad y administrador | HU015 |
| `GET` y `PUT /api/mis-datos` | Ver, completar y corregir sus propios datos y los de sus beneficiarios | Apoderado | HU051 |
| `GET /api/valores` | Ver los valores de cada año | Tesorero, administrador y Responsable de Grupo | HU020 |
| `POST /api/valores` | Cambiar un valor | Tesorero y administrador | HU020 |
| `POST /api/valores/credencial` | Cambiar el valor de la credencial de esta temporada | Tesorero y administrador | HU028 |
| `GET /api/planilla` | Ver la planilla de un año y el reparto de las cuotas | Tesorero y administrador | HU026, HU027 |
| `GET /api/credenciales/posibles` | Ver a qué apoderados se les puede agregar la credencial | Tesorero y administrador | HU027 |
| `GET /api/beneficiarios` | Ver los beneficiarios que permite el rol | Con sesión | HU002 |
| `GET /api/beneficiarios/{id}` | Ver los datos y apoderados de un beneficiario | Según el rol | HU003 |
| `GET /api/unidades` | Ver la lista de unidades | Con sesión, salvo el comité | HU014 |
| `GET /api/beneficiarios/{id}/deudas` | Ver las deudas de un beneficiario | Según el rol, salvo Asistente de Unidad | HU002 |
| `GET /api/atrasados` | Ver quién tiene deudas atrasadas | Tesorero, administrador, responsables y Asistente de Grupo | HU021 |
| `POST /api/cobros` | Cobrar a una unidad o a todo el grupo | Tesorero y administrador | HU005 |
| `GET /api/cobros` | Ver los cobros extraordinarios y cuántos los pagaron | Tesorero y administrador | HU022 |
| `PUT /api/cobros/{id}` | Corregir un cobro completo | Tesorero y administrador | HU022 |
| `POST /api/cobros/{id}/anular` | Anular un cobro completo con su motivo | Tesorero y administrador | HU022 |
| `GET /api/beneficios` | Ver los beneficios y cuánto juntó cada uno | Tesorero y administrador | HU029 |
| `POST /api/beneficios` | Crear un beneficio | Tesorero y administrador | HU029 |
| `PUT /api/beneficios/{id}` | Corregir el nombre o el plazo | Tesorero y administrador | HU029 |
| `POST /api/beneficios/{id}/anular` | Anular un beneficio con su motivo | Tesorero y administrador | HU029 |
| `GET /api/beneficios/{id}/ventas` | Ver cuánto vendió cada beneficiario | Tesorero y administrador | HU029 |
| `POST /api/beneficios/{id}/ventas` | Anotar una venta | Tesorero y administrador | HU029 |
| `POST /api/beneficios/{id}/ventas/{beneficiarioId}/anular` | Anular una venta con su motivo | Tesorero y administrador | HU029 |
| `GET /api/saldos` | Ver el saldo de cada beneficiario | Tesorero y administrador | HU029 |
| `POST /api/saldos` | Cargar un saldo anterior o corregirlo | Tesorero y administrador | HU029 |
| `GET /api/saldos/disponibles` | Ver los saldos que sirven para un pago | Tesorero y administrador | HU030 |
| `GET /api/beneficiarios/{id}/saldo` | Ver el saldo y sus movimientos | Tesorero, administrador y sus apoderados | HU031 |
| `POST /api/credenciales/{deudaId}/anular` | Anular una credencial agregada por error | Tesorero y administrador | HU022 |
| `GET /api/mis-deudas` | Ver la credencial propia | Con sesión | HU017 |
| `GET /api/noticias` | Leer los avisos, de 20 en 20 | Con sesión, según su rol y unidad | HU025 |
| `POST /api/noticias` | Publicar un aviso | Dirigentes, tesorero y administrador | HU025 |
| `PUT /api/noticias/{id}` | Corregir el título y el texto | Quien lo publicó | HU025 |
| `DELETE /api/noticias/{id}` | Quitar un aviso | Quien lo publicó o el administrador | HU025 |
| `GET /api/lista` | Ver la lista de la unidad con patrulla, etapa, papeles y contacto | Dirigentes y administrador | HU033 |
| `PUT /api/beneficiarios/{id}` | Corregir nombre, RUT, fecha de nacimiento y dirección | Dirigentes de la unidad, dirigentes de grupo y administrador | HU013 |
| `PUT /api/beneficiarios/{id}/progresion` | Cambiar patrulla, etapa y papeles entregados | Dirigentes de la unidad y administrador | HU033 |
| `PUT /api/beneficiarios/{id}/contacto` | Cambiar el contacto de emergencia | Dirigentes de la unidad y administrador | HU033 |
| `GET /api/unidad/dirigentes` | Ver quiénes son los dirigentes de la unidad | Dirigentes de la unidad | HU045 |
| `GET /api/cambios` | Ver los pedidos de receso, retiro, vuelta y cambio de unidad que esperan respuesta | Tesorero, administrador, Responsable y Asistente de Grupo y Responsable de Unidad, cada uno los suyos | HU047, HU049 |
| `GET /api/beneficiarios/{id}/cambios` | Ver en qué está un beneficiario y qué pasaría con cada cambio | Responsable de esa unidad, dirigentes de grupo, tesorero y administrador | HU046, HU048, HU049 |
| `POST /api/beneficiarios/{id}/cambios` | Pedir un receso, un retiro, una vuelta o un cambio de unidad | Responsable de esa unidad y administrador. El tesorero, todo menos el cambio de unidad. Los de grupo, solo el cambio de unidad | HU046, HU048, HU049 |
| `PUT /api/cambios/{id}/respuesta` | Aceptar o rechazar un pedido | Tesorero y administrador. El cambio de unidad: Responsable de la unidad nueva, dirigentes de grupo y administrador | HU047, HU048, HU049 |
| `POST /api/cambios/{id}/cancelar` | Cancelar un pedido | Quien lo pudo pedir. Si ya se aceptó y su fecha no llega: tesorero y administrador | HU046, HU049 |
| `GET /api/beneficiarios/{id}/asistencia` | Ver la asistencia de un beneficiario en todas sus unidades | Los mismos que ven su ficha | HU049 |
| `GET /api/patrullas` | Ver las patrullas | Dirigentes y administrador | HU033 |
| `POST`, `PUT` y `DELETE /api/patrullas` | Crear, corregir o quitar una patrulla sin integrantes | Dirigentes de la unidad y administrador | HU033 |
| `GET /api/asistencia` | Ver la asistencia de un período | Dirigentes y administrador | HU034 |
| `PUT /api/asistencia/{fecha}` | Pasar o corregir la lista de un día | Dirigentes de la unidad | HU034 |
| `GET /api/eventos` | Ver el calendario | Con sesión, según su rol | HU035 |
| `POST`, `PUT` y `DELETE /api/eventos` | Ingresar, corregir o quitar un evento | Dirigentes en su unidad. Los del grupo: dirigentes de grupo, tesorero y comité. Todos: administrador | HU035 |
| `PUT` y `DELETE /api/usuarios/{id}/comite` | Dar o quitar el rol del comité | Administrador | HU036 |
| `GET /api/rendiciones/unidad` | Ver la rendición de un mes de la unidad | Dirigentes de la unidad | HU037 |
| `POST /api/rendiciones/compras` | Subir una compra con su boleta | Dirigentes de la unidad | HU037 |
| `PUT /api/rendiciones/tesorero-unidad` | Elegir al tesorero de unidad | Responsable de Unidad | HU037 |
| `GET /api/rendiciones` | Ver las rendiciones de un mes de todas las unidades | Tesorero y administrador | HU038 |
| `GET /api/rendiciones/pendientes` | Ver las rendiciones que faltan por revisar o transferir | Tesorero y administrador | HU038 |
| `GET /api/rendiciones/{unidadId}/{mes}` | Ver la rendición de una unidad | Tesorero y administrador | HU038 |
| `PUT /api/gastos/{id}/revision` | Aceptar o rechazar una compra | Tesorero y administrador | HU038 |
| `POST /api/rendiciones/{unidadId}/{mes}/transferencia` | Registrar la transferencia y cerrar el mes | Tesorero y administrador | HU038 |
| `POST /api/solicitudes` | Pedir más dinero | Responsable de Unidad | HU039 |
| `GET /api/solicitudes/unidad` | Ver las solicitudes de la unidad | Responsable de Unidad | HU039 |
| `GET /api/solicitudes` | Ver las solicitudes de todas las unidades | Tesorero y administrador | HU039 |
| `PUT /api/solicitudes/{id}/respuesta` | Aceptar o rechazar una solicitud | Tesorero y administrador | HU039 |
| `GET /api/gastos` | Ver los gastos del grupo y de formación | Tesorero y administrador | HU040 |
| `POST /api/gastos` | Anotar un gasto con su boleta | Tesorero y administrador | HU040 |
| `POST /api/gastos/{id}/anular` | Anular un gasto con su motivo | Tesorero y administrador | HU040 |
| `GET /api/campamentos` | Ver los campamentos | Tesorero y administrador | HU041 |
| `GET /api/campamentos/posibles` | Ver quiénes pueden ir y los eventos del calendario | Tesorero y administrador | HU041 |
| `POST /api/campamentos` | Crear un campamento con sus costos | Tesorero y administrador | HU041 |
| `GET /api/campamentos/{id}` | Ver un campamento, quiénes van y sus gastos | Tesorero y administrador | HU041, HU044 |
| `PUT /api/campamentos/{id}` | Corregir un campamento | Tesorero y administrador | HU041 |
| `POST /api/campamentos/{id}/anular` | Anular un campamento con su motivo | Tesorero y administrador | HU041 |
| `POST /api/campamentos/{id}/abonos` | Anotar una parte pagada | Tesorero y administrador | HU042 |
| `GET /api/campamentos/{id}/desglose` | Ver por qué cuesta lo que cuesta | Tesorero, administrador, Responsable y Asistente de Grupo, Responsable de Unidad y el apoderado de quien va | HU043 |
| `GET /api/boletas/{gastoId}` | Ver una boleta | Dirigentes de la unidad que compró, tesorero y administrador | HU037, HU040 |
| `GET /api/credenciales` | Ver las credenciales de dirigentes y apoderados | Tesorero y administrador | HU017 |
| `POST /api/credenciales` | Agregar una credencial | Tesorero y administrador | HU017 |
| `GET /api/pagos` | Ver el historial de pagos | Tesorero y administrador | HU018 |
| `POST /api/pagos` | Registrar un pago | Tesorero y administrador | HU018 |
| `GET /api/pagos/anulados` | Ver los pagos anulados, de 50 en 50 | Tesorero y administrador | HU019 |
| `POST /api/pagos/{id}/anular` | Anular un pago con su motivo | Tesorero y administrador | HU019 |

Después de entrar o salir, el frontend debe llamar a `GET /api/sesion` antes de enviar otro cambio. Esa llamada renueva la protección CSRF. Sin ella, el servidor responde 403.

## 3. Cómo correrlo

El [README](https://github.com/Alexinho01/alborada-project#readme) tiene los comandos, las variables de entorno y los pasos para entrar la primera vez.

- `alborada_db`: base para desarrollar.
- `alborada_pruebas`: base para las pruebas automáticas.
- Se trabaja solo con datos falsos.

## 4. Cómo colaborar

```mermaid
graph TD
    A{"¿Existe la HU?"} -- No --> B[Crear la HU en los issues]
    A -- "Sí" --> C[Mover la tarjeta a In progress]
    B --> C
    C --> D[Crear una rama desde master]
    D --> E[Programar con sus pruebas]
    E --> F[Actualizar la HU y la wiki]
    F --> G{"¿Pasan las pruebas y la revisión de seguridad?"}
    G -- No --> E
    G -- "Sí" --> H[Pedir aprobación y mezclar a master]
    H --> I{"¿Están listos el backend y la pantalla?"}
    I -- "Sí" --> J[Mover la tarjeta a Done]
    I -- No --> K[La tarjeta sigue en In progress]
```

- `master` siempre debe funcionar.
- Las ramas son cortas y se llaman `nombre/tarea`.
- Los commits son chicos, en español, y dicen qué cambió.
- Las tablas nuevas y los datos personales nuevos se conversan antes de crearlos.
- Las contraseñas y claves van en variables de entorno, nunca en el código.
- Una falla de seguridad grave se corrige antes de mezclar.

## 5. Cómo escribir una HU

El título es `HU0XX: Nombre` y lleva la etiqueta `Historia-Usuario`.

```
**Yo como**: Rol.

**Quiero**: Lo que necesito hacer.

**Para**: El beneficio.

**Criterio de aceptación 1**: Dado que..., cuando..., entonces...

**_Importancia HU_**: Esta HU es importante porque...
```

Una HU grande se divide en otras más chicas, enlazadas como sub-issues.
