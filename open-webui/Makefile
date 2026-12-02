## —— 🐝 open-webui commands ———————————————————————————————————
OPEN_WEBUI_STACK_NAME := open-webui
OPEN_WEBUI_SERVICES_SHORT := open-webui
OPEN_WEBUI_ENV := $(OPEN_WEBUI_STACK_NAME)/.env
OPEN_WEBUI_ENV_EXAMPLE := $(OPEN_WEBUI_STACK_NAME)/.env.example
OPEN_WEBUI_SECRET_VARS := OPEN_WEBUI_SECRET_KEY
# Env file written by setup: always <project>/.env (override only with an explicit OPEN_WEBUI_ENV=...).
# The root ENV_FILE (default $(INFRA_DIR)/.env) is intentionally NOT read or written here.

open-webui-pull-images: ## Pull images for the open-webui stack
	$(MAKE) docker-pull-images PROJECT_NAME=$(OPEN_WEBUI_STACK_NAME)
open-webui-setup: ## Ensure open-webui/.env, generate missing OPEN_WEBUI_SECRET_KEY (CSPRNG, never printed), sync DEFAULT_NETWORK_EXTERNAL, warn on placeholder domains (never touches the root ENV_FILE)
	@set -e; \
	envf='$(OPEN_WEBUI_ENV)'; \
	exf='$(OPEN_WEBUI_ENV_EXAMPLE)'; \
	if [ ! -f "$$exf" ]; then echo "Error: missing $$exf" >&2; exit 1; fi; \
	if [ ! -f "$$envf" ]; then cp "$$exf" "$$envf"; chmod 600 "$$envf"; echo "Created $$envf from .env.example"; fi; \
	upsert() { \
		_f=$$1; _k=$$2; _v=$$3; \
		if [ ! -f "$$_f" ]; then ( umask 077; printf '%s=%s\n' "$$_k" "$$_v" > "$$_f" ); return; fi; \
		tmp=$$(mktemp); \
		awk -v k="$$_k" -v v="$$_v" 'BEGIN{done=0} index($$0,k"=")==1 {print k"="v; done=1; next} {print} END{if(!done) print k"="v}' "$$_f" > "$$tmp" && cat "$$tmp" > "$$_f" && rm -f "$$tmp"; chmod 600 "$$_f"; \
	}; \
	file_get() { \
		_f=$$1; _k=$$2; \
		[ -f "$$_f" ] || return 0; \
		sed -n "s/^$${_k}=//p" "$$_f" | head -n 1; \
	}; \
	for k in $(OPEN_WEBUI_SECRET_VARS); do \
		v=$$(file_get "$$envf" "$$k"); \
		if [ -z "$$v" ]; then \
			if command -v openssl >/dev/null 2>&1; then v=$$(openssl rand -hex 32); \
			elif [ -r /dev/urandom ]; then v=$$(head -c 32 /dev/urandom | od -An -tx1 | tr -d ' \n'); \
			else echo "Error: $$k is empty and no CSPRNG (openssl, /dev/urandom) is available." >&2; exit 1; fi; \
			upsert "$$envf" "$$k" "$$v"; \
			echo "Generated $$k -> $$envf; value not printed."; \
		fi; \
	done; \
	net=$$(file_get "$$envf" DEFAULT_NETWORK_NAME); \
	[ -n "$$net" ] || net=open-webui-network; \
	if [ "$$net" = "dokploy-network" ]; then ext=true; else ext=false; fi; \
	upsert "$$envf" DEFAULT_NETWORK_EXTERNAL "$$ext"; \
	upsert "$$envf" DEFAULT_NETWORK_NAME "$$net"; \
	d=$$(file_get "$$envf" OPEN_WEBUI_DOMAIN); \
	case "$$d" in *example.com*) echo "Warning: OPEN_WEBUI_DOMAIN=$$d still a placeholder - set it in $$envf" >&2 ;; esac; \
	echo "open-webui env OK ($$envf)."
.open-webui-setup: open-webui-setup
open-webui-stack-up: .open-webui-setup ## Deploy the open-webui stack
	$(MAKE) stack-deploy STACK_NAME=$(OPEN_WEBUI_STACK_NAME)
open-webui-stack-down: ## Remove the open-webui stack
	$(MAKE) stack-rm STACK_NAME=$(OPEN_WEBUI_STACK_NAME)
open-webui-stack-recreate: open-webui-stack-down open-webui-stack-up ## Recreate the open-webui stack
open-webui-stack-upgrade: ## Upgrade open-webui swarm images (pull + deploy)
	$(MAKE) docker-pull-images PROJECT_NAME=$(OPEN_WEBUI_STACK_NAME)
	$(MAKE) stack-deploy STACK_NAME=$(OPEN_WEBUI_STACK_NAME)
open-webui-stack-logs: ## Show logs of the open-webui stack
	$(MAKE) stack-logs STACK_NAME=$(OPEN_WEBUI_STACK_NAME)
open-webui-debug: ## Debug open-webui swarm stack
	@echo "--- docker stack services ($(OPEN_WEBUI_STACK_NAME))"
	@$(DOCKER) stack services $(OPEN_WEBUI_STACK_NAME) 2>/dev/null || echo "(stack missing or swarm unavailable)"
	@echo
	@echo "--- docker stack ps --no-trunc ($(OPEN_WEBUI_STACK_NAME))"
	@$(DOCKER) stack ps $(OPEN_WEBUI_STACK_NAME) --no-trunc
open-webui-debug-logs: ## Tail recent logs for each open-webui service
	@for s in $(OPEN_WEBUI_SERVICES_SHORT); do \
		echo "==================== $(OPEN_WEBUI_STACK_NAME)_$$s ===================="; \
		$(DOCKER) service logs "$(OPEN_WEBUI_STACK_NAME)_$$s" --tail 50 --timestamps 2>&1 || echo "(no logs or service missing)"; \
		echo; \
	done
open-webui-compose-up: .open-webui-setup ## Deploy the open-webui stack (compose)
	$(MAKE) docker-project-up PROJECT_NAME=$(OPEN_WEBUI_STACK_NAME)
open-webui-compose-down: ## Remove the open-webui stack (compose)
	$(MAKE) docker-project-down PROJECT_NAME=$(OPEN_WEBUI_STACK_NAME)
open-webui-compose-restart: ## Restart the open-webui stack (compose)
	$(MAKE) docker-project-restart PROJECT_NAME=$(OPEN_WEBUI_STACK_NAME)
open-webui-compose-recreate: open-webui-compose-down open-webui-compose-up ## Recreate the open-webui stack (compose)
open-webui-compose-logs: ## Show logs of the open-webui stack (compose)
	$(MAKE) docker-project-logs PROJECT_NAME=$(OPEN_WEBUI_STACK_NAME)
open-webui-compose-watch-logs: ## Watch logs of the open-webui stack (compose)
	$(MAKE) docker-project-watch PROJECT_NAME=$(OPEN_WEBUI_STACK_NAME)
