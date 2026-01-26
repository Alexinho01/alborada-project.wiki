# Especificación de Requerimientos

## 1. Historias de Usuario (HU)

| ID | Título | Descripción| Estado | Link |
| :--- | :--- | :--- | :--- | :--- |
| **HU001** | Gestión de Cobros | Generación automática de deudas mensuales. | `Backlog` | [#1](https://github.com/Alexinho01/alborada-project/issues/1) |
| **HU002** | Estado de Deuda | Consulta de Estado Beneficiario/a | `Backlog` | [#2](https://github.com/Alexinho01/alborada-project/issues/2) |
| **HU003** | Acceso a Información | Acceso a Información de Beneficiarios | `Backlog` | [#3](https://github.com/Alexinho01/alborada-project/issues/3) |
| **HU004** | Pago de deudas | Pago de deudas asociadas a beneficiario | `Backlog` | [#4](https://github.com/Alexinho01/alborada-project/issues/4) |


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