---
tags: [memoria/sesion]
date: 2026-12-04
tipo: sesion
estado: activa
---

# Sesión actual

**Fecha**: 2026-12-04
**Rama**: `fix/unificar-telefonos`
**Objetivo**: Reemplazar todos los números de teléfono del sitio por uno solo: `+57 321 3062852`.

---

## Resumen

### Problema
El sitio tenía tres números distintos usados sin un criterio claro:
- `+57 321 306 2852` — teléfono de ventas (contacto, footer, JSON-LD)
- `+57 311 609 5224` — WhatsApp principal (todos los CTAs)
- `+57 322 300 6013` — teléfono adicional (footer, términos)

### Cambios realizados
Se unificó todo a `+57 321 3062852` (enlaces `tel:` y `wa.me` → `573213062852`):

| Archivo | Cambio |
|---------|--------|
| `components/Footer.jsx` | Un solo teléfono (se eliminó el segundo), WhatsApp actualizado |
| `components/ProductClient.jsx` | CTA de WhatsApp |
| `components/testimonios.jsx` | CTA de WhatsApp |
| `app/layout.jsx` | `phoneNumber` del botón flotante |
| `app/page.jsx` | JSON-LD FAQ + CTA de WhatsApp |
| `app/contacto/page.jsx` | Array de WhatsApp y teléfono visible |
| `app/materiales/page.jsx` | 2 CTAs de WhatsApp |
| `app/coleccion/page.jsx` | 4 CTAs de WhatsApp |
| `app/terminos-y-condiciones/page.jsx` | Teléfonos de contacto |
| `.impeccable/design.json` | Enlace de WhatsApp del snapshot de diseño |

### Verificación
- `rg "573116095224|573223006013"` → 0 ocurrencias en código (solo quedan en la auditoría histórica)
- `pnpm build` → compilación exitosa
- `pnpm lint` → falla por problema pre-existente de ESLint 10 + `@eslint/eslintrc` (no relacionado)

## Pendiente
- Revisar cambios en el navegador
- Preguntar antes de hacer merge a `main`

---
**Sesiones anteriores**: [[2026-07-13|Dominio www unificado (2026-07-13)]] · [[2026-06-14|SEO integral (2026-06-14)]] · [[2026-06-13|Rediseño materiales + auditoría (2026-06-13)]]
