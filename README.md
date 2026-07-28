# ruleta-aleatoria-web

Ruleta visual para elegir un resultado al azar entre una lista de valores — 100% client-side, sin backend ni almacenamiento de datos.

Es un proyecto personal que comparto con mi pareja — nos gusta usarlo juntos para decidir cosas del día a día (qué comer, a dónde ir, etc.), y por eso lo vamos puliendo con detalles propios: una nube de personajes pixel art de los dos que aparece al caer el resultado, y actualmente estamos probando llevar toda la interfaz a un estilo pixel art más marcado (tipografía retro, bordes duros, botones "8-bit").

## Features

- Elección uniforme e independiente (equivalente a `random.choice`) entre cualquier lista de valores, no solo números
- Animación de ruleta con Canvas — el resultado se decide antes de animar, la rueda solo lo dramatiza visualmente
- Segmento ganador resaltado con una animación de "explosión" y pulso al caer el resultado, más confeti y un sonido de celebración
- Nube de personajes pixel art (bocadillo de cómic dibujado en SVG) que muestra una imagen al azar de la pareja cuando cae el resultado — las imágenes viven en `web/personajes/`
- Historial de giros en la sesión actual (conteo por valor + log cronológico), se reinicia al recargar
- Interfaz en modo oscuro fijo, con paleta propia (rojo/oliva/crema/café) y estilo pixel art en proceso de pulido (tipografías Press Start 2P / VT323, bordes rectos, sombras duras)
- Sin dependencias externas más allá de las fuentes de Google Fonts, un solo archivo HTML

## Privacy Promise

- **No server, no backend:** todo corre en el navegador del usuario
- **Sin almacenamiento persistente:** el historial de giros vive en memoria y desaparece al recargar
- **Sin cookies ni tracking**
- **Código abierto:** verifica tú mismo en GitHub

## Demo

[Live en ruleta-aleatoria-web.vercel.app](https://ruleta-aleatoria-web.vercel.app)

## Cómo usarlo

1. Visita el sitio
2. Escribe tu lista de valores (uno por línea) en el recuadro
3. Click en "Girar la ruleta"
4. El resultado aparece debajo de la rueda, y se suma al historial de esta sesión

## Local Setup

```bash
git clone https://github.com/Kromativo/ruleta-aleatoria-web.git
cd ruleta-aleatoria-web
python3 -m http.server 8000 --directory web
# Abrir http://localhost:8000
```

## License

MIT © 2026 Richard Diaz | Kromativo

## Contact

- Email: kromativo@gmail.com
- Web: https://kromativo.com
