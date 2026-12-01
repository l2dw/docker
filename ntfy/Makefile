## —— 🐝 ntfy commands ———————————————————————————————————
NTFY_STACK_NAME := ntfy
NTFY_SERVICES_SHORT := ntfy
NTFY_ENV := $(NTFY_STACK_NAME)/.env
NTFY_ENV_EXAMPLE := $(NTFY_STACK_NAME)/.env.example
NTFY_SECRET_VARS :=
NTFY_NOTIFY_VARS := NTFY_DOMAIN NTFY_BASE_URL
NETWORK_DRIVER ?= overlay

ntfy-pull-images: ## Pull images for the ntfy stack
	$(MAKE) docker-pull-images PROJECT_NAME=$(NTFY_STACK_NAME)
ntfy-setup: ## Ensure ntfy/.env, create the stack network, sync DEFAULT_NETWORK_EXTERNAL (true only for dokploy-network)
	@set -e; \
	envf='$(NTFY_ENV)'; \
	exf='$(NTFY_ENV_EXAMPLE)'; \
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
	[ -n "$$net" ] || net='ntfy-network'; \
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
	for k in $(NTFY_NOTIFY_VARS); do \
		v=$$(get "$$k"); \
		case "$$v" in \
			*example.com*) echo "Warning: $$k=$$v still uses example.com — set the real value in $$envf" >&2 ;; \
		esac; \
	done; \
	if [ "$$(get NTFY_AUTH_DEFAULT_ACCESS)" != deny-all ]; then \
		echo "Warning: NTFY_AUTH_DEFAULT_ACCESS is not deny-all — topics are open to anonymous users." >&2; \
	fi; \
	echo "ntfy env OK ($$envf) — ntfy has no generated secrets."
.ntfy-setup: ntfy-setup
ntfy-stack-up: .ntfy-setup ## Deploy the ntfy stack
	$(MAKE) stack-deploy STACK_NAME=$(NTFY_STACK_NAME)
ntfy-stack-down: ## Remove the ntfy stack
	$(MAKE) stack-rm STACK_NAME=$(NTFY_STACK_NAME)
ntfy-stack-recreate: ntfy-stack-down ntfy-stack-up ## Recreate the ntfy stack
ntfy-stack-upgrade: ## Upgrade ntfy swarm images (pull + deploy)
	$(MAKE) docker-pull-images PROJECT_NAME=$(NTFY_STACK_NAME)
	$(MAKE) stack-deploy STACK_NAME=$(NTFY_STACK_NAME)
ntfy-stack-logs: ## Show logs of the ntfy stack
	$(MAKE) stack-logs STACK_NAME=$(NTFY_STACK_NAME)
ntfy-stack-watch-logs: ## Watch logs of the ntfy stack
	$(MAKE) stack-watch-logs STACK_NAME=$(NTFY_STACK_NAME)
ntfy-debug: ## Debug ntfy swarm stack
	@echo "--- docker stack services ($(NTFY_STACK_NAME))"
	@$(DOCKER) stack services $(NTFY_STACK_NAME) 2>/dev/null || echo "(stack missing or swarm unavailable)"
	@echo
	@echo "--- docker stack ps --no-trunc ($(NTFY_STACK_NAME))"
	@$(DOCKER) stack ps $(NTFY_STACK_NAME) --no-trunc
ntfy-debug-logs: ## Tail recent logs for each ntfy service
	@for s in $(NTFY_SERVICES_SHORT); do \
		echo "==================== $(NTFY_STACK_NAME)_$$s ===================="; \
		$(DOCKER) service logs "$(NTFY_STACK_NAME)_$$s" --tail 50 --timestamps 2>&1 || echo "(no logs or service missing)"; \
		echo; \
	done
ntfy-compose-upgrade: ## Upgrade the ntfy compose project
	$(MAKE) docker-project-upgrade PROJECT_NAME=$(NTFY_STACK_NAME)
ntfy-compose-up: .ntfy-setup ## Deploy ntfy (compose)
	$(MAKE) docker-project-up PROJECT_NAME=$(NTFY_STACK_NAME)
ntfy-compose-down: ## Remove ntfy (compose)
	$(MAKE) docker-project-down PROJECT_NAME=$(NTFY_STACK_NAME)
ntfy-compose-restart: ## Restart ntfy (compose)
	$(MAKE) docker-project-restart PROJECT_NAME=$(NTFY_STACK_NAME)
ntfy-compose-recreate: ntfy-compose-down ntfy-compose-up ## Recreate ntfy (compose)
ntfy-compose-logs: ## Show ntfy compose logs
	$(MAKE) docker-project-logs PROJECT_NAME=$(NTFY_STACK_NAME)
ntfy-compose-watch-logs: ## Watch ntfy compose logs
	$(MAKE) docker-project-watch PROJECT_NAME=$(NTFY_STACK_NAME)
