## —— 🐝 oneuptime commands ———————————————————————————————————
ONEUPTIME_STACK_NAME := oneuptime
ONEUPTIME_SERVICES_SHORT := oneuptime oneuptime-ingress oneuptime-probe oneuptime-db oneuptime-valkey oneuptime-clickhouse
ONEUPTIME_ENV := $(ONEUPTIME_STACK_NAME)/.env
ONEUPTIME_ENV_EXAMPLE := $(ONEUPTIME_STACK_NAME)/.env.example
ONEUPTIME_SECRET_VARS := ONEUPTIME_SECRET ONEUPTIME_ENCRYPTION_SECRET ONEUPTIME_REGISTER_PROBE_KEY ONEUPTIME_PROBE_KEY ONEUPTIME_DB_PASSWORD ONEUPTIME_VALKEY_PASSWORD ONEUPTIME_CLICKHOUSE_PASSWORD

oneuptime-pull-images: ## Pull images for the oneuptime stack
	$(MAKE) docker-pull-images PROJECT_NAME=$(ONEUPTIME_STACK_NAME)
oneuptime-setup: ## Ensure oneuptime/.env, generate missing secrets (never printed), sync DEFAULT_NETWORK_EXTERNAL, warn on placeholder domains
	@set -e; \
	envf='$(ONEUPTIME_ENV)'; \
	exf='$(ONEUPTIME_ENV_EXAMPLE)'; \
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
	for k in $(ONEUPTIME_SECRET_VARS); do \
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
	[ -n "$$net" ] || net=oneuptime-network; \
	if [ "$$net" = "dokploy-network" ]; then ext=true; else ext=false; fi; \
	upsert "$$envf" DEFAULT_NETWORK_EXTERNAL "$$ext"; \
	d=$$(file_get "$$envf" ONEUPTIME_DOMAIN); \
	case "$$d" in *example.com*) echo "Warning: ONEUPTIME_DOMAIN=$$d still a placeholder - set it in $$envf" >&2 ;; esac; \
	echo "oneuptime env OK ($$envf)."
.oneuptime-setup: oneuptime-setup
oneuptime-stack-up: .oneuptime-setup ## Deploy the oneuptime stack
	$(MAKE) stack-deploy STACK_NAME=$(ONEUPTIME_STACK_NAME)
oneuptime-stack-down: ## Remove the oneuptime stack
	$(MAKE) stack-rm STACK_NAME=$(ONEUPTIME_STACK_NAME)
oneuptime-stack-recreate: oneuptime-stack-down oneuptime-stack-up ## Recreate the oneuptime stack
oneuptime-stack-upgrade: ## Upgrade oneuptime swarm images (pull + deploy)
	$(MAKE) docker-pull-images PROJECT_NAME=$(ONEUPTIME_STACK_NAME)
	$(MAKE) stack-deploy STACK_NAME=$(ONEUPTIME_STACK_NAME)
oneuptime-stack-logs: ## Show logs of the oneuptime stack
	$(MAKE) stack-logs STACK_NAME=$(ONEUPTIME_STACK_NAME)
oneuptime-debug: ## Debug oneuptime swarm stack
	@echo "--- docker stack services ($(ONEUPTIME_STACK_NAME))"
	@$(DOCKER) stack services $(ONEUPTIME_STACK_NAME) 2>/dev/null || echo "(stack missing or swarm unavailable)"
	@echo
	@echo "--- docker stack ps --no-trunc ($(ONEUPTIME_STACK_NAME))"
	@$(DOCKER) stack ps $(ONEUPTIME_STACK_NAME) --no-trunc
oneuptime-debug-logs: ## Tail recent logs for each oneuptime service
	@for s in $(ONEUPTIME_SERVICES_SHORT); do \
		echo "==================== $(ONEUPTIME_STACK_NAME)_$$s ===================="; \
		$(DOCKER) service logs "$(ONEUPTIME_STACK_NAME)_$$s" --tail 50 --timestamps 2>&1 || echo "(no logs or service missing)"; \
		echo; \
	done
oneuptime-compose-up: .oneuptime-setup ## Deploy the oneuptime stack (compose)
	$(MAKE) docker-project-up PROJECT_NAME=$(ONEUPTIME_STACK_NAME)
oneuptime-compose-down: ## Remove the oneuptime stack (compose)
	$(MAKE) docker-project-down PROJECT_NAME=$(ONEUPTIME_STACK_NAME)
oneuptime-compose-restart: ## Restart the oneuptime stack (compose)
	$(MAKE) docker-project-restart PROJECT_NAME=$(ONEUPTIME_STACK_NAME)
oneuptime-compose-recreate: oneuptime-compose-down oneuptime-compose-up ## Recreate the oneuptime stack (compose)
oneuptime-compose-logs: ## Show logs of the oneuptime stack (compose)
	$(MAKE) docker-project-logs PROJECT_NAME=$(ONEUPTIME_STACK_NAME)
oneuptime-compose-watch-logs: ## Watch logs of the oneuptime stack (compose)
	$(MAKE) docker-project-watch PROJECT_NAME=$(ONEUPTIME_STACK_NAME)
