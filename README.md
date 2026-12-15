# Alta y entrega de usuarios por tramos de control

Diagrama interactivo por componentes (carriles) y tramos de control para dar de alta, entregar, restablecer, dar de baja y revisar usuarios de una aplicación sin que nadie más que el usuario conozca su contraseña.

- `index.html`: el diagrama. Se abre en cualquier navegador; no necesita internet ni instalar nada.
- `GUION.md`: guion para presentarlo, versión genérica.
- `guion-completo.html`: guion completo para la sesión, con un diagrama por tramo; el contenido está cifrado y pide contraseña.
- `presentacion.html`: presentación de 27 diapositivas con la identidad de ERA, un diagrama por tramo y con las normas que se aplican (ISO/IEC 27001, OWASP ASVS, NIST SP 800-63, guías de OWASP, Microsoft y el manual de auditoría), con sus logotipos y portadas.
- `assets/` y `ASSETS.md`: imágenes de las normas y sus créditos.

## Cómo modificarlo

Todo el contenido está en el bloque de datos al inicio del `<script>` de `index.html`:

- `CARRILES`: los componentes (filas).
- `TRAMOS`: cada tramo con su título, objetivo, controles, quién conoce la contraseña, pasos y flechas.
- Cada paso lleva `c` (carril), `col` (columna), `tipo` (`inicio`, `actividad`, `envio`, `decision`, `registro`, `resultado` o `sinacceso`), `t` (texto) y, si se quiere, `d` (detalle con `que`, `control` y `evidencia`).
- Cada flecha es `[origen, destino, etiqueta, ruta]`; la ruta es `"h"` (primero horizontal, por omisión) o `"v"` (primero vertical).

Para proponer un cambio, abrir un *issue* o una solicitud de cambios.

## Estándares en que se basa

| Estándar | Qué se tomó |
| --- | --- |
| *The Operational Auditing Handbook* (Chambers y Rand), capítulo 36, «System Access Control» | Alta con autorización, baja inmediata, revisión periódica, y la pregunta sobre cómo se entregan las contraseñas iniciales y cómo se protegen en tránsito |
| [OWASP ASVS 5.0](https://github.com/OWASP/ASVS/tree/v5.0.0_release/5.0/en), requisitos 6.2.1, 6.2.4, 6.2.5, 6.2.10, 6.2.12, 6.3.2, 6.3.3, 6.3.7, 6.4.1, 6.4.6, 7.4.1, 7.4.2, 8.2.1, 8.2.2 y 8.3.1 | Credencial inicial aleatoria, de un solo uso y con caducidad; el administrador no conoce la contraseña; reglas de contraseña; segundo factor; avisos al usuario; cierre de sesiones; mínimo privilegio en el servidor |
| [NIST SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b.html), secciones 3.1.1.2 y 4.6, y [SP 800-63A-4](https://pages.nist.gov/800-63-4/sp800-63a.html), secciones 3.8 y 4.1 | Longitud mínima de 15 caracteres (8 con segundo factor), sin reglas de composición ni cambio periódico, lista de contraseñas comprometidas, códigos de confirmación de 24 horas por correo y confirmación por otro canal |
| [OWASP Forgot Password Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html) | Canal aparte, tokens de un solo uso con caducidad, nunca mandar la contraseña por correo |
| [Microsoft Learn: Temporary Access Pass](https://learn.microsoft.com/entra/identity/authentication/howto-authentication-temporary-access-pass) y [acceso de externos](https://learn.microsoft.com/entra/architecture/6-secure-access-entitlement-managment) | Primer ingreso sin contraseña temporal; vencimiento y revisión trimestral de accesos externos |

Colores y formas por significado: verde, actividad; morado, envío por un canal; amarillo en rombo, decisión; naranja, registro del evento; verde intenso, resultado; gris punteado, sin acceso a credenciales.

Versión pública de referencia, sin datos de ninguna organización.
