---
title: "Config por Entorno en GitLab CI: Placeholders, sed y Runtime"
category: "gitlab"
tags: ["gitlab-ci", "variables", "configuracion", "sed", "xml", "frontend", "kubernetes", "build-once"]
keywords: ["reemplazar placeholders gitlab ci", "sed caracteres especiales", "sed ampersand barra", "escapar xml bash", "app.config variables pipeline", "variables frontend runtime", "window env docker nginx", "vite variables runtime", "env.example validar variables"]
description: "Cómo poner la configuración de cada entorno en el deploy sin recompilar: reemplazo seguro de placeholders (por qué sed rompe valores con & / \\ y cómo escapar para XML), fallar si quedan placeholders o faltan variables, y config en runtime para frontends."
---

# Config por Entorno: Placeholders, sed y Runtime

La regla es **una imagen o un paquete, varios entornos**: la config de cada entorno se pone en el **deploy**, no en el build ([build once, deploy many](/article/gitlab/10-environments-y-deploys/)). Hay tres formas, según la aplicación:

| Aplicación | Dónde va la config del entorno |
|---|---|
| Backend en contenedor | Variables de entorno del contenedor (`environment:` del compose, ConfigMap/Secret en Kubernetes). |
| .NET Framework / IIS, apps con archivos `.config` o `.xml` | Placeholders en el archivo, reemplazados en el deploy. |
| Frontend SPA (Vite, React, Angular, Next.js estático) | Un `env.js` generado al **arrancar** el contenedor. |

---

## 1. Reemplazar Placeholders sin Romper Valores

El patrón clásico: el archivo trae `{DB_PASSWORD}` y el pipeline hace

```bash
sed -i "s/{DB_PASSWORD}/$DB_PASSWORD/g" app.config     # ❌
```

Esto se rompe en silencio con valores reales:

| Valor | Qué pasa con `sed` |
|---|---|
| `abc/123` | `/` cierra la expresión: error `unknown option to s`. |
| `p&ss` | `&` en el reemplazo significa "lo que matcheó": queda `p{DB_PASSWORD}ss`. |
| `a\nb` | `\` se interpreta como escape. |
| Valor vacío | Reemplaza por nada y sigue: el error aparece recién en runtime. |
| Typo en el placeholder | No reemplaza nada y sigue. |

Y si el archivo es XML (`app.config`, `web.config`), un `&`, `<` o `"` en el valor deja el XML inválido aunque `sed` haga bien su trabajo.

### Versión segura con `sed`

Escapar los caracteres especiales del reemplazo y fallar ante un valor vacío:

```bash
reemplazar() {
  archivo="$1"; placeholder="$2"; variable="$3"
  valor=$(printenv "$variable" || true)
  if [ -z "$valor" ]; then
    echo "ERROR la variable $variable no llegó al job (o está vacía)"; exit 1
  fi
  escapado=$(printf '%s' "$valor" | sed -e 's/[\\&|]/\\&/g')
  sed -i "s|{$placeholder}|$escapado|g" "$archivo"
}

reemplazar app.config DB_PASSWORD DB_PASSWORD_TESTING
```

Se usa `|` como separador y se escapan `\`, `&` y `|`. `printenv` evita que el shell expanda nada.

### Escape para XML

Si el destino es `.config` o `.xml`, además hay que escapar las entidades **antes** de reemplazar (el `&` primero):

```bash
escapar_xml() {
  printf '%s' "$1" | sed -e 's/&/\&amp;/g' -e 's/</\&lt;/g' -e 's/>/\&gt;/g' \
                         -e 's/"/\&quot;/g' -e "s/'/\&apos;/g"
}
```

Con `jq` también se puede hacer un reemplazo literal (sin regex) leyendo el archivo como string, lo que evita todo el problema de los metacaracteres de `sed`:

```bash
jq -Rrs --arg ph "{$placeholder}" --arg v "$valor" 'split($ph) | join($v)' "$archivo" > "$archivo.tmp" \
  && mv "$archivo.tmp" "$archivo"
```

### Que falle si queda algo sin reemplazar

Al final, verificar que no quede ningún placeholder. Así un typo o una variable olvidada corta el deploy en vez de llegar a producción:

```bash
verificar_placeholders() {
  restantes=$(grep -oE '\{[A-Z0-9_]+\}' "$1" | sort -u || true)
  if [ -n "$restantes" ]; then
    echo "ERROR quedaron placeholders sin reemplazar en $1:"; echo "$restantes"; exit 1
  fi
}
```

> **El `|| true` no es decorativo.** GitLab corre los scripts con `set -eo pipefail`: un `grep` sin coincidencias dentro de `$(...)` devuelve 1 y mata el job **sin ningún mensaje**.

> **Scripts `.sh` con CRLF:** si el script se editó en Windows, `bash` falla con `$'\r': command not found`. Un `.gitattributes` con `*.sh text eol=lf` lo evita.

---

## 2. Validar que el Deploy Tenga Todas las Variables

En los servicios con `.env.example`, ese archivo puede ser la **lista de lo que el deploy necesita**. Dos marcas simples:

```dotenv
# Secretos: el valor de ejemplo es un marcador
DB_PASSWORD=__CAMBIAR__

# Valores que cambian por entorno: comentario antes de la variable
# @por-entorno
PUBLIC_URL=http://localhost:3000

# Lo demás tiene un default razonable
LOG_LEVEL=info
```

El deploy falla si falta cualquiera de las marcadas:

```bash
secretos=$(grep -E '^[A-Z_]+=__CAMBIAR__' .env.example | cut -d= -f1 || true)
por_entorno=$(awk '/^# *@por-entorno/ {f=1; next}
                   f && /^[A-Za-z_][A-Za-z0-9_]*=/ {split($0, a, "="); print a[1]; f=0}' .env.example)
faltan=""
for v in $secretos $por_entorno; do
  [ -n "$(printenv "$v" || true)" ] || faltan="$faltan $v"
done
[ -z "$faltan" ] || { echo "ERROR faltan variables de GitLab para $CI_ENVIRONMENT_NAME:$faltan"; exit 1; }
```

Las variables se cargan en GitLab con **environment scope** (`testing/*`, `production/*`), y el job de deploy declara su `environment:`. Si el job no tiene `environment:`, las variables con scope no le llegan ([ver por qué](/article/gitlab/05-variables-y-secretos/)).

---

## 3. Frontends: Config en Runtime con `window.__ENV`

En una SPA, las variables `VITE_*`, `NEXT_PUBLIC_*` o `REACT_APP_*` se **copian dentro del JS al compilar**. Por eso muchos equipos terminan con un build por entorno. La alternativa: compilar una vez y generar un `env.js` **al arrancar el contenedor**, a partir de sus variables de entorno.

### Script de arranque (imagen `nginx`)

La imagen oficial de nginx ejecuta todo lo que esté en `/docker-entrypoint.d/` antes de arrancar:

```sh
#!/bin/sh
# /docker-entrypoint.d/40-env.sh: publica en window.__ENV las variables PUBLIC_*
set -e
destino=/usr/share/nginx/html/env.js
{
  echo "window.__ENV = {"
  env | grep '^PUBLIC_' | while IFS='=' read -r clave valor; do
    valor=$(printf '%s' "$valor" | sed -e 's/\\/\\\\/g' -e 's/"/\\"/g')
    echo "  \"$clave\": \"$valor\","
  done
  echo "};"
} > "$destino"
```

Solo se publican las variables con prefijo `PUBLIC_`: todo lo que va a `env.js` lo puede leer cualquiera que abra la página, así que **nunca** un secreto.

### Dockerfile

```dockerfile
FROM node:22-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:1.27-alpine
COPY --from=build /app/dist /usr/share/nginx/html
COPY 40-env.sh /docker-entrypoint.d/40-env.sh
RUN chmod +x /docker-entrypoint.d/40-env.sh     # sin +x, nginx lo saltea en silencio
```

### nginx: que `env.js` no quede en caché

```nginx
location = /env.js {
    add_header Cache-Control "no-store";
}
```

### En el código

```html
<!-- index.html, antes del bundle -->
<script src="/env.js"></script>
```

```js
const API_URL = window.__ENV?.PUBLIC_API_URL ?? "http://localhost:8080";
```

### En Kubernetes

La misma imagen en todos los entornos; lo que cambia es el ConfigMap:

```yaml
containers:
  - name: web
    image: registry.example.com/web:3f9c1a2b7e10
    envFrom:
      - configMapRef:
          name: web-config-testing
```

> Si el tag de la imagen no cambia entre deploys (mismo código, otra config), Kubernetes no reinicia los pods al cambiar el ConfigMap: hace falta un `kubectl rollout restart deployment/<nombre>`.

---

## Si Venís de Jenkins

| En Jenkins | En GitLab |
|---|---|
| Plugin *Config File Provider* o `contentReplace` | Script de reemplazo seguro + `verificar_placeholders`. |
| Un job de build por entorno con parámetros distintos | Un build y la config puesta en el deploy de cada entorno. |
| Credenciales por carpeta de Jenkins | Variables con *environment scope* y jobs con `environment:`. |

---

## Relacionado

- [/article/gitlab/05-variables-y-secretos/](/article/gitlab/05-variables-y-secretos/) — Por qué una variable llega vacía (protected, scope, expand).
- [/article/gitlab/10-environments-y-deploys/](/article/gitlab/10-environments-y-deploys/) — Build once, deploy many y promoción a producción.
- [/article/gitlab/17-troubleshooting/](/article/gitlab/17-troubleshooting/) — Jobs que fallan sin mensaje por `set -e`.
- [/article/kubernetes/114-secrets-y-configmaps/](/article/kubernetes/114-secrets-y-configmaps/) — ConfigMaps y Secrets.
