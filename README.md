# Biblioteca municipal de Villanorte en Kubernetes

Despliegue de dos servicios internos de una biblioteca ficticia en un clúster local k3d, en **dos entornos (desarrollo y producción) sin duplicar ficheros**, con Kustomize y gestionado desde un Makefile.

## Arquitectura

```mermaid
flowchart TB
    base["base/<br>web + catalogo"]
    base --> dev
    base --> prod
    subgraph cluster["Clúster k3d biblioteca: 1 server y 2 agents"]
        subgraph dev["Namespace biblioteca-dev"]
            sw1["Service web :80"] --> dw1["Deployment web<br>1 réplica, 128Mi"]
            sc1["Service catalogo :80"] --> dc1["Deployment catalogo<br>1 réplica, puerto 5678"]
        end
        subgraph prod["Namespace biblioteca-prod"]
            sw2["Service web :80"] --> dw2["Deployment web<br>3 réplicas, 256Mi"]
            sc2["Service catalogo :80"] --> dc2["Deployment catalogo<br>2 réplicas, puerto 5678"]
        end
    end
```

## Tecnologías

| Herramienta | Para qué se usa |
|---|---|
| Docker | Ejecuta los nodos del clúster como contenedores |
| k3d y K3s `v1.35.5-k3s1` | Clúster de Kubernetes local |
| Kustomize | Base común y variantes por entorno |
| Make | Validar, desplegar, probar y borrar |
| nginx `1.30.9-alpine` | Página de la biblioteca (`web`) |
| http-echo `1.0.0` | Simula la consulta del catálogo (`catalogo`) |
| busybox `1.37.0` | Pod temporal para las pruebas |

## Requisitos previos

Docker, k3d, kubectl (probado con `v1.37.4`), make y git. Probado en Fedora.

## Cómo levantarlo

```bash
git clone https://github.com/RUYA237/biblioteca-k8s.git
cd biblioteca-k8s
k3d cluster create --config k3d/cluster.yaml
make -C k8s/labs/biblioteca todo
make -C k8s/labs/biblioteca todo ENTORNO=produccion
```

## Objetivos del Makefile

| Objetivo | Qué hace |
|---|---|
| `help` | Muestra la ayuda (por defecto) |
| `ver` | Muestra el YAML final sin aplicarlo |
| `validar` | Comprueba que las dos variantes se generan |
| `deploy` | Aplica la variante y espera a que esté lista |
| `test` | Comprueba `web` y `catalogo` desde un Pod temporal |
| `estado` | Muestra Deployments y Services |
| `borrar` | Borra la variante indicada |
| `todo` | `validar`, `deploy` y `test` |

## Entornos

| | Desarrollo | Producción |
|---|---|---|
| Namespace | `biblioteca-dev` | `biblioteca-prod` |
| Réplicas web / catalogo | 1 / 1 | 3 / 2 |
| Límite de memoria de web | 128Mi | 256Mi |
| Texto del catálogo | acaba en `[DESARROLLO]` | acaba en `[PRODUCCION]` |

## Estructura

```text
.
├── k3d/cluster.yaml
└── k8s/labs/biblioteca/
    ├── Makefile
    ├── README.md
    ├── base/
    └── overlays/
        ├── desarrollo/
        └── produccion/
```

## Comprobaciones

Comandos ejecutados desde `k8s/labs/biblioteca/`.

### 1. Las dos variantes funcionan a la vez

```text
$ make -s todo
Las dos variantes se generan sin errores
namespace/biblioteca-dev unchanged
service/catalogo unchanged
service/web unchanged
deployment.apps/catalogo unchanged
deployment.apps/web unchanged
deployment "web" successfully rolled out
deployment "catalogo" successfully rolled out
web OK
Catálogo de la Biblioteca de Villanorte [DESARROLLO]
```
```text
$ make -s todo ENTORNO=produccion
Las dos variantes se generan sin errores
namespace/biblioteca-prod unchanged
service/catalogo unchanged
service/web unchanged
deployment.apps/catalogo unchanged
deployment.apps/web unchanged
deployment "web" successfully rolled out
deployment "catalogo" successfully rolled out
web OK
Catálogo de la Biblioteca de Villanorte [PRODUCCION]
```

### 2. make test muestra el texto de cada entorno

```text
$ make -s test
web OK
Catálogo de la Biblioteca de Villanorte [DESARROLLO]
```
```text
$ make -s test ENTORNO=produccion
web OK
Catálogo de la Biblioteca de Villanorte [PRODUCCION]
```

### 3. Réplicas por namespace

```text
$ make -s estado
NAMESPACE         NAME                       READY   UP-TO-DATE   AVAILABLE   AGE
biblioteca-dev    deployment.apps/catalogo   1/1     1            1           5m29s
biblioteca-dev    deployment.apps/web        1/1     1            1           5m29s
biblioteca-prod   deployment.apps/catalogo   2/2     2            2           5m19s
biblioteca-prod   deployment.apps/web        3/3     3            3           5m19s

NAMESPACE         NAME               TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)   AGE
biblioteca-dev    service/catalogo   ClusterIP   10.43.211.121   <none>        80/TCP    5m29s
biblioteca-dev    service/web        ClusterIP   10.43.218.72    <none>        80/TCP    5m29s
biblioteca-prod   service/catalogo   ClusterIP   10.43.45.31     <none>        80/TCP    5m19s
biblioteca-prod   service/web        ClusterIP   10.43.95.183    <none>        80/TCP    5m19s
```

### 4. Memoria de web duplicada en producción

```text
$ make -s ver | grep -A12 'image: nginx' | grep -A2 limits
          limits:
            cpu: 100m
            memory: 128Mi
```
```text
$ make -s ver ENTORNO=produccion | grep -A12 'image: nginx' | grep -A2 limits
          limits:
            cpu: 100m
            memory: 256Mi
```

### 5. La versión de nginx se cambia en un solo fichero

```text
$ git diff --stat -- base
 k8s/labs/biblioteca/base/web-deployment.yaml | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
```
```text
$ make -s ver | grep 'image: nginx'
      - image: nginx:1.30.8-alpine
```
```text
$ make -s ver ENTORNO=produccion | grep 'image: nginx'
      - image: nginx:1.30.8-alpine
```

### 6. Un fichero mal escrito hace fallar la validación

```text
$ make -s validar
error: accumulating resources: accumulation err='accumulating resources from '../../base': '/home/anon23/biblioteca-k8s/k8s/labs/biblioteca/base' must resolve to a file': recursed accumulation of path '/home/anon23/biblioteca-k8s/k8s/labs/biblioteca/base': accumulating resources: accumulation err='accumulating resources from 'web-servise.yaml': evalsymlink failure on '/home/anon23/biblioteca-k8s/k8s/labs/biblioteca/base/web-servise.yaml' : lstat /home/anon23/biblioteca-k8s/k8s/labs/biblioteca/base/web-servise.yaml: no such file or directory': must build at directory: not a valid directory: evalsymlink failure on '/home/anon23/biblioteca-k8s/k8s/labs/biblioteca/base/web-servise.yaml' : lstat /home/anon23/biblioteca-k8s/k8s/labs/biblioteca/base/web-servise.yaml: no such file or directory
make: *** [Makefile:28: validar] Error 1
```

### 7. make borrar no deja rastro

```text
$ make -s borrar
namespace "biblioteca-dev" deleted
service "catalogo" deleted from biblioteca-dev namespace
service "web" deleted from biblioteca-dev namespace
deployment.apps "catalogo" deleted from biblioteca-dev namespace
deployment.apps "web" deleted from biblioteca-dev namespace
```
```text
$ make -s borrar ENTORNO=produccion
namespace "biblioteca-prod" deleted
service "catalogo" deleted from biblioteca-prod namespace
service "web" deleted from biblioteca-prod namespace
deployment.apps "catalogo" deleted from biblioteca-prod namespace
deployment.apps "web" deleted from biblioteca-prod namespace
```
```text
$ make -s estado
No resources found
```
```text
$ kubectl get namespaces
NAME              STATUS   AGE
default           Active   174m
kube-node-lease   Active   174m
kube-public       Active   174m
kube-system       Active   174m
```

## Preguntas

### ¿Por qué el namespace se crea en cada variante y no en la base?

Cada entorno tiene su propio namespace porque, si desarrollo y producción compartieran uno, sus recursos chocarían. Con el mismo nombre solo existiría un Service, y el segundo despliegue lo sobrescribiría. Por eso cada variante define su namespace y la base no lo fija.

### ¿Qué diferencia hay entre cambiar las réplicas con `replicas` y hacerlo con un parche?

El resultado es el mismo. Con `replicas` solo pongo el nombre del Deployment y el número de copias, como en mis variantes. Con un parche tendría que escribir un trozo de Deployment con `apiVersion`, `kind`, `name` y `spec.replicas`, normalmente en un fichero aparte. Por eso uso `replicas` para escalar y dejo los parches para lo que no tiene un campo propio en mi caso, como los `args` del catalogo o la memoria de web.

### Si mañana hubiera un entorno de pruebas, ¿qué ficheros crearías y cuáles no tocarías?

Crearía la carpeta `overlays/pruebas/` con `kustomization.yaml`, `namespace.yaml` y `catalogo-patch.yaml`. No tocaría `base/` ni las carpetas de desarrollo y producción. En el Makefile no haría falta un objetivo nuevo, porque ya usa la variable `ENTORNO`; solo añadiría pruebas al `ifeq` que elige el namespace y a `validar`.

## Limitaciones

- Es un clúster local: los nodos son contenedores en un solo equipo.
- Los Services son `ClusterIP`, sin acceso desde el navegador.
- El catálogo es una simulación, sin datos reales.

## Autor

Raúl Yagüe Hidalgo, 2.º ASIR. Proyecto formativo con una biblioteca ficticia.
