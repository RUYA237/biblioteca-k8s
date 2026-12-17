ENTORNO ?= desarrollo
DIR = overlays/$(ENTORNO)

.DEFAULT_GOAL := help
.PHONY: help ver validar

help:
	@echo "Uso: make <objetivo> ENTORNO=desarrollo|produccion"
	@echo "  help     Muestra esta ayuda"
	@echo "  ver      Muestra el YAML final, sin aplicarlo"
	@echo "  validar  Comprueba que las dos variantes se generan"

ver:
	kubectl kustomize $(DIR)

validar:
	kubectl kustomize overlays/desarrollo > /dev/null
	kubectl kustomize overlays/produccion > /dev/null
	@echo "Las dos variantes se generan sin errores"
