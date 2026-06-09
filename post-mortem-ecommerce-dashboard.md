# Cómo resolvimos el bloqueo de autenticación en nuestro panel de e-commerce: Un análisis constructivo de equipo

> **Categorías:** `DevOps` · `Post-Mortem` · `API Integration` · `Buenas Prácticas` · `Trabajo en Equipo`
> **Tiempo de lectura estimado:** 8 minutos

---

## 1. Contexto

El proyecto consiste en un **panel de control de e-commerce** desarrollado para gestionar inventario, órdenes y reportes en tiempo real. La plataforma sirve tanto al equipo interno de operaciones como al público usuario final que consulta el estado de sus pedidos a través de una interfaz web.

Al momento del incidente, el equipo técnico se encontraba en la **fase de integración final (sprint 7/8)**, a semanas de un despliegue planificado a producción. El entorno afectado fue **staging**, aunque la configuración replicaba fielmente las variables del entorno productivo, lo que incrementó el nivel de urgencia del problema.

El stack involucrado incluía una API REST externa de terceros para procesamiento de pagos, un backend en **Node.js + Express**, y un pipeline de CI/CD corriendo sobre **GitHub Actions**.

---

## 2. El Problema

Durante una sesión de pruebas de regresión, el equipo técnico detectó que todas las solicitudes al módulo de integración con la API de pagos retornaban un **error HTTP `403 Forbidden`**, bloqueando por completo el flujo de checkout.

El fallo no era intermitente: era **consistente y reproducible** en todos los endpoints autenticados. La primera hipótesis apuntó a un error de red o un cambio de política por parte del proveedor; sin embargo, el sistema de monitoreo no registraba caídas del servicio externo.

```
HTTP/1.1 403 Forbidden
Content-Type: application/json

{
  "error": "invalid_client",
  "error_description": "The provided credentials are expired or revoked."
}
```

La raíz del problema, identificada tras el análisis, fue **la rotación de credenciales por parte del proveedor externo**, una práctica de seguridad estándar que no estaba contemplada en el proceso de actualización de variables de entorno del equipo. Las llaves de API almacenadas en el repositorio de configuración tenían más de 90 días sin revisión.

El impacto fue claro: **ningún pago podía procesarse** en el entorno de staging, retrasando las pruebas de aceptación de usuario (UAT) programadas para esa semana.

---

## 3. Acciones y Post-Mortem Constructivo

### Línea de tiempo del incidente

A continuación se detalla la secuencia de acciones tomadas desde la detección hasta la resolución completa.

---

**`T+0:00` — Detección y alerta**

El error fue identificado por el equipo de QA durante una sesión de pruebas manuales. Se abrió un issue en el repositorio y se notificó al canal `#incidentes` en Slack.

---

**`T+0:15` — Rollback preventivo y aislamiento**

Como medida inmediata, se ejecutó un rollback de la última configuración de variables de entorno conocida como estable:

```bash
# Revertir variables de entorno en staging
git checkout HEAD~1 -- .env.staging
git push origin staging --force-with-lease
```

El rollback no resolvió el error (confirmando que el problema no era del código reciente), pero permitió **aislar la causa** del resto de cambios recientes.

---

**`T+0:45` — Diagnóstico con Postman**

El equipo técnico replicó la llamada fallida directamente en **Postman** para aislar variables:

```http
POST https://api.proveedor-pagos.com/v2/auth/token
Authorization: Basic {{ base64(client_id:client_secret) }}
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials
```

La misma petición con las credenciales antiguas devolvía `403`. Al regenerar las llaves desde el portal del proveedor y probar las nuevas credenciales, la respuesta fue `200 OK`. **Causa raíz confirmada.**

---

**`T+1:30` — Reconfiguración segura en staging**

Se procedió a actualizar las credenciales de forma segura, sin exponerlas en el repositorio:

```bash
# Actualización segura mediante GitHub Secrets (CLI)
gh secret set PAYMENT_API_CLIENT_ID --body "nuevo_client_id_aqui"
gh secret set PAYMENT_API_CLIENT_SECRET --body "nuevo_secret_aqui"

# Verificación de que el pipeline accede correctamente
gh workflow run deploy-staging.yml
```

> **Nota para audiencias no técnicas:** Las credenciales nunca se escriben directamente en el código fuente. Se almacenan en un "cofre seguro" (GitHub Secrets) al que solo accede el sistema de despliegue automático.

---

**`T+2:00` — Validación y reapertura de pruebas UAT**

Con las nuevas credenciales activas, el flujo de checkout respondió correctamente. Las pruebas de aceptación de usuario se reprogramaron para el día siguiente y se completaron sin inconvenientes.

---

## 4. Aprendizajes y Mejoras Implementadas

El incidente dejó aprendizajes concretos que se tradujeron en cambios de proceso, no solo en documentación.

### ✅ Automatización de alertas de expiración de credenciales

Se incorporó un job semanal en el pipeline de CI/CD que verifica la validez de todas las credenciales externas y emite una alerta proactiva con 15 días de anticipación:

```yaml
# .github/workflows/check-credentials.yml
name: Credential Health Check

on:
  schedule:
    - cron: '0 9 * * 1'  # Cada lunes a las 09:00 UTC

jobs:
  check-api-keys:
    runs-on: ubuntu-latest
    steps:
      - name: Verificar credenciales de API de pagos
        run: |
          RESPONSE=$(curl -s -o /dev/null -w "%{http_code}" \
            -X POST https://api.proveedor-pagos.com/v2/auth/token \
            -u "${{ secrets.PAYMENT_API_CLIENT_ID }}:${{ secrets.PAYMENT_API_CLIENT_SECRET }}" \
            -d "grant_type=client_credentials")
          
          if [ "$RESPONSE" != "200" ]; then
            echo "⚠️ ALERTA: Credenciales de pago posiblemente expiradas (HTTP $RESPONSE)"
            exit 1
          fi
          echo "✅ Credenciales válidas"
```

---

### ✅ Pruebas de integración en el pipeline de CI/CD

Se añadió una suite de pruebas de integración que se ejecuta en cada Pull Request antes del merge, cubriendo los endpoints externos críticos en modo sandbox:

```javascript
// tests/integration/payment-api.test.js
describe('Payment API Integration', () => {
  test('debe obtener token de autenticación correctamente', async () => {
    const response = await paymentClient.getAuthToken();
    expect(response.status).toBe(200);
    expect(response.data).toHaveProperty('access_token');
  });

  test('debe rechazar credenciales inválidas con 403', async () => {
    const response = await paymentClient.getAuthToken({ 
      useInvalidCredentials: true 
    });
    expect(response.status).toBe(403);
  });
});
```

---

### ✅ Actualización de guías en Notion

Se creó y publicó un **protocolo de gestión de credenciales externas** en el espacio de documentación del equipo en Notion, que incluye:

- Inventario de todas las credenciales con su fecha de emisión y expiración estimada.
- Flujo de actualización segura paso a paso (para quienes no sean del equipo técnico central).
- Responsable designado por API crítica y sustituto en caso de ausencia.

---

### ✅ Runbook de incidentes en el repositorio

Se agregó un archivo `INCIDENT_RUNBOOK.md` al repositorio con el protocolo de respuesta a fallos de autenticación, detallando los pasos de diagnóstico validados durante este incidente.

---

## 5. Control de Versiones (Evidencia)

Los siguientes commits y Pull Requests documentan las acciones tomadas y los cambios implementados en el repositorio:

| Tipo | Descripción | Enlace simulado |
|------|-------------|-----------------|
| `fix` | Actualización de estructura de tokens de autenticación | [`fix(auth): update payment API token structure (#42)`](https://github.com/equipo/ecommerce-dashboard/commit/a3f8c21d) |
| `fix` | Rotación segura de credenciales en entorno staging | [`fix(config): rotate staging API credentials via secrets (#43)`](https://github.com/equipo/ecommerce-dashboard/commit/b7e1d94f) |
| `feat` | Job de verificación semanal de credenciales en CI/CD | [`feat(ci): add weekly credential health check workflow (#44)`](https://github.com/equipo/ecommerce-dashboard/pull/44) |
| `test` | Suite de pruebas de integración para API de pagos | [`test(integration): add payment API auth test suite (#45)`](https://github.com/equipo/ecommerce-dashboard/pull/45) |
| `docs` | Protocolo de post-mortem y runbook en el repositorio | [`docs: add post-mortem protocol and incident runbook to README (#46)`](https://github.com/equipo/ecommerce-dashboard/commit/c9d2e55a) |
| `docs` | Actualización del inventario de credenciales en Notion | [`docs(notion): update credentials inventory and rotation SOP`](https://notion.so/equipo/credenciales-api-inventario-abc123) |

---

## 6. Reflexión: Feedback Radicalmente Sincero Como Herramienta de Resolución

Lo que permitió resolver este incidente en **menos de dos horas** no fue únicamente la competencia técnica del equipo, sino la cultura de comunicación que lo sostiene.

Cuando el error apareció, nadie esperó a tener "la respuesta completa" para hablar. Quien detectó el problema lo comunicó de inmediato, sin minimizarlo. Quien había configurado las credenciales meses atrás lo señaló sin defensas innecesarias: *"las credenciales no tenían fecha de expiración controlada, eso fue un punto ciego del proceso"*.

Esa honestidad directa, sin culpas pero con claridad, permitió que el diagnóstico fuera quirúrgico. El feedback radicalmente sincero no es crueldad disfrazada de eficiencia: es decir la verdad técnica con empatía, enfocándose en el sistema y no en las personas. En equipos donde esa cultura existe, los incidentes dejan de ser crisis y se convierten en oportunidades de mejora documentada.

---

*Publicado por el equipo técnico de [Nombre del Proyecto] · Última revisión: junio 2026*

---
---

## CHECKLIST DE ENTREGA PARA EL DOCUMENTO GOOGLE DOCS

> Esta sección es de uso interno y **no forma parte del artículo publicado**. Úsala para armar tu entregable final.

---

### 📋 Tabla de Estado de Entrega

| Campo | Valor |
|-------|-------|
| **URL Pública (Simulada)** | `https://equipo.github.io/ecommerce-dashboard/blog/post-mortem-auth-2026` |
| **Enlace al Repositorio (Simulado)** | `https://github.com/equipo/ecommerce-dashboard` |
| **Rama de publicación** | `gh-pages` |
| **Estado de la Entrega** | ⏳ Pendiente de publicación / ✅ Publicado |
| **Fecha límite** | _Completar según tu cronograma_ |
| **Responsable de revisión** | _Completar con nombre o rol_ |

---

### 📸 Lista de Verificación de Capturas de Pantalla

Marca cada ítem una vez que tengas la captura correspondiente lista para insertar en tu documento de Google Docs.

#### Etapa 1: Creación del Repositorio
- [ ] Captura de la pantalla de creación del repositorio en GitHub/GitLab (nombre, visibilidad pública/privada, inicialización con README).
- [ ] Captura de la página principal del repositorio ya creado, mostrando la URL y la estructura inicial de archivos.

#### Etapa 2: Subida del Código y el Artículo
- [ ] Captura del proceso de `git push` o del panel de subida de archivos con el archivo `.md` del artículo visible.
- [ ] Captura de la vista del archivo `post-mortem-ecommerce-dashboard.md` renderizado en la interfaz del repositorio.
- [ ] Captura de la sección de **Commits** del repositorio mostrando al menos dos de los commits listados en el artículo (fix, docs, etc.).
- [ ] Captura de la sección de **Pull Requests** (si aplica) mostrando los PRs relacionados con la solución.

#### Etapa 3: Publicación en GitHub/GitLab Pages
- [ ] Captura de la configuración de Pages en el repositorio (`Settings → Pages`), mostrando la rama seleccionada (`gh-pages` o `main /docs`).
- [ ] Captura del mensaje de confirmación de despliegue exitoso (ej: *"Your site is live at..."*).
- [ ] Captura de la **URL pública activa** en el navegador mostrando el artículo renderizado correctamente.
- [ ] Captura del artículo completo con al menos el título y la primera sección visibles en la URL pública.

#### Etapa 4: Evidencia Adicional (Opcional pero Recomendada)
- [ ] Captura del pipeline de CI/CD ejecutándose correctamente (GitHub Actions / GitLab CI).
- [ ] Captura del archivo `INCIDENT_RUNBOOK.md` visible en el repositorio.
- [ ] Captura de la sección de **Secrets** del repositorio (sin revelar valores, solo los nombres de las variables configuradas).

---

### 💡 Notas Finales para el Google Docs

1. **Orden sugerido de capturas en el documento:** Creación de repo → Subida de archivos → Commits → Configuración de Pages → URL pública activa.
2. **Nombra cada imagen** con un esquema claro antes de insertarla, por ejemplo: `01-creacion-repo.png`, `02-commit-fix-auth.png`, `03-pages-activo.png`.
3. **Incluye un pie de figura** debajo de cada captura describiendo qué muestra y en qué paso del proceso se tomó.
4. **Resolución mínima recomendada** para las capturas: 1280×720 px para que el texto sea legible en el documento impreso o exportado a PDF.
