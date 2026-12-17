ENTORNO ?= desarrollo
DIR = overlays/$(ENTORNO)

ifeq ($(ENTORNO),produccion)
NS = biblioteca-prod
else
NS = biblioteca-dev
endif

.DEFAULT_GOAL := help
.PHONY: help ver validar deploy estado borrar

help:
	@echo "Uso: make <objetivo> ENTORNO=desarrollo|produccion"
	@echo "  help     Muestra esta ayuda"
	@echo "  ver      Muestra el YAML final, sin aplicarlo"
	@echo "  validar  Comprueba que las dos variantes se generan"
	@echo "  deploy   Aplica la variante y espera a que esté lista"
	@echo "  estado   Muestra Deployments y Services"
	@echo "  borrar   Borra la variante indicada"

ver:
	kubectl kustomize $(DIR)

validar:
	kubectl kustomize overlays/desarrollo > /dev/null
	kubectl kustomize overlays/produccion > /dev/null
	@echo "Las dos variantes se generan sin errores"

deploy:
	kubectl apply -k $(DIR)
	kubectl -n $(NS) rollout status deployment/web --timeout=120s
	kubectl -n $(NS) rollout status deployment/catalogo --timeout=120s

estado:
	kubectl get deployments,services --all-namespaces -l part-of=biblioteca

borrar:
	kubectl delete -k $(DIR) --ignore-not-found
