<p align="center">
  <a href="https://ag.tavardt.com/es/">
    <img src="https://ag.tavardt.com/assets/img/tavardt-banner.png" alt="TAVARDT" width="1024" />
  </a>
</p>

# Framework Consent Mode v2 & RGPD, LOPDGDD & LSSI-CE (`@tavardt-es/consent-mode-v2-framework`)

[![CI](https://github.com/TAVARDT-Espana/consent-mode-v2-rgpd-framework/actions/workflows/ci.yml/badge.svg)](https://github.com/TAVARDT-Espana/consent-mode-v2-rgpd-framework/actions/workflows/ci.yml)
[![TAVARDT Validador Web](https://img.shields.io/badge/TAVARDT-Validador%20Web-1e00ff.svg)](https://tools.tavardt.com/es/validador-consent-mode-v2-rgpd/)
[![Zero Dependencies](https://img.shields.io/badge/dependencies-0-brightgreen.svg)](package.json)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

RGPD (UE) 2016/679, LOPDGDD (Ley Orgánica 3/2018), LSSI-CE (Ley 34/2002, Art. 22.2) y Guía sobre el uso de las cookies de la AEPD: runtime en JavaScript sin dependencias + **Auditor CLI vía `npx`** + **GitHub Action**.

## Requisitos Legales Locales

" + "
".join(f"* {it}" for it in r['checklist_items']) + "

***

## 1. Audite su sitio en 5 segundos (CLI)

Sin clonar repositorios ni instalar dependencias:

```bash
npx @tavardt-es/consent-mode-v2-framework https://ag.tavardt.com/es/
```

### Ejemplo real de salida en terminal

```text
==============================================================
  TAVARDT: Auditor Consent Mode v2 & RGPD, LOPDGDD & LSSI-CE
==============================================================
  Objetivo:  https://ag.tavardt.com/es/
  Puntuación:   [####################] 100/100 (Nota A+)
  Estado:  CONFORME (>= 80)
--------------------------------------------------------------
  [OK]    Declaración consent default presente (+25 pts)
  [OK]    Orden de ejecución previo a GTM / gtag.js (+20 pts)
  [OK]    4 señales obligatorias v2 en "denied" (+25 pts)
  [OK]    ads_data_redaction & url_passthrough activos (+10 pts)
  [OK]    Sin píxeles de terceros disparando antes del consentimiento (+15 pts)
  [OK]    Referencia de Privacidad / RGPD, LOPDGDD & LSSI-CE detectada (+5 pts)
--------------------------------------------------------------
  Validador web: https://tools.tavardt.com/es/validador-consent-mode-v2-rgpd/
==============================================================
```

### Opciones del CLI (listo para CI/CD e informes)

* `--markdown`: genera tabla lista para Pull Requests, Notion o informes de cliente.
* `--json`: salida estructurada para automatizaciones y monitoreo.
* `--strict`: retorna código `1` si la puntuación es menor a `80`.

***

## 2. Automatización en GitHub Actions

Agregue a `.github/workflows/consent-audit.yml`:

```yaml
name: Consent Mode v2 Audit
on: [push, pull_request]

jobs:
  consent-audit:
    runs-on: ubuntu-latest
    steps:
      - uses: TAVARDT-Espana/consent-mode-v2-rgpd-framework@v1
        with:
          target: https://ag.tavardt.com/es/
          strict: 'true'
          format: 'markdown'
```

***

## 3. Implementación del Runtime en `<head>`

Inserte `consent-mode-v2.js` estrictamente **antes** de Google Tag Manager o `gtag.js`:

```html
<script src="consent-mode-v2.js"></script>
```

### Bloqueo declarativo de píxeles de terceros (`Meta`, `TikTok`, `Hotjar`, etc.)

Los píxeles sin soporte nativo de Consent Mode deben usar `type="text/plain"` y `data-tavardt-consent`:

```html
<script type="text/plain" data-tavardt-consent="marketing">
  fbq('init', 'TU_PIXEL_ID');
  fbq('track', 'PageView');
</script>
```

### API en navegador / npm (persistencia automática y TypeScript)

```javascript
window.tavardtUpdateConsent({
  marketing: true,
  analytics: true,
  preferences: false
});

const current = window.tavardtGetConsent();
window.tavardtResetConsent();
```

O vía npm / bundler (incluye `index.d.ts`):

```bash
npm install @tavardt-es/consent-mode-v2-framework
```

```ts
import TAVARDTConsent from '@tavardt-es/consent-mode-v2-framework';

TAVARDTConsent.updateConsent({ marketing: true, analytics: true, preferences: false });
```

***

## 4. Pruebas Automatizadas

```bash
npm test
```

***

## 5. Preguntas Frecuentes (FAQ Legal y Técnico en España)

### 1. ¿Por qué la LSSI-CE (Art. 22.2) y la AEPD exigen estado inicial `denied` antes de GTM?

La LSSI-CE y la Guía sobre el uso de las cookies de la AEPD prohíben instalar cookies no técnicas (incluidas analítica y publicidad) antes del consentimiento previo e informado. Declarar `denied` antes de cargar GTM evita cualquier escritura o envío prematuro.

### 2. ¿Basta el runtime técnico para cumplir con la Guía de Cookies de la AEPD?

El runtime garantiza el bloqueo técnico y la sincronización con GTM, pero su banner CMP también debe incluir un botón de "Rechazar todo" en primera capa al mismo nivel visual que "Aceptar todo", sin aceptar la opción de "seguir navegando".

### 3. ¿Cómo se bloquean píxeles de Meta, TikTok o Hotjar que no leen Consent Mode v2?

Etiquételos con `type="text/plain" data-tavardt-consent="marketing"` (o `"analytics"`). Solo se ejecutarán cuando el usuario pulse aceptar y se invoque `window.tavardtUpdateConsent(...)`.

### 4. ¿Cómo se implementa la revocación del consentimiento exigida por el RGPD y la LOPDGDD?

Conecte su enlace permanente de configuración de cookies a `window.tavardtResetConsent()`, que elimina la preferencia guardada en `localStorage` y restablece todos los parámetros no esenciales a `denied`.

### 5. ¿Cómo auditar un sitio español antes de pasar a producción?

Ejecute `npx @tavardt-es/consent-mode-v2-framework https://su-sitio.es --strict` o integre la GitHub Action en sus Pull Requests para detectar etiquetas mal ordenadas o píxeles expuestos.

***

## Enlaces Útiles

* **Validador Web Gratuito (Navegador):** https://tools.tavardt.com/es/validador-consent-mode-v2-rgpd/
* **Portal Corporativo:** https://ag.tavardt.com/es/
* **Checklist Técnico:** [checklist.md](checklist.md)
* **Contacto Técnico:** https://ag.tavardt.com/es/contacto/

***

## Licencia

Distribuido bajo la Licencia MIT. Consulte [LICENSE](LICENSE).

© 2027 TAVARDT. Todos los derechos reservados.
