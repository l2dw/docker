## —— 🐝 hyperdx commands ———————————————————————————————————
HYPERDX_STACK_NAME := hyperdx
HYPERDX_SERVICES_SHORT := hyperdx hyperdx-mongo hyperdx-clickhouse hyperdx-otel-collector
HYPERDX_ENV := $(HYPERDX_STACK_NAME)/.env
HYPERDX_ENV_EXAMPLE := $(HYPERDX_STACK_NAME)/.env.example
HYPERDX_SECRET_VARS := HYPERDX_SESSION_SECRET HYPERDX_TOKEN_ENCRYPTION_KEY HYPERDX_CLICKHOUSE_PASSWORD

hyperdx-pull-images: ## Pull images for the hyperdx stack
	$(MAKE) docker-pull-images PROJECT_NAME=$(HYPERDX_STACK_NAME)
hyperdx-setup: ## Ensure hyperdx/.env, generate missing secrets (never printed), sync DEFAULT_NETWORK_EXTERNAL, warn on placeholder domains
	@set -e; \
	envf='$(HYPERDX_ENV)'; \
	exf='$(HYPERDX_ENV_EXAMPLE)'; \
	root='$(ENV_FILE)'; \
	if [ ! -f "$$exf" ]; then echo "Error: missing $$exf" >&2; exit 1; fi; \
	if [ ! -f "$$envf" ]; then cp "$$exf" "$$envf"; chmod 600 "$$envf"; echo "Created $$envf from .env.example"; fi; \
	upsert() { \
		_f=$$1; _k=$$2; _v=$$3; \
		if [ ! -f "$$_f" ]; then printf '%s=%s\n' "$$_k" "$$_v" > "$$_f"; return; fi; \
		tmp=$$(mktemp); \
		awk -v k="$$_k" -v v="$$_v" 'BEGIN{done=0} index($$0,k"=")==1 {print k"="v; done=1; next} {print} END{if(!done) print k"="v}' "$$_f" > "$$tmp" && cat "$$tmp" > "$$_f" && rm -f "$$tmp"; \
	}; \
	file_get() { \
		_f=$$1; _k=$$2; \
		[ -f "$$_f" ] || return 0; \
		sed -n "s/^$${_k}=//p" "$$_f" | head -n 1; \
	}; \
	for k in $(HYPERDX_SECRET_VARS); do \
		v=$$(file_get "$$envf" "$$k"); \
		[ -n "$$v" ] || v=$$(file_get "$$root" "$$k"); \
		if [ -z "$$v" ]; then \
			if ! command -v openssl >/dev/null 2>&1; then \
				echo "Error: $$k is empty and openssl is not available." >&2; exit 1; \
			fi; \
			v=$$(openssl rand -hex 32); \
			upsert "$$envf" "$$k" "$$v"; \
			if [ -n "$$root" ] && [ -f "$$root" ]; then upsert "$$root" "$$k" "$$v"; fi; \
			echo "Generated $$k -> $$envf (and $$root if present); value not printed."; \
		elif [ -z "$$(file_get "$$envf" "$$k")" ]; then \
			upsert "$$envf" "$$k" "$$v"; \
		fi; \
	done; \
	net=$$(file_get "$$envf" DEFAULT_NETWORK_NAME); \
	[ -n "$$net" ] || net=hyperdx-network; \
	if [ "$$net" = "dokploy-network" ]; then ext=true; else ext=false; fi; \
	upsert "$$envf" DEFAULT_NETWORK_EXTERNAL "$$ext"; \
	d=$$(file_get "$$envf" HYPERDX_DOMAIN); \
	case "$$d" in *example.com*) echo "Warning: HYPERDX_DOMAIN=$$d still a placeholder - set it in $$envf" >&2 ;; esac; \
	u=$$(file_get "$$envf" HYPERDX_APP_URL); \
	case "$$u" in *example.com*) echo "Warning: HYPERDX_APP_URL=$$u still a placeholder - set it in $$envf" >&2 ;; esac; \
	echo "hyperdx env OK ($$envf)."
.hyperdx-setup: hyperdx-setup
hyperdx-stack-up: .hyperdx-setup ## Deploy the hyperdx stack
	$(MAKE) stack-deploy STACK_NAME=$(HYPERDX_STACK_NAME)
hyperdx-stack-down: ## Remove the hyperdx stack
	$(MAKE) stack-rm STACK_NAME=$(HYPERDX_STACK_NAME)
hyperdx-stack-recreate: hyperdx-stack-down hyperdx-stack-up ## Recreate the hyperdx stack
hyperdx-stack-upgrade: ## Upgrade hyperdx swarm images (pull + deploy)
	$(MAKE) docker-pull-images PROJECT_NAME=$(HYPERDX_STACK_NAME)
	$(MAKE) stack-deploy STACK_NAME=$(HYPERDX_STACK_NAME)
hyperdx-stack-logs: ## Show logs of the hyperdx stack
	$(MAKE) stack-logs STACK_NAME=$(HYPERDX_STACK_NAME)
hyperdx-debug: ## Debug hyperdx swarm stack
	@echo "--- docker stack services ($(HYPERDX_STACK_NAME))"
	@$(DOCKER) stack services $(HYPERDX_STACK_NAME) 2>/dev/null || echo "(stack missing or swarm unavailable)"
	@echo
	@echo "--- docker stack ps --no-trunc ($(HYPERDX_STACK_NAME))"
	@$(DOCKER) stack ps $(HYPERDX_STACK_NAME) --no-trunc
hyperdx-debug-logs: ## Tail recent logs for each hyperdx service
	@for s in $(HYPERDX_SERVICES_SHORT); do \
		echo "==================== $(HYPERDX_STACK_NAME)_$$s ===================="; \
		$(DOCKER) service logs "$(HYPERDX_STACK_NAME)_$$s" --tail 50 --timestamps 2>&1 || echo "(no logs or service missing)"; \
		echo; \
	done
hyperdx-compose-up: .hyperdx-setup ## Deploy the hyperdx stack (compose)
	$(MAKE) docker-project-up PROJECT_NAME=$(HYPERDX_STACK_NAME)
hyperdx-compose-down: ## Remove the hyperdx stack (compose)
	$(MAKE) docker-project-down PROJECT_NAME=$(HYPERDX_STACK_NAME)
hyperdx-compose-restart: ## Restart the hyperdx stack (compose)
	$(MAKE) docker-project-restart PROJECT_NAME=$(HYPERDX_STACK_NAME)
hyperdx-compose-recreate: hyperdx-compose-down hyperdx-compose-up ## Recreate the hyperdx stack (compose)
hyperdx-compose-logs: ## Show logs of the hyperdx stack (compose)
	$(MAKE) docker-project-logs PROJECT_NAME=$(HYPERDX_STACK_NAME)
hyperdx-compose-watch-logs: ## Watch logs of the hyperdx stack (compose)
	$(MAKE) docker-project-watch PROJECT_NAME=$(HYPERDX_STACK_NAME)
