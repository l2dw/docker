## —— 🐝 ClickHouse commands ———————————————————————————————————
CLICKHOUSE_STACK_NAME := clickhouse
CLICKHOUSE_SERVICES_SHORT := clickhouse
CLICKHOUSE_ENV := $(CLICKHOUSE_STACK_NAME)/.env
CLICKHOUSE_ENV_EXAMPLE := $(CLICKHOUSE_STACK_NAME)/.env.example
CLICKHOUSE_SECRET_VARS := CLICKHOUSE_PASSWORD

clickhouse-pull-images: ## Pull images for the clickhouse stack
	$(MAKE) docker-pull-images PROJECT_NAME=$(CLICKHOUSE_STACK_NAME)
clickhouse-setup: ## Ensure clickhouse/.env, generate CLICKHOUSE_PASSWORD (CSPRNG, never printed), sync DEFAULT_NETWORK_EXTERNAL
	@set -e; \
	envf='$(CLICKHOUSE_ENV)'; \
	exf='$(CLICKHOUSE_ENV_EXAMPLE)'; \
	if [ ! -f "$$exf" ]; then echo "Error: missing $$exf" >&2; exit 1; fi; \
	if [ ! -f "$$envf" ]; then cp "$$exf" "$$envf"; chmod 600 "$$envf"; echo "Created $$envf from .env.example"; fi; \
	upsert() { \
		_f=$$1; _k=$$2; _v=$$3; \
		tmp=$$(mktemp); \
		awk -v k="$$_k" -v v="$$_v" 'BEGIN{done=0} index($$0,k"=")==1 {print k"="v; done=1; next} {print} END{if(!done) print k"="v}' "$$_f" > "$$tmp" && mv "$$tmp" "$$_f"; \
		chmod 600 "$$_f"; \
	}; \
	file_get() { \
		[ -f "$$1" ] || return 0; \
		sed -n "s/^$$2=//p" "$$1" | head -n 1; \
	}; \
	for k in $(CLICKHOUSE_SECRET_VARS); do \
		v=$$(file_get "$$envf" "$$k"); \
		if [ -z "$$v" ]; then \
			upsert "$$envf" "$$k" "$$(openssl rand -hex 32)"; \
			echo "Generated $$k → $$envf (value not printed)."; \
		fi; \
	done; \
	net=$$(file_get "$$envf" DEFAULT_NETWORK_NAME); \
	[ -n "$$net" ] || net='clickhouse-network'; \
	if [ "$$net" = "dokploy-network" ]; then ext=true; else ext=false; fi; \
	upsert "$$envf" DEFAULT_NETWORK_EXTERNAL "$$ext"; \
	dom=$$(file_get "$$envf" CLICKHOUSE_DOMAIN); \
	case "$$dom" in ""|*example.com*) echo "Warning: CLICKHOUSE_DOMAIN is a placeholder ($$dom) — set a real host in $$envf before enabling Traefik." >&2 ;; esac; \
	echo "ClickHouse env OK ($$envf)."
.clickhouse-setup: clickhouse-setup
clickhouse-stack-up: .clickhouse-setup ## Deploy the clickhouse stack
	$(MAKE) stack-deploy STACK_NAME=$(CLICKHOUSE_STACK_NAME)
clickhouse-stack-down: ## Remove the clickhouse stack
	$(MAKE) stack-rm STACK_NAME=$(CLICKHOUSE_STACK_NAME)
clickhouse-stack-recreate: clickhouse-stack-down clickhouse-stack-up ## Recreate the clickhouse stack
clickhouse-stack-upgrade: ## Upgrade clickhouse swarm images (pull + deploy)
	$(MAKE) docker-pull-images PROJECT_NAME=$(CLICKHOUSE_STACK_NAME)
	$(MAKE) stack-deploy STACK_NAME=$(CLICKHOUSE_STACK_NAME)
clickhouse-stack-logs: ## Show logs of the clickhouse stack
	$(MAKE) stack-logs STACK_NAME=$(CLICKHOUSE_STACK_NAME)
clickhouse-stack-watch-logs: ## Watch logs of the clickhouse stack
	$(MAKE) stack-watch-logs STACK_NAME=$(CLICKHOUSE_STACK_NAME)
clickhouse-debug: ## Debug clickhouse swarm stack: services, tasks, inspect
	@echo "--- docker stack services ($(CLICKHOUSE_STACK_NAME))"
	@$(DOCKER) stack services $(CLICKHOUSE_STACK_NAME) 2>/dev/null || echo "(stack missing or swarm unavailable)"
	@echo
	@echo "--- docker service ls (${CLICKHOUSE_STACK_NAME}_*) ---"
	@$(DOCKER) service ls --filter label=com.docker.stack.namespace=$(CLICKHOUSE_STACK_NAME) 2>/dev/null \
		|| $(DOCKER) service ls | grep '$(CLICKHOUSE_STACK_NAME)_' \
		|| echo "(could not filter services)"
	@echo
	@echo "--- docker stack ps --no-trunc ($(CLICKHOUSE_STACK_NAME))"
	@$(DOCKER) stack ps $(CLICKHOUSE_STACK_NAME) --no-trunc
	@echo
	@echo "--- clickhouse service inspect ---"
	@$(DOCKER) service inspect $(CLICKHOUSE_STACK_NAME)_clickhouse --pretty 2>/dev/null || echo "(no clickhouse service or inspect failed)"
clickhouse-debug-logs: ## Tail recent logs for each clickhouse service
	@for s in $(CLICKHOUSE_SERVICES_SHORT); do \
		echo "==================== $(CLICKHOUSE_STACK_NAME)_$$s ===================="; \
		$(DOCKER) service logs "$(CLICKHOUSE_STACK_NAME)_$$s" --tail 50 --timestamps 2>&1 || echo "(no logs or service missing)"; \
		echo; \
	done
clickhouse-compose-upgrade: ## Upgrade the clickhouse compose project
	$(MAKE) docker-project-upgrade PROJECT_NAME=$(CLICKHOUSE_STACK_NAME)
clickhouse-compose-up: .clickhouse-setup ## Deploy the clickhouse stack (compose)
	$(MAKE) docker-project-up PROJECT_NAME=$(CLICKHOUSE_STACK_NAME)
clickhouse-compose-down: ## Remove the clickhouse stack (compose)
	$(MAKE) docker-project-down PROJECT_NAME=$(CLICKHOUSE_STACK_NAME)
clickhouse-compose-restart: ## Restart the clickhouse stack (compose)
	$(MAKE) docker-project-restart PROJECT_NAME=$(CLICKHOUSE_STACK_NAME)
clickhouse-compose-recreate: clickhouse-compose-down clickhouse-compose-up ## Recreate the clickhouse stack
clickhouse-compose-logs: ## Show logs of the clickhouse stack (compose)
	$(MAKE) docker-project-logs PROJECT_NAME=$(CLICKHOUSE_STACK_NAME)
clickhouse-compose-watch-logs: ## Watch logs of the clickhouse stack (compose)
	$(MAKE) docker-project-watch PROJECT_NAME=$(CLICKHOUSE_STACK_NAME)
