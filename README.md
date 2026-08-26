# Eccelenza QS — Prototipo web

Repositorio maestro para diseñar, validar y convertir en producción el nuevo sitio de Eccelenza QS.

La experiencia sigue el concepto **Industrial Cinematic Intelligence**: parte de la operación física, la convierte en información comprensible y construye confianza antes de solicitar una conversión. El sistema visual admite dos expresiones —**Industrial Editorial** y **Precision Systems**— sobre los mismos componentes, contenido y arquitectura.

> Estado: prototipo conceptual de alta fidelidad. Todo elemento marcado como `PENDIENTE` requiere aprobación antes de producción.

## Revisión rápida

1. Abrir `index.html` directamente en un navegador moderno.
2. Usar el selector superior para alternar las dos expresiones visuales.
3. Recorrer las 13 escenas en desktop y mobile.
4. Revisar las capturas anonimizadas de EccelenIA únicamente como evidencia de la herramienta existente.

La maqueta principal es autocontenida: las imágenes necesarias están incrustadas en el HTML para que la revisión local no dependa de un servidor o de internet.

## Alcance actual

- Storyboard maestro de 13 escenas.
- Responsive para desktop, tablet y mobile.
- Dos paletas sobre componentes compartidos.
- Navegación sticky y progreso de lectura.
- Revelados de contenido, transiciones y fallback para `prefers-reduced-motion`.
- Fotografías públicas provisionales con trazabilidad.
- Tres capturas anonimizadas de la aplicación EccelenIA.
- Etiquetas explícitas para contenido pendiente de aprobación.

## Fuera del alcance

- Rediseñar EccelenIA.
- Simular funcionalidades de EccelenIA.
- Autenticarse o integrar datos reales.
- Publicar cifras, clientes, certificaciones o testimonios sin evidencia.
- Lanzar a producción sin revisión legal, de accesibilidad, rendimiento y contenido.

EccelenIA es una herramienta existente e independiente. El sitio conserva solamente un punto de integración futura, sujeto a discovery funcional, arquitectura, seguridad, permisos y ambiente de prueba.

## Estructura

```text
.
├── index.html                         # maqueta integral y autocontenida
├── assets/
│   ├── eccelenia/                     # capturas anonimizadas
│   ├── photography/                   # fuentes fotográficas provisionales
│   └── previews/                      # imágenes para revisión
├── docs/
│   ├── Manual_Etapa_Conceptual_Eccelenza_QS.docx
│   ├── MOTION-SPEC.md
│   ├── CONTENT-APPROVAL.md
│   ├── ASSET-REGISTER.md
│   └── TECHNICAL-HANDOFF.md
├── prototypes/
│   ├── eccelenza-wireflow.html
│   ├── eccelenza-direcciones-visuales.html
│   └── eccelenza-ui-kit.html
├── CONTRIBUTING.md
└── LICENSE.md
```

## Storyboard

| Escena | Propósito | Estado clave |
|---|---|---|
| 01 · Entry | Promesa y entrada cinematográfica | Foto y headline pendientes |
| 02 · The promise | Expresar el problema operativo | Copy pendiente |
| 03 · EccelenIA bridge | Aclarar que la herramienta ya existe | Integración posterior |
| 04–06 · System evidence | Mostrar capacidades reales anonimizadas | Validar permisos |
| 07 · Human operation | Conectar tecnología con ejecución en planta | Foto pendiente |
| 08 · Services | Presentar familias de servicio | Copy y agrupación pendientes |
| 09 · Method | Detectar, contener y resolver | Validar metodología |
| 10 · Proof | Construir confianza mediante evidencia | Cifras pendientes |
| 11 · Clients | Prueba social | Logos y permisos pendientes |
| 12 · Quality system | Respaldar capacidad y procesos | Evidencia pendiente |
| 13 · Conversion | Cerrar con CTA claro | Contactos y flujo pendientes |

## Sistema visual

### Industrial Editorial

Dirección primaria. Contraste alto, composición editorial, fotografía dominante y ritmo cinematográfico. Debe sentirse industrial, humano y premium.

### Precision Systems

Expresión alternativa. Mayor presencia de retícula, información técnica, líneas finas y comportamiento de interfaz. Debe sentirse preciso y sistemático sin convertirse en un dashboard genérico.

Ambas expresiones comparten HTML, jerarquía, accesibilidad y componentes. Nunca se debe duplicar una sección sólo para resolver una paleta.

## Principios de motion

La referencia de ritmo es [SSTR](https://sstr.tech/en/), no una plantilla para copiar. Eccelenza adopta:

- revelados por máscara para titulares;
- progresión visual sincronizada con scroll;
- profundidad muy sutil en fotografía;
- métricas animadas únicamente cuando exista evidencia aprobada;
- transiciones de tema sin destellos ni pérdida de contexto;
- microinteracciones de 150–250 ms;
- secuencias narrativas de 600–1,000 ms;
- movimiento funcional: orientar, explicar estado o reforzar jerarquía.

No se copiarán assets, layouts, textos, marcas ni secuencias propietarias de SSTR. La especificación completa está en [docs/MOTION-SPEC.md](docs/MOTION-SPEC.md).

## Ejecutar localmente

La opción más simple es abrir `index.html`. Si el navegador restringe archivos locales:

```bash
python3 -m http.server 8080
```

Después abrir `http://localhost:8080`.

No se requieren dependencias ni proceso de compilación en esta etapa.

## Reglas de contenido

- No eliminar marcadores `PENDIENTE` sin aprobación documentada.
- No usar nombres de clientes dentro de capturas o datos demostrativos.
- Todo dato provisional debe ser neutral y claramente identificado.
- No afirmar que el sitio está integrado con EccelenIA.
- No publicar logos de clientes sin autorización.
- No publicar ISO, métricas o testimonios sin fuente comprobable.
- Mantener el español como idioma fuente hasta definir localización.

Ver [docs/CONTENT-APPROVAL.md](docs/CONTENT-APPROVAL.md).

## Fotografía y licencias

Las imágenes actuales son provisionales y provienen de Pexels. Pexels permite uso y modificación, pero no autoriza sugerir respaldo comercial de personas o marcas visibles. Antes de producción:

1. validar pertinencia sectorial y equipo de protección;
2. revisar marcas o identificadores visibles;
3. confirmar que el uso no implica endorsement;
4. guardar fuente, autor y fecha de descarga;
5. sustituirlas por fotografía propia cuando exista.

Licencia: <https://www.pexels.com/license/>

Fuentes y créditos: [docs/ASSET-REGISTER.md](docs/ASSET-REGISTER.md).

## Seguridad y privacidad

- Las capturas de EccelenIA deben permanecer anonimizadas.
- No incorporar credenciales, tokens, cookies ni endpoints privados.
- No subir exports con nombres de clientes o usuarios.
- Cualquier integración futura deberá usar un ambiente de prueba.
- Los formularios requerirán aviso de privacidad, validación, protección antispam y consentimiento donde corresponda.

## Accesibilidad

Objetivo mínimo: WCAG 2.2 AA.

- Navegación completa por teclado.
- Foco visible.
- Contraste suficiente en ambos temas.
- Texto alternativo significativo.
- Contenido comprensible sin animación.
- Respeto a `prefers-reduced-motion`.
- No depender únicamente del color para comunicar estado.

## Rendimiento

Metas preliminares:

- LCP menor a 2.5 s en condiciones razonables.
- CLS menor a 0.1.
- INP menor a 200 ms.
- Imágenes responsivas y optimizadas.
- Animaciones limitadas a `transform` y `opacity` cuando sea posible.
- Evitar video pesado en mobile; usar póster o secuencia alternativa.

## Flujo de ramas

- `main`: versión aprobada y revisable.
- `feature/<nombre>`: trabajo nuevo.
- `fix/<nombre>`: correcciones.
- `docs/<nombre>`: documentación.

Cada cambio debe incluir:

1. descripción y escena afectada;
2. capturas desktop/mobile;
3. estado de aprobaciones;
4. verificación de ambas expresiones;
5. revisión con reduced motion.

## Próximos sprints

1. **Motion foundation:** tokens, máquina de estados, Intersection Observer y reduced motion.
2. **Hero cinematic:** carga, mask reveal, profundidad y transición al reto.
3. **Physical → digital:** puente a EccelenIA y secuencia de capturas.
4. **Services and method:** ritmo de tarjetas, navegación y método.
5. **Proof and conversion:** métricas, clientes, calidad y CTA.
6. **Responsive refinement:** coreografía específica para tablet/mobile.
7. **Accessibility and performance:** auditoría, optimización y QA.
8. **Integration discovery:** alcance posterior de EccelenIA.

## Fuentes de verdad

- Manual conceptual: `docs/Manual_Etapa_Conceptual_Eccelenza_QS.docx`.
- Manual vivo: [Google Docs](https://docs.google.com/document/d/1n_ffRk6HULQQlS3CrG5M5_6e0flps7S5SuS6RfY--iE/edit).
- Prototipo integral: `index.html`.
- Motion: `docs/MOTION-SPEC.md`.
- Aprobaciones: `docs/CONTENT-APPROVAL.md`.

En caso de conflicto, prevalece la decisión aprobada más reciente registrada en el manual vivo.

## Propiedad

Material de trabajo para Eccelenza QS y Vector Inside. No se concede licencia pública de reutilización. Consultar [LICENSE.md](LICENSE.md).
