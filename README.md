# logos

Repositorio de imágenes: logos e iconos usados en otros proyectos, para enlazarlos desde una URL fija (`raw.githubusercontent.com`) o tenerlos a mano.

| Ruta | Qué es |
|---|---|
| `logo_bimi.svg` | Logo en SVG Tiny-PS (1080×1080), el formato que exige **BIMI** para mostrar el logo junto a los correos en Gmail y otros clientes. |
| `circle.png` | Logo circular, 1079×1079, fondo transparente. |
| `sin fondo.png` | Logo sin fondo, 1080×1080. |
| `receibo/` | Identidad de la app **Receibo**: logo, logo con texto (versión clara y oscura), favicons (`.ico`, `.svg`, 96 px), `apple-touch-icon` y los iconos del manifest web (192 y 512, `maskable`) con su `site.webmanifest`. |
| `trabajo/` | Logos pequeños de la empresa (`logo.jpg` 227×48 y `logo1979.jpg`). |

## Uso

URL directa a un fichero:

```
https://raw.githubusercontent.com/cansi22/logos/main/<ruta>
```

Para BIMI, el registro DNS `default._bimi.<dominio>` tendría que apuntar con `l=` a la URL del SVG. A 13/12/2026 ningún dominio (cansi.es, satmadrid.es, expofarm.es) tiene ese registro, y además Gmail solo muestra el logo si hay un certificado VMC/CMC.
