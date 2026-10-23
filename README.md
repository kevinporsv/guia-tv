# Guía TV Latinoamérica (GatoTV + mi.tv)

Guía de programación XMLTV que se genera **todos los días** con GitHub Actions y se publica en GitHub Pages.

- **URL de la guía:** `https://kevinporsv.github.io/guia-tv/guia.xml.gz`
- **Canales:** `channels.xml` — 3 098 canales:
  - mi.tv: El Salvador, Guatemala, Honduras, México, Argentina, Colombia, Chile y Perú
  - GatoTV: canales latinos de cable y locales
- **Extractor:** [iptv-org/epg](https://github.com/iptv-org/epg) (se descarga en cada ejecución, así siempre usa la versión más reciente).

## Uso en IPTV Box
Ajustes → Guía de programación → **URL XMLTV propia** → pegar la URL de arriba → Agregar.

## Cambiar canales
Edita `channels.xml`. Puedes copiar más líneas de `sites/<sitio>/*.channels.xml` del repo de iptv-org/epg.
Menos canales = guía más rápida y más liviana.

## Generar a mano
Pestaña **Actions** → *Actualizar guía* → **Run workflow**.

## Aviso
Los datos vienen de sitios de terceros (GatoTV, mi.tv). Respeta sus términos de uso.
La guía se genera una sola vez al día desde aquí, no desde cada dispositivo.
