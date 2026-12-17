# Checkpoint 4: Sincronización del Cerebro Agéntico con Ecosistemas de Negocio

## 🌐 1. Ecosistema de Integraciones y Roles
Este sistema multi-agente integra tres herramientas fundamentales para la atención al cliente:
* **Gmail (Casilla de correo):** Canal de entrada de clientes y generación de borradores (*Create Draft*) para revisión humana (*Human-in-the-Loop*).
* **HubSpot (CRM):** Fuente Única de Verdad (*SSOT*) para registrar, buscar y actualizar información del cliente evitando duplicados.
* **Slack (Canal del equipo):** Notificación interna en tiempo real a todo el equipo.

---

## 🛡️ 2. Guardrails de Gobernanza y Resiliencia
Para garantizar la estabilidad en producción, el flujo incluye 4 controles preventivos:
1. **Filtro Anti-Bucle (`IF`):** Escanea asuntos y remitentes (`Auto-reply`, `Out of office`, `Undeliverable`, `no-reply`) y corta la ejecución inmediatamente si es una respuesta automática.
2. **Sanitización y Validación Anti-400 (`Set / Edit Fields`):** Limpia metadatos pesados, asigna valores de resguardo (*fallback*) a campos vacíos (`email`, `nombre`, `asunto`) y previene fallas 400 Bad Request en llamadas API.
3. **Búsqueda Previa en CRM (`Look up`):** Consulta la existencia del contacto en HubSpot antes de crear uno nuevo para mitigar el **Error 409** (contactos duplicados).
4. **Supervisión Humana (`Create Draft`):** Genera la respuesta del agente como borrador en la casilla de Gmail sin emisión automática (*Human-in-the-Loop*).

---

## 🔑 3. Credenciales OAuth2 Activas
<img width="983" height="403" alt="credencial gemini" src="https://github.com/user-attachments/assets/5c919ebf-b759-4f41-9316-9af42f67e46d" />
<img width="967" height="506" alt="credencial hubspot" src="https://github.com/user-attachments/assets/dc6bf979-bc8f-444e-a1fc-17c7db42b82a" />
<img width="977" height="320" alt="credencial slack" src="https://github.com/user-attachments/assets/e5f0d878-efe0-4b21-81b9-4c06a9157fa9" />
<img width="990" height="507" alt="credencial calendar" src="https://github.com/user-attachments/assets/cc44cd45-fc06-44e3-802c-3c17f3a52c39" />
<img width="990" height="502" alt="credencial gmail" src="https://github.com/user-attachments/assets/51d446be-4f1a-49c4-8ac9-7fc17be4d82f" />
<img width="963" height="332" alt="credencial airtable" src="https://github.com/user-attachments/assets/f6164384-a823-406c-9afa-a51fb0d86c34" />
<img width="979" height="320" alt="credencial groq" src="https://github.com/user-attachments/assets/b2e9f346-de2d-4f47-b47e-9144fc2edb05" />
