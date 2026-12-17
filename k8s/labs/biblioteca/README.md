# Biblioteca municipal de Villanorte en Kubernetes

Dos servicios (`web` y `catalogo`) desplegados en desarrollo y producción con Kustomize, sin duplicar ficheros.

## Diagrama

```text
namespace biblioteca-dev / biblioteca-prod

Service web      :80  -->  Deployment web       (nginx, puerto 80)
Service catalogo :80  -->  Deployment catalogo  (http-echo, puerto 5678)
```

## Cómo se usa

```bash
k3d cluster create --config ../../../k3d/cluster.yaml
make                              # ayuda
make todo                         # desarrollo
make todo ENTORNO=produccion      # producción
```

Objetivos: `help`, `ver`, `validar`, `deploy`, `test`, `estado`, `borrar` y `todo`.

## Comprobaciones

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
