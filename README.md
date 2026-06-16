# ITEEA Campus — Mockup

Mockup navegable de la plataforma educativa para ITEEA (Instituto Tecnológico para el Estudio y Enseñanza del Ascensor), desarrollado por Pinaro.

Es un único archivo `index.html` autocontenido (HTML + CSS + JS, sin dependencias ni build). Se puede abrir con doble clic o servir como sitio estático.

## Contenido de la demo

- **Login** de alumno (usuario de prueba precargado).
- **Vista Alumno:** inicio, mis cursos, catálogo, vista de módulo (video + PDF + mini evaluación interactiva), progreso/certificado y checkout de pago.
- **Vista Admin ITEEA:** panel general, cursos y módulos, alumnos, pagos. Se accede con el switch *ITEEA Admin* en la barra superior.

Curso de ejemplo: **Nivel 1 (Inicial)**, con 4 módulos.

## Deploy

Sitio estático. En Vercel no requiere configuración: detecta `index.html` automáticamente. `vercel.json` agrega `X-Robots-Tag: noindex` para que la demo no se indexe en buscadores.

> Mockup de demostración. Datos y precios son ilustrativos.
