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
    S -. "por crear" .-> M[Servicio de correo]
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
| `POST /api/usuarios/{id}/enlace` | Entregar un enlace nuevo | Administrador | HU008 |
| `GET /api/registro-cambios` | Ver el registro de cambios | Administrador | HU011 |
| `POST /api/beneficiarios/inscribir` | Inscribir con su apoderado | Dirigentes y administrador | HU014 |
| `POST /api/beneficiarios/{id}/apoderados` | Agregar al segundo apoderado | Dirigentes de la unidad y administrador | HU015 |
| `DELETE /api/beneficiarios/{id}/apoderados/{apoderadoId}` | Quitar a un apoderado | Dirigentes de la unidad y administrador | HU015 |
| `GET /api/valores` | Ver los valores de cada año | Tesorero, administrador y Responsable de Grupo | HU020 |
| `POST /api/valores` | Cambiar un valor | Tesorero y administrador | HU020 |
| `POST /api/valores/credencial` | Cambiar el valor de la credencial de esta temporada | Tesorero y administrador | HU028 |
| `GET /api/planilla` | Ver la planilla de un año y el reparto de las cuotas | Tesorero y administrador | HU026, HU027 |
| `GET /api/credenciales/posibles` | Ver a qué apoderados se les puede agregar la credencial | Tesorero y administrador | HU027 |
| `GET /api/beneficiarios` | Ver los beneficiarios que permite el rol | Con sesión | HU002 |
| `GET /api/beneficiarios/{id}` | Ver los datos y apoderados de un beneficiario | Según el rol | HU003 |
| `GET /api/unidades` | Ver la lista de unidades | Con sesión | HU014 |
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
| `GET /api/noticias` | Leer las noticias, de 20 en 20 | Con sesión, según su rol y unidad | HU025 |
| `POST /api/noticias` | Publicar una noticia | Dirigentes, tesorero y administrador | HU025 |
| `PUT /api/noticias/{id}` | Corregir el título y el texto | Quien la publicó | HU025 |
| `DELETE /api/noticias/{id}` | Quitar una noticia | Quien la publicó o el administrador | HU025 |
| `GET /api/credenciales` | Ver las credenciales de dirigentes y apoderados | Tesorero y administrador | HU017 |
| `POST /api/credenciales` | Agregar una credencial | Tesorero y administrador | HU017 |
| `GET /api/pagos` | Ver el historial de pagos | Tesorero y administrador | HU018 |
| `POST /api/pagos` | Registrar un pago | Tesorero y administrador | HU018 |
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
