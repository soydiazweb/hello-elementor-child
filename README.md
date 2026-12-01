# Hello Elementor Child personalizado

Tema hijo para **Hello Elementor** con utilidades pequeñas de presentación y acceso. La lógica está separada por módulos dentro de `inc/`, los estilos/scripts están en `assets/` y el icono fijo de WhatsApp está en `assets/img/whatsapp.svg`.

## Requisitos

- WordPress 5.9 o superior.
- PHP 7.4 o superior recomendado.
- Tema padre activo o instalado: `hello-elementor`.

## Instalación

1. En WordPress entra a **Apariencia > Temas > Añadir nuevo > Subir tema**.
2. Sube el ZIP del tema hijo.
3. Activa **Hello Elementor Child**.
4. Entra a **Apariencia > Opciones del tema** y revisa textos, botones, colores, tamaños, URLs configurables y seguridad antispam de formularios.
5. Entra a **Apariencia > Conexión al panel**, pon la dirección del panel y la clave de registro, y pulsa **Registrar este sitio**.
6. Ve a **Ajustes > Enlaces permanentes** y pulsa **Guardar cambios** si la ruta `/panel/admin/` no responde después de actualizar archivos.

## Estructura

```text
hello-theme-child/
├── functions.php
├── style.css
├── README.md
├── readme.txt
├── .gitignore
├── .distignore
├── assets/
│   ├── css/
│   │   ├── back-to-top.css
│   │   ├── login.css
│   │   └── shortcodes.css
│   ├── img/
│   │   └── whatsapp.svg
│   └── js/
│       ├── back-to-top.js
│       ├── custom.js
│       └── login.js
├── inc/
│   ├── access-rules.php
│   ├── agente.php
│   ├── agente/
│   │   ├── class-admin.php
│   │   ├── class-ajustes.php
│   │   ├── class-bitacora.php
│   │   ├── class-correo.php
│   │   ├── class-dos-factores.php
│   │   ├── class-firma.php
│   │   ├── class-fondo.php
│   │   ├── class-formularios.php
│   │   ├── class-normas.php
│   │   ├── class-ordenes.php
│   │   ├── class-reporte.php
│   │   ├── class-silencio.php
│   │   ├── class-tienda.php
│   │   └── class-vigilante.php
│   ├── assets.php
│   ├── back-to-top.php
│   ├── custom-login.php
│   ├── email-templates.php
│   ├── form-security.php
│   ├── helpers.php
│   ├── i18n.php
│   ├── shortcodes.php
│   ├── theme-options.php
│   └── whatsapp-button.php
└── languages/
```

## Opciones del tema

La configuración está en:

```text
Apariencia > Opciones del tema
```

La pantalla administrativa incluye una guía en español y un diseño más moderno con tarjetas, controles tipo switch y pestañas para idiomas.

Desde ahí se administra:

- **Back to Top:** activación, icono, texto accesible, tamaño, color de fondo, color del icono, color del borde y color al pasar el mouse.
- **WhatsApp:** activación, número, tamaño, texto accesible y mensaje inicial.
- **Shortcode `[back]`:** icono, texto y URL de respaldo.
- **Shortcode `[powerby]`:** texto, URL, texto del enlace y apertura en nueva pestaña.
- **Formularios `formsw`:** contenedor para activar etiquetas flotantes desde placeholder, validaciones básicas y textarea sin resize en los formularios internos.
- **Seguridad antispam de formularios:** bloqueo de palabras spam, bloqueo de URLs fuera de campos enlace, bloqueo de fragmentos maliciosos e IPs bloqueadas.
- **Login y redirecciones:** título, subtítulo, texto de regreso y URL de contacto/respaldo.
- **Idiomas:** traducciones administrables por pestañas.

## Conexión al panel

El tema trae dentro el **agente de Solución Web**: no hay nada que instalar
aparte. Su pantalla está en:

```text
Apariencia > Conexión al panel
```

Desde la versión 2.6.1 son cuatro pestañas:

- **Conexión** — la dirección del panel, la clave de registro y el interruptor
  de reporte. Al registrar el sitio, el agente manda su primer reporte en ese
  momento; no hay que esperar al del día siguiente.
- **Correo** — comprueba que el sitio puede enviar correo. Hay que hacerlo
  antes de encender los dos pasos: si el correo no sale, el código no llega y
  los administradores se quedan fuera.
- **Dos pasos** — pide un código por correo al entrar, además de la contraseña.
- **Códigos de respaldo** — para entrar si se pierde el acceso al correo.

### Apagar el reporte

La casilla **«Este sitio le reporta al Panel Kinsta»**, en la pestaña de
Conexión, se apaga en los sitios que no están en ese servidor. Apagada:

- no sale el reporte diario ni se pregunta si hay algo pendiente;
- se quitan los dos eventos programados, no solo se deja de enviar;
- **el resto del tema no cambia**: el código por correo al entrar y el silencio
  de los avisos automáticos de WordPress siguen funcionando igual.

### El registro de actividad

Desde la versión 2.6.3 el agente lleva, **dentro del propio sitio**, el
registro de quién entró y qué tocó: accesos y salidas, intentos fallidos,
usuarios creados y borrados, cambios de rol, plugins y temas activados o
actualizados, contenido publicado o enviado a la papelera, y cambios en cinco
ajustes que son normas de seguridad.

Lo que **no** guarda, a propósito: contraseñas, la IP entera —se le quita el
último trozo— y nada de lo que hacen los visitantes del sitio.

Se queda en una tabla del sitio durante doce meses, con limpieza automática
cada noche. Al panel sube solo un resumen pegado al reporte diario; el detalle
sube únicamente si alguien lo pide desde el panel, y entonces se enseña y se
borra a los siete días.

Si el agente se desactiva, el registro deja de anotar. Y de antes de
instalarlo no hay nada.

### Qué manda, y cuándo

Una vez al día, a las 05:00, con un desfase fijo que sale del propio dominio
para que muchos sitios no llamen al panel en el mismo minuto. Manda quién tiene
acceso de administrador, cómo está el sitio respecto a las normas de seguridad
y, desde la 2.6.3, un resumen del registro de actividad —las cuentas, no las
filas—. Si hace falta antes, hay un botón para mandarlo en el momento.

El sitio **nunca abre una puerta hacia afuera**: es el sitio el que llama al
panel, nunca al revés.

## Botón flotante de WhatsApp

El botón se configura desde **Apariencia > Opciones del tema > Botón flotante de WhatsApp**.

Para activarlo:

1. Marca **Mostrar botón**.
2. Coloca el número en formato internacional, sin espacios ni signo `+`.
3. Configura el tamaño del botón.
4. Configura el texto accesible y el mensaje inicial.

Ejemplo de número:

```text
50255555555
```

El icono de WhatsApp **no es administrable**. El tema usa siempre el vector fijo incluido en:

```text
assets/img/whatsapp.svg
```

Cuando WhatsApp y Back to Top están activos, WhatsApp se coloca automáticamente arriba de Back to Top. Ambos botones se mantienen circulares aunque cambies el tamaño.

## Back to Top

El botón **Back to Top** aparece globalmente en el frontend y permite volver al inicio de la página actual.

Desde opciones puedes configurar:

- Activar/desactivar.
- Icono.
- Texto accesible.
- Tamaño.
- Color de fondo.
- Color del icono.
- Color del borde.
- Color de fondo al pasar el mouse.

## Shortcodes disponibles

Solo existen 2 shortcodes oficiales.

### `[powerby]`

Muestra el año actual y un enlace configurable.

Ejemplos:

```text
[powerby]
[powerby text="Solución Web"]
[powerby label="Desarrollado por" text="fullcom" url="https://fullcom.ec"]
```

### `[back]`

Muestra un botón para regresar a la página anterior del navegador. Si no existe historial, usa una URL de respaldo.

Ejemplos:

```text
[back]
[back text="Volver"]
[back icon="‹" fallback="/contacto/"]
```

## Formularios dentro de un contenedor con clase `formsw`

Para activar las mejoras automáticas, agrega la clase CSS `formsw` a un contenedor padre. El tema buscará automáticamente cualquier `<form>` dentro de ese contenedor, aunque esté en varios niveles internos, y aplicará el efecto y las validaciones.

Ejemplo base:

```html
<div class="formsw">
  <!-- El form puede estar directamente aquí o dentro de otros divs/widgets -->
  <div class="contenedor-interno">
    <form>
      <input type="text" name="nombre" placeholder="Nombre">
      <input type="number" name="cantidad" placeholder="Cantidad">
      <input type="tel" name="telefono" placeholder="Teléfono">
      <textarea name="mensaje" placeholder="Mensaje"></textarea>
      <button type="submit">Enviar</button>
    </form>
  </div>
</div>
```

También sigue funcionando si colocas `formsw` directamente en el `<form>`, pero la forma recomendada es usarla en un `div` o contenedor padre.

Qué hace automáticamente:

- Convierte el `placeholder` de cada `input` y `textarea` en una etiqueta flotante dentro del campo.
- Los `input type="text"` no permiten números.
- Los `input type="number"` solo permiten números.
- Los `textarea` quedan con `resize: none`.
- Los teléfonos aceptan solo números, mínimo 8 y máximo 11 caracteres.

Para campos especiales puedes usar estas clases o atributos:

```html
<input type="text" class="sw-only-text" placeholder="Nombre">
<input type="text" class="sw-only-number" placeholder="Código numérico">
<input type="text" class="sw-phone" placeholder="Teléfono">
<input type="text" class="sw-allow-numbers" placeholder="Dirección con número">
<input type="text" class="sw-no-validate" placeholder="Campo sin validación automática">
```

También puedes usar `data-sw-field`: `text`, `number` o `phone`.


## Seguridad antispam de formularios

El tema integra las funcionalidades del plugin **No URL Field** para que puedas usar solo el tema hijo.

La configuración está en:

```text
Apariencia > Opciones del tema > Seguridad antispam de formularios
```

Funcionamiento:

- Bloquea envíos de formularios de Elementor Pro cuando un campo contiene palabras o frases definidas como spam.
- Bloquea URLs dentro de campos normales de texto, teléfono, email o textarea.
- Permite URLs únicamente cuando el campo del formulario es de tipo enlace/URL.
- Incluso en campos de enlace, bloquea protocolos o fragmentos sospechosos como `javascript:`, `data:`, acortadores o dominios agregados a la lista de fragmentos maliciosos.
- Trae una lista inicial editable de IPs y rangos CIDR bloqueados, uno por línea.
- Puede agregar automáticamente a la lista de IPs bloqueadas la IP que envía spam.

Notas de uso:

- Si un campo necesita aceptar un enlace, créalo como campo tipo URL/enlace en Elementor Pro.
- Si un visitante legítimo queda bloqueado por una palabra demasiado general, elimina o ajusta esa palabra en la lista de palabras spam.
- Las opciones antiguas del plugin `custom_form_keywords` e `ips_bloqueadas` se migran automáticamente al tema si existían en la base de datos.
- La lista inicial se puede borrar, reemplazar o ampliar desde el administrador. Acepta IP exacta, por ejemplo `203.0.113.10`, y rango CIDR, por ejemplo `45.82.76.0/24`.

## Idiomas y traducciones administrables

En **Apariencia > Opciones del tema > Idiomas** los textos se administran mediante pestañas.

Idiomas incluidos en la pantalla:

- Español.
- Inglés.
- Francés.
- Italiano.
- Portugués.
- Alemán.

Funcionamiento:

1. Los campos generales funcionan como respaldo.
2. Los campos por idioma reemplazan el texto general cuando WordPress detecta ese idioma.
3. Si un campo de idioma queda vacío, el tema usa el valor general.
4. Para textos técnicos que no aparecen en la pantalla de opciones, usa los archivos `.po/.mo` dentro de `languages/` o un plugin como Loco Translate.

## Login personalizado

El tema crea el acceso privado en:

```text
/panel/admin/
```

También adapta enlaces de login, logout y recuperación de contraseña para evitar que el usuario termine en `wp-login.php`.

## Reglas de acceso

Para usuarios anónimos:

- `/wp-login.php` devuelve 404.
- `/wp-admin/` devuelve 404.
- Las páginas 404 se redirigen a la URL de contacto/respaldo configurada.

Los usuarios con permisos de administración pueden seguir trabajando normalmente.

## Limpieza de archivos

El tema incluye:

```text
.gitignore
.distignore
```

Estos archivos evitan que se suban o empaqueten archivos basura de macOS, Windows, editores, temporales y paquetes generados, por ejemplo:

```text
.DS_Store
__MACOSX/
._*
Thumbs.db
Desktop.ini
.idea/
.vscode/
*.log
*.tmp
*.zip
*.rar
```

## Mantenimiento recomendado

- No agregar lógica directamente en `functions.php`.
- Crear un archivo nuevo dentro de `inc/` para cada funcionalidad nueva.
- Colocar CSS en `assets/css/`.
- Colocar JavaScript en `assets/js/`.
- Mantener recursos visuales, como SVG o imágenes, en `assets/img/`.
- Actualizar la versión en `functions.php`, `style.css` y `readme.txt` cuando haya cambios.

## Cambios en 2.6.4 (2026-11-30)

- **Corregido el conteo de contraseñas de aplicación.** La cifra que el agente
  le mandaba al panel no era de contraseñas: era, casi exacta, la de usuarios
  del sitio. Un usuario sin ninguna no tiene esa meta, `get_user_meta( …, true )`
  devuelve cadena vacía, y el `(array) ''` de antes daba `[ '' ]`, que cuenta
  uno. Así que cada usuario sin contraseñas sumaba una, y la norma «las
  contraseñas de aplicación están contadas» fallaba en todos los sitios.
- Mismo arreglo que el plugin del agente trajo en su 0.7.1. La versión del
  agente que declara el tema pasa de `0.7.0-tema` a **`0.7.1-tema`**.

## Cambios en 2.6.3 (2026-11-26)

- El agente lleva el **registro de actividad del sitio**: quién entró, quién
  intentó entrar y falló, y qué se tocó. Tabla propia dentro del sitio, doce
  meses de historial y limpieza automática cada noche.
- No guarda contraseñas, ni la IP entera, ni nada de lo que hacen los
  visitantes.
- Al panel sube solo un resumen pegado al reporte diario. El detalle sube
  únicamente si alguien lo pide, por el mismo camino firmado de las demás
  órdenes: **el sitio no abre ninguna puerta nueva hacia afuera**.

## Cambios en 2.6.2 (2026-11-26)

- **Corregida la medición de la tienda.** Al contar pedidos pagados se
  comprobaba que la tabla `wc_orders` existiera, dando por hecho la columna
  `date_paid_gmt`. WooCommerce la renombró por el camino, así que una tienda
  que encendió HPOS hace tiempo puede no tenerla: la consulta moría con
  «Unknown column» y el error salía impreso en medio del reporte. Ahora se
  comprueba la columna, y sin ella se cuenta por entradas.
- **La casilla «Este sitio le reporta al Panel Kinsta» ahora apaga de
  verdad.** El candado estaba solo en los eventos programados, pero no son la
  única puerta: el agente también llama al panel cuando cambia quién tiene
  control del sitio, y desde el botón «Reportar ahora». Un sitio con el
  reporte apagado seguía llamando al panel en cuanto alguien creaba un
  usuario. El candado se movió a la única puerta por la que pasan todas.

## Cambios en 2.6.1 (2026-11-19)

- **Apariencia > Conexión al panel** pasa a cuatro pestañas —Conexión, Correo,
  Dos pasos y Códigos de respaldo— en vez de cuatro bloques en una sola página.
- Nueva casilla **«Este sitio le reporta al Panel Kinsta»**. Apagada, el sitio
  deja de reportar y se quitan sus dos eventos programados; el código por
  correo y el silencio de los avisos de WordPress siguen funcionando.
- Al registrar el sitio, el agente manda su **primer reporte en ese momento**.
  Antes solo pedía el token y el panel no sabía nada del sitio hasta el día
  siguiente. Si ese envío falla, el registro no se deshace.

## Cambios en 2.6.0 (2026-11-18)

- El **agente de Solución Web** vive dentro del tema (`inc/agente.php` y
  `inc/agente/`). No hace falta instalar el plugin suelto.
- Si el plugin *Agente Solución Web* sigue instalado en el sitio, manda el
  plugin y el tema se aparta: no se duplica nada.
- Pantalla **Apariencia > Conexión al panel**, con el diseño de este tema.
- Corregida la verificación en dos pasos en los sitios con login propio: antes
  daba error fatal al entrar, y el código no tenía dónde llegar porque el tema
  rebota `wp-login.php`.

## Corrección de idiomas en 2.5.1 (2026-11-16)

- Corregidos los nombres de las traducciones del tema hijo: WordPress busca `languages/es_GT.mo`, `languages/es_ES.mo`, etc., **no** `languages/hello-elementor-child-es_GT.mo` dentro del tema.
- Se incluyen los archivos `.po` editables y `.mo` compilados para los 17 locales regionales de español, además de `es` y `es_419`.
- Completadas las traducciones de mostrar/ocultar contraseña, mensajes de correos y shortcodes.
- Se mantiene el dominio `hello-elementor-child` para todas las llamadas `__()` y el registro del dominio en `after_setup_theme`.
- Después de actualizar el tema, limpia la caché del sitio (y PHP OPcache si está activo) y abre nuevamente `/panel/admin/`. El sitio debe estar en un locale español en **Ajustes > Generales > Idioma del sitio**.

## Cambios en 2.5.0 (2026-11-09)

- Iconos de mostrar/ocultar contraseña renovados y consistentes en inicio de sesión y restablecimiento, con etiquetas accesibles traducibles.
- Nueva plantilla HTML para los mensajes de texto plano enviados con `wp_mail` (notificaciones de nuevo usuario, cambios de cuenta, recuperación de contraseñas y otras notificaciones de WordPress).
- El color de marca se obtiene de la paleta principal del kit activo de Elementor, luego de los ajustes de color del tema, y finalmente del color neutro del tema hijo. Los cambios de paleta se reflejan en nuevos mensajes automáticamente.
- Enlaces a `wp-login.php` en notificaciones WordPress se convierten a la ruta personalizada `/panel/admin/` en los casos admitidos, preservando parámetros de recuperación.
- Los correos que ya sean HTML se conservan, evitando sobrescribir las plantillas de WooCommerce u otros complementos.
- Desactivar la plantilla global desde PHP: `add_filter( 'hello_elementor_child_enable_email_template', '__return_false' );`.

> La plantilla modifica la presentación, no la infraestructura de entrega. Es recomendable configurar un proveedor SMTP/transaccional y probar la entrega real tras instalar el tema. La versión no modifica archivos del tema padre.
