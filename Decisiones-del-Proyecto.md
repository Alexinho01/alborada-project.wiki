# Decisiones del Proyecto

Cada decisión dice qué se eligió y por qué. Las reglas completas están en [Reglas del Grupo](Reglas-del-Grupo).

## 1. Cuentas y acceso

| ID | Decisión | Por qué |
| :--- | :--- | :--- |
| **D01** | Se entra con correo o con teléfono. | No todos los apoderados tienen correo. |
| **D02** | Cada persona crea su contraseña con un enlace que sirve una vez y dura 48 horas. | Nadie más conoce la contraseña, tampoco el administrador. |
| **D03** | El enlace se envía por correo. Quien no tiene correo lo recibe por WhatsApp. | Llega a todas las familias. |
| **D04** | Solo el administrador entrega un segundo enlace. | Con un enlace se cambia la contraseña. Si lo diera un dirigente, podría entrar a la cuenta de una familia de otra unidad. |
| **D05** | Después de 5 intentos fallidos seguidos, la cuenta se bloquea 15 minutos. | Dificulta adivinar contraseñas. |
| **D06** | Al crear una contraseña nueva se cierran las demás sesiones de esa cuenta. | Si alguien había entrado sin permiso, queda fuera. |
| **D07** | Cada persona trabaja con un rol a la vez. | Es claro qué puede hacer, y el registro muestra con qué rol lo hizo. |

## 2. Beneficiarios y apoderados

| ID | Decisión | Por qué |
| :--- | :--- | :--- |
| **D08** | El beneficiario se inscribe junto con su apoderado. | Ningún beneficiario queda sin una persona responsable. |
| **D09** | Puede haber hasta dos apoderados con los mismos permisos. | Muchas familias comparten la responsabilidad. |
| **D10** | Si el apoderado ya tiene cuenta, se usa la misma. | Quien tiene varios hijos entra una sola vez y los ve a todos. |
| **D11** | Las personas no se borran, quedan inactivas. | Se conserva el historial de pagos, y pueden volver. |
| **D12** | La fecha de nacimiento es obligatoria y la dirección es opcional. | Se piden solo los datos que el grupo necesita. |
| **D13** | El RUT se revisa y se guarda siempre con el mismo formato. | Evita inscribir dos veces a la misma persona. |
| **D62** | La etapa actual la pone el dirigente cuando la entrega. La que corresponde por edad la calcula el sistema. | Se nota de inmediato a quién le falta avanzar. |
| **D63** | La asistencia no cuenta los días sin actividad. | A nadie le baja el porcentaje por una reunión que no se hizo. |

## 3. Cobros y pagos

| ID | Decisión | Por qué |
| :--- | :--- | :--- |
| **D14** | El sistema crea las cuotas y la credencial. | El tesorero no las carga una por una y no se olvida ninguna. |
| **D15** | Si el sistema estuvo apagado, al encender crea lo que falta. | Un corte no deja meses sin cobrar. |
| **D16** | No puede existir dos veces la misma cuota o credencial para una persona. | Evita cobrar dos veces. |
| **D17** | Los valores se cambian desde el sistema, con el mes desde el que rigen. | El tesorero no depende de un programador. |
| **D18** | Un valor nuevo no cambia las cuotas pagadas ni las de meses que ya comenzaron. Sí cambia las pendientes de meses futuros. | Nadie paga más por un mes que ya debía, y todos pagan lo mismo por el mismo mes. |
| **D19** | La primera cuota depende del día 15 \*. | Quien entra a fin de mes no paga un mes que casi no usó. |
| **D20** | La credencial se paga completa en cualquier mes \*. | El registro es anual. |
| **D21** | Las cuotas se adelantan hasta marzo \*. | En abril puede cambiar el valor. |
| **D22** | Las cuotas se pagan en orden. | No quedan meses antiguos sin pagar entre meses pagados. |
| **D23** | El sistema calcula el total del pago. | Evita errores al escribir montos. |
| **D24** | Los pagos se anulan con un motivo, no se borran. | Todo cambio en el dinero se puede revisar después. |
| **D25** | Para anular un pago antiguo se anulan primero los más nuevos \*. | Mantiene el orden de las cuotas. |
| **D26** | Solo el tesorero y el administrador crean cobros y registran pagos. | El dinero tiene responsables claros. |
| **D27** | El pago en línea queda para el final. Las opciones son Khipu y Fintoc \*. | El sistema ya sirve con pagos en efectivo y transferencia. |
| **D43** | Para cobrar a todo el grupo se escribe el monto en palabras. | Un cero de más llegaría a todas las familias. Escribirlo obliga a revisar la cifra. |
| **D44** | Un cobro extraordinario se corrige o se anula completo. | El tesorero arregla el error una vez y no familia por familia. |
| **D45** | Las deudas de un cobro extraordinario se unen en la tabla `cobros`. | Permite corregirlas todas a la vez. |
| **D46** | El tesorero cambia el valor de la credencial en cualquier mes de la temporada, con un motivo. | Un valor mal puesto se debe poder corregir rápido. El cambio queda en el registro con su motivo. |
| **D47** | La credencial que no se pagó en su temporada vence y no se arrastra. | Vale por un año. Pagarla después de la temporada no sirve, y en abril comienza otra. |
| **D49** | El pago de una credencial no se anula después de su temporada. | Quedaría vencida y no se podría volver a registrar. |
| **D66** | El precio de un campamento lo calcula el sistema con sus costos y quiénes van. | Evita sacar la cuenta en una planilla y permite mostrarles el desglose a las familias. |
| **D67** | El dinero de cada campamento se cuenta aparte del dinero del grupo. | Se ve si lo juntado alcanza para lo que se debe pagar. |
| **D68** | Los recesos, retiros, vueltas y cambios de unidad van en una sola tabla. | Los cuatro son un pedido que alguien responde, con una fecha y un estado. |
| **D69** | No se pregunta la razón de un receso, y el registro no guarda el motivo de un rechazo. | Puede ser un tema de salud o de la familia. |
| **D70** | Los dirigentes saben si un beneficiario tiene saldo, pero no cuánto. | El monto lo necesitan solo el tesorero, el administrador y sus apoderados. |

## 4. Receso y dinero de la unidad

| ID | Decisión | Por qué |
| :--- | :--- | :--- |
| **D28** | El receso y el retiro funcionan igual. | Una sola regla es más fácil de entender y de aplicar. |
| **D29** | El receso cuenta desde la fecha pedida, aunque se confirme después. | El apoderado no paga por la demora. |
| **D30** | En un receso se perdonan las cuotas pendientes, pero no la credencial \*. | La persona deja de participar, pero su registro anual ya se cobró. |
| **D31** | El saldo de la unidad se calcula con lo pagado y se acumula \*. | La unidad cuenta solo con dinero que existe. |
| **D32** | Las compras del mes de una unidad se juntan en una sola rendición y se devuelven a su tesorero de unidad. | El tesorero del grupo hace una sola transferencia por unidad. |
| **D56** | Las cuotas se reparten en tercios entre grupo, formación y unidad \*. | Es lo que se hizo en 2025. |
| **D58** | Lo que un beneficiario vende de más en un beneficio queda como saldo suyo, separado del dinero del grupo. | Ese dinero es para sus propios pagos y se guarda de un año a otro. |
| **D48** | El dinero de la credencial se cuenta aparte. | Es de la Asociación. Sumarlo mostraría un saldo que el grupo no puede gastar. |

## 5. Avisos y calendario

| ID | Decisión | Por qué |
| :--- | :--- | :--- |
| **D53** | Un dirigente de unidad publica solo para su unidad. Los dirigentes de grupo, el Tesorero y el Administrador eligen una unidad o todo el grupo. | Cada familia recibe la información que le corresponde. |
| **D54** | Los avisos van sin fotos. | En las fotos aparecen menores, y publicarlas necesita la autorización de sus familias. |
| **D55** | Un aviso quitado se oculta, no se borra. | Se puede revisar qué se informó y quién lo hizo. |
| **D59** | Existe un calendario de todo el grupo, además del de cada unidad. | Los dirigentes saben cuándo otra unidad tiene un evento y evitan que coincidan. |
| **D60** | Si dos eventos coinciden, el sistema avisa y deja guardar. | A veces dos unidades salen el mismo día a propósito. |
| **D61** | El Comité de Apoderados tiene su propio rol, solo para el calendario. | Organiza las actividades del grupo y no necesita ver datos de otras familias. |

## 6. Técnicas

| ID | Decisión | Por qué | Qué se descartó |
| :--- | :--- | :--- | :--- |
| **D33** | Backend con Java 25 y Spring Boot 4. Frontend con React 19 y Astryx. | Están separados y se comunican por la API. | |
| **D50** | La interfaz usa los colores, las letras y la insignia del manual de marca, y se diseña primero para celular. | Las familias reconocen al grupo, y lo que cabe en una pantalla chica también funciona en una grande. | El tema matcha de Astryx, de tonos verdes |
| **D51** | El apoderado tiene cuatro vistas: Inicio, Pagos, Avisos y Mi perfil. En celular van en una barra abajo y en computador, arriba. | Son pocas opciones y quedan a mano. Los demás roles tienen más, por eso usan un menú lateral. | Un mismo menú para todos los roles |
| **D52** | Las cuotas se muestran mes a mes, como pagadas o debidas. | La cuota cambia poco de valor, y lo que la familia necesita saber es qué mes le falta. | Un gráfico de barras |
| **D57** | El tesorero ve una planilla por unidad, con los meses en columnas. En computador usa un menú al lado. | Sigue el orden del Excel que ya conoce, y sus secciones no caben arriba. | Una lista simple de personas |
| **D34** | Código y tablas simples. | Cualquier colaborador debe entenderlos al leerlos. | Capas y patrones que no hacen falta |
| **D35** | La sesión usa una cookie segura. | Se puede cerrar desde el servidor en cualquier momento. | JWT |
| **D36** | Las contraseñas se guardan cifradas con BCrypt. | No se pueden recuperar, ni siquiera con acceso a la base de datos. | |
| **D37** | La API responde con objetos propios y nunca con las entidades. | Evita entregar por error datos de menores. | Devolver las entidades |
| **D38** | Los identificadores son números. | Son simples de leer. La protección está en los permisos. | UUID |
| **D39** | Las pruebas usan PostgreSQL en una base aparte. | Se prueba con el mismo motor que se usará de verdad. | H2 y Testcontainers |
| **D40** | Hibernate actualiza las tablas mientras no haya datos reales. | Es más rápido al comenzar. Se volverá a evaluar antes de guardar datos reales. | Flyway, por ahora |
| **D41** | El correo se enviará con Brevo, usando SMTP común. | El dominio del grupo ya estaba registrado ahí, y se puede cambiar de servicio sin tocar el código. | La cuenta de correo de una persona |
| **D42** | Las fechas de cobro usan la hora de Chile. | El servidor puede estar en otro país. | |
| **D71** | Si el correo no se puede enviar, la inscripción queda hecha y el enlace se manda a mano. | Un problema del correo no debe frenar una inscripción. | Repetir la inscripción completa |
| **D72** | El correo con el enlace va en texto simple. | El servicio de correo no cambia el enlace y se lee en cualquier teléfono. | Un correo con diseño e imágenes |
| **D73** | El dirigente inscribe con pocos datos y la familia completa el resto al entrar. | Los escribe quien los conoce, y la inscripción no se frena. | Pedir todos los datos al inscribir |
| **D74** | La ficha médica usa las mismas preguntas y el mismo formato de la Asociación. | La lee personal de salud y la Asociación pide su propio formulario. | Una ficha con preguntas propias |
| **D75** | La ficha, la firma y los documentos de salud se guardan cifrados. | Son los datos más delicados del sistema. | Guardarlos como el resto de los datos |
| **D76** | Los papeles se llenan en el sistema y además se entregan impresos. | El grupo debe llevarlos en físico a cada actividad. | Tenerlos solo en el sistema |
| **D77** | El bloqueo por datos incompletos se revisa en el servidor, en cada consulta del apoderado. | Ocultar las páginas no alcanza para proteger los datos. | Revisarlo solo en la pantalla |
| **D78** | Si un RUT ya está inscrito, el sistema avisa sin decir de quién es. El RUT del apoderado no se compara con otras cuentas. | Nadie debe averiguar quién tiene cuenta. | Mostrar el nombre de la otra persona |
| **D79** | Para ligar a un beneficiario con una cuenta que ya existe, también debe coincidir el nombre del apoderado. | Un celular mal escrito no debe unir a dos familias. | Buscar solo por el celular o el correo |
| **D64** | Las boletas se guardan en la base de datos, en una tabla aparte. | Un solo respaldo guarda todo, y las listas no cargan los archivos. | Una carpeta del servidor o un servicio en la nube |
| **D65** | Las compras de las unidades y los gastos del grupo y de formación van en una misma tabla. | Guardan los mismos datos y solo cambia de dónde sale el dinero. | Una tabla para cada tipo |
