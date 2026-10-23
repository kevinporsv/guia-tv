# Guía TV Latinoamérica

Guía de programación XMLTV que se genera **todos los días** con GitHub Actions y se publica en GitHub Pages.

Un archivo por país, para que la app descargue solo lo que el usuario elige:

| Archivo | Fuentes | Canales |
|---|---|---|
| `sv.xml.gz` El Salvador | mi.tv | 88 |
| `gt.xml.gz` Guatemala | mi.tv | 98 |
| `hn.xml.gz` Honduras | mi.tv | 131 |
| `mx.xml.gz` México | mi.tv | 121 |
| `ar.xml.gz` Argentina | mi.tv, DirecTV Argentina, Reportv | 744 |
| `co.xml.gz` Colombia | mi.tv, SIBA, Movistar TV Colombia | 559 |
| `cl.xml.gz` Chile | mi.tv | 192 |
| `pe.xml.gz` Perú | mi.tv, Movistar TV Perú | 377 |
| `py.xml.gz` Paraguay | mi.tv | 86 |
| `uy.xml.gz` Uruguay | Antel TV, Cable Plus, Nuevo Siglo, TCC, DirecTV Uruguay | 921 |
| `cable.xml.gz` Cable LatAm | GatoTV | 1 925 |
| `pluto.xml.gz` Pluto TV LatAm | Pluto TV | 205 |
| `uk.xml.gz` Reino Unido e Irlanda | Freeview, MyTelly, TV Ireland | 1 174 |
| `pt.xml.gz` Portugal | MEO, NOS | 364 |
| `de.xml.gz` Alemania | MagentaTV | 337 |
| `fr.xml.gz` Francia | Programme TV | 299 |
| `it.xml.gz` Italia | SuperGuidaTV, Sky Guida TV | 358 |

URL: `https://kevinporsv.github.io/guia-tv/<archivo>` (por ejemplo `.../sv.xml.gz`).
Si un país falla un día, se mantiene la guía del día anterior.
- **Extractor:** [iptv-org/epg](https://github.com/iptv-org/epg) (se descarga en cada ejecución, así siempre usa la versión más reciente).

## Uso en IPTV Box
Ya vienen incluidas: Ajustes → Guía de programación → elegir los países (y *Cable LatAm*).
**No cambies el nombre del repositorio ni de los archivos**: la app usa estas URLs fijas.

## Cambiar canales
Edita el archivo del país en `canales/`. Puedes copiar más líneas de `sites/<sitio>/*.channels.xml` del repo de iptv-org/epg.
Menos canales = guía más rápida y más liviana.

## Generar a mano
Pestaña **Actions** → *Actualizar guía* → **Run workflow**.

## Aviso
Los datos vienen de sitios de terceros (mi.tv, GatoTV, DirecTV, Movistar, etc.). Respeta sus términos de uso.
La guía se genera una sola vez al día desde aquí, no desde cada dispositivo.

## Agregar otra web
Las webs disponibles son las de `sites/` en [iptv-org/epg](https://github.com/iptv-org/epg/tree/master/sites)
(las que están en verde en su `SITES.md` funcionan). Copia las líneas `<channel …>` de su `*.channels.xml` al
archivo del país en `canales/`. Si el `xmltv_id` está vacío o repetido, ponle `sitio:site_id` para que no se mezcle.
