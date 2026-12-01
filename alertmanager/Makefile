## —— 🐝 Alertmanager commands ———————————————————————————————————
ALERTMANAGER_STACK_NAME := alertmanager
ALERTMANAGER_SERVICES_SHORT := alertmanager
ALERTMANAGER_ENV := $(ALERTMANAGER_STACK_NAME)/.env
ALERTMANAGER_ENV_EXAMPLE := $(ALERTMANAGER_STACK_NAME)/.env.example
ALERTMANAGER_NOTIFY_VARS := ALERTMANAGER_DOMAIN ALERTMANAGER_EXTERNAL_URL
NETWORK_DRIVER ?= overlay

alertmanager-pull-images: ## Pull images for the alertmanager stack
	$(MAKE) docker-pull-images PROJECT_NAME=$(ALERTMANAGER_STACK_NAME)
alertmanager-setup: ## Ensure alertmanager/.env, sync DEFAULT_NETWORK_EXTERNAL
	@set -e; \
	envf='$(ALERTMANAGER_ENV)'; \
	exf='$(ALERTMANAGER_ENV_EXAMPLE)'; \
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
	[ -n "$$net" ] || net='alertmanager-network'; \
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
	for k in $(ALERTMANAGER_NOTIFY_VARS); do \
		v=$$(get "$$k"); \
		case "$$v" in \
			*example.com*) echo "Warning: $$k=$$v still uses example.com — set the real value in $$envf" >&2 ;; \
		esac; \
	done; \
	echo "Alertmanager env OK ($$envf)."
.alertmanager-setup: alertmanager-setup
alertmanager-stack-up: .alertmanager-setup ## Deploy the alertmanager stack
	$(MAKE) stack-deploy STACK_NAME=$(ALERTMANAGER_STACK_NAME)
alertmanager-stack-down: ## Remove the alertmanager stack
	$(MAKE) stack-rm STACK_NAME=$(ALERTMANAGER_STACK_NAME)
alertmanager-stack-recreate: alertmanager-stack-down alertmanager-stack-up ## Recreate the alertmanager stack
alertmanager-stack-upgrade: ## Upgrade alertmanager swarm images (pull + deploy)
	$(MAKE) docker-pull-images PROJECT_NAME=$(ALERTMANAGER_STACK_NAME)
	$(MAKE) stack-deploy STACK_NAME=$(ALERTMANAGER_STACK_NAME)
alertmanager-stack-logs: ## Show logs of the alertmanager stack
	$(MAKE) stack-logs STACK_NAME=$(ALERTMANAGER_STACK_NAME)
alertmanager-stack-watch-logs: ## Watch logs of the alertmanager stack
	$(MAKE) stack-watch-logs STACK_NAME=$(ALERTMANAGER_STACK_NAME)
alertmanager-debug: ## Debug alertmanager swarm stack
	@echo "--- docker stack services ($(ALERTMANAGER_STACK_NAME))"
	@$(DOCKER) stack services $(ALERTMANAGER_STACK_NAME) 2>/dev/null || echo "(stack missing or swarm unavailable)"
	@echo
	@echo "--- docker stack ps --no-trunc ($(ALERTMANAGER_STACK_NAME))"
	@$(DOCKER) stack ps $(ALERTMANAGER_STACK_NAME) --no-trunc
alertmanager-debug-logs: ## Tail recent logs for each alertmanager service
	@for s in $(ALERTMANAGER_SERVICES_SHORT); do \
		echo "==================== $(ALERTMANAGER_STACK_NAME)_$$s ===================="; \
		$(DOCKER) service logs "$(ALERTMANAGER_STACK_NAME)_$$s" --tail 50 --timestamps 2>&1 || echo "(no logs or service missing)"; \
		echo; \
	done
alertmanager-compose-upgrade: ## Upgrade the alertmanager compose project
	$(MAKE) docker-project-upgrade PROJECT_NAME=$(ALERTMANAGER_STACK_NAME)
alertmanager-compose-up: .alertmanager-setup ## Deploy alertmanager (compose)
	$(MAKE) docker-project-up PROJECT_NAME=$(ALERTMANAGER_STACK_NAME)
alertmanager-compose-down: ## Remove alertmanager (compose)
	$(MAKE) docker-project-down PROJECT_NAME=$(ALERTMANAGER_STACK_NAME)
alertmanager-compose-restart: ## Restart alertmanager (compose)
	$(MAKE) docker-project-restart PROJECT_NAME=$(ALERTMANAGER_STACK_NAME)
alertmanager-compose-recreate: alertmanager-compose-down alertmanager-compose-up ## Recreate alertmanager (compose)
alertmanager-compose-logs: ## Show alertmanager compose logs
	$(MAKE) docker-project-logs PROJECT_NAME=$(ALERTMANAGER_STACK_NAME)
alertmanager-compose-watch-logs: ## Watch alertmanager compose logs
	$(MAKE) docker-project-watch PROJECT_NAME=$(ALERTMANAGER_STACK_NAME)
