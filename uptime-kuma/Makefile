## —— 🐝 Uptime Kuma commands ———————————————————————————————————
UPTIME_KUMA_STACK_NAME := uptime-kuma
UPTIME_KUMA_SERVICES_SHORT := uptime-kuma
UPTIME_KUMA_ENV := $(UPTIME_KUMA_STACK_NAME)/.env
UPTIME_KUMA_ENV_EXAMPLE := $(UPTIME_KUMA_STACK_NAME)/.env.example
NETWORK_DRIVER ?= overlay

uptime-kuma-pull-images: ## Pull images for the uptime-kuma stack
	$(MAKE) docker-pull-images PROJECT_NAME=$(UPTIME_KUMA_STACK_NAME)
uptime-kuma-setup: ## Ensure uptime-kuma/.env, sync DEFAULT_NETWORK_EXTERNAL (true only for dokploy-network); no secrets needed
	@set -e; \
	envf='$(UPTIME_KUMA_ENV)'; \
	exf='$(UPTIME_KUMA_ENV_EXAMPLE)'; \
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
	[ -n "$$net" ] || net='uptime-kuma-network'; \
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
	echo "Uptime Kuma env OK ($$envf)."
.uptime-kuma-setup: uptime-kuma-setup
uptime-kuma-stack-up: .uptime-kuma-setup ## Deploy the uptime-kuma stack
	$(MAKE) stack-deploy STACK_NAME=$(UPTIME_KUMA_STACK_NAME)
uptime-kuma-stack-down: ## Remove the uptime-kuma stack
	$(MAKE) stack-rm STACK_NAME=$(UPTIME_KUMA_STACK_NAME)
uptime-kuma-stack-recreate: uptime-kuma-stack-down uptime-kuma-stack-up ## Recreate the uptime-kuma stack
uptime-kuma-stack-upgrade: ## Upgrade uptime-kuma swarm images (pull + deploy)
	$(MAKE) docker-pull-images PROJECT_NAME=$(UPTIME_KUMA_STACK_NAME)
	$(MAKE) stack-deploy STACK_NAME=$(UPTIME_KUMA_STACK_NAME)
uptime-kuma-stack-logs: ## Show logs of the uptime-kuma stack
	$(MAKE) stack-logs STACK_NAME=$(UPTIME_KUMA_STACK_NAME)
uptime-kuma-stack-watch-logs: ## Watch logs of the uptime-kuma stack
	$(MAKE) stack-watch-logs STACK_NAME=$(UPTIME_KUMA_STACK_NAME)
uptime-kuma-debug: ## Debug uptime-kuma swarm stack
	@echo "--- docker stack services ($(UPTIME_KUMA_STACK_NAME))"
	@$(DOCKER) stack services $(UPTIME_KUMA_STACK_NAME) 2>/dev/null || echo "(stack missing or swarm unavailable)"
	@echo
	@echo "--- docker stack ps --no-trunc ($(UPTIME_KUMA_STACK_NAME))"
	@$(DOCKER) stack ps $(UPTIME_KUMA_STACK_NAME) --no-trunc
uptime-kuma-debug-logs: ## Tail recent logs for each uptime-kuma service
	@for s in $(UPTIME_KUMA_SERVICES_SHORT); do \
		echo "==================== $(UPTIME_KUMA_STACK_NAME)_$$s ===================="; \
		$(DOCKER) service logs "$(UPTIME_KUMA_STACK_NAME)_$$s" --tail 50 --timestamps 2>&1 || echo "(no logs or service missing)"; \
		echo; \
	done
uptime-kuma-compose-upgrade: ## Upgrade the uptime-kuma compose project
	$(MAKE) docker-project-upgrade PROJECT_NAME=$(UPTIME_KUMA_STACK_NAME)
uptime-kuma-compose-up: .uptime-kuma-setup ## Deploy uptime-kuma (compose)
	$(MAKE) docker-project-up PROJECT_NAME=$(UPTIME_KUMA_STACK_NAME)
uptime-kuma-compose-down: ## Remove uptime-kuma (compose)
	$(MAKE) docker-project-down PROJECT_NAME=$(UPTIME_KUMA_STACK_NAME)
uptime-kuma-compose-restart: ## Restart uptime-kuma (compose)
	$(MAKE) docker-project-restart PROJECT_NAME=$(UPTIME_KUMA_STACK_NAME)
uptime-kuma-compose-recreate: uptime-kuma-compose-down uptime-kuma-compose-up ## Recreate uptime-kuma (compose)
uptime-kuma-compose-logs: ## Show uptime-kuma compose logs
	$(MAKE) docker-project-logs PROJECT_NAME=$(UPTIME_KUMA_STACK_NAME)
uptime-kuma-compose-watch-logs: ## Watch uptime-kuma compose logs
	$(MAKE) docker-project-watch PROJECT_NAME=$(UPTIME_KUMA_STACK_NAME)
