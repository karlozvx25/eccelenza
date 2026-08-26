# Especificación de motion

## Objetivo

Convertir el storyboard en una experiencia continua de “industria física → datos → inteligencia → confianza → conversión”. La animación debe explicar relaciones, jerarquía, progreso o cambio de estado.

La página de [SSTR](https://sstr.tech/en/) se utiliza como referencia de calidad y ritmo: carga técnica, titulares con reveal, objetos ligados al scroll, métricas cinéticas, cambios de escena y microinteracciones compactas. No se copiarán componentes, assets o secuencias de manera literal.

## Tokens

```css
:root {
  --motion-instant: 120ms;
  --motion-fast: 180ms;
  --motion-ui: 240ms;
  --motion-section: 700ms;
  --motion-cinematic: 1000ms;
  --ease-ui: cubic-bezier(.2,.8,.2,1);
  --ease-enter: cubic-bezier(.16,1,.3,1);
  --ease-exit: cubic-bezier(.7,0,.84,0);
}
```

## Reglas

1. Animar primero `transform` y `opacity`.
2. No bloquear scroll.
3. Una sección no debe tener más de un gesto protagonista.
4. El texto debe ser legible incluso si la animación no se ejecuta.
5. Las métricas sólo cuentan cuando los datos estén aprobados.
6. Mobile reduce amplitud, capas y duración; no replica desktop.
7. El cambio de tema preserva posición, foco y contenido.
8. Cualquier loop ambiental debe ser lento y pausable.

## Estados base

- `idle`: contenido estable.
- `entering`: entrada al viewport.
- `active`: escena principal.
- `leaving`: transición hacia la siguiente escena.
- `complete`: estado final persistente.

La implementación debe usar clases o atributos legibles, por ejemplo `data-motion-state="active"`, evitando estilos inline calculados en cada frame.

## Coreografía por escena

### 01 · Entry

- Preloader técnico opcional de 600–900 ms, sólo durante carga real.
- Fotografía: escala 1.03 → 1.00 y desplazamiento vertical máximo de 2%.
- Eyebrow: fade/translate de 16 px.
- Headline: mask reveal por línea, stagger de 70–100 ms.
- CTA: aparece después del argumento, no simultáneamente.
- Al iniciar scroll, el hero pierde contraste ligeramente y entrega foco a escena 02.

### 02 · The promise

- Pin corto únicamente en desktop si la altura disponible lo permite.
- Entrada tipográfica secuencial.
- Línea secundaria activada por progreso, no por tiempo autónomo.

### 03 · EccelenIA bridge

- Cambio visual de materia a sistema mediante retícula/líneas.
- Aclaración “herramienta existente” visible desde el primer frame.
- No simular login, consultas ni datos en vivo.

### 04–06 · Evidence

- Capturas entran con máscara horizontal o clip.
- Navegación entre módulos con progreso 01/03.
- Parallax interno máximo de 12 px.
- Mantener textos y capturas totalmente legibles.

### 07 · Human operation

- Fotografía con entrada lenta.
- Copy aparece en dos tiempos: tesis y evidencia.
- Sin loops decorativos sobre la persona.

### 08 · Services

- Cada servicio obtiene foco al entrar al centro del viewport.
- Imagen: escala 1.02 → 1.
- Número y título entran antes del cuerpo.
- Hover de CTA: 180 ms y desplazamiento de flecha de 4 px.

### 09 · Method

- Detectar → Contener → Resolver se activa secuencialmente.
- La línea de conexión representa progreso real del scroll.
- En mobile se convierte en secuencia vertical.

### 10–12 · Proof

- Conteo numérico sólo con cifras aprobadas.
- Logos sin movimiento perpetuo; si existe carrusel, debe pausarse.
- Certificaciones aparecen con evidencia y enlace.

### 13 · Conversion

- Entrada limpia, sin competir con el CTA.
- El CTA debe reaccionar en 150–200 ms.
- Confirmación de interacción accesible y persistente.

## Temas

### Industrial Editorial

- Revelados amplios.
- Fotografía con mayor protagonismo.
- Ritmo ligeramente más lento.
- Contraste de masa y vacío.

### Precision Systems

- Líneas, estados y progresos.
- Staggers más compactos.
- Microdesplazamientos de 8–12 px.
- Mayor presencia de retícula.

El código de motion debe ser compartido. Los temas sólo ajustan tokens y amplitudes.

## Reduced motion

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    scroll-behavior: auto !important;
    transition-duration: 0.01ms !important;
  }
}
```

Además:

- desactivar parallax y pinning;
- mostrar cifras en su valor final;
- evitar máscaras que oculten contenido;
- mantener feedback inmediato de foco y activación.

## Arquitectura sugerida

- `IntersectionObserver` para entradas discretas.
- `requestAnimationFrame` sólo para progreso continuo estrictamente necesario.
- Una capa central de tokens.
- Observadores desconectados al destruir componentes.
- Estado inicial visible en ausencia de JavaScript.
- Progressive enhancement: el contenido debe funcionar antes que la coreografía.

## Criterios de aceptación

- 60 fps razonables en equipo medio.
- Sin saltos de layout.
- Sin scroll-jacking.
- Navegación por teclado intacta.
- Ambas paletas verificadas.
- Desktop, tablet y mobile verificados.
- Reduced motion verificado.
- No hay animaciones que comuniquen capacidades inexistentes.
