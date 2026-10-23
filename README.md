# Guía TV Latinoamérica (GatoTV + mi.tv)

Guía de programación XMLTV que se genera **todos los días** con GitHub Actions y se publica en GitHub Pages.

Un archivo por país, para que la app descargue solo lo que el usuario elige:

| Archivo | Fuente | Canales |
|---|---|---|
| `sv.xml.gz` El Salvador | mi.tv | 88 |
| `gt.xml.gz` Guatemala | mi.tv | 98 |
| `hn.xml.gz` Honduras | mi.tv | 131 |
| `mx.xml.gz` México | mi.tv | 121 |
| `ar.xml.gz` Argentina | mi.tv | 210 |
| `co.xml.gz` Colombia | mi.tv | 218 |
| `cl.xml.gz` Chile | mi.tv | 192 |
| `pe.xml.gz` Perú | mi.tv | 115 |
| `cable.xml.gz` Cable LatAm | GatoTV | 1 925 |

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
Los datos vienen de sitios de terceros (GatoTV, mi.tv). Respeta sus términos de uso.
La guía se genera una sola vez al día desde aquí, no desde cada dispositivo.
