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
