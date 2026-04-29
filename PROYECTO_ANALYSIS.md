# Análisis del Proyecto: Liam's Jungle Adventure - 1er Cumpleaños

Este proyecto ha sido transformado en una invitación digital interactiva y temática para el primer cumpleaños de **Liam**, con una estética de "Aventura en la Selva" (Safari).

## 1. Identidad Visual y ADN de Diseño

*   **Temática:** Safari/Jungla Aventurera.
*   **Colores:**
    *   `Jungle Green` (#2d5a27, #1b4332): Para elementos estructurales y textos de énfasis.
    *   `Safari Tan/Cream` (#fefae0): Fondo principal para reducir la fatiga visual.
    *   `Accent Orange/Yellow` (#fb8500, #ffb703): Para llamados a la acción (CTA) y títulos.
*   **Tipografía:**
    *   `Luckiest Guy`: Estilo lúdico y de "cómic" para el nombre del cumpleañero.
    *   `Fredoka One`: Para títulos secundarios y elementos de navegación.
    *   `Montserrat`: Para el cuerpo de texto, garantizando legibilidad en móviles.

## 2. Características Principales

1.  **Liam's Photo Journey to ONE:**
    *   Galería interactiva de 10 fotos que narran el crecimiento de Liam mes a mes.
    *   Marcos personalizados estilo "Polaroid de la Selva" con adornos de hojas.
    *   Sistema de transiciones dinámicas con **"Leaf Scatter"** (explosión de hojas) al cambiar de imagen.
2.  **Animales Safari Interactivos:**
    *   Personajes (León, Jirafa) integrados como SVGs animados y emojis que reaccionan al scroll.
3.  **Sugerencia Subliminal de Regalo:**
    *   Integración de un patrón de fondo (`gift-pattern`) sutil en la sección de RSVP.
    *   Hint visual minimalista para invitados interesados en detalles/regalos, sin ser una petición directa.
4.  **Entorno Inmersivo:**
    *   Animación ambiental continua de hojas cayendo.
    *   Fondo con patrón de follaje tropical en baja opacidad.

## 3. Especificaciones Técnicas

*   **Framework:** Tailwind CSS para un diseño atómico y responsivo.
*   **Animaciones:** Combinación de CSS Transitions, Keyframes y Vanilla JS para manejar la lógica de la galería y las partículas.
*   **Optimización:**
    *   Uso de SVGs embebidos para reducir latencia de carga.
    *   Lógica de limpieza de DOM para las animaciones de partículas, evitando fugas de memoria.
    *   Diseño "Mobile-First" asegurando que la experiencia sea fluida en smartphones (el medio principal para invitaciones digitales).

## 4. Recursos del Proyecto (Assets)

El sistema espera las siguientes imágenes en el directorio raíz (nombres sugeridos para fácil reemplazo):
*   `Liam1.jpg` a `Liam10.jpg`: Fotos para el "Photo Journey".

---
*Documentación actualizada por el Senior Full-Stack Lead el 28 de abril de 2026.*
