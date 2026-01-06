# Especificación de Requerimientos

## 1. Historias de Usuario (HU)

### HU001: Gestión de Cobros

**Yo como**: Tesorero de Grupo. \
**Quiero**: Que el sistema asigne automáticamente las cuotas mensuales y me permita registrar pagos basados en los comprobantes recibidos. \
**Para**: Eliminar la carga manual de cobros recurrentes y asegurar que el saldo de cada beneficiario esté siempre actualizado de forma fidedigna.

**Criterio de aceptación 1**: Dado que es el primer día de cada mes, cuando el sistema ejecuta su proceso programado, entonces se debe crear automáticamente una entidad Deuda con el monto de la "Cuota Mensual" para todos los beneficiarios activos del grupo.

**Criterio de aceptación 2**: Dado que he recibido un comprobante de pago vía correo electrónico, cuando ingreso al perfil del beneficiario en el sistema y registro el monto pagado, entonces el sistema debe descontar o eliminar las deudas más antiguas (meses vencidos) hasta agotar el saldo ingresado.

**Criterio de aceptación 3**: Dado que el pago ha sido registrado con éxito, cuando el apoderado consulte su estado de cuenta, entonces el sistema debe reflejar el nuevo saldo y marcar los meses correspondientes como "Pagados" en tiempo real.

**_Importancia HU_**: Esta HU es crítica porque transforma el sistema de una simple libreta de notas a una herramienta de automatización financiera, reduce el error humano en el cobro y permite al tesorero gestionar la morosidad de forma inteligente, aplicando los pagos a los meses que corresponden por antigüedad.

--- 

### HU002: Consulta de Estado Familiar

**Yo como**: Apoderado. \
**Quiero**: Visualizar el desglose de deudas pendientes de mis beneficiarios asociados. \
**Para**: Conocer mis compromisos financieros y recibir información relevante de la unidad de forma oportuna.

**Criterio de aceptación 1**: Dado que he iniciado sesión en la plataforma, cuando accedo al módulo de consulta, entonces el sistema debe filtrar y mostrar únicamente la información vinculada a mis beneficiarios directos.

**Criterio de aceptación 2**: Dado que selecciono una deuda específica, cuando presiono el botón de detalle, entonces el sistema debe desplegar el motivo del cobro (ej. Campamento de Verano, cuotas mensuales) y la fecha de plazo.

**_Importancia HU_**: Esta HU es fundamental porque transparenta el proceso de cobro hacia las familias y permite que el apoderado gestione sus pagos sin necesidad de consultar manualmente al dirigente.

---

### HU003: Acceso a Información de Beneficiarios

**Yo como**: Dirigente de Unidad. \
**Quiero**: Consultar la ficha médica y/o datos de los beneficiarios de mi unidad. \
**Para**: Tener acceso inmediato a información, que resulte útil en ese momento (numero de participantes, inscritos, pagos, etc).

**Criterio de aceptación 1**: Dado que tengo el rol de dirigente asignado a una unidad específica, cuando ingreso al perfil de un scout de mi sección, entonces el sistema debe permitir la visualización de su ficha médica, autorizaciones y pagos.

**Criterio de aceptación 2**: Dado que intento acceder a la información de un beneficiario que no pertenece a mi unidad, cuando el sistema valida mis permisos, entonces se debe restringir el acceso para proteger la privacidad de los datos sensibles.

**_Importancia HU_**: Esta HU es crítica para la seguridad y gestión de riesgos en actividades al aire libre, garantizando que el responsable directo tenga la información vital del menor bajo su cuidado.

## 2. Diagramas de Secuencia
