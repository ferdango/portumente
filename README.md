# Por tu mente · Verano REC

Landing page del **programa de verano Verano REC** (Regular · Enseñar · Conectar) de **Por tu mente**, construida con el manual de identidad de la marca.

🔗 **Sitio publicado:** https://ferdango.github.io/portumente/

## Contenido del programa

- **Fechas:** del 11 de enero al 26 de febrero de 2027
- **Edades:** 4 a 18 años · estimulación temprana por las mañanas (desde los 8 meses)
- **Áreas (Método R.E.C.):** Regular (terapia sensorial, verde) · Enseñar (terapia de atención, celeste) · Conectar (terapia de conducta, rosa)
- **También:** reforzamiento escolar con el enfoque «Primero regulo, luego enseño» (edades, cursos y horarios por WhatsApp)
- **Contacto:** WhatsApp 940 399 776 · Instagram @portu_mente · Av. Mariscal Castilla 263, Huacho (frente al colegio Cristo Rey)

## Estructura

```
index.html                 Página única (HTML semántico, accesible)
css/styles.css             Estilos y animaciones (tokens de color del manual)
js/init.js                 Inicialización temprana + protección anti-clickjacking
js/main.js                 Interacciones (scroll, formulario → WhatsApp, mapa, menú)
js/vendor/lenis.min.js     Desplazamiento suave (Lenis 1.1.20, MIT) alojado localmente
fonts/                     Inter variable (SIL OFL 1.1) alojada localmente
assets/                    Logotipo e isotipo en SVG, imagen para redes (og) y logo de Wuality
```

Los cinco personajes de la marca (tulipán, flor, estrella, trébol y masita) están como símbolos SVG dentro de `index.html`, redibujados en vector a partir de las piezas de Por tu mente para que se vean nítidos y puedan animarse.

Sin dependencias de compilación: es HTML, CSS y JavaScript estático.

## Ver en local

```bash
python3 -m http.server 8080
```

Y abre http://localhost:8080

## Despliegue

GitHub Pages publica automáticamente la rama `master` (carpeta raíz). El archivo `.nojekyll` hace que los archivos se sirvan tal cual, sin procesarlos con Jekyll.

## Seguridad y privacidad

- **Content-Security-Policy estricta** (`default-src 'none'`, scripts y estilos solo del propio sitio, sin código en línea).
- **Sin terceros al cargar la página:** fuentes y librerías alojadas en el repositorio (no se envía la IP de los visitantes a CDNs ni a Google Fonts).
- **Mapa con consentimiento:** Google Maps solo se carga cuando la persona pulsa «Ver mapa», dentro de un iframe con `sandbox`.
- **Formulario sin servidor:** no guarda ni envía datos; solo arma el mensaje y abre WhatsApp. Pide nombre, celular, edad del menor e interés (Terapias REC, Reforzamiento escolar o Estimulación temprana), sin el nombre del menor, y limpia caracteres de control y de dirección de texto.
- **Chat interactivo de ejemplo:** las respuestas están escritas en la página y no se envía nada; solo arma un enlace de WhatsApp con la preocupación elegida (sin datos personales).
- **Enlaces externos** con `rel="noopener noreferrer"` y política de referer `strict-origin-when-cross-origin`.
- **Anti-clickjacking** por JavaScript (GitHub Pages no permite enviar `X-Frame-Options`).

Ver [SECURITY.md](SECURITY.md) para el detalle y cómo reportar vulnerabilidades.

## Licencias de terceros

- Lenis © darkroom.engineering — MIT (`js/vendor/LENIS-LICENSE.txt`)
- Inter © The Inter Project Authors — SIL Open Font License 1.1 (`fonts/INTER-OFL-LICENSE.txt`)

La marca, el logotipo y los contenidos pertenecen a Por tu mente. Diseño: [Wuality](https://wuality.agency/) (su logotipo pertenece a Wuality).
