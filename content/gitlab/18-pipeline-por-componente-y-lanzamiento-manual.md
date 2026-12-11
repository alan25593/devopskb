---
title: "Pipeline por Componente y Lanzamiento Manual en GitLab CI"
category: "gitlab"
tags: ["gitlab-ci", "monorepo", "docker-compose", "rules", "needs", "deploy", "run-pipeline"]
keywords: ["build y deploy por componente gitlab", "monorepo gitlab ci", "run pipeline variables options", "solo deploy gitlab", "rollback imagen gitlab", "rules changes por carpeta", "lanzar pipeline manual gitlab"]
description: "Cómo armar un job de build y otro de deploy por cada componente (stack, imagen o servicio) de un repo, que en un push corran solo los que cambiaron y que se puedan lanzar a mano desde Run pipeline: solo build, solo deploy o ambos."
---

# Pipeline por Componente y Lanzamiento Manual

Un repo que contiene varios componentes (por ejemplo, varios stacks de Docker Compose: `monitoring/`, `vault/`, `password-manager/`) suele arrancar con **un solo job de build y uno de deploy** que recorren todo. Eso trae tres problemas:

- Un cambio en un componente recompila y redespliega todos.
- No se ve en el pipeline qué componente falló.
- No hay forma de redesplegar uno solo, ni de volver a una imagen anterior, sin tocar el código.

El patrón de este artículo: **un job de build y uno de deploy por componente**, que corren solos cuando cambia su carpeta y se pueden lanzar a mano desde **Build > Pipelines > Run pipeline**.

---

## Estructura

```text
repo/
├── .gitlab-ci.yml
└── docker/
    ├── monitoring/   (compose.yaml, Dockerfile, .env.example)
    ├── vault/
    └── password-manager/
```

Resultado en el pipeline:

```text
build:monitoring   →  deploy-testing:monitoring
build:vault        →  deploy-testing:vault
...
```

---

## Las Variables del Lanzamiento Manual

Las variables globales con `options` aparecen como **listas desplegables** en *Run pipeline*:

```yaml
variables:
  STACKS:
    value: "todos"
    options: ["todos", "monitoring", "vault", "password-manager"]
    description: "Qué componente lanzar a mano"
  ACCION:
    value: "build-y-deploy"
    options: ["build-y-deploy", "solo-build", "solo-deploy"]
    description: "solo-deploy reusa una imagen existente (redeploy o rollback)"
  IMAGEN_TAG:
    value: ""
    description: "Solo con solo-deploy: tag a desplegar. Vacío = la última imagen que exista"
```

> **Ojo con el nombre:** la variable de selección se llama `STACKS`, no `STACK`. Una variable del pipeline **pisa** las del `variables:` de cada job, así que si se llamara igual que la variable interna `STACK`, todos los jobs terminarían apuntando al mismo componente.

---

## Plantillas de Filtro con `!reference`

Cada filtro es una regla `when: never` que se reutiliza con `!reference`. Así, cada job declara solo su componente:

```yaml
.filtro-componente:
  rules:
    - if: $CI_PIPELINE_SOURCE =~ /^(web|api)$/ && $STACKS != "todos" && $STACKS != $STACK
      when: never

.filtro-solo-deploy:      # en solo-deploy no hay build
  rules:
    - if: $CI_PIPELINE_SOURCE =~ /^(web|api)$/ && $ACCION == "solo-deploy"
      when: never

.filtro-solo-build:       # en solo-build no hay deploy
  rules:
    - if: $CI_PIPELINE_SOURCE =~ /^(web|api)$/ && $ACCION == "solo-build"
      when: never
```

`web` es un pipeline lanzado desde la UI y `api`, uno creado por la API: la regla cubre los dos.

---

## Templates de Build y Deploy

```yaml
.build-componente:
  stage: build
  rules:
    - !reference [.filtro-componente, rules]
    - !reference [.filtro-solo-deploy, rules]
    - if: $CI_PIPELINE_SOURCE =~ /^(web|api)$/     # lanzado a mano
    - if: $CI_COMMIT_TAG                            # release
    - changes: ["docker/$STACK/**/*"]               # push que tocó la carpeta
  script:
    - cd docker/$STACK
    - export IMAGE_TAG=$CI_COMMIT_SHORT_SHA
    - docker compose build
    - docker compose push

.deploy-componente-testing:
  stage: deploy
  environment:
    name: testing/$STACK
  rules:
    - !reference [.filtro-componente, rules]
    - !reference [.filtro-solo-build, rules]
    - if: $CI_COMMIT_BRANCH != $CI_DEFAULT_BRANCH
      when: never
    - if: $CI_PIPELINE_SOURCE =~ /^(web|api)$/
    - changes: ["docker/$STACK/**/*"]
  script:
    - ./scripts/deploy.sh
```

`rules: changes:` sí expande variables definidas en el job, así que la carpeta sale de `$STACK`.

**No hay fallback `when: manual`.** Si en un push no cambió la carpeta, el componente directamente no aparece. Un build manual opcional haría que su deploy quede en gris (*skipped*) en cada pipeline, lo que confunde. Para lanzar a mano está *Run pipeline*.

---

## Los Jobs Concretos

Los nombres en `needs` no admiten variables, así que cada componente se escribe a mano (son 6 líneas):

```yaml
build:monitoring:
  extends: .build-componente
  variables: { STACK: monitoring }

deploy-testing:monitoring:
  extends: .deploy-componente-testing
  variables: { STACK: monitoring }
  needs:
    - job: "build:monitoring"
      optional: true      # en solo-deploy el build no existe
```

`optional: true` hace que el deploy espere al build cuando está y que no rompa el pipeline cuando no está.

---

## Solo Deploy: Redeploy o Rollback sin Recompilar

Con `ACCION=solo-deploy`, el deploy no tiene un build que le dé el tag. Dos casos:

- **`IMAGEN_TAG` con valor:** se despliega ese tag (rollback a una versión puntual).
- **`IMAGEN_TAG` vacío:** se busca **la última imagen que exista**, recorriendo los commits hacia atrás. Para eso el job necesita historia, así que se sube el `GIT_DEPTH` del job.

```bash
existe_tag() {   # ¿están todas las imágenes del compose con este tag?
  for img in $(IMAGE_TAG="$1" docker compose config --images); do
    docker manifest inspect "$img" >/dev/null 2>&1 || return 1
  done
}

if [ "$ACCION" = "solo-deploy" ]; then
  if [ -n "$IMAGEN_TAG" ]; then
    IMAGE_TAG="$IMAGEN_TAG"
  else
    IMAGE_TAG=""
    for sha in $(git log -n "$GIT_DEPTH" --format=%h --abbrev=8); do
      if existe_tag "$sha"; then IMAGE_TAG="$sha"; break; fi
    done
  fi
  existe_tag "$IMAGE_TAG" || { echo "ERROR no existe la imagen con tag '$IMAGE_TAG'"; exit 1; }
fi

docker compose pull
docker compose up -d --no-build --remove-orphans --wait --wait-timeout "${COMPOSE_WAIT_TIMEOUT:-180}"
```

- `--no-build` garantiza que el deploy **nunca** compile: usa la imagen del registry o falla.
- `--wait` hace que el job falle si los contenedores no quedan *healthy*, en vez de dar verde con un servicio caído. Los componentes lentos (como un Nexus) necesitan un `COMPOSE_WAIT_TIMEOUT` mayor.
- Si el tag es el SHA corto, hay que usar el mismo largo en ambos lados (`--abbrev=8` acá y `CI_COMMIT_SHORT_SHA`, que también es de 8).

---

## Qué Pasa en Cada Caso

| Evento | Qué corre |
|---|---|
| Push a la rama principal que toca `docker/vault/` | `build:vault` → `deploy-testing:vault`. Los demás no aparecen. |
| Push en una rama de feature | Solo builds de lo que cambió; sin deploy. |
| Run pipeline: `STACKS=monitoring`, `build-y-deploy` | Build y deploy de monitoring, aunque no haya cambios. |
| Run pipeline: `STACKS=todos`, `solo-build` | Todos los builds, ningún deploy. |
| Run pipeline: `STACKS=vault`, `solo-deploy`, tag vacío | Deploy de vault con la última imagen que exista. |
| Run pipeline: `solo-deploy` con un tag que no existe | El deploy falla con un mensaje claro y no toca nada. |

---

## Si Venís de Jenkins

| En Jenkins | En GitLab |
|---|---|
| Job parametrizado con `choice` | Variables con `options` en *Run pipeline*. |
| `when { changeset "docker/vault/**" }` | `rules: changes: ["docker/$STACK/**/*"]`. |
| Un stage por componente generado con un `for` en el Jenkinsfile | Un template con `extends` y un job por componente (los `needs` tienen que ser literales). |

---

## Relacionado

- [/article/gitlab/04-rules-workflow-y-needs/](/article/gitlab/04-rules-workflow-y-needs/) — `needs` opcional y variables del pipeline vs del job.
- [/article/gitlab/10-environments-y-deploys/](/article/gitlab/10-environments-y-deploys/) — Build once, deploy many.
- [/article/gitlab/19-config-por-entorno-y-placeholders/](/article/gitlab/19-config-por-entorno-y-placeholders/) — Validar que el deploy tenga todas las variables del entorno.
- [/article/docker/03-compose/](/article/docker/03-compose/) — Docker Compose.
