# ruleta-aleatoria-web

Ruleta visual para elegir un resultado al azar entre una lista de valores — 100% client-side, sin backend ni almacenamiento de datos.

## Features

- Elección uniforme e independiente (equivalente a `random.choice`) entre cualquier lista de valores, no solo números
- Animación de ruleta con Canvas — el resultado se decide antes de animar, la rueda solo lo dramatiza visualmente
- Historial de giros en la sesión actual (conteo por valor + log cronológico), se reinicia al recargar
- Dos paletas de colores seleccionables (Kromativo original + una paleta alterna), aplicadas a toda la página
- Modo claro / oscuro con persistencia y detección de preferencia del sistema
- Sin dependencias externas, un solo archivo HTML

## Privacy Promise

- **No server, no backend:** todo corre en el navegador del usuario
- **Sin almacenamiento persistente:** el historial de giros vive en memoria y desaparece al recargar
- **Sin cookies ni tracking:** solo `localStorage` para recordar la preferencia de tema claro/oscuro
- **Código abierto:** verifica tú mismo en GitHub

## Demo

[Live en ruleta-aleatoria-web.vercel.app](https://ruleta-aleatoria-web.vercel.app) (pendiente de primer deploy)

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
