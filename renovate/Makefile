## —— 🐝 Renovate commands ———————————————————————————————————
RENOVATE_STACK_NAME := renovate
RENOVATE_SERVICES_SHORT := renovate
RENOVATE_ENV := $(RENOVATE_STACK_NAME)/.env
RENOVATE_ENV_EXAMPLE := $(RENOVATE_STACK_NAME)/.env.example

renovate-pull-images: ## Pull images for the renovate stack
	$(MAKE) docker-pull-images PROJECT_NAME=$(RENOVATE_STACK_NAME)
renovate-setup: ## Ensure renovate/.env, sync DEFAULT_NETWORK_EXTERNAL, warn on empty token / placeholder endpoint (no secret generated)
	@set -e; \
	envf='$(RENOVATE_ENV)'; \
	exf='$(RENOVATE_ENV_EXAMPLE)'; \
	if [ ! -f "$$exf" ]; then echo "Error: missing $$exf" >&2; exit 1; fi; \
	if [ ! -f "$$envf" ]; then cp "$$exf" "$$envf"; chmod 600 "$$envf"; echo "Created $$envf from .env.example"; fi; \
	upsert() { \
		_f=$$1; _k=$$2; _v=$$3; \
		tmp=$$(mktemp); \
		awk -v k="$$_k" -v v="$$_v" 'BEGIN{done=0} index($$0,k"=")==1 {print k"="v; done=1; next} {print} END{if(!done) print k"="v}' "$$_f" > "$$tmp" && mv "$$tmp" "$$_f"; \
	}; \
	file_get() { \
		_f=$$1; _k=$$2; \
		[ -f "$$_f" ] || return 0; \
		sed -n "s/^$${_k}=//p" "$$_f" | head -n 1; \
	}; \
	net=$$(file_get "$$envf" DEFAULT_NETWORK_NAME); \
	[ -n "$$net" ] || net=renovate-network; \
	if [ "$$net" = "dokploy-network" ]; then ext=true; else ext=false; fi; \
	upsert "$$envf" DEFAULT_NETWORK_EXTERNAL "$$ext"; \
	tok=$$(file_get "$$envf" RENOVATE_TOKEN); \
	if [ -z "$$tok" ]; then \
		echo "Warning: RENOVATE_TOKEN is empty in $$envf - set the bot access token there (it is never generated)." >&2; \
	fi; \
	ep=$$(file_get "$$envf" RENOVATE_ENDPOINT); \
	case "$$ep" in \
		*example.com*) echo "Warning: RENOVATE_ENDPOINT still uses example.com - set the real API endpoint in $$envf" >&2 ;; \
	esac; \
	echo "Renovate env OK ($$envf)."
.renovate-setup: renovate-setup
renovate-stack-up: .renovate-setup ## Deploy (run once) the renovate stack
	$(MAKE) stack-deploy STACK_NAME=$(RENOVATE_STACK_NAME)
renovate-stack-down: ## Remove the renovate stack
	$(MAKE) stack-rm STACK_NAME=$(RENOVATE_STACK_NAME)
renovate-stack-recreate: renovate-stack-down renovate-stack-up ## Recreate the renovate stack (re-run the job)
renovate-stack-upgrade: ## Upgrade renovate swarm image (pull + deploy)
	$(MAKE) docker-pull-images PROJECT_NAME=$(RENOVATE_STACK_NAME)
	$(MAKE) stack-deploy STACK_NAME=$(RENOVATE_STACK_NAME)
renovate-stack-logs: ## Show logs of the renovate stack
	$(MAKE) stack-logs STACK_NAME=$(RENOVATE_STACK_NAME)
renovate-stack-watch-logs: ## Watch logs of the renovate stack
	$(MAKE) stack-watch-logs STACK_NAME=$(RENOVATE_STACK_NAME)
renovate-debug: ## Debug renovate swarm stack
	@echo "--- docker stack services ($(RENOVATE_STACK_NAME))"
	@$(DOCKER) stack services $(RENOVATE_STACK_NAME) 2>/dev/null || echo "(stack missing or swarm unavailable)"
	@echo
	@echo "--- docker stack ps --no-trunc ($(RENOVATE_STACK_NAME))"
	@$(DOCKER) stack ps $(RENOVATE_STACK_NAME) --no-trunc
renovate-debug-logs: ## Tail recent logs for each renovate service
	@for s in $(RENOVATE_SERVICES_SHORT); do \
		echo "==================== $(RENOVATE_STACK_NAME)_$$s ===================="; \
		$(DOCKER) service logs "$(RENOVATE_STACK_NAME)_$$s" --tail 50 --timestamps 2>&1 || echo "(no logs or service missing)"; \
		echo; \
	done
renovate-compose-upgrade: ## Upgrade the renovate compose project
	$(MAKE) docker-project-upgrade PROJECT_NAME=$(RENOVATE_STACK_NAME)
renovate-compose-up: .renovate-setup ## Run the renovate job once (compose)
	$(MAKE) docker-project-up PROJECT_NAME=$(RENOVATE_STACK_NAME)
renovate-compose-down: ## Remove renovate (compose)
	$(MAKE) docker-project-down PROJECT_NAME=$(RENOVATE_STACK_NAME)
renovate-compose-restart: ## Restart renovate (compose)
	$(MAKE) docker-project-restart PROJECT_NAME=$(RENOVATE_STACK_NAME)
renovate-compose-recreate: renovate-compose-down renovate-compose-up ## Recreate renovate (compose)
renovate-compose-logs: ## Show renovate compose logs
	$(MAKE) docker-project-logs PROJECT_NAME=$(RENOVATE_STACK_NAME)
renovate-compose-watch-logs: ## Watch renovate compose logs
	$(MAKE) docker-project-watch PROJECT_NAME=$(RENOVATE_STACK_NAME)
