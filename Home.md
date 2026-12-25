# Wiki Alborada-Project

Este proyecto/aplicación está pensado para organizaciones que deban tener registro de participantes, pagos, circulares, eventos, etc. En específico, este proyecto está enfocado en el grupo Guías y Scouts Alborada, distrito San Antonio, zona Valparaíso. Pero la idea es que sea escalable a más organizaciones que la necesiten.

También en general este proyecto se realizara de la manera mas ordenada posible para que cualquier colaborador pueda ayudar con todo el contexto necesario.

---
## 1. Por dónde empezar

Si acabas de llegar al proyecto, lee las páginas en este orden:

1. [Contexto del Proyecto](Contexto-del-Proyecto): qué problema resuelve, quiénes lo usan, glosario y modelos.
2. [Reglas del Grupo](Reglas-del-Grupo): cuotas, credencial, pagos, receso, unidades y eventos.
3. [Roles y Permisos](Roles-y-Permisos): qué ve y qué hace cada persona.
4. [Documentación de Procesos y HU](Documentación-de-Procesos-y-HU): historias de usuario y diagramas de cada proceso.
5. [Decisiones del Proyecto](Decisiones-del-Proyecto): qué se decidió y por qué.
6. [Guía de Desarrollo](Guía-de-Desarrollo): cómo está hecho, cómo correrlo y cómo colaborar.

## 2. Dónde encontrar cada cosa

| Quiero saber... | Página |
| :--- | :--- |
| Cuánto se cobra y cuándo | [Reglas del Grupo, 1](Reglas-del-Grupo#1-cobros) |
| Qué pasa cuando alguien se va o vuelve | [Reglas del Grupo, 4](Reglas-del-Grupo#4-receso-y-retiro) |
| Quién puede registrar un pago | [Roles y Permisos, 2](Roles-y-Permisos#2-tabla-de-permisos) |
| Cómo se crea una cuenta | [Documentación de Procesos, 3.1](Documentación-de-Procesos-y-HU#31-inscripción-de-un-beneficiario-hu014) |
| Por qué se eligió algo | [Decisiones del Proyecto](Decisiones-del-Proyecto) |
| Qué tablas existen | [Contexto del Proyecto, 1.4](Contexto-del-Proyecto#14-modelo-de-datos) |
| Qué falta por hacer | La tabla de etapas, aquí abajo |

## 3. Etapas del proyecto

El sistema se construye por etapas. En cada una se hace primero el backend y después las pantallas.

| Etapa | Contenido | HU | Estado |
| :--- | :--- | :--- | :--- |
| 1 | Cuentas, inicio de sesión, roles y registro de cambios | HU006 a HU012, HU016 | Entrada, contraseña, cambio de rol, cuentas y registro de cambios listos. El correo está en revisión. |
| 2 | Beneficiarios y apoderados | HU013 a HU015 | Inscripción y segundo apoderado listos. Falta la autorización de datos. |
| 3 | Cuotas, credencial, pagos y atrasados | HU001, HU002, HU005, HU017 a HU024, HU026 a HU028 | Backend y pantallas del apoderado y del tesorero listos. Lista de atrasados lista. |
| 4 | Receso, retiro y cambio de unidad | HU046 a HU049 | Listo |
| 5 | Vista del dirigente y ficha médica | HU003, HU033, HU034, HU045, HU050, HU051, HU055 a HU059 | Lista y asistencia de la unidad listas. La inscripción corta y los datos de la familia están en revisión. La ficha médica y las autorizaciones están diseñadas. |
| 6 | Dinero de la unidad, beneficios, rendiciones y campamentos | HU029 a HU031, HU037 a HU044 | Beneficios listos. Rendiciones, gastos y solicitudes listos. Campamentos listos. |
| 7 | Eventos y avisos | HU025, HU032, HU035, HU036, HU052 a HU054 | Avisos, calendario y rol del comité listos. Las actividades con respuesta están diseñadas. |

El pago en línea (HU004) se hará al final, cuando el grupo elija la pasarela.
