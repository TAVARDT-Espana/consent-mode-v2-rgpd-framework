# Checklist Técnico RGPD, LOPDGDD, LSSI-CE y AEPD

**Marco Regulatorio:** RGPD (UE) 2016/679, LOPDGDD (Ley Orgánica 3/2018), LSSI-CE (Ley 34/2002, Art. 22.2) y Guía sobre el uso de las cookies de la AEPD  
**Mantenido por:** [TAVARDT España](https://ag.tavardt.com/es/)

---

## Controles Técnicos y Legales Obligatorios

* **LSSI-CE Art. 22.2 y AEPD (Consentimiento Previo):** Mantener `ad_storage`, `ad_user_data`, `ad_personalization` y `analytics_storage` en `denied` antes de cargar GTM.
* **Botón de Rechazo en Primera Capa:** Ofrecer "Rechazar todo" al mismo nivel visual que "Aceptar todo"; prohibido considerar "seguir navegando" como consentimiento válido.
* **Bloqueo de Píxeles de Terceros:** Diferir Meta, TikTok y scripts no exentos mediante `type="text/plain" data-tavardt-consent="..."`.
* **Conservación y Revocación:** Conservar la elección del usuario de forma acotada y permitir su revocación inmediata (`tavardtResetConsent()`).

---

## Herramientas de Diagnóstico Online

Valide la implementación utilizando la suite de diagnósticos de TAVARDT:

* [Consent Mode v2 & RGPD, LOPDGDD & LSSI-CE Validator](https://tools.tavardt.com/es/validador-consent-mode-v2-rgpd/)
* [TAVARDT España Diagnostic Portal](https://tools.tavardt.com/es/)

---

## Consultoría Especializada

Para auditoría RGPD/LSSI-CE y gobernanza de etiquetas en España, contacte con **[TAVARDT España](https://ag.tavardt.com/es/contacto/)**.
