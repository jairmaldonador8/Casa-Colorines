# Casa Colorines · EB-WM6420

Landing pages de la propiedad **Casa Colorines** ($26,900,000 MXN · Los Colorines, San Pedro Garza García) para **Montana Realty Co.** Derivadas del template [Casa-Carrizalejo](https://github.com/jairmaldonador8/Casa-Carrizalejo).

## Páginas (4 propuestas de diseño)

| Archivo | Estilo |
|---|---|
| **`casa.html`** | **«Holístico» — la versión principal.** Video hero a pantalla completa sin texto, título revelado al bajar, ficha técnica, descripción con fotos intercaladas, la casa narrada en 4 elementos (luz · tierra · agua · descanso), carrusel-río de 22 fotos, mapa de zona delimitada (sin dirección exacta, política EB) y cierre a WhatsApp. |
| `index.html` | Editorial cálido (paleta terracota, Fraunces) con formulario de 3 pasos y lead-scoring |
| `fable.html` | Dossier en blanco: garamondas, fotos en arcos, video hero con tipografía monumental |
| `pro.html` | Listing profesional estilo brokerage: mosaico de fotos, sidebar de contacto fija, tabla de specs |

## Stack

- HTML single-file por página, CSS y JS inline. **Sin build tools, sin npm.**
- Mapa de zona: Leaflet + OpenStreetMap vía CDN (círculo sobre la colonia, sin pin).
- Video: `colorines-hero.mp4` (1920, CRF 22, ~58 MB, streaming faststart) + `colorines-hero-mobile.mp4` (960, ~9 MB). Selección automática por tamaño de pantalla.
- Deploy: archivos estáticos (Vercel). Leads → WhatsApp `528123532365`.

## Fotos

En `img/`, extraídas de la ficha técnica oficial (PDF EB-WM6420). **Nota:** las fuentes del PDF son de baja resolución (450–900 px); cuando estén disponibles las fotos originales de la sesión, reemplazarlas 1:1 por archivo (mismo nombre) mejorará mucho la nitidez. Encodear a JPG calidad 82 progressive.

| Archivo | Espacio |
|---|---|
| `sala-doble-altura.jpg` | Doble sala de doble altura (hero) |
| `recibidor-arte.jpg` | Recibidor con arte huichol |
| `puertas-vestibulo.jpg` | Puertas dobles al vestíbulo |
| `comedor-formal.jpg` | Comedor formal |
| `cocina-granito.jpg` | Cocina con granito y tragaluz |
| `antecomedor.jpg` | Antecomedor |
| `desayunador-atardecer.jpg` | Desayunador con luz de tarde |
| `estudio-biblioteca.jpg` | Estudio / family room |
| `estancia-ventanal.jpg` | Estancia con ventanal y arcos |
| `terraza-barra.jpg` | Terraza con asador y barra |
| `alberca-noche.jpg` | Alberca al anochecer (signature) |
| `recamara-principal.jpg` | Recámara principal |
| `bano-principal.jpg` | Baño principal |

## Preview local

```sh
python -m http.server 8000
# → http://localhost:8000
```
