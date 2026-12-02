## —— 🐝 openobserve commands ———————————————————————————————————
OPENOBSERVE_STACK_NAME := openobserve
OPENOBSERVE_SERVICES_SHORT := openobserve
OPENOBSERVE_ENV := $(OPENOBSERVE_STACK_NAME)/.env
OPENOBSERVE_ENV_EXAMPLE := $(OPENOBSERVE_STACK_NAME)/.env.example
OPENOBSERVE_SECRET_VARS := OPENOBSERVE_ROOT_USER_PASSWORD
OPENOBSERVE_NOTIFY_VARS := OPENOBSERVE_DOMAIN OPENOBSERVE_WEB_URL OPENOBSERVE_ROOT_USER_EMAIL
NETWORK_DRIVER ?= overlay

openobserve-pull-images: ## Pull images for the openobserve stack
	$(MAKE) docker-pull-images PROJECT_NAME=$(OPENOBSERVE_STACK_NAME)
openobserve-setup: ## Ensure openobserve/.env, generate missing OPENOBSERVE_ROOT_USER_PASSWORD (CSPRNG, never printed), create the stack network, sync DEFAULT_NETWORK_EXTERNAL
	@set -e; \
	envf='$(OPENOBSERVE_ENV)'; \
	exf='$(OPENOBSERVE_ENV_EXAMPLE)'; \
	root='$(ENV_FILE)'; \
	if [ ! -f "$$exf" ]; then echo "Error: missing $$exf" >&2; exit 1; fi; \
	if [ ! -f "$$envf" ]; then cp "$$exf" "$$envf"; chmod 600 "$$envf"; echo "Created $$envf from .env.example"; fi; \
	upsert() { \
		_f=$$1; _k=$$2; _v=$$3; \
		if [ ! -f "$$_f" ]; then printf '%s=%s\n' "$$_k" "$$_v" > "$$_f"; return; fi; \
		tmp=$$(mktemp); \
		awk -v k="$$_k" -v v="$$_v" 'BEGIN{done=0} index($$0,k"=")==1 {print k"="v; done=1; next} {print} END{if(!done) print k"="v}' "$$_f" > "$$tmp" && mv "$$tmp" "$$_f"; \
		chmod 600 "$$_f"; \
	}; \
	file_get() { \
		_f=$$1; _k=$$2; \
		[ -f "$$_f" ] || return 0; \
		sed -n "s/^$${_k}=//p" "$$_f" | head -n 1; \
	}; \
	get() { _v=$$(file_get "$$envf" "$$1"); [ -n "$$_v" ] || _v=$$(file_get "$$root" "$$1"); printf '%s' "$$_v"; }; \
	net=$$(get DEFAULT_NETWORK_NAME); \
	[ -n "$$net" ] || net='openobserve-network'; \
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
	for k in $(OPENOBSERVE_SECRET_VARS); do \
		v=$$(get "$$k"); \
		if [ -z "$$v" ]; then \
			command -v openssl >/dev/null 2>&1 || { echo "Error: $$k is empty and openssl is not available." >&2; exit 1; }; \
			v=$$(openssl rand -hex 24); \
			upsert "$$envf" "$$k" "$$v"; \
			if [ -n "$$root" ]; then upsert "$$root" "$$k" "$$v"; fi; \
			echo "Generated $$k → $$envf (and $$root); value not displayed."; \
		fi; \
	done; \
	for k in $(OPENOBSERVE_NOTIFY_VARS); do \
		v=$$(get "$$k"); \
		case "$$v" in \
			*example.com*) echo "Warning: $$k=$$v still uses example.com — set the real value in $$envf" >&2 ;; \
		esac; \
	done; \
	echo "openobserve env OK ($$envf)."
.openobserve-setup: openobserve-setup
openobserve-stack-up: .openobserve-setup ## Deploy the openobserve stack
	$(MAKE) stack-deploy STACK_NAME=$(OPENOBSERVE_STACK_NAME)
openobserve-stack-down: ## Remove the openobserve stack
	$(MAKE) stack-rm STACK_NAME=$(OPENOBSERVE_STACK_NAME)
openobserve-stack-recreate: openobserve-stack-down openobserve-stack-up ## Recreate the openobserve stack
openobserve-stack-upgrade: ## Upgrade openobserve swarm images (pull + deploy)
	$(MAKE) docker-pull-images PROJECT_NAME=$(OPENOBSERVE_STACK_NAME)
	$(MAKE) stack-deploy STACK_NAME=$(OPENOBSERVE_STACK_NAME)
openobserve-stack-logs: ## Show logs of the openobserve stack
	$(MAKE) stack-logs STACK_NAME=$(OPENOBSERVE_STACK_NAME)
openobserve-stack-watch-logs: ## Watch logs of the openobserve stack
	$(MAKE) stack-watch-logs STACK_NAME=$(OPENOBSERVE_STACK_NAME)
openobserve-debug: ## Debug openobserve swarm stack
	@echo "--- docker stack services ($(OPENOBSERVE_STACK_NAME))"
	@$(DOCKER) stack services $(OPENOBSERVE_STACK_NAME) 2>/dev/null || echo "(stack missing or swarm unavailable)"
	@echo
	@echo "--- docker stack ps --no-trunc ($(OPENOBSERVE_STACK_NAME))"
	@$(DOCKER) stack ps $(OPENOBSERVE_STACK_NAME) --no-trunc
openobserve-debug-logs: ## Tail recent logs for each openobserve service
	@for s in $(OPENOBSERVE_SERVICES_SHORT); do \
		echo "==================== $(OPENOBSERVE_STACK_NAME)_$$s ===================="; \
		$(DOCKER) service logs "$(OPENOBSERVE_STACK_NAME)_$$s" --tail 50 --timestamps 2>&1 || echo "(no logs or service missing)"; \
		echo; \
	done
openobserve-compose-upgrade: ## Upgrade the openobserve compose project
	$(MAKE) docker-project-upgrade PROJECT_NAME=$(OPENOBSERVE_STACK_NAME)
openobserve-compose-up: .openobserve-setup ## Deploy openobserve (compose)
	$(MAKE) docker-project-up PROJECT_NAME=$(OPENOBSERVE_STACK_NAME)
openobserve-compose-down: ## Remove openobserve (compose)
	$(MAKE) docker-project-down PROJECT_NAME=$(OPENOBSERVE_STACK_NAME)
openobserve-compose-restart: ## Restart openobserve (compose)
	$(MAKE) docker-project-restart PROJECT_NAME=$(OPENOBSERVE_STACK_NAME)
openobserve-compose-recreate: openobserve-compose-down openobserve-compose-up ## Recreate openobserve (compose)
openobserve-compose-logs: ## Show openobserve compose logs
	$(MAKE) docker-project-logs PROJECT_NAME=$(OPENOBSERVE_STACK_NAME)
openobserve-compose-watch-logs: ## Watch openobserve compose logs
	$(MAKE) docker-project-watch PROJECT_NAME=$(OPENOBSERVE_STACK_NAME)
