# Atria · Simulador del Bot de WhatsApp

Simulador interactivo del guion conversacional del bot de WhatsApp para Atria Consultoría Legal y Financiera (proyecto Vision Media). Permite recorrer cada rama del flujo (calificación de deuda, agendamiento, situaciones especiales, secuencias de re-engagement), consultar el mapa de puntos de silencio y la guía de producción de las piezas grabadas por Majo.

Sitio estático, sin build ni dependencias — un solo archivo `index.html`.

## Ver en local

Abre `index.html` directamente en el navegador, o sirve la carpeta con cualquier servidor estático:

```bash
python3 -m http.server 8000
```

y visita `http://localhost:8000`.

## Despliegue

Desplegado en Vercel como sitio estático (sin framework) apuntando a la raíz del repo.
