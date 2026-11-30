# Módulos del tema

Esta carpeta contiene la lógica PHP del tema hijo. `functions.php` solo define constantes y carga estos módulos.

## Archivos

- `i18n.php`: carga traducciones desde `/languages`.
- `helpers.php`: funciones compartidas como URLs de login, recuperación y contacto.
- `theme-options.php`: pantalla **Apariencia > Opciones del tema**, diseño administrativo moderno, opciones configurables y pestañas de idiomas.
- `assets.php`: carga CSS/JS del tema e imprime variables CSS para tamaños y colores de botones flotantes.
- `access-rules.php`: reglas para bloquear `/wp-login.php`, `/wp-admin/` y redirigir 404.
- `custom-login.php`: login personalizado en `/panel/admin/`.
- `back-to-top.php`: botón global para volver arriba; su icono, textos, colores y tamaño se administran desde opciones del tema.
- `whatsapp-button.php`: botón flotante global de WhatsApp, colocado arriba de Back to Top cuando ambos están activos; su número, mensaje y tamaño se administran desde opciones del tema. El icono no es administrable y usa `assets/img/whatsapp.svg`.
- `shortcodes.php`: registra únicamente `[powerby]` y `[back]`.
- `agente.php`: arranca el agente de Solución Web, que le reporta al Panel Kinsta quién tiene acceso de administrador y enciende la verificación en dos pasos por correo. Se aparta solo si el plugin suelto *Agente Solución Web* sigue instalado en el sitio.
- `agente/`: las clases del agente. Nueve de los trece archivos son **copia exacta** del plugin `agente-sitio`, para poder traer una corrección sin tocarlos. Los cuatro que cambian, y por qué:
  - `agente/class-admin.php`: dibuja la pantalla **Apariencia > Conexión al panel** con el diseño de este tema en vez del aspecto suelto de WordPress. Es un archivo distinto de arriba abajo.
  - `agente/class-ajustes.php`, `agente/class-reporte.php` y `agente/class-ordenes.php`: el plugin tal cual, **más** el ajuste `panel_activo` y su candado. El plugin no lo necesita porque solo se instala donde se quiere que reporte; el tema va también en sitios que no están en el servidor del panel. En los tres el añadido va marcado con su comentario, así que el diff contra el plugin debe ser **solo** ese bloque.

## Recursos visuales

Los recursos visuales deben ir en:

```text
assets/img/
```

El SVG fijo de WhatsApp está en:

```text
assets/img/whatsapp.svg
```

## Regla de mantenimiento

El tema incluye `.gitignore` y `.distignore` en la raíz para evitar que se migren archivos basura de macOS/Windows, temporales, logs, carpetas de editores o ZIPs generados.

Si hay que actualizar el agente:

1. Se copian los nueve archivos de copia exacta de `includes/` del plugin a `inc/agente/`.
2. `class-ajustes.php`, `class-reporte.php` y `class-ordenes.php` también se copian del plugin, y **se les vuelve a poner el bloque de `panel_activo`**. No basta con dejar la versión vieja del tema: así fue como la copia del tema se quedó sin el arreglo del 23 de noviembre en `class-tienda.php` y el reporte reventaba en las tiendas con el esquema viejo de HPOS.
3. `class-admin.php` **no se toca**: es la pantalla con el diseño de este tema.
4. Se sube la marca de versión en `inc/agente.php` (`SWA_VERSION`, con el sufijo `-tema`) a la del plugin, y la versión del tema en `style.css`, `functions.php` y `readme.txt`.
5. Se comprueba que el diff contra el plugin sea **solo** `class-admin.php` entero y los tres bloques de `panel_activo`. Cualquier otra diferencia es una corrección del plugin que no se trajo.

El candado de `panel_activo` va dentro de `SWA_Reporte::enviar()`, no solo en los relojes: el vigilante llama a `enviar()` cuando cambia quién tiene control del sitio, y el botón «Reportar ahora» también. Si el candado estuviera solo en el reloj, un sitio con el panel apagado seguiría llamando al panel.

No agregar lógica directamente en `functions.php`. Para nuevas funcionalidades, crear un módulo claro en esta carpeta y cargarlo desde `functions.php`. Si la funcionalidad es visual y depende del tema, puede quedar aquí; si es una regla de negocio reutilizable entre muchos sitios, conviene convertirla en plugin.
