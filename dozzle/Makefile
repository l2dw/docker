## —— 🐝 dozzle commands ———————————————————————————————————
DOZZLE_STACK_NAME := dozzle
DOZZLE_SERVICES_SHORT := dozzle
DOZZLE_ENV := $(DOZZLE_STACK_NAME)/.env
DOZZLE_ENV_EXAMPLE := $(DOZZLE_STACK_NAME)/.env.example
DOZZLE_SECRET_VARS :=
DOZZLE_NOTIFY_VARS := DOZZLE_DOMAIN
NETWORK_DRIVER ?= overlay

dozzle-pull-images: ## Pull images for the dozzle stack
	$(MAKE) docker-pull-images PROJECT_NAME=$(DOZZLE_STACK_NAME)
dozzle-setup: ## Ensure dozzle/.env, create the stack network, sync DEFAULT_NETWORK_EXTERNAL (true only for dokploy-network)
	@set -e; \
	envf='$(DOZZLE_ENV)'; \
	exf='$(DOZZLE_ENV_EXAMPLE)'; \
	root='$(ENV_FILE)'; \
	if [ ! -f "$$exf" ]; then echo "Error: missing $$exf" >&2; exit 1; fi; \
	if [ ! -f "$$envf" ]; then cp "$$exf" "$$envf"; echo "Created $$envf from .env.example"; fi; \
	upsert() { \
		_f=$$1; _k=$$2; _v=$$3; \
		if [ ! -f "$$_f" ]; then printf '%s=%s\n' "$$_k" "$$_v" > "$$_f"; return; fi; \
		tmp=$$(mktemp); \
		awk -v k="$$_k" -v v="$$_v" 'BEGIN{done=0} index($$0,k"=")==1 {print k"="v; done=1; next} {print} END{if(!done) print k"="v}' "$$_f" > "$$tmp" && mv "$$tmp" "$$_f"; \
	}; \
	file_get() { \
		_f=$$1; _k=$$2; \
		[ -f "$$_f" ] || return 0; \
		sed -n "s/^$${_k}=//p" "$$_f" | head -n 1; \
	}; \
	get() { _v=$$(file_get "$$envf" "$$1"); [ -n "$$_v" ] || _v=$$(file_get "$$root" "$$1"); printf '%s' "$$_v"; }; \
	net=$$(get DEFAULT_NETWORK_NAME); \
	[ -n "$$net" ] || net='dozzle-network'; \
	case "$$net" in \
		dokploy-network) ext=true ;; \
		*) ext=false ;; \
	esac; \
	upsert "$$envf" DEFAULT_NETWORK_NAME "$$net"; \
	upsert "$$envf" DEFAULT_NETWORK_EXTERNAL "$$ext"; \
	if [ -n "$$root" ]; then \
		upsert "$$root" DEFAULT_NETWORK_NAME "$$net"; \
		upsert "$$root" DEFAULT_NETWORK_EXTERNAL "$$ext"; \
	fi; \
	echo "DEFAULT_NETWORK_NAME=$$net → DEFAULT_NETWORK_EXTERNAL=$$ext"; \
	case "$$ext" in \
		true) ;; \
		*) \
			if ! $(DOCKER) network ls --format '{{.Name}}' | grep -qx "$$net"; then \
				$(DOCKER) network create "$$net" --driver $(NETWORK_DRIVER); \
				echo "Created network $$net (driver=$(NETWORK_DRIVER))."; \
			fi ;; \
	esac; \
	for k in $(DOZZLE_NOTIFY_VARS); do \
		v=$$(get "$$k"); \
		case "$$v" in \
			*example.com*) echo "Warning: $$k=$$v still uses example.com — set the real value in $$envf" >&2 ;; \
		esac; \
	done; \
	if [ "$$(get DOZZLE_AUTH_PROVIDER)" = none ] || [ -z "$$(get DOZZLE_AUTH_PROVIDER)" ]; then \
		echo "Warning: DOZZLE_AUTH_PROVIDER=none - anyone reaching Dozzle can read ALL container logs. Set DOZZLE_MIDDLEWARES (Traefik auth/SSO) or DOZZLE_AUTH_PROVIDER." >&2; \
	fi; \
	echo "dozzle env OK ($$envf) — dozzle has no generated secrets."
.dozzle-setup: dozzle-setup
dozzle-stack-up: .dozzle-setup ## Deploy the dozzle stack
	$(MAKE) stack-deploy STACK_NAME=$(DOZZLE_STACK_NAME)
dozzle-stack-down: ## Remove the dozzle stack
	$(MAKE) stack-rm STACK_NAME=$(DOZZLE_STACK_NAME)
dozzle-stack-recreate: dozzle-stack-down dozzle-stack-up ## Recreate the dozzle stack
dozzle-stack-upgrade: ## Upgrade dozzle swarm images (pull + deploy)
	$(MAKE) docker-pull-images PROJECT_NAME=$(DOZZLE_STACK_NAME)
	$(MAKE) stack-deploy STACK_NAME=$(DOZZLE_STACK_NAME)
dozzle-stack-logs: ## Show logs of the dozzle stack
	$(MAKE) stack-logs STACK_NAME=$(DOZZLE_STACK_NAME)
dozzle-stack-watch-logs: ## Watch logs of the dozzle stack
	$(MAKE) stack-watch-logs STACK_NAME=$(DOZZLE_STACK_NAME)
dozzle-debug: ## Debug dozzle swarm stack
	@echo "--- docker stack services ($(DOZZLE_STACK_NAME))"
	@$(DOCKER) stack services $(DOZZLE_STACK_NAME) 2>/dev/null || echo "(stack missing or swarm unavailable)"
	@echo
	@echo "--- docker stack ps --no-trunc ($(DOZZLE_STACK_NAME))"
	@$(DOCKER) stack ps $(DOZZLE_STACK_NAME) --no-trunc
dozzle-debug-logs: ## Tail recent logs for each dozzle service
	@for s in $(DOZZLE_SERVICES_SHORT); do \
		echo "==================== $(DOZZLE_STACK_NAME)_$$s ===================="; \
		$(DOCKER) service logs "$(DOZZLE_STACK_NAME)_$$s" --tail 50 --timestamps 2>&1 || echo "(no logs or service missing)"; \
		echo; \
	done
dozzle-compose-upgrade: ## Upgrade the dozzle compose project
	$(MAKE) docker-project-upgrade PROJECT_NAME=$(DOZZLE_STACK_NAME)
dozzle-compose-up: .dozzle-setup ## Deploy dozzle (compose)
	$(MAKE) docker-project-up PROJECT_NAME=$(DOZZLE_STACK_NAME)
dozzle-compose-down: ## Remove dozzle (compose)
	$(MAKE) docker-project-down PROJECT_NAME=$(DOZZLE_STACK_NAME)
dozzle-compose-restart: ## Restart dozzle (compose)
	$(MAKE) docker-project-restart PROJECT_NAME=$(DOZZLE_STACK_NAME)
dozzle-compose-recreate: dozzle-compose-down dozzle-compose-up ## Recreate dozzle (compose)
dozzle-compose-logs: ## Show dozzle compose logs
	$(MAKE) docker-project-logs PROJECT_NAME=$(DOZZLE_STACK_NAME)
dozzle-compose-watch-logs: ## Watch dozzle compose logs
	$(MAKE) docker-project-watch PROJECT_NAME=$(DOZZLE_STACK_NAME)
