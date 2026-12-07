# Landings para gastronomía + buscador de leads

Dos piezas para conseguir clientes de desarrollo web en Córdoba: landings de muestra por rubro para mostrar cómo quedaría el sitio de un negocio, y un script que arma la lista de negocios a los que conviene escribirles (los que todavía no tienen web).

## `landings/`

Tres sitios demo completos y una página índice que los agrupa. HTML, CSS y JavaScript sin dependencias: se abren con doble clic.

| Archivo | Demo | Lo más interesante |
|---|---|---|
| `cafeteria.html` | Café Aurora, café de especialidad | Menú por pestañas y horarios con el día actual resaltado |
| `restaurante.html` | Terrazza, cocina de autor | Formulario de reservas con validación (no deja elegir fechas pasadas) |
| `comida-rapida.html` | Bravo Burger, hamburguesería | Carrito real con filtro por categoría, envío calculado y pedido que se abre armado en WhatsApp |
| `index.html` | Página de presentación | Muestra las tres demos y los planes |

Las ilustraciones son SVG dentro de cada archivo, así que no dependen de servicios externos ni tienen problemas de derechos. Para un cliente real se reemplazan por fotos del local.

Para adaptar una demo: el número de WhatsApp del carrito está en la constante `TELEFONO_WSP` de `comida-rapida.html`, y los datos de contacto de `index.html` están en la sección de contacto.

## `automatizacion locales/`

`leadgen.py` busca negocios de una ciudad y rubro y genera un Excel con nombre, dirección, teléfono, sitio web y una columna que marca cuáles no tienen web, más columnas para ir anotando el seguimiento.

Usa fuentes legítimas, no scrapea Google Maps:

- **OpenStreetMap** (Overpass): gratis y sin API key.
- **Google Places API (New)**: datos más completos, con una key propia en la variable `GOOGLE_PLACES_API_KEY`.
- **Las dos juntas** (`--source both`), deduplicando por nombre y completando datos faltantes de una con la otra.

```bash
cd "automatizacion locales"
pip install -r requirements.txt
python leadgen.py --city "Córdoba, Argentina" --category cafeterias --source osm --out leads.xlsx
```

Rubros: `cafeterias`, `comercios_barrio` y `profesionales` (se agregan más en `CATEGORY_MAP`). Detalles de uso y costos de Google en el README de esa carpeta.
