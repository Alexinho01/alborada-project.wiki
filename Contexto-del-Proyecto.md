## 1.1 Diagrama de Contexto

``` mermaid
graph LR
    Core((SISTEMA CENTRAL))
    
    T[Tesorero de Grupo]
    D[Dirigentes y Guiadoras]
    A[Apoderados/as]
    S[Administrador]

    T -- "Define cobros y registra pagos" --> Core
    Core -- "Genera estados financieros" --> T

    D -- "Inscribe beneficiarios y apoderados" --> Core
    Core -- "Muestra estado de la unidad" --> D

    A -- "Consulta deuda de beneficiario" --> Core
    Core -- "Envía notificaciones relevantes" --> A

    S -- "Gestiona roles y usuarios" --> Core

    style Core fill:#2ea44f,stroke:#fff,stroke-width:2px,color:#fff
```
## 1.2 Definición Actores Relevantes

### 1. Tesorero de Grupo

Es el administrador financiero del sistema, su objetivo principal es garantizar la transparencia y el orden de las cuentas del grupo.

- Responsabilidades: Definir los valores del año y los cobros extraordinarios, registrar y anular pagos, revisar atrasados, confirmar recesos y gestionar dinero de las unidades.
- Accesos: Posee acceso de lectura y escritura a módulos contables de todas las unidades del grupo.

### 2. Dirigentes y Guiadoras

Encargados de cada unidad (Manada, bandada, Tropa, Compañía, Pioneros y Caminantes), proveen al sistema de datos y rinden cuentas de unidad a tesorería.
- Responsabilidades: Inscribir beneficiarios con sus apoderados, mantener sus datos y revisar el estado financiero de la propia unidad.
- Accesos: Su acceso está restringido únicamente a los datos de los beneficiarios y el estado financiero de su propia unidad.
- Responsable de Unidad: Ve quién debe y cuánto en su unidad, y solicita recesos, retiros y cambios de unidad.
- Asistente de Unidad: Ve los datos de los beneficiarios y si tienen la credencial pagada, pero no las demás deudas.
- Responsable y Asistente de Grupo: Ven todas las unidades. El dinero solo lo consultan. El Responsable de Grupo define quién es Responsable de cada unidad.

### 3. Apoderados/as

Usuario que representa al beneficiario ante el grupo, su interacción es principalmente de consulta y recepción de información.
- Responsabilidades: Visualizar el desglose de deudas pendientes, revisar sus pagos y recibir comunicados oficiales de la unidad.
- Cada beneficiario tiene uno o dos apoderados, con los mismos permisos.
- Accesos: Solo puede visualizar información vinculada a sus propios beneficiarios asociados.

### 4. Administrador

Responsable de la plataforma, se encarga de la integridad, seguridad y disponibilidad del sistema.
- Responsabilidades: Gestión de cuentas de usuario, configuración de niveles de seguridad, mantenimiento de la base de datos y soporte técnico.
- Accesos: Control total sobre la infraestructura del sistema y gestión de roles.

El detalle de lo que puede hacer cada uno está en [Roles y Permisos](Roles-y-Permisos).


## 1.3 Modelo de Dominio
```mermaid
classDiagram
    direction TB

    class Dirigente { nombre }
    class Apoderado { nombre, telefono }
    class Tesorero { nombre }
    class Unidad { nombre, fondosDisponibles }
    class Beneficiario { nombre, rut}
    class FichaMedica { enfermedades, alergias, autorizacionFirmada }
    class Deuda { monto, motivo, estado }
    class Pago { fecha, total, medio }

    Dirigente "1..* " -- " 1" Unidad : gestiona
    Unidad "1 " -- " 1..*" Beneficiario : contiene
    
    Apoderado "1..2  " -- "  1..*" Beneficiario : responsable
    
    Beneficiario "1 " -- " 1" FichaMedica : posee
    Beneficiario "1 " -- " 0..*" Deuda : contrae
    Dirigente "1 " -- " 0..*" Deuda : paga-credencial
    Deuda "1..* " -- " 0..1" Pago : cancela-con
    Tesorero "1 " -- " *" Deuda : supervisa
```

Este modelo es una representación gráfica que interpreta la lógica del grupo y sirve para visualizar y comprender cómo interactúan los elementos significativos antes de la implementación. Se trata de un mapa de contexto que organiza el sistema en torno a la gestión de las Unidades y la protección de datos sensibles de los Beneficiarios (como su Ficha Médica), vinculándolos con un flujo financiero transparente donde se registran Deudas y Pagos bajo la supervisión de roles específicos como el Tesorero, el Dirigente y el Apoderado.

## 1.4 Modelo de Datos

```mermaid
erDiagram
    unidades ||--o{ beneficiarios : contiene
    unidades |o--o{ usuarios : agrupa
    usuarios ||--o{ usuarios_roles : tiene
    roles ||--o{ usuarios_roles : asigna
    beneficiarios ||--|{ beneficiarios_apoderados : "queda a cargo de"
    usuarios ||--o{ beneficiarios_apoderados : "es apoderado"
    beneficiarios |o--o{ deudas : debe
    usuarios |o--o{ deudas : "debe credencial"
    pagos |o--o{ deudas : cancela
    cobros |o--o{ deudas : agrupa
    unidades |o--o{ cobros : "recibe cobro"
    beneficiarios ||--o{ movimientos_saldo : "junta y usa saldo"
    cobros |o--o{ movimientos_saldo : "deja saldo"
    pagos |o--o{ movimientos_saldo : "usa o crea saldo"
    usuarios ||--o{ movimientos_saldo : registra
    usuarios ||--o{ pagos : registra
    usuarios ||--o{ enlaces_acceso : recibe
    usuarios |o--o{ registro_cambios : genera
    usuarios ||--o{ noticias : publica
    unidades |o--o{ noticias : recibe
    unidades ||--o{ patrullas : tiene
    patrullas |o--o{ beneficiarios : agrupa
    unidades ||--o{ reuniones : hace
    reuniones ||--o{ asistencias : anota
    beneficiarios ||--o{ asistencias : tiene
    unidades |o--o{ eventos : organiza
    unidades |o--o{ gastos : compra
    usuarios ||--o{ gastos : sube
    gastos ||--|| boletas : tiene
    unidades ||--o{ transferencias : recibe
    beneficiarios ||--o{ cambios : tiene
    unidades ||--o{ cambios : "entrega o recibe"
    usuarios ||--o{ cambios : pide
    unidades ||--o{ solicitudes : pide
    usuarios ||--o{ solicitudes : envía
    transferencias |o--o{ gastos : devuelve
    cobros |o--o{ gastos : "tiene gastos"
    cobros ||--o{ costos : "se compone de"
    costos |o--o{ gastos : "se paga con"
    eventos |o--o| cobros : "da la fecha"
    deudas ||--o{ abonos : "se paga en partes"
    pagos ||--o{ abonos : cubre
    usuarios |o--o{ unidades : "es tesorero de unidad"

    unidades {
        bigint id PK
        varchar nombre
        bigint tesorero_id FK
    }
    usuarios {
        bigint id PK
        varchar nombre
        varchar email
        varchar telefono
        varchar contrasena
        boolean activo
        varchar ultimo_rol
        bigint unidad_id FK
    }
    beneficiarios {
        bigint id PK
        varchar nombre
        varchar rut
        date fecha_nacimiento
        varchar direccion
        boolean activo
        bigint unidad_id FK
        bigint patrulla_id FK
        text etapa
        text contacto_nombre
        varchar contacto_telefono
        boolean ficha_medica
        boolean autoriza_imagen
    }
    patrullas {
        bigint id PK
        text nombre
        varchar color
        bigint unidad_id FK
    }
    reuniones {
        bigint id PK
        date fecha
        boolean hubo_actividad
        bigint unidad_id FK
    }
    asistencias {
        bigint id PK
        varchar marca
        bigint reunion_id FK
        bigint beneficiario_id FK
    }
    eventos {
        bigint id PK
        text nombre
        varchar tipo
        date fecha
        date fecha_fin
        text encargado
        integer valor
        bigint unidad_id FK
    }
    noticias {
        bigint id PK
        text titulo
        text texto
        timestamp fecha
        boolean eliminada
        bigint unidad_id FK
        bigint autor_id FK
    }
    deudas {
        bigint id PK
        varchar tipo
        numeric monto
        varchar estado
        varchar mes_ref
        text motivo
        date vence
        bigint beneficiario_id FK
        bigint usuario_id FK
        bigint pago_id FK
        bigint cobro_id FK
    }
    cobros {
        bigint id PK
        text motivo
        numeric monto
        numeric valor_venta
        integer obligatorias
        date vence
        numeric monto_apoderado
        integer dirigentes
        bigint unidad_id FK
        bigint evento_id FK
    }
    costos {
        bigint id PK
        text nombre
        bigint valor
        integer cantidad
        integer dias
        varchar pagan
        bigint cobro_id FK
    }
    abonos {
        bigint id PK
        numeric monto
        bigint deuda_id FK
        bigint pago_id FK
    }
    movimientos_saldo {
        bigint id PK
        bigint beneficiario_id FK
        timestamp fecha
        numeric monto
        text motivo
        bigint cobro_id FK
        bigint pago_id FK
        bigint registrado_por FK
    }
    pagos {
        bigint id PK
        timestamp fecha
        numeric monto
        varchar medio
        bigint registrado_por FK
        bigint anulado_por FK
        timestamp anulado_fecha
        text anulado_motivo
    }
    gastos {
        bigint id PK
        text que
        text para_que
        bigint monto
        date fecha
        varchar sale_de
        varchar estado
        text motivo
        bigint unidad_id FK
        bigint cobro_id FK
        bigint costo_id FK
        bigint usuario_id FK
        bigint transferencia_id FK
    }
    boletas {
        bigint id PK
        text tipo
        bytea archivo
        bigint gasto_id FK
    }
    cambios {
        bigint id PK
        varchar tipo
        date desde
        varchar estado
        text respuesta
        bigint beneficiario_id FK
        bigint unidad_id FK
        bigint unidad_nueva_id FK
        bigint usuario_id FK
    }
    solicitudes {
        bigint id PK
        bigint monto
        text motivo
        varchar estado
        date fecha
        bigint aporte
        text respuesta
        bigint unidad_id FK
        bigint usuario_id FK
    }
    transferencias {
        bigint id PK
        varchar mes
        date fecha
        bigint monto
        bigint unidad_id FK
        bigint recibe_id FK
        bigint registrada_por FK
    }
    valores {
        bigint id PK
        varchar tipo
        numeric monto
        date desde
    }
    enlaces_acceso {
        bigint id PK
        varchar codigo
        timestamp vence
        boolean usado
        bigint usuario_id FK
    }
    registro_cambios {
        bigint id PK
        varchar rol
        timestamp fecha
        varchar accion
        text detalle
        bigint usuario_id FK
    }
```

| Tabla | Qué guarda |
| :--- | :--- |
| `unidades` | Las seis unidades del grupo y su tesorero de unidad |
| `usuarios` | Las cuentas de todas las personas que entran al sistema |
| `roles` y `usuarios_roles` | Los roles y quién los tiene |
| `beneficiarios` | Los datos de cada beneficiario, su etapa, su contacto de emergencia y si entregó sus papeles |
| `beneficiarios_apoderados` | Quién es apoderado de quién |
| `deudas` | Cuotas, credenciales y cobros extraordinarios. Cada deuda es de un beneficiario o de un usuario, nunca de los dos |
| `pagos` | Los pagos registrados |
| `cobros` | Los cobros extraordinarios, los beneficios y los campamentos. La unidad queda vacía si es para todo el grupo |
| `costos` | Cada cosa que se paga en un campamento: bus, camión, estadía u otra |
| `abonos` | Cada parte que se pagó de un campamento |
| `movimientos_saldo` | Lo que cada beneficiario juntó al vender y en qué lo usó |
| `noticias` | Los avisos. La unidad queda vacía si es para todo el grupo |
| `patrullas` | Las patrullas de Guías y Scouts |
| `reuniones` | Los días de cada unidad, con o sin actividad |
| `asistencias` | Si cada beneficiario vino, faltó o justificó en una reunión |
| `eventos` | El calendario. La unidad queda vacía si es de todo el grupo |
| `gastos` | Las compras de las unidades y los gastos del grupo, de formación y de los campamentos |
| `boletas` | La foto o el PDF de cada boleta |
| `cambios` | Los recesos, retiros, vueltas y cambios de unidad, desde cuándo rigen y si se aceptaron |
| `solicitudes` | Lo que una unidad pide para gastar más, la respuesta y cuánto puso el grupo |
| `transferencias` | Lo que se devolvió a cada unidad, una vez por mes |
| `valores` | El valor de la cuota y la credencial, y desde cuándo rige |
| `enlaces_acceso` | Los enlaces para crear la contraseña |
| `registro_cambios` | Quién hizo cada cambio y cuándo |

La [primera versión del modelo](https://github.com/Alexinho01/alborada-project/blob/master/docs/db-schema-v1.png) se conserva como referencia.

## 1.5 Glosario

| Palabra | Qué significa |
| :--- | :--- |
| Beneficiario/a | Niño, niña o joven que participa en una unidad |
| Unidad | Golondrinas, Lobatos, Guías, Scouts, Pioneros o Caminantes |
| Dirigente o guiadora | Persona adulta a cargo de una unidad |
| Credencial | Inscripción o registro anual. En las tablas aparece como `REGISTRO` |
| Cuota | Pago mensual del beneficiario. En las tablas aparece como `CUOTA_MENSUAL` |
| Cobro extraordinario | Cobro aparte de la cuota y la credencial. En las tablas aparece como `BENEFICIOS` |
| Beneficio | Venta que organiza el comité de apoderados, como una rifa o un plato único |
| Saldo a favor | Dinero que un beneficiario junta al vender más de lo obligatorio en un beneficio |
| Receso | Tiempo en que un beneficiario deja de participar y no se le cobran cuotas |
| Rendición | Compras del mes que los dirigentes de una unidad presentan para recuperar su dinero |
| Tesorero de unidad | Dirigente que recibe la transferencia de la rendición de su unidad |
| Consejo de Grupo | Reunión donde el grupo toma sus decisiones |
| Enlace | Dirección de un solo uso para crear o cambiar la contraseña |
