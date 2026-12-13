# Tienda de aseo "Brillo de Feria" — contexto para Claude Code

Catálogo web para un conocido del usuario que vende productos de aseo (loza, ropa, papel, aseo personal) desde su casa y en ferias. Los pedidos se arman en el carrito y se envían como mensaje de WhatsApp (`wa.me`). Sin servidor, sin cuentas, sin base de datos.

- Publicada: https://scott-diaz-urrea.github.io/tienda-aseo/ (GitHub Pages, rama `main`). Vivía antes en el repo `carbon-lector` (`/carbon-lector/tienda-aseo/`, hoy solo una redirección); se movió con `git subtree split` el 2026-12-13 y conserva su historial.
- Stack: HTML + CSS + JS vanilla con módulos ES, sin build ni dependencias. PWA (`manifest.webmanifest`, `sw.js` red primero con caché de respaldo: subir `VERSION` en cada cambio y sumar a `CORE` todo archivo JS nuevo).
- Probar: `python -m http.server 8771` aquí y abrir http://localhost:8771. En el navegador integrado de las pruebas los service workers no se registran (error "unknown error fetching the script"): es normal. Tras editar, `fetch(url,{cache:'reload'})` y recargar para saltar la caché de módulos.
- Publicar: commit a `main` (este repo no tiene ramas ni PR por ahora) y esperar `gh api repos/Scott-Diaz-Urrea/tienda-aseo/pages/builds/latest`.

## Archivos
- `js/datos.js`: TODO el contenido (TIENDA, CATEGORIAS, MARCAS, PRODUCTOS, PACKS). Es de EJEMPLO (`ejemplo:true` muestra el aviso) hasta tener precios reales y el WhatsApp del vendedor. Hoy el número es de prueba del usuario (56936147926).
  - Producto: `{id, marca, cat, nombre, desc, color, envase, foto, destacado?, nuevo?, aromas, formatos:[{nombre, precio, antes?, foto?}], advertencias, agotado?}`. `envase` es el dibujo de respaldo si falla la foto. `antes` > `precio` = oferta.
  - Pack: `{id, nombre, desc, items:[[idProducto, índiceFormato, aroma]], precio}`; su precio debe ser menor que la suma.
- `js/app.js`: pantallas, carrito, hojas (con `history.pushState`, así el Atrás del celular las cierra), mensaje de WhatsApp, compartir (enlace `#p=<id>` abre la ficha). `localStorage` clave `tienda_aseo_v1`.
- `js/arte.js`: dibujos SVG de envases (respaldo) y `logoSVG()` (burbuja con destello, logo propio).
- `js/iconos.js`: íconos de línea propios `ic(nombre, size, clase)`. **Nunca usar emojis en la interfaz** (pedido del usuario: "son como emojis, cámbialo").
- `img/productos/*.webp`: fotos 600×600 sobre blanco.
- `icons/`: íconos de la app (generados con Pillow desde el logo) y `favicon.svg` (enlazado con `?v=2`; si se cambia, subir la versión para saltar la caché del navegador).
- `qr/`: cartel A5 para el puesto (`cartel-puesto.pdf/png`) y QR solo; `qr/generar_cartel.py` los regenera (Pillow + segno). Verificar siempre que el QR se lea (zxing-cpp), también reducido.

## Fotos de productos
Solo fotos oficiales de las marcas o de sus tiendas oficiales; nunca de supermercados ni revendedores. Fuentes usadas: tienda oficial de Unilever en Mercado Libre (Omo, Quix, Bio Frescura; `https://listado.mercadolibre.cl/tienda/unilever/<búsqueda>`, imagen grande `https://http2.mlstatic.com/D_NQ_NP_2X_<id>-F.webp`; las páginas dan 403 a descargas automáticas, leer con Claude in Chrome), tienda oficial de Elite, swan.cl, nova.cl, ballerina.cl, herbalessences-la.com, gillettevenus.com.mx, Liquimax (Downy). Normalizar: componer sobre blanco, recortar, cuadrado ×1.08, 600×600, WEBP q82, y revisar una hoja de contacto antes de usar.

## Diseño
Paleta verde/coral (las variables CSS se llaman `--azul*` por historia, pero son verdes; `--amarillo` es el coral). El usuario pidió explícitamente que NO se parezca a Líder (no copiar su logo, nombre, chispa ni azul). Portada con banner, cinta de beneficios, marcas con foto, ofertas/novedades/packs/más pedidos, orden por precio y filtro por marca, botón flotante de WhatsApp.

## Pendiente
Precios reales y número del vendedor; tamaños de Ballerina no confirmados; recordar que desinfectantes requieren registro ISP. Etapas futuras posibles: panel del vendedor con base de datos en la nube, modo feria con stock compartido, pagos con links (Mercado Pago/Flow).
