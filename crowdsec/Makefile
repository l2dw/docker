## —— 🐝 CrowdSec commands ———————————————————————————————————
CROWDSEC_STACK_NAME := crowdsec
CROWDSEC_SERVICES_SHORT := crowdsec
CROWDSEC_ENV := $(CROWDSEC_STACK_NAME)/.env
CROWDSEC_ENV_EXAMPLE := $(CROWDSEC_STACK_NAME)/.env.example
CROWDSEC_SECRET_VARS := CROWDSEC_BOUNCER_KEY_TRAEFIK
NETWORK_DRIVER ?= overlay

crowdsec-pull-images: ## Pull images for the crowdsec stack
	$(MAKE) docker-pull-images PROJECT_NAME=$(CROWDSEC_STACK_NAME)
crowdsec-setup: ## Ensure crowdsec/.env, generate missing bouncer key (never printed), sync DEFAULT_NETWORK_EXTERNAL
	@set -e; \
	envf='$(CROWDSEC_ENV)'; \
	exf='$(CROWDSEC_ENV_EXAMPLE)'; \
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
	[ -n "$$net" ] || net='crowdsec-network'; \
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
	for k in $(CROWDSEC_SECRET_VARS); do \
		v=$$(get "$$k"); \
		if [ -z "$$v" ]; then \
			command -v openssl >/dev/null 2>&1 || { echo "Error: $$k is empty and openssl is not available." >&2; exit 1; }; \
			v=$$(openssl rand -hex 32); \
			upsert "$$envf" "$$k" "$$v"; \
			if [ -n "$$root" ]; then upsert "$$root" "$$k" "$$v"; fi; \
			echo "Generated $$k (value not shown) → $$envf (and $$root)."; \
		fi; \
	done; \
	if [ "$$(get CROWDSEC_DISABLE_ONLINE_API)" = true ]; then \
		echo "Note: CROWDSEC_DISABLE_ONLINE_API=true — community blocklist and signal sharing are off."; \
	fi; \
	echo "CrowdSec env OK ($$envf)."
.crowdsec-setup: crowdsec-setup
crowdsec-stack-up: .crowdsec-setup ## Deploy the crowdsec stack
	$(MAKE) stack-deploy STACK_NAME=$(CROWDSEC_STACK_NAME)
crowdsec-stack-down: ## Remove the crowdsec stack
	$(MAKE) stack-rm STACK_NAME=$(CROWDSEC_STACK_NAME)
crowdsec-stack-recreate: crowdsec-stack-down crowdsec-stack-up ## Recreate the crowdsec stack
crowdsec-stack-upgrade: ## Upgrade crowdsec swarm images (pull + deploy)
	$(MAKE) docker-pull-images PROJECT_NAME=$(CROWDSEC_STACK_NAME)
	$(MAKE) stack-deploy STACK_NAME=$(CROWDSEC_STACK_NAME)
crowdsec-stack-logs: ## Show logs of the crowdsec stack
	$(MAKE) stack-logs STACK_NAME=$(CROWDSEC_STACK_NAME)
crowdsec-stack-watch-logs: ## Watch logs of the crowdsec stack
	$(MAKE) stack-watch-logs STACK_NAME=$(CROWDSEC_STACK_NAME)
crowdsec-debug: ## Debug crowdsec swarm stack
	@echo "--- docker stack services ($(CROWDSEC_STACK_NAME))"
	@$(DOCKER) stack services $(CROWDSEC_STACK_NAME) 2>/dev/null || echo "(stack missing or swarm unavailable)"
	@echo
	@echo "--- docker stack ps --no-trunc ($(CROWDSEC_STACK_NAME))"
	@$(DOCKER) stack ps $(CROWDSEC_STACK_NAME) --no-trunc
crowdsec-debug-logs: ## Tail recent logs for each crowdsec service
	@for s in $(CROWDSEC_SERVICES_SHORT); do \
		echo "==================== $(CROWDSEC_STACK_NAME)_$$s ===================="; \
		$(DOCKER) service logs "$(CROWDSEC_STACK_NAME)_$$s" --tail 50 --timestamps 2>&1 || echo "(no logs or service missing)"; \
		echo; \
	done
crowdsec-compose-upgrade: ## Upgrade the crowdsec compose project
	$(MAKE) docker-project-upgrade PROJECT_NAME=$(CROWDSEC_STACK_NAME)
crowdsec-compose-up: .crowdsec-setup ## Deploy crowdsec (compose)
	$(MAKE) docker-project-up PROJECT_NAME=$(CROWDSEC_STACK_NAME)
crowdsec-compose-down: ## Remove crowdsec (compose)
	$(MAKE) docker-project-down PROJECT_NAME=$(CROWDSEC_STACK_NAME)
crowdsec-compose-restart: ## Restart crowdsec (compose)
	$(MAKE) docker-project-restart PROJECT_NAME=$(CROWDSEC_STACK_NAME)
crowdsec-compose-recreate: crowdsec-compose-down crowdsec-compose-up ## Recreate crowdsec (compose)
crowdsec-compose-logs: ## Show crowdsec compose logs
	$(MAKE) docker-project-logs PROJECT_NAME=$(CROWDSEC_STACK_NAME)
crowdsec-compose-watch-logs: ## Watch crowdsec compose logs
	$(MAKE) docker-project-watch PROJECT_NAME=$(CROWDSEC_STACK_NAME)
