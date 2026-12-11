---
title: "Qué Versión Hay en Cada Entorno: Inventario desde los Deployments de GitLab"
category: "gitlab"
tags: ["gitlab-ci", "environments", "deployments", "api", "confluence", "auditoria", "inventario"]
keywords: ["que version hay en produccion gitlab", "deployments api gitlab", "inventario de versiones por entorno", "tabla de versiones confluence", "confluence api v2 python", "pipeline schedule gitlab", "auditoria de deploys"]
description: "Cómo armar una tabla componentes × entornos (qué versión hay en testing, preprod y producción) a partir de los deployments que GitLab ya registra, y publicarla en Confluence u otra wiki con un pipeline programado."
---

# Qué Versión Hay en Cada Entorno

La pregunta "¿qué versión está en producción?" se responde muchas veces de memoria o revisando pipelines uno por uno. GitLab ya tiene la respuesta: **cada job con `environment:` deja registrado un deployment** con el commit, el ref (rama o tag), la fecha, quién lo lanzó y el pipeline.

Con eso se puede armar una tabla automática:

| Componente | testing | preprod | prod |
|---|---|---|---|
| apps/web | **main** · 49299de4 · 11/12 08:06 | **v1.4.0** · 49299de4 · 11/12 08:08 | **v1.3.2** · 1c0ffee0 · 02/12 10:15 |
| apps/api | **main** · 234efd86 · 11/12 08:08 | — | — |
| infra/monitoring | **main** · 0f42ad1f · 11/12 09:58 | — | — |

---

## La Fuente: la API de Deployments

Para cada proyecto: listar sus environments y pedir el último deployment exitoso de cada uno.

```bash
# environments del proyecto
curl -s -H "PRIVATE-TOKEN: $TOKEN" \
  "$GITLAB/api/v4/projects/$ID/environments?states=available"

# último deploy exitoso de un environment
curl -s -H "PRIVATE-TOKEN: $TOKEN" \
  "$GITLAB/api/v4/projects/$ID/deployments?environment=production&status=success&order_by=finished_at&sort=desc&per_page=1"
```

Cada deployment trae `ref`, `sha`, `finished_at`, `user.username` y `deployable.pipeline.web_url`. Para recorrer todos los proyectos de un grupo: `GET /groups/:grupo/projects?include_subgroups=true&archived=false`, paginando con el header `Link`.

**Ventaja clave:** no hay que tocar ningún job de deploy. Funciona con los pipelines que ya existen, siempre que declaren `environment:`.

### Normalizar nombres

En la práctica, cada proyecto llama distinto a sus entornos (`produccion`, `production`, `prod`, `testingweb`...). Conviene un mapa de alias:

```python
ALIAS = {"produccion": "prod", "production": "prod", "testingweb": "testing", "staging": "preprod"}
entorno, _, sub = env_name.partition("/")     # testing/vault -> ("testing", "vault")
entorno = ALIAS.get(entorno.lower(), entorno.lower())
componente = proyecto + (f"/{sub}" if sub else "")
```

Los environments con `/` (un repo con varios componentes, como `testing/vault`) quedan como una fila por componente.

---

## Publicar en Confluence (Cloud, API v2)

```python
import base64, json, urllib.request

BASE = "https://<sitio>.atlassian.net/wiki/api/v2"
AUTH = {"Authorization": "Basic " + base64.b64encode(f"{USUARIO}:{API_TOKEN}".encode()).decode()}

def llamar(metodo, url, cuerpo=None):
    req = urllib.request.Request(url, method=metodo, headers={**AUTH, "Content-Type": "application/json",
                                 "Accept": "application/json"}, data=json.dumps(cuerpo).encode() if cuerpo else None)
    with urllib.request.urlopen(req) as r:
        return json.loads(r.read() or b"null")

space_id = llamar("GET", f"{BASE}/spaces?keys=DEVOPS")["results"][0]["id"]
pagina = llamar("GET", f"{BASE}/pages?space-id={space_id}&title=Versiones%20por%20entorno&body-format=storage")["results"][0]

llamar("PUT", f"{BASE}/pages/{pagina['id']}", {
    "id": pagina["id"], "status": "current", "title": pagina["title"],
    "body": {"representation": "storage", "value": tabla_html},
    "version": {"number": pagina["version"]["number"] + 1, "message": f"huella:{huella}"},
})
```

- **Formato `storage`:** es XHTML. La tabla se arma con `<table><tbody><tr><th>`... y los valores van escapados con `html.escape`.
- **El número de versión** tiene que ser exactamente el actual + 1; si otro proceso escribió antes, la API devuelve `409`.
- **Escribir solo si cambió:** calcular un hash de los datos (no de la hora) y guardarlo en el mensaje de la versión. Si la versión actual ya tiene esa huella, no se escribe. Así el **historial de la página** queda como registro real de cambios, útil para auditoría.
- Un aviso arriba de la tabla ("generada automáticamente, no editar a mano") evita que alguien la corrija a mano y la pierda en la próxima corrida.

---

## El Job Programado

Corre en un repo de plataforma, **separado de los deploys**: si Confluence no responde, falla solo este job.

```yaml
workflow:
  rules:
    - if: $CI_PIPELINE_SOURCE =~ /^(schedule|web|api)$/   # un push no corre nada

versiones-por-entorno:
  image: python:3.13-alpine
  script:
    - python scripts/versiones_por_entorno.py
  resource_group: versiones-por-entorno    # nunca dos a la vez escribiendo la página
```

Después: **Build > Pipeline schedules** con, por ejemplo, `*/15 * * * *`.

**Permisos mínimos:**

- GitLab: un **token de grupo** con `read_api` (solo lectura).
- Confluence: un **usuario de servicio** con API token y permiso de edición **solo en el espacio** donde vive la página.

Ambos como variables *masked* y *protected* en el proyecto.

> **Para probar sin tocar la wiki real:** que el script tenga un modo `--solo-ver` que imprima la tabla, y probar la escritura contra un servidor HTTP local que imite los 4 endpoints usados (`GET spaces`, `GET pages`, `POST pages`, `PUT pages/:id`).

---

## Limitaciones

- **Redeploys y rollbacks** de una imagen vieja quedan registrados con el commit del pipeline que los lanzó, no con el de la imagen. Si importa, que el job de deploy publique el tag real (por ejemplo, en `environment:url` o en un artifact) y que el script lo lea de ahí.
- **Componentes dados de baja** siguen en la tabla hasta que se detenga su environment (**Operate > Environments > Stop**).
- Los jobs sin `environment:` no dejan rastro: son invisibles para este inventario.

---

## Si Venís de Jenkins

| En Jenkins | En GitLab |
|---|---|
| Planilla de versiones actualizada a mano, o un paso al final de cada deploy que escribe en la wiki | La API de deployments, leída por un job programado. |
| Plugin *Deployment Dashboard* | **Operate > Environments** por proyecto, y esta tabla para la vista global. |

---

## Relacionado

- [/article/gitlab/10-environments-y-deploys/](/article/gitlab/10-environments-y-deploys/) — Environments y deployments.
- [/article/gitlab/15-api-tokens-y-glab/](/article/gitlab/15-api-tokens-y-glab/) — Tokens y API de GitLab.
- [/article/gitlab/09-pipelines-avanzados/](/article/gitlab/09-pipelines-avanzados/) — `resource_group` y pipelines programados.
