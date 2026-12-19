# Laptops Dell en venta

Catálogo de laptops Dell usadas de oficina, en venta en Querétaro.

- Página: https://hebelmx.github.io/laptops-dell-venta/
- Catálogo en PDF: https://hebelmx.github.io/laptops-dell-venta/catalogo.pdf
- Contacto: WhatsApp 442 230 2111, hebelmx@gmail.com

## Qué hay aquí

| Archivo | Para qué |
|---|---|
| `index.html` | La página. Los datos de cada laptop (specs, precio, notas) están en la variable `E` del script; el contacto, en `CONTACTO`. |
| `equipos.json` | Copia legible de los mismos datos. |
| `img/` | Fotos: `NN-1.jpg` abierta, `NN-2.jpg` tapa, `NN-3.jpg` base; `-g` es la versión grande. `NN` es la etiqueta pegada en la laptop. |
| `catalogo.pdf` | La misma página impresa a PDF, carta, 2 laptops por hoja. |
| `anuncios.md` | Textos para Facebook, WhatsApp y Marketplace. |

## Cómo actualizar

1. Cambia el equipo en `index.html` (variable `E`) y en `equipos.json`. Para marcar uno como vendido, quítalo de `E` y agrégalo a la línea "Ya se vendieron".
2. Regenera el PDF:
   ```
   google-chrome --headless=new --no-pdf-header-footer --virtual-time-budget=8000 --print-to-pdf=catalogo.pdf "file://$PWD/index.html"
   ```
3. `git commit -am "..." && git push`. GitHub Pages publica en uno o dos minutos.

## Carpeta privado/

No se sube a GitHub (está en `.gitignore`). Tiene el inventario, los precios internos, el estado de cada equipo, las fotos originales y las etiquetas.
