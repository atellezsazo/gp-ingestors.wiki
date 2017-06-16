La librería para realizar ingestión se llama [libingester](https://www.npmjs.com/package/libingester) y esta disponible como una librería de [NPM](https://www.npmjs.com/package/libingester)

La librería cuenta con un [GitHub](https://github.com/endlessm/libingester) y un pequeño [Wiki](https://github.com/endlessm/libingester/wiki) de aspectos generales que se deben de considerar al momento de ingestar. 

## Tipos de articulo
Se debe considerar que actualmente existen dos tipos de template para la ingestión uno para paginas que tienen una estructura tipo Blog y otro para Noticias. 

<pre>new libingester.NewsArticle(); 
new libingester. BlogArticle();</pre>

Adicional se pueden crear asset relacionados a las imagenes y videos, los cuales pueden encontrarse de forma incrustada en el articulo o como articulo separado (Solo los videos) 

Se debe utilizar las siguientes funciones para hacer la descarga del contenido:

<pre>new libingester.VideoAsset();
new libingester.ImageAsset();</pre>

Los post contienen definido en cada tarea el tipo de fuentes que se tienen que utilizar y se debe agregar como un parametro de metadata 

## Metadata para cada articulo 

La información es muy variada pero deben considerarse los campos que se encuentran creados en la clase `BaseAsset` adicional a los campos de cada template 

(Más información)[https://github.com/endlessm/libingester/wiki/Converting-1.x-ingester-to-2.x-API]

## Uso de imágenes, rss, contenido HTML y videos incrustados 

Las imágenes y videos incrustados deben descargarse usando las utilidades disponibles en la librería. 

1. `fetch_rss_entries` 

Herramienta para uso de RSS 

2. `encode_uri`

Normalizador de URLs

3. `download_img`

Reemplaza una imagen a partir de un objeto cheerio

4. `download_image`

Descarga una imagen de una URL

5. `get_embedded_video_asset`

Reemplaza un video incrustado, en un iframe 

6. `get_doc_base_uri`

Obtiene base_uri de un asset 

7. `fetch_html`

Descarga DOM de una pagina HTML como un objeto cheerio 

## Hatch

Es necesario crear un Hatch de esta manera luego de la ingestión de todas las páginas mediante un `Promise` se debe cerrar el hatch 

<pre>const hatch = new libingester.Hatch('hipwee', { argv: process.argv.slice(2) });
   rss2json.load(FEED_RSS, (err, rss) =>
        Promise.all(rss.items.map(item => ingest_article(hatch, item)))
        .then(() => hatch.finish())
 );</pre>





