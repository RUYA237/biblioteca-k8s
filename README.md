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

## Pruebas

Las 7 comprobaciones con sus salidas y las preguntas del ejercicio están en el [README del ejercicio](k8s/labs/biblioteca/README.md).

## Limitaciones

- Es un clúster local: los nodos son contenedores en un solo equipo.
- Los Services son `ClusterIP`, sin acceso desde el navegador.
- El catálogo es una simulación, sin datos reales.

## Autor

Raúl Yagüe Hidalgo, 2.º ASIR. Proyecto formativo con una biblioteca ficticia.
