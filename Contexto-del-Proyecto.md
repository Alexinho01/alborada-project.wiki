## 1.1 Diagrama de Contexto

``` mermaid
graph LR
    Core((SISTEMA CENTRAL))
    
    T[Tesorero de Grupo]
    D[Dirigentes y Guiadoras]
    A[Apoderados/as]
    S[Administrador]

    T -- "Carga deudas y valida pagos" --> Core
    Core -- "Genera estados financieros" --> T

    D -- "Sube fichas médicas y datos" --> Core
    Core -- "Muestra estado de la unidad" --> D

    A -- "Consulta deuda de beneficiario" --> Core
    Core -- "Envía notificaciones relevantes" --> A

    S -- "Gestiona roles y usuarios" --> Core

    style Core fill:#2ea44f,stroke:#fff,stroke-width:2px,color:#fff
```
## 1.2 Definición Actores Relevantes

### 1. Tesorero de Grupo

Es el administrador financiero del sistema, su objetivo principal es garantizar la transparencia y el orden de las cuentas del grupo.

- Responsabilidades: Crear y asignar deudas a los beneficiarios, validar comprobantes de pago manuales, generar reportes financieros globales y gestionar dinero de las unidades.
- Accesos: Posee acceso de lectura y escritura a módulos contables de todas las unidades del grupo.

### 2. Dirigentes y Guiadoras

Encargados de cada unidad (Manada, bandada, Tropa, Compañía, Pioneros y Caminantes), proveen al sistema de datos y rinden cuentas de unidad a tesorería.
- Responsabilidades: Cargar y gestionar información de los beneficiarios (fichas médicas, autorizaciones y datos personales) y consultar el estado de deuda de su unidad para autorizar la participación en actividades y revisar estado financiero de la propia unidad.
- Accesos: Su acceso está restringido únicamente a los datos de los beneficiarios y el estado financiero de su propia unidad.

### 3. Apoderados/as

Usuario que representa al beneficiario ante el grupo, su interacción es principalmente de consulta y recepción de información.
- Responsabilidades: Visualizar el desglose de deudas pendientes, descargar comprobantes de pago y recibir comunicados oficiales de la unidad.
- Accesos: Solo puede visualizar información vinculada a sus propios beneficiarios asociados.

### 4. Administrador

Responsable de la plataforma, se encarga de la integridad, seguridad y disponibilidad del sistema.
- Responsabilidades: Gestión de cuentas de usuario, configuración de niveles de seguridad, mantenimiento de la base de datos y soporte técnico.
- Accesos: Control total sobre la infraestructura del sistema y gestión de roles.


## 1.2 Modelo de Dominio
```mermaid
classDiagram
    class Unidad {
        nombre
        fondosDisponibles
    }

    class Beneficiario {
        nombre
        rut
        fechaNacimiento
    }

    class FichaMedica {
        grupoSanguineo
        alergias
        autorizacionFirmada
    }

    class Deuda {
        monto
        motivo
        estado
    }

    class Pago {
        fecha
        montoInformado
        estaValidado
    }

    class Apoderado {
        nombre
        telefono
    }

    class Tesorero {
        nombre
    }

    class Dirigente {
        nombre
    }

    Unidad "1" -- "1..*" Beneficiario : contiene
    Apoderado "1" -- "1..*" Beneficiario : es-responsable-de
    Dirigente "1..*" -- "1" Unidad : gestiona
    Beneficiario "1" -- "1" FichaMedica : posee
    Beneficiario "1" -- "0..*" Deuda : contrae
    Deuda "1" -- "0..1" Pago : se-cancela-con
    Tesorero "1" -- "*" Deuda : supervisa
```

Este modelo representación gráfica que interpreta la lógica del grupo, este modelo sirve para visualizar y comprender cómo interactúan los elementos significativos antes de la implementación. Se trata de un mapa de contexto que organiza el sistema en torno a la gestión de las Unidades y la protección de datos sensibles de los Beneficiarios (como su Ficha Médica), vinculándolos con un flujo financiero transparente donde se registran Deudas y se validan Pagos bajo la supervisión de roles específicos como el Tesorero, el Dirigente y el Apoderado.
