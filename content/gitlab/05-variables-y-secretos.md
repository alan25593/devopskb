---
title: "Variables y Secretos en GitLab CI: Predefinidas y Vault"
category: "gitlab"
tags: ["gitlab-ci", "variables", "secretos", "vault", "seguridad", "oidc"]
keywords: ["variable protegida vacia gitlab", "environment scope variables gitlab", "expand variable reference gitlab", "variables gitlab ci", "ci predefinidas gitlab", "masked variables gitlab", "protected variables gitlab", "secrets vault gitlab", "id_tokens oidc gitlab", "variables grupo proyecto gitlab"]
description: "Aprende a gestionar variables de entorno, secretos enmascarados, variables protegidas, integración OIDC con HashiCorp Vault y buenas prácticas de seguridad."
---

# Variables y Secretos en GitLab CI/CD

El manejo de variables y credenciales en GitLab CI/CD difiere notablemente del plugin *Credentials* de Jenkins. En GitLab existen variables predefinidas del sistema, variables jerárquicas definidas en la UI/API y mecanismos nativos para consumir secretos externos mediante **OIDC / JWT** sin almacenar contraseñas estáticas en el repositorio.

---

## Variables Predefinidas Más Utilizadas

GitLab inyecta automáticamente decenas de variables informativas en cada job. Las más frecuentes en tareas de compilación y despliegue son:

| Variable | Descripción / Ejemplo |
|---|---|
| `CI_COMMIT_SHA` | Hash completo de 40 caracteres del commit actual. |
| `CI_COMMIT_SHORT_SHA` | Hash corto (8 caracteres), ideal para etiquetar imágenes Docker (`v1.0.0-$CI_COMMIT_SHORT_SHA`). |
| `CI_COMMIT_BRANCH` | Nombre de la rama en ejecución (ej: `main`, `develop`). Vacío en tags o pipelines de MR. |
| `CI_COMMIT_TAG` | Nombre del tag Git si el pipeline fue disparado por un tag. |
| `CI_DEFAULT_BRANCH` | Rama por defecto del repositorio (generalmente `main`). |
| `CI_PIPELINE_SOURCE` | Origen del evento: `push`, `merge_request_event`, `schedule`, `web`, `trigger`. |
| `CI_PROJECT_NAME` | Nombre del proyecto actual (ej: `api-auth`). |
| `CI_PROJECT_PATH` | Ruta con namespaces (ej: `mi-grupo/backend/api-auth`). |
| `CI_REGISTRY_IMAGE` | Dirección completa del Container Registry para el proyecto (`registry.example.com/grupo/proyecto`). |
| `CI_JOB_TOKEN` | Token temporal efímero con los permisos del usuario que disparó el job. |

---

## Jerarquía y Precedencia de Variables

Cuando una variable tiene el mismo nombre en varios niveles, GitLab aplica este orden de precedencia (la primera sobrescribe a las siguientes):

1. **Variables disparadas manualmente (UI / API)** (`Run pipeline` con variables).
2. **Variables a nivel de Job** (definidas en el bloque `job: variables:` del YAML).
3. **Variables globales en el YAML** (definidas en `variables:` global).
4. **Variables de Proyecto** (definidas en **Settings > CI/CD > Variables** del proyecto).
5. **Variables de Subgrupo** (heredadas del subgrupo padre).
6. **Variables de Grupo Raíz** (heredadas de la organización).
7. **Variables de Instancia** (solo en Self-Managed).

---

## Tipos y Atributos de Seguridad de Variables

Al crear variables en **Settings > CI/CD > Variables**, contás con opciones críticas de seguridad:

### 1. Protect variable (`Protected`)
La variable **solo se inyecta** en pipelines que corren sobre ramas protegidas (como `main` o `release/*`) o tags protegidos. Evita que un desarrollador cree una rama arbitraria en un branch común para imprimir los secretos de producción.

### 2. Mask variable (`Masked`)
GitLab oculta automáticamente el valor de la variable en la consola de logs del job, reemplazándolo por `[MASKED]`.
> **Ojo:** Para poder ser enmascarada, la variable debe cumplir con un formato específico (mínimo 8 caracteres, sin espacios ni caracteres de escape complejos como nuevas líneas).

### 3. File type (`File`)
En lugar de exportar el valor como una variable de texto plana en el shell, GitLab escribe el contenido en un archivo temporal en disco y setea la variable con la ruta absoluta a dicho archivo (ej: `$KUBECONFIG` → `/builds/grupo/repo.tmp/KUBECONFIG`).

---

## Cuándo una Variable Llega (y Cuándo No)

Que una variable esté cargada en la UI no significa que llegue a todos los jobs. GitLab filtra por tres cosas, y cualquiera de ellas la deja afuera **sin error**: el job simplemente la ve vacía.

### 1. Protected: se decide al crear el pipeline

Una variable *Protected* solo llega a pipelines de **refs protegidas** (ramas o tags) del mismo proyecto. El detalle que más confunde: GitLab marca el pipeline como protegido o no **en el momento en que lo crea**, y esa marca no cambia después.

| Secuencia | Resultado |
|---|---|
| Crear la rama → push → proteger la rama → **Retry** del job | ❌ Vacía. El Retry reusa el pipeline viejo, que nació "no protegido". |
| Crear la rama → proteger → push | ✅ Llega. |
| Rama ya pusheada → proteger → **Run pipeline** (o un push nuevo, aunque sea `git commit --allow-empty`) | ✅ Llega. El pipeline nuevo nace protegido. |

Lo mismo al revés: si se desprotege una rama, los pipelines creados antes siguen pudiendo recibir los secretos.

Otros dos casos donde una variable protected **no** llega aunque la rama esté protegida:

- **Pipelines de merge request** (`refs/merge-requests/<iid>/head`): no se consideran refs protegidas.
- **Forks**: los pipelines de un fork nunca reciben las variables protegidas del proyecto padre.

> **Buena práctica:** no protejas ramas de feature solo para que les lleguen secretos. Cada rama protegida es una rama más que puede leer la contraseña. Que solo la rama de integración (y los tags de release) despliegue y reciba secretos, y que las ramas de feature compilen y testeen sin ellos.

### 2. Environment scope: solo para jobs con ese `environment:`

Una variable con scope `production` (o `testing/*`) solo se inyecta en jobs que declaran un `environment:` que coincida. Un job **sin** `environment:` recibe únicamente las variables con scope `*`.

```yaml
leer-config-testing:
  environment:
    name: testing
    action: prepare     # recibe las variables del entorno, pero NO registra un deploy
  script:
    - ./generar-config.sh
```

`action: prepare` es la forma correcta para jobs que necesitan las variables del entorno pero no despliegan (generar config, leer secretos, migraciones previas): no ensucia el historial de deploys del environment.

> **Ojo:** un environment puede venir de otro archivo incluido. Si dos archivos definen un job con el mismo nombre, GitLab los fusiona, y el `environment:` puede estar en el otro. Para ver el YAML final: **Build > Pipeline editor > Full configuration**.

### 3. Variables que se pisan

- Si la misma clave existe en el grupo y en el proyecto, gana el proyecto, **aunque esté vacía**.
- Una variable pasada en *Run pipeline* o por API pisa la del `variables:` del job. Por eso una variable de "selección" del pipeline no debería llamarse igual que una variable interna de los jobs.
- **Expand variable reference** (activo por defecto): GitLab interpreta los `$` del valor como referencias a otras variables. Una contraseña como `ab$cd9` llega como `ab9`. Para secretos, desmarcá esa opción (o `raw: true` por API).

### Diagnosticar sin mostrar el secreto

Un `echo $SECRETO` muestra `[MASKED]` si llegó, pero una línea en blanco no dice si la variable falta o si está vacía. Mejor imprimir **si existe** y **su largo**:

```yaml
  script:
    - echo "rama=$CI_COMMIT_REF_NAME protegida=$CI_COMMIT_REF_PROTECTED environment=${CI_ENVIRONMENT_NAME:-ninguno}"
    - echo "existe=${MI_SECRETO+si} con_valor=${MI_SECRETO:+si} largo=${#MI_SECRETO}"
```

| Salida | Significa |
|---|---|
| `existe=` (vacío) | GitLab no la pasó: rama no protegida, pipeline creado antes de proteger, o scope que no coincide con el environment del job. |
| `existe=si con_valor=` | Llegó, pero vacía: otra variable con el mismo nombre la pisa, o se cargó vacía. |
| `existe=si con_valor=si largo=N` | Llegó bien: el problema está en cómo se usa. |

> En bash, `$VAR` y `${VAR}` son lo mismo; las llaves hacen falta para los operadores (`${VAR:-x}`, `${VAR+si}`, `${#VAR}`) o con texto pegado (`${ENTORNO}_config`). En runners de **PowerShell**, las variables de GitLab se leen con `$env:VAR`: `${VAR}` es una variable de PowerShell y da vacía.

---

## Integración con HashiCorp Vault vía OIDC (`id_tokens`)

El estándar moderno de seguridad en GitLab evita guardar tokens estáticos de larga duración. GitLab puede autenticarse contra Vault usando **JSON Web Tokens (JWT)** respaldados por OIDC:

```yaml
obtener_secreto_vault:
  stage: build
  image: hashicorp/vault:latest
  id_tokens:
    GITLAB_OIDC_TOKEN:
      aud: https://vault.example.com
  secrets:
    DATABASE_PASSWORD:
      vault: secret/data/production/db#password
      file: false
  script:
    - echo "La contraseña fue obtenida de forma segura sin credenciales estáticas"
    - ./deploy.sh --db-pass "$DATABASE_PASSWORD"
```

---

## Si Venís de Jenkins

| En Jenkins | En GitLab |
|---|---|
| `withCredentials([string(credentialsId: '...', variable: 'TOKEN')])` | Definir la variable en Settings > CI/CD y consumirla directo como `$TOKEN`. |
| `withCredentials([file(credentialsId: '...', variable: 'KUBE')])` | Crear la variable con tipo **File**; su valor es la ruta al archivo. |
| Plugin *HashiCorp Vault Plugin* con `vault:<path>#<key>` | Keyword nativa `secrets: { vault: ... }` e `id_tokens`. |

---

## Relacionado

- [/article/gitlab/04-rules-workflow-y-needs/](/article/gitlab/04-rules-workflow-y-needs/) — Uso de variables predefinidas en condiciones rules.
- [/article/gitlab/06-runners/](/article/gitlab/06-runners/) — Aislamiento y ejecución segura en runners.
- [/article/jenkins/05-credenciales-y-secretos/](/article/jenkins/05-credenciales-y-secretos/) — Gestión de credenciales y secretos en Jenkins.
