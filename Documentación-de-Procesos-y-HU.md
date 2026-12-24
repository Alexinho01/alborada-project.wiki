# Especificación de Requerimientos

## 1. Historias de Usuario (HU)

| ID | Título | Descripción| Estado | Link |
| :--- | :--- | :--- | :--- | :--- |
| **HU001** | Gestión de Cobros | Generación automática de deudas mensuales. Se divide en HU017 a HU021. | `In progress` | [#1](https://github.com/Alexinho01/alborada-project/issues/1) |
| **HU002** | Estado de Deuda | Consulta de Estado Beneficiario/a | `Backlog` | [#2](https://github.com/Alexinho01/alborada-project/issues/2) |
| **HU003** | Acceso a Información | Acceso a Información de Beneficiarios | `Backlog` | [#3](https://github.com/Alexinho01/alborada-project/issues/3) |
| **HU004** | Pago de deudas | Pago de deudas asociadas a beneficiario | `Backlog` | [#4](https://github.com/Alexinho01/alborada-project/issues/4) |
| **HU005** | Creación Masiva de Deudas | El tesorero cobra a una unidad o a todo el grupo. | `Backlog` | [#5](https://github.com/Alexinho01/alborada-project/issues/5) |
| **HU006** | Acceso al Sistema | Cada persona entra con su cuenta y ve lo de su rol. Se divide en HU007 a HU012 y HU016. | `In progress` | [#6](https://github.com/Alexinho01/alborada-project/issues/6) |
| **HU007** | Creación de Cuentas | El administrador crea las cuentas y envía el enlace. | `In progress` | [#7](https://github.com/Alexinho01/alborada-project/issues/7) |
| **HU008** | Creación y Recuperación de Contraseña | Cada persona define su contraseña con un enlace. | `In progress` | [#8](https://github.com/Alexinho01/alborada-project/issues/8) |
| **HU009** | Inicio de Sesión | Entrar con correo o teléfono. | `In progress` | [#9](https://github.com/Alexinho01/alborada-project/issues/9) |
| **HU010** | Cambio de Rol | Elegir con qué rol se trabaja. | `In progress` | [#10](https://github.com/Alexinho01/alborada-project/issues/10) |
| **HU011** | Registro de Cambios | Quién hizo cada cambio y cuándo. | `In progress` | [#11](https://github.com/Alexinho01/alborada-project/issues/11) |
| **HU012** | Envío de Enlace por Correo | El sistema envía el enlace al correo. | `Backlog` | [#12](https://github.com/Alexinho01/alborada-project/issues/12) |
| **HU013** | Gestión de Beneficiarios y Apoderados | Beneficiarios de la unidad y sus apoderados. Se divide en HU014 y HU015. | `In progress` | [#13](https://github.com/Alexinho01/alborada-project/issues/13) |
| **HU014** | Inscripción de Beneficiario | Inscribir al beneficiario con su apoderado. | `In progress` | [#14](https://github.com/Alexinho01/alborada-project/issues/14) |
| **HU015** | Segundo Apoderado | Agregar o quitar un segundo apoderado. | `In progress` | [#15](https://github.com/Alexinho01/alborada-project/issues/15) |
| **HU016** | Edición de Cuentas | Corregir datos, cambiar roles o desactivar una cuenta. | `Backlog` | [#16](https://github.com/Alexinho01/alborada-project/issues/16) |
| **HU017** | Creación de Cuotas y Credencial | El sistema crea las cuotas de cada mes y la credencial de cada año. | `In progress` | [#17](https://github.com/Alexinho01/alborada-project/issues/17) |
| **HU018** | Registro de Pagos | El tesorero marca lo que recibió y el sistema suma. | `In progress` | [#18](https://github.com/Alexinho01/alborada-project/issues/18) |
| **HU019** | Anulación de Pagos | Corregir un pago mal registrado sin borrarlo. | `In progress` | [#19](https://github.com/Alexinho01/alborada-project/issues/19) |
| **HU020** | Valores del Año | Cambiar el valor de la cuota y la credencial. | `In progress` | [#20](https://github.com/Alexinho01/alborada-project/issues/20) |
| **HU021** | Lista de Atrasados | Quién debe y cuánto, según el rol. | `Backlog` | [#21](https://github.com/Alexinho01/alborada-project/issues/21) |


## 2. Diagramas de Secuencia
### 2.1 Flujo de Cobro Mensual (HU001)
``` mermaid
sequenceDiagram
    autonumber
    participant T as Tesorero 
    participant B as Spring Boot API 
    participant DB as DATABASE
    participant E as Servicio Mensajeria

    T->>B: Inicia proceso de cobro mensual
    B->>DB: Consulta beneficiarios activos
    DB-->>B: Lista de scouts
    loop Por cada scout
        B->>DB: Registra nueva Deuda (Mes Actual)
    end
    B->>E: Envía notificaciones a Apoderados
    E-->>T: Reporte de cobros generados
``` 

### 2.2 Pago de deudas (HU004)


``` mermaid
sequenceDiagram
    autonumber
    participant A as Apoderado
    participant B as Spring Boot API
    participant F as API Pasarela
    participant DB as DATABASE

    Note over A, B: Selección de Deudas
    A->>B: POST /pagos/intent (lista de deudas_id)
    B->>DB: Verificar deudas y sumar monto total
    DB-->>B: Monto total ($)
    
    Note over B, F: Comunicación con Pasarela
    B->>F: Create Payment Intent (monto, callback_url)
    F-->>B: Retorna public_key y widget_token
    B-->>A: Retorna token para el Widget
    
    Note over A, F: Interacción del Usuario
    A->>F: Abre Widget de Pasarela de pago
    A->>F: Elige Banco y realiza transferencia
    F-->>A: Pago Exitoso (Redirección a Success)
    
    Note over F, B: Confirmación (Webhook)
    F->>B: POST /webhooks/fintoc (event: payment.succeeded)
    B->>DB: INSERT INTO pagos (monto, transaccion_id, fecha)
    B->>DB: UPDATE deudas SET estado = 'PAGADO', pago_id = new_id WHERE ids...
    B-->>F: HTTP 200 OK
    
    Note over A, B: Actualización Final
    A->>B: GET /deudas/beneficiario/{id}
    B->>DB: SELECT deudas
    DB-->>B: Lista actualizada
    B-->>A: Muestra: "¡Tu deuda está al día!"
``` 