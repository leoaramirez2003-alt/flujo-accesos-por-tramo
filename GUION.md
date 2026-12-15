# Guion para explicar el alta y la entrega de usuarios por tramos de control

Duración sugerida: 15 minutos de exposición y 10 de decisiones. Abrir `index.html` en la pantalla «Qué se corrige».

**Regla para quien expone.** Hablar del proceso, no de herramientas. Si preguntan «¿con qué se hace?», la respuesta es: «eso lo resuelve el área de sistemas; aquí acordamos qué debe pasar».

**Mensaje central.** En ningún tramo un tercero ni quien da de alta conocen la contraseña de una persona. Antes de la activación la contraseña no existe; después, sólo la conoce el usuario.

## Apertura (1 minuto) · «Qué se corrige»

«Este flujo lleva a la práctica la matriz de permisos y las reglas del área: cómo se pide un acceso, quién lo autoriza, cómo se entrega sin que nadie más conozca la contraseña, y cómo se quita y se revisa. Cada pantalla es un tramo de control. Arriba a la derecha siempre dice quién conoce la contraseña en ese momento.»

## Tramo 1 · Solicitud autorizada (1.5 minutos)

«Todo empieza con una solicitud por escrito, con folio, que firma el jefe del área. Dice qué perfil de la matriz lleva la persona y qué cuentas revisa. Nadie pide ni autoriza su propio acceso, y nadie recibe listas de personas por mensajería.»

## Tramo 2 · Perfiles privilegiados (1 minuto)

«Si el perfil es de analista o coordinador, basta la firma del jefe. Si es Administrador, Sistemas o una cuenta de un proveedor, que pueden cambiar el sistema o ver todo, además aprueba Dirección. Las cuentas de proveedores siempre tienen fecha de vencimiento.»

## Tramo 3 · Alta de la cuenta (1 minuto)

«Sistemas crea la cuenta exactamente como se autorizó. La cuenta nace sin contraseña: quien da de alta no escribe, no elige y no ve ninguna.»

## Tramo 4 · Entrega por dos canales (2.5 minutos)

«La activación llega en dos piezas. Un enlace de un solo uso, que sale del buzón institucional de avisos y llega sólo al buzón de la persona, y vence en 24 horas. Y un código de seis dígitos que Sistemas dicta por una llamada, después de confirmar la identidad. Ninguna de las dos sirve sola y ninguna es la contraseña.»

Si preguntan por qué no mandar la contraseña por correo: «Porque quien la manda la conoce y queda guardada en sus enviados. Con dos piezas, quien manda el enlace no tiene el código, y el código solo no abre nada.»

Si preguntan por qué del buzón de avisos y no del de Sistemas: «Si saliera del buzón de quien da de alta, esa persona tendría las dos piezas.»

## Tramo 5 · Activación (1.5 minutos)

«La persona abre el enlace, captura el código y define ella misma su contraseña. Desde aquí sólo ella la conoce, y se guarda de forma que nadie la pueda leer. Si el enlace venció, se reemite.»

Reglas de la contraseña: mínimo 15 caracteres sin segundo factor, o 8 con segundo factor; se permiten frases; no se obligan mayúsculas ni símbolos; se rechazan las contraseñas conocidas o filtradas.

## Tramo 6 · Confirmación y cierre (1 minuto)

«La persona entra y confirma que ve sólo su perfil y sus cuentas. La sesión se cierra sola tras un tiempo sin actividad, sin perder lo guardado, y el usuario se bloquea si falla varias veces.»

## Tramo 7 · Restablecimiento y cambios (1 minuto)

«Si alguien olvida su contraseña, la restablece él mismo con un enlace nuevo. Sistemas puede iniciar el restablecimiento, pero nunca ve la contraseña nueva. Un cambio de perfil es una solicitud nueva firmada por el jefe.»

## Tramo 8 · Baja (1 minuto)

«Cuando alguien sale o cambia de puesto, el jefe avisa el mismo día y la cuenta se suspende; sus sesiones se cortan en ese momento. La cuenta no se borra, para conservar quién hizo qué.»

## Tramo 9 · Revisión trimestral (1 minuto)

«Cada tres meses cada jefe recibe la lista de su equipo con perfil, cuentas y último ingreso, y confirma o pide bajas. Dirección revisa los perfiles privilegiados y las cuentas de proveedores. Las cuentas sin ingreso en 90 días se suspenden solas.»

## Decisiones que pedir

1. Confirmar que el jefe del área autoriza y que Dirección aprueba sólo los perfiles privilegiados.
2. Quién tiene los perfiles «Sistemas» y «Administrador».
3. Que cada alta registre quién la autorizó.
4. Que ningún perfil de sistemas opere el negocio y que ningún perfil pueda preparar y aprobar lo mismo.
5. Contar con un buzón institucional de avisos antes de dar de alta usuarios de producción.
