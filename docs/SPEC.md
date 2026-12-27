# USA Boxing y Tenax · SPEC (fuente de verdad)

Cada hilo: leer este archivo, hacer solo el PR en turno, cerrar con `ESTADO PARA SIGUIENTE HILO` (máx. 10 líneas).

## 1. Producto
- Dos marcas en la Unidad Deportiva San Antonio. Calle Claudio Guerra López, Fracc. Jardines de San Antonio (dentro de la deportiva). Ciudad: por confirmar.
- **USA Boxing** (Los Pérez Team, "La escuela de los campeones"). Lun a vie, 5:00 a 7:00 PM y 7:00 a 10:00 PM. Precio: por confirmar. https://www.instagram.com/equipo.usaboxing/
- **Tenax Gimnasio** ("La disciplina vence al talento"). Lun a vie 7:00 AM a 9:30 PM; sáb y dom 8:00 AM a 2:30 PM. Día $35, semana $180, mes $380. https://www.instagram.com/tenax_gym/
- WhatsApp: por confirmar. "USA" es Unidad Deportiva San Antonio: sin afiliación ni logos de la federación USA Boxing.
- No inventar precios, horarios, entrenadores, reseñas ni servicios. Lo sugerido (clases, primer día) se marca hasta confirmarse.

## 2. Rutas
`/` (hub dual), `/usaboxing`, `/tenax`. El menú es el único cruce entre marcas.

## 3. Requisitos
- RF: WhatsApp con mensaje propio por marca; datos en `src/data/` (cambiar un horario = un archivo); ubicación en cada ruta; parallax con recorrido reducido bajo 768 px y apagado con `prefers-reduced-motion`.
- RNF: LCP ≤ 2.5 s, CLS ≤ 0.1, INP ≤ 200 ms; Lighthouse rendimiento ≥ 90, accesibilidad y SEO ≥ 95; WCAG 2.2 AA; JS mínimo; mobile-first desde 360 px; título, descripción, canonical, Open Graph y JSON-LD por ruta.

## 4. Tokens
En `src/styles/global.css`. Texto sobre `ring` es `bone`; sobre `iron` es `ink`. `ring` sobre `ink` solo en texto grande o formas.

## 5. Diseño (demos aprobadas)
El cliente mezcla secciones de tres estilos: 1 Parallax, 2 Cartelera, 3 Dos puertas. **La mezcla está pendiente**; no construir páginas (PR-05 a 07) sin ella.

| Sección | 1 | 2 | 3 |
|---|---|---|---|
| Inicio | diagonal con parallax | cartel "Ring contra Hierro" | dos puertas que se expanden |
| Clases | tarjetas apiladas | programa de pelea | pestañas |
| Horarios | línea del día | rounds | semana con hoy marcado |
| Precios | barra 3D | boletos | calculadora |
| Entrenadores | carrusel | fichas | tarjetas que giran |
| Extra boxeo | costal 3D | cronómetro | combos |

También: galería, primer día y contacto. Fotos y entrenadores: pendientes.

## 6. Backlog
01 setup y tokens · 02 Layout, Navbar, Footer, SEO · 03 datos, WhatsappCTA, HorarioTabla · 04 ParallaxLayer · 05 `/` · 06 `/usaboxing` · 07 `/tenax` · 08 QA · 09 README y caso de estudio.
