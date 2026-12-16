---
title: "Sumar un servidor nuevo a un despliegue"
category: "clarive"
tags: ["clarive", "ci", "generic_server", "clax", "despliegue", "variables"]
keywords: ["alta de servidor clarive", "generic_server", "variables de proyecto", "agente clax", "clax_status", "servidor no aparece en reporte", "mismo mid en todos los entornos", "migrar ci entre entornos"]
description: "Cómo incorporar un servidor nuevo (CI generic_server con agente CLAX) a los despliegues de un proyecto: qué pedir, dónde se carga, cómo mantener el mismo mid entre entornos y por qué no aparece en el reporte de estado."
---

# Sumar un servidor nuevo a un despliegue

Caso típico: infraestructura clona un servidor de aplicación (por ejemplo, para balancear un servicio) y pide que reciba los despliegues igual que los demás. Este artículo sirve para no olvidarse ninguna pieza.

## 1. Qué pedir antes de cargar nada

1. **Agente CLAX:** si está instalado y corriendo, y si el servidor de Clarive llega por red (firewall abierto al puerto del agente).
2. **Servicio de aplicación:** nombre del servicio (por ejemplo, el Tomcat) y ruta de despliegue. Tienen que ser iguales a los del servidor de referencia.
3. **DNS:** si el FQDN resuelve desde el servidor de Clarive. Si no resuelve, se carga por IP.
4. **Rol:** a qué servidor existente se parece. Ese servidor es la referencia para copiar la configuración.
5. **Otros entornos:** si hay un equivalente en preproducción o test.

## 2. Las tres piezas

| Pieza | Qué es | Cómo se carga |
|---|---|---|
| **CI `generic_server`** | El servidor: `hostname`, `os`, `arch`, `connect_clax = 1` | Copiando el CI del servidor de referencia |
| **Variables del proyecto** | En el CI de clase `project`, las variables por entorno. Son variables de tipo CI, múltiples, de clase `generic_server`, y en la base quedan como una lista de mids separada por comas. **Definen a qué servidores despliega el pipeline.** | Interfaz: CI del proyecto → Variables → entorno |
| **Catálogo / CMDB** (si existe) | El tópico del servicio que lista sus servidores por entorno | Campo de CIs del tópico |

El entorno de las variables (por ejemplo `PROD`) existe en **todas** las instancias de Clarive (DEV, TST, PROD). Lo que activa los despliegues reales es el valor en la instancia productiva.

## 3. Mantener el mismo mid en todos los entornos

Si el CI se crea por separado en cada instancia, cada una le asigna un mid distinto, y las variables y relaciones dejan de ser comparables entre entornos. Conviene crearlo en DEV y copiar el documento tal cual:

1. En DEV, crear el CI copiando el de referencia. Se cambian solo `name`, `moniker` y `hostname`, y se descartan los campos nulos.
2. Verificar en el destino que el **mid** y el **nombre** estén libres.
3. Insertar el documento en el `master_doc` del destino **con el mismo mid**:
   - el `_seq` se asigna en el destino (tiene índice único y es propio de cada instancia);
   - hay que avanzar los contadores `ci-seq` y `mid-generic_server` hasta superar los valores usados. Si no se avanzan, el próximo CI que se cree desde la interfaz choca por clave duplicada (ver [Cómo cambiar el ID de un CI](./cambiar-id-ci.md)).
4. Comparar el documento del destino contra el de DEV: no tiene que diferir en nada salvo `_id` y `_seq`.

## 4. Verificar después de guardar las variables

- El mid aparece en las variables correctas del entorno correcto.
- Existe la relación `master_rel` del proyecto al servidor (`rel_field: variables`).
- **Nada más cambió:** comparar el documento del proyecto contra otra instancia nivelada. Guardar desde la interfaz reescribe el documento completo.

## 5. "No aparece en el reporte de estado de servidores"

Un reporte típico de estado de agentes no consulta en vivo. Lee una colección (por ejemplo `clax_status`) que llena un **scheduler** cada cierto tiempo. El scheduler hace `connect()` y `execute('whoami')` en cada `generic_server`.

Motivos por los que un servidor nuevo no aparece:

- **Todavía no corrió el scheduler.** Se puede ejecutar la tarea a mano, que adelanta su `next_exec`.
- **El scheduler solo escribe cuando cambia el estado.** Si el primer intento falla y el código solo registra el KO cuando el estado anterior era OK, un servidor nuevo sin estado previo **no se registra nunca**. Hay que forzar un refresco individual, que escribe siempre, o corregir la condición para que también escriba cuando no hay estado previo.
- **Listas fijas en el código:** si el scheduler alerta solo para una lista de servidores críticos escrita a mano, el servidor nuevo hay que sumarlo ahí.

## Checklist

- [ ] Respuestas de infraestructura (agente, servicio, DNS, rol, entornos)
- [ ] CI creado en DEV y copiado con el mismo mid a las demás instancias
- [ ] Servidor sumado al servicio del catálogo, si aplica
- [ ] Variables del proyecto en la instancia productiva, y opcionalmente niveladas en las demás
- [ ] Documento del proyecto comparado: solo cambió el servidor nuevo
- [ ] Conexión probada desde la instancia productiva y visible en el reporte
- [ ] Validado en el primer despliegue real
