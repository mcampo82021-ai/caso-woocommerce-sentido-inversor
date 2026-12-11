# Estudio de caso: tienda WooCommerce para un ebook en PDF

> **English summary.** This is how a small WordPress + WooCommerce store selling one educational ebook was made safe to sell in roughly a month (November 2026). The work covered four areas:
> - **Protected delivery:** the PDF is served only through WooCommerce, and a full purchase was tested end to end without charging anyone.
> - **File and price changes:** the product file and price were replaced without breaking existing downloads.
> - **Legal compliance at checkout:** a mandatory terms checkbox for every payment method, opt-in email marketing, and analytics loaded only after cookie consent.
> - **Security incidents:** a public script that exposed an AI API key, internal files served from the web root, and an app database whose row-level security did not protect user data.
>
> Every change to the live server followed the same protocol: written approval, backup with checksums, single exact replacement, hash check before writing, atomic swap, cache purge, verification without a session, and a documented rollback. Real sales, order numbers, IDs and infrastructure details are left out on purpose.

## Contexto

[Sentido Inversor](https://sentidoinversor.com) es un proyecto de educación financiera en español. Su producto principal es un ebook sobre inversión en dividendos, vendido como PDF descargable.

| Pieza | Herramienta |
| --- | --- |
| Sitio | WordPress en hosting compartido, con caché LiteSpeed |
| Portada | HTML estático, servido aparte de WordPress |
| Tienda | WooCommerce, con producto virtual y descargable |
| Pagos | PayPal, Mercado Pago y tarjeta (vía Mercado Pago) |
| Correo | SMTP del hosting para los correos de la tienda; Brevo para la lista de suscripción |
| Analítica | Google Analytics 4 |
| App educativa | Página aparte con base de datos en Supabase |

**Cómo se trabajó:** la autora decide y aprueba; un agente de IA (Claude Code) diagnostica, prepara y ejecuta los cambios en el servidor por SSH y WP-CLI. El caso de IA está en el repositorio [caso-ia-agentes](https://github.com/mcampo82021-ai/caso-ia-agentes).

## El problema

La tienda funcionaba, pero nadie había comprobado de punta a punta qué recibía un comprador, ni qué pasaba con sus datos:

- No se sabía si un pedido real dispararía integraciones viejas, como plugins de correo o automatizaciones de marketing.
- El enlace a la política de privacidad del pago llevaba a un borrador que daba error 404, y el aviso del pago estaba en inglés.
- No había casilla de términos en el pago. Además, el botón de pago exprés de PayPal permitía comprar sin pasar por ella.
- Google Analytics se cargaba sin pedir consentimiento.
- El formulario de recursos gratuitos obligaba a aceptar el correo de marketing para recibir el recurso.
- Una auditoría de seguridad encontró tres problemas graves: un script público con una clave de API, archivos internos servidos desde la web y una base de datos de la app con datos de usuarios legibles por cualquiera.

## Lo que se hizo

### 1. Entrega protegida y compra de prueba sin cobro

El PDF vive en la carpeta protegida de WooCommerce y solo se entrega con un permiso de descarga ligado a un pedido.

Para probar la compra completa sin cobrar a nadie se usó un cupón de un solo uso, con estas restricciones:
- 100% de descuento;
- válido solo para ese producto y para un correo;
- vencimiento a las 48 horas.

Antes de activarlo, el agente revisó **en modo lectura** todo lo que se dispara al crear un pedido:
- ganchos de WooCommerce, fragmentos de código, plugins de correo y marketing, webhooks y pasarelas;
- qué correos salen y a quién.

```mermaid
flowchart LR
    A[Comprador con cupón<br/>de un solo uso] --> B[Checkout<br/>total 0]
    B -->|needs_payment = falso| C[Pedido sin pasarela]
    C -->|producto virtual<br/>y descargable| D[Estado: Completado]
    D --> E[Permiso de descarga<br/>con el archivo protegido]
    E --> F[Correo con el enlace]
    F --> G[Descarga y comprobación<br/>del PDF por su hash]
```

Hallazgos que cambiaron el plan:

- **Un pedido con total 0 se completa solo:** el producto es virtual y descargable, y ningún filtro cambia ese comportamiento. Se comprobó leyendo el código de WooCommerce instalado, sin suponerlo.
- **Un plugin de marketing tenía la autosuscripción activada, aunque sin audiencia elegida.** Con esta prueba no suscribía a nadie. Pero si algún día se elegía una audiencia, cada compra habría empezado a suscribir clientes sin pedirles permiso. Quedó documentado y más tarde el plugin se desactivó.
- **Cancelar el pedido de prueba sí revirtió el contador de ventas.** Se había anticipado lo contrario: es una corrección documentada en el mismo informe.
- **Un cupón antiguo seguía activo, sin vencimiento ni restricción de correo.** Se señaló para decidir qué hacer con él.

La limpieza posterior dejó el cupón en la papelera, sin borrarlo, y el pedido con una nota interna y cancelado. Los permisos de descarga anteriores se compararon fila por fila con el respaldo.

### 2. Cambiar el archivo y el precio sin romper descargas

Al publicarse una edición nueva del libro, el PDF se reemplazó **con el mismo nombre y en la misma ruta**. Así, los compradores anteriores siguen descargando desde su enlace y reciben la versión nueva.

- El archivo se subió a una carpeta de borradores y se comparó su hash con el local.
- Se confirmó, dos veces, que el destino seguía siendo el archivo esperado.
- Se copió como temporal, con los mismos permisos, y se movió sobre el original (`mv`).
- Se comprobó con WooCommerce, en modo lectura, que la descarga resuelve al archivo nuevo.

Para el cambio de precio se buscaron primero todas las apariciones del precio antiguo:
- en la base de datos: contenido, metadatos y opciones;
- en los archivos HTML;
- en las páginas públicas.

Así se separó lo que era de este libro de lo que era de otro producto con el mismo precio.

### 3. Cumplimiento legal en el pago y en los formularios

| Antes | Después |
| --- | --- |
| El enlace a la política de privacidad del pago llevaba a un borrador (404) | Política asignada y verificada sin sesión (HTTP 200) |
| Aviso de privacidad del pago en inglés | Aviso en español, con el texto aprobado |
| Sin casilla de términos | Casilla obligatoria: «He leído y acepto los términos y condiciones y la política de devoluciones», con los dos enlaces |
| Botones de PayPal exprés en la ficha y el carrito, que evitaban la casilla | Retirados de la ficha y del carrito; PayPal sigue en la página de pago |
| Páginas legales duplicadas | Las versiones viejas pasaron a borrador, sin borrarse, con redirección 301 a las vigentes |
| Recurso gratuito solo si aceptabas el correo de marketing | El recurso se envía siempre; la suscripción es una casilla aparte y opcional |
| Google Analytics se cargaba sin consentimiento | Aviso de cookies con «Aceptar» y «Rechazar» del mismo tamaño; GA4 solo se carga después de aceptar |
| Plugin de marketing con autosuscripción latente | Desactivado, sin borrar sus datos |

El orden de los pasos importó:
- **Redirecciones antes de despublicar.** Se desplegaron antes de pasar las páginas viejas a borrador, así que no hubo ningún momento con errores 404.
- **Analítica.** La etiqueta antigua se apagó antes de instalar la nueva, que espera el consentimiento. Así no hubo un intervalo con medición sin permiso.

```mermaid
flowchart TD
    V[Visita] --> C{Aviso de cookies}
    C -->|Aceptar| G[Se carga GA4]
    C -->|Rechazar| N[Sin GA4<br/>y se borran las cookies _ga]
    C -->|Sin respuesta| N2[Sin GA4]
    F[Formulario de recursos] --> R[Se envía el recurso]
    F --> S{¿Casilla de correo<br/>mensual marcada?}
    S -->|Sí| B[Alta en la lista de Brevo]
    S -->|No| X[El correo no se guarda]
```

### 4. Auditoría de captación de correos

Una auditoría de solo lectura encontró tres puntos de captación de correos:
- **Calculadora:** guardaba los correos en la lista de Brevo, pero no tenía doble confirmación ni secuencia de bienvenida comprobable.
- **Formulario de recursos gratuitos:** enviaba el recurso y descartaba el correo.
- **Pago:** guardaba el correo solo como dato del pedido, sin consentimiento de marketing.

La conclusión fue que el embudo «herramienta gratis → correo → libro» todavía no estaba listo para recibir tráfico pagado.

### 5. Incidentes de seguridad

| Hallazgo | Gravedad | Contención |
| --- | --- | --- |
| Un script público reenviaba texto a una API de IA con la clave escrita en el código, sin autenticación y aceptando peticiones de cualquier origen | Crítico | Script y carpeta retirados de la web (respaldados, no borrados), regla del servidor que los exponía quitada y clave revocada el mismo día |
| Archivos internos servidos desde la raíz web: notas de trabajo, registros de errores y respaldos | Importante | Retirados de la web y bloqueo de `.md`, `.log` y `.bak*` en el servidor |
| Editor de archivos del panel de WordPress activo | Importante | Desactivado por configuración, con permisos más estrictos en el archivo de configuración |
| La base de datos de la app dejaba que cualquiera con la clave pública leyera 4 de sus 5 tablas, con datos de usuarios de la app | Crítico | Acceso anónimo cerrado por SQL, app reemplazada por un aviso y comprobación desde fuera |

La comprobación de la base de datos **no leyó ningún dato personal**. Se pidió solo el conteo de filas visibles (`limit=0` con `Prefer: count=exact`). Después del cierre, las 4 tablas responden «permiso denegado», y una inserción anónima de prueba, con un valor claramente falso, fue rechazada.

## El protocolo de despliegue

Cada cambio en el servidor siguió los mismos pasos. Al final se convirtieron en una habilidad reutilizable del agente, que se cuenta en [caso-ia-agentes](https://github.com/mcampo82021-ai/caso-ia-agentes).

```mermaid
sequenceDiagram
    participant A as Autora
    participant C as Agente (Claude Code)
    participant S as Servidor
    A->>C: Aprobación por escrito (alcance exacto)
    C->>C: Tomar el candado del servidor
    C->>S: Respaldo + sha256 (servidor y local)
    C->>S: Subir y comparar el hash de lo subido
    C->>S: ¿El destino sigue con el hash esperado?
    alt cambió
        C-->>A: ALTO, no se escribe
    else igual
        C->>S: Reemplazo único y atómico
        C->>S: Purgar la caché
        C->>S: Verificar sin sesión (HTTP, hash, textos)
    end
    C->>C: Reversión escrita, sin ejecutar
    C->>C: Soltar el candado
    C-->>A: Informe con resultados y límites
```

Reglas que se mantuvieron en todo el proyecto:

- **Nada se borra.** Lo retirado va a una carpeta de descarte y lo despublicado queda en borrador.
- **Cada informe deja escrita la reversión exacta,** comprobada con `bash -n` y `php -l`, pero sin ejecutarla.
- **Solo se escribe con el hash esperado.** Si el destino cambió desde el respaldo, el script se detiene sin escribir.
- **Se verifica sin sesión,** como un visitante, con parámetros que saltan la caché.
- **Cada informe tiene una sección de «límites».** Dice qué no pudo comprobar el agente: por ejemplo, abrir el PDF descargado en el equipo de la autora.
- **Se cuentan las sesiones de administrador** al empezar y al terminar.

## Resultados

- **Compra probada de punta a punta** dos veces, sin cobros, con limpieza verificada.
- **Cambios de archivo y de precio** sin cortar las descargas de compras anteriores.
- **Pago y formularios** con consentimiento explícito, separado y comprobado en el navegador y en el servidor.
- **Cuatro incidentes de seguridad contenidos** sin borrar nada y con reversión disponible.
- **Todo documentado** en informes con fecha, respaldo y estado final.

## Lecciones

1. **Leer el código instalado antes de suponer.** Dos supuestos razonables resultaron falsos al verificarlos: el contador de ventas sí se revierte al cancelar, y un plugin podía suscribir compradores en silencio.
2. **Probar con datos reales, pero de mentira.** Un cupón de un solo uso, ligado a un correo y con vencimiento, permite una compra real sin dinero ni riesgo de abuso.
3. **El orden de los pasos es parte del cambio.** Las redirecciones van antes de despublicar, y el consentimiento antes de la analítica.
4. **Una auditoría de solo lectura puede encontrar lo más grave.** Los incidentes críticos aparecieron sin escribir nada en el servidor.

## Autora

Martha Campo · [sentidoinversor.com](https://sentidoinversor.com) · contacto@sentidoinversor.com

© 2026 Martha Campo. Todos los derechos reservados.
