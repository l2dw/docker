## —— 🐝 n8n commands ———————————————————————————————————
N8N_STACK_NAME := n8n
N8N_SERVICES_SHORT := n8n n8n-db
N8N_ENV := $(N8N_STACK_NAME)/.env
N8N_ENV_EXAMPLE := $(N8N_STACK_NAME)/.env.example
N8N_SECRET_VARS := N8N_ENCRYPTION_KEY N8N_DB_PASSWORD

n8n-pull-images: ## Pull images for the n8n stack
	$(MAKE) docker-pull-images PROJECT_NAME=$(N8N_STACK_NAME)
n8n-setup: ## Ensure n8n/.env, generate missing secrets (never printed), sync DEFAULT_NETWORK_EXTERNAL, warn on placeholder domains
	@set -e; \
	envf='$(N8N_ENV)'; \
	exf='$(N8N_ENV_EXAMPLE)'; \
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
	for k in $(N8N_SECRET_VARS); do \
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
	[ -n "$$net" ] || net=n8n-network; \
	if [ "$$net" = "dokploy-network" ]; then ext=true; else ext=false; fi; \
	upsert "$$envf" DEFAULT_NETWORK_EXTERNAL "$$ext"; \
	d=$$(file_get "$$envf" N8N_DOMAIN); \
	case "$$d" in *example.com*) echo "Warning: N8N_DOMAIN=$$d still a placeholder - set it in $$envf" >&2 ;; esac; \
	echo "n8n env OK ($$envf)."
.n8n-setup: n8n-setup
n8n-stack-up: .n8n-setup ## Deploy the n8n stack
	$(MAKE) stack-deploy STACK_NAME=$(N8N_STACK_NAME)
n8n-stack-down: ## Remove the n8n stack
	$(MAKE) stack-rm STACK_NAME=$(N8N_STACK_NAME)
n8n-stack-recreate: n8n-stack-down n8n-stack-up ## Recreate the n8n stack
n8n-stack-upgrade: ## Upgrade n8n swarm images (pull + deploy)
	$(MAKE) docker-pull-images PROJECT_NAME=$(N8N_STACK_NAME)
	$(MAKE) stack-deploy STACK_NAME=$(N8N_STACK_NAME)
n8n-stack-logs: ## Show logs of the n8n stack
	$(MAKE) stack-logs STACK_NAME=$(N8N_STACK_NAME)
n8n-debug: ## Debug n8n swarm stack
	@echo "--- docker stack services ($(N8N_STACK_NAME))"
	@$(DOCKER) stack services $(N8N_STACK_NAME) 2>/dev/null || echo "(stack missing or swarm unavailable)"
	@echo
	@echo "--- docker stack ps --no-trunc ($(N8N_STACK_NAME))"
	@$(DOCKER) stack ps $(N8N_STACK_NAME) --no-trunc
n8n-debug-logs: ## Tail recent logs for each n8n service
	@for s in $(N8N_SERVICES_SHORT); do \
		echo "==================== $(N8N_STACK_NAME)_$$s ===================="; \
		$(DOCKER) service logs "$(N8N_STACK_NAME)_$$s" --tail 50 --timestamps 2>&1 || echo "(no logs or service missing)"; \
		echo; \
	done
n8n-compose-up: .n8n-setup ## Deploy the n8n stack (compose)
	$(MAKE) docker-project-up PROJECT_NAME=$(N8N_STACK_NAME)
n8n-compose-down: ## Remove the n8n stack (compose)
	$(MAKE) docker-project-down PROJECT_NAME=$(N8N_STACK_NAME)
n8n-compose-restart: ## Restart the n8n stack (compose)
	$(MAKE) docker-project-restart PROJECT_NAME=$(N8N_STACK_NAME)
n8n-compose-recreate: n8n-compose-down n8n-compose-up ## Recreate the n8n stack (compose)
n8n-compose-logs: ## Show logs of the n8n stack (compose)
	$(MAKE) docker-project-logs PROJECT_NAME=$(N8N_STACK_NAME)
n8n-compose-watch-logs: ## Watch logs of the n8n stack (compose)
	$(MAKE) docker-project-watch PROJECT_NAME=$(N8N_STACK_NAME)
