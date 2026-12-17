ENTORNO ?= desarrollo
DIR = overlays/$(ENTORNO)

ifeq ($(ENTORNO),produccion)
NS = biblioteca-prod
else
NS = biblioteca-dev
endif

.DEFAULT_GOAL := help
.PHONY: help ver validar deploy test estado borrar todo

help:
	@echo "Uso: make <objetivo> ENTORNO=desarrollo|produccion"
	@echo "  help     Muestra esta ayuda"
	@echo "  ver      Muestra el YAML final, sin aplicarlo"
	@echo "  validar  Comprueba que las dos variantes se generan"
	@echo "  deploy   Aplica la variante y espera a que esté lista"
	@echo "  estado   Muestra Deployments y Services"
	@echo "  borrar   Borra la variante indicada"
	@echo "  test     Comprueba que web y catalogo responden"
	@echo "  todo     Ejecuta validar, deploy y test"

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

test:
	kubectl -n $(NS) run test-$(ENTORNO) --rm -i --quiet --restart=Never --image=busybox:1.37.0 -- sh -c 'sleep 3; wget -qO- -T 5 http://web > /dev/null && echo "web OK" && wget -qO- -T 5 http://catalogo'

todo:
	$(MAKE) validar
	$(MAKE) deploy
	$(MAKE) test
