# Handoff técnico

## Decisión preliminar

El prototipo actual es HTML/CSS/JavaScript autocontenido para revisión. La implementación final deberá modularizarse sin alterar el storyboard aprobado.

## Capas

1. **Contenido:** copy, estados de aprobación y metadatos.
2. **Componentes:** navegación, hero, escenas, tarjetas, pruebas y CTA.
3. **Temas:** tokens Industrial Editorial y Precision Systems.
4. **Motion:** estados compartidos y amplitudes por tema.
5. **Integraciones:** formularios, analítica y, posteriormente, EccelenIA.

## Requisitos

- HTML semántico.
- CSS basado en tokens.
- JavaScript progresivo.
- Imágenes responsivas AVIF/WebP con fallback.
- Analítica sólo con consentimiento cuando aplique.
- Variables de entorno para endpoints.
- Sin secretos en el repositorio.

## Integración futura de EccelenIA

Requiere discovery previo:

- objetivo de la integración;
- usuarios y permisos;
- API o mecanismo disponible;
- sandbox;
- autenticación;
- tratamiento de datos;
- CORS, rate limiting y errores;
- propietarios técnicos;
- monitoreo y soporte.

Hasta concluir ese proceso, el sitio sólo presenta capturas aprobadas y un enlace o CTA informativo si el cliente lo autoriza.

## Definition of done

- Aprobación de contenido.
- Ambas expresiones verificadas.
- Responsive verificado.
- Accesibilidad AA revisada.
- Rendimiento medido.
- Motion y reduced motion aprobados.
- Formularios y analítica probados.
- Seguridad básica revisada.
- Manual y README actualizados.
