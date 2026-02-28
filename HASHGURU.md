# 📄 PRD – Plataforma de Gestión de Campañas con Influencers (Modelo Agencia)
---
# 1. Visión del Producto
Desarrollar una plataforma SaaS para agencias que permita:
- Cargar o conectar bases de datos de influencers.
- Segmentar y clusterizar influencers por etiquetas.
- Gestionar campañas vía WhatsApp interactivo.
- Controlar cupos de aceptación.
- Automatizar comunicación pre y post campaña.
- Recibir métricas mediante formularios.
- Extraer KPIs automáticamente usando IA (visión computacional).
- Visualizar resultados en tiempo real.
El sistema debe permitir gestionar campañas con cuotas definidas (ej. 200 influencers) de manera automatizada y escalable.
---
# 2. Objetivo del Producto
Permitir a agencias ejecutar campañas masivas con control total del embudo:
Base de datos → Segmentación → Invitación → Aceptación → Coordinación → Recolección de métricas → Reportería en tiempo real.
---
# 3. Tipo de Usuario
- Agencia de marketing
- Brand manager
- Campaign manager
- Equipo de operaciones
---
# 4. Módulos del Sistema
---
# 5. Módulo 1 – Gestión de Base de Datos
## Entrada de Datos
La plataforma debe permitir:
### Opción A – Carga Manual (CSV / Excel)
Campos mínimos requeridos:
- Nombre
- Apellido
- Instagram username
- Email
- Teléfono (formato internacional)
- Etiquetas (tags)
### Opción B – Conexión vía API
- Integración con CRM externo.
- Sincronización periódica.
---
## Estructura de Datos – Tabla Influencers
| Campo | Tipo |
|-------|------|
| id | UUID |
| first_name | string |
| last_name | string |
| instagram | string |
| email | string |
| phone | string |
| tags | array |
| category | string |
| status | enum |
| campaign_id | UUID |
| created_at | timestamp |
---
# 6. Módulo 2 – Segmentación y Clusterización
El sistema debe permitir:
- Filtrar por etiquetas.
- Filtrar por categoría.
- Filtrar por campañas previas.
- Crear segmentos guardados dinámicos.
- Crear clusters personalizados.
Ejemplo:
- Beauty + México + Micro
- Fitness + >20k followers
- Campaña previa “Skincare 2024”
---
# 7. Módulo 3 – Envío de WhatsApp Interactivo
Integración con WhatsApp Business API.
## Funcionalidades:
- Envío masivo controlado.
- Mensaje con botones interactivos:
- ✅ Aceptar
- ❌ Rechazar
- ℹ Pedir más información
## Flujo:
1. Agencia define cuota (ej: 200 influencers).
2. Sistema envía invitación.
3. Influencers responden.
4. El sistema cuenta aceptaciones en tiempo real.
5. Cuando se alcanza la cuota:
- Se detiene el envío.
- Se marca la campaña como “Cupo completo”.
---
# 8. Estados del Influencer dentro de la Campaña
- Invitado
- Interesado
- Rechazado
- Cupo cerrado
- Confirmado
- En ejecución
- Métricas pendientes
- Métricas recibidas
- Finalizado
---
# 9. Módulo 4 – Gestión Post Aceptación
Una vez confirmado:
- Se agrega a lista privada de campaña.
- Se habilita canal de comunicación.
- Se envían:
- Scripts
- Mejores prácticas
- Guía creativa
- Brief
---
# 10. Recordatorios Automáticos
Sistema programado para:
- Enviar recordatorio antes de fecha de publicación.
- Enviar formulario automático post publicación.
---
# 11. Módulo 5 – Formulario de Recolección de KPIs
El influencer debe poder:
- Subir capturas de métricas.
- Seleccionar plataforma:
- Instagram
- TikTok
- Facebook
- YouTube
- Adjuntar múltiples imágenes.
---
# 12. Procesamiento con IA (Visión Computacional)
Una vez enviado el formulario:
## Proceso:
1. Sistema recibe imágenes.
2. Motor de IA:
- Detecta números.
- Extrae métricas:
- Likes
- Comentarios
- Shares
- Views
- Guardados
- Alcance
3. Estructura datos en formato JSON.
---
# 13. Estructura de KPIs
Tabla: campaign_metrics
| Campo | Tipo |
|-------|------|
| influencer_id | UUID |
| campaign_id | UUID |
| platform | string |
| post_type | string |
| likes | int |
| comments | int |
| shares | int |
| views | int |
| reach | int |
| impressions | int |
| extracted_at | timestamp |
---
# 14. Módulo 6 – Dashboard en Tiempo Real
El sistema debe mostrar:
- Influencers confirmados vs cuota.
- KPIs acumulados.
- Engagement promedio.
- Costo por resultado.
- Visualización por plataforma.
- Comparativa por segmento.
Tecnología sugerida:
- Dashboard BI embebido.
- Actualización en tiempo real vía WebSockets.
---
# 15. Reglas de Negocio
- El sistema no puede superar la cuota definida.
- Una vez alcanzado el cupo, nuevos interesados pasan a lista de espera.
- El sistema debe evitar duplicidad de influencers por campaña.
- Cada campaña tiene su propio ciclo independiente.
---
# 16. Métricas de Éxito del Producto
- Tiempo promedio para llenar cupo.
- % aceptación por campaña.
- Tasa de cumplimiento de publicación.
- % formularios completados.
- Precisión de extracción de IA.
- Tiempo promedio de generación de reporte.
---
# 17. Roadmap
## MVP
- Carga de base.
- Segmentación básica.
- WhatsApp con botones.
- Control de cuota.
- Formulario manual.
- Dashboard simple.
## Fase 2
- IA de extracción automática.
- Automatización avanzada.
- Scoring de influencers.
- Historial de desempeño.
## Fase 3
- API pública.
- Integración con CRMs.
- Motor predictivo de performance.
- Matching automático marca ↔ influencer.
---
# 18. Visión de Escalabilidad
El sistema debe soportar:
- 100+ campañas simultáneas.
- 100.000+ influencers en base.
- Procesamiento concurrente de imágenes.
- Multi-agencia (modelo SaaS multi-tenant).
---
# 19. Propuesta de Valor
Para la Agencia:
- Automatización completa del embudo.
- Control de cupo en tiempo real.
- Reportería automática.
- Reducción drástica de operaciones manuales.
Para la Marca:
- Transparencia total.
- KPIs estructurados.
- Seguimiento en vivo.
- Datos verificables.
---
# 20. Resultado Final Esperado
Una plataforma integral que gestione:
Base de datos → Segmentación → Invitación → Confirmación → Ejecución → Recolección de KPIs → Visualización en tiempo real
Todo dentro de un mismo ecosistema automatizado.