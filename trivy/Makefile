## —— 🐝 Trivy commands ———————————————————————————————————
TRIVY_STACK_NAME := trivy
TRIVY_SERVICES_SHORT := trivy
TRIVY_ENV := $(TRIVY_STACK_NAME)/.env
TRIVY_ENV_EXAMPLE := $(TRIVY_STACK_NAME)/.env.example
TRIVY_SECRET_VARS := TRIVY_TOKEN
NETWORK_DRIVER ?= overlay

trivy-pull-images: ## Pull images for the trivy stack
	$(MAKE) docker-pull-images PROJECT_NAME=$(TRIVY_STACK_NAME)
trivy-setup: ## Ensure trivy/.env, generate missing TRIVY_TOKEN (CSPRNG, never printed), sync DEFAULT_NETWORK_EXTERNAL
	@set -e; \
	envf='$(TRIVY_ENV)'; \
	exf='$(TRIVY_ENV_EXAMPLE)'; \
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
	[ -n "$$net" ] || net='trivy-network'; \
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
	for k in $(TRIVY_SECRET_VARS); do \
		v=$$(get "$$k"); \
		if [ -z "$$v" ]; then \
			command -v openssl >/dev/null 2>&1 || { echo "Error: $$k is empty and openssl is not available." >&2; exit 1; }; \
			v=$$(openssl rand -hex 32); \
			upsert "$$envf" "$$k" "$$v"; \
			if [ -n "$$root" ]; then upsert "$$root" "$$k" "$$v"; fi; \
			echo "Generated $$k → $$envf (and $$root); value not displayed."; \
		fi; \
	done; \
	d=$$(get TRIVY_DOMAIN); \
	case "$$d" in \
		*example.com*) echo "Warning: TRIVY_DOMAIN=$$d still uses example.com — set the real value in $$envf" >&2 ;; \
	esac; \
	echo "Trivy env OK ($$envf)."
.trivy-setup: trivy-setup
trivy-stack-up: .trivy-setup ## Deploy the trivy stack
	$(MAKE) stack-deploy STACK_NAME=$(TRIVY_STACK_NAME)
trivy-stack-down: ## Remove the trivy stack
	$(MAKE) stack-rm STACK_NAME=$(TRIVY_STACK_NAME)
trivy-stack-recreate: trivy-stack-down trivy-stack-up ## Recreate the trivy stack
trivy-stack-upgrade: ## Upgrade trivy swarm images (pull + deploy)
	$(MAKE) docker-pull-images PROJECT_NAME=$(TRIVY_STACK_NAME)
	$(MAKE) stack-deploy STACK_NAME=$(TRIVY_STACK_NAME)
trivy-stack-logs: ## Show logs of the trivy stack
	$(MAKE) stack-logs STACK_NAME=$(TRIVY_STACK_NAME)
trivy-stack-watch-logs: ## Watch logs of the trivy stack
	$(MAKE) stack-watch-logs STACK_NAME=$(TRIVY_STACK_NAME)
trivy-debug: ## Debug trivy swarm stack
	@echo "--- docker stack services ($(TRIVY_STACK_NAME))"
	@$(DOCKER) stack services $(TRIVY_STACK_NAME) 2>/dev/null || echo "(stack missing or swarm unavailable)"
	@echo
	@echo "--- docker stack ps --no-trunc ($(TRIVY_STACK_NAME))"
	@$(DOCKER) stack ps $(TRIVY_STACK_NAME) --no-trunc
trivy-debug-logs: ## Tail recent logs for each trivy service
	@for s in $(TRIVY_SERVICES_SHORT); do \
		echo "==================== $(TRIVY_STACK_NAME)_$$s ===================="; \
		$(DOCKER) service logs "$(TRIVY_STACK_NAME)_$$s" --tail 50 --timestamps 2>&1 || echo "(no logs or service missing)"; \
		echo; \
	done
trivy-compose-upgrade: ## Upgrade the trivy compose project
	$(MAKE) docker-project-upgrade PROJECT_NAME=$(TRIVY_STACK_NAME)
trivy-compose-up: .trivy-setup ## Deploy trivy (compose)
	$(MAKE) docker-project-up PROJECT_NAME=$(TRIVY_STACK_NAME)
trivy-compose-down: ## Remove trivy (compose)
	$(MAKE) docker-project-down PROJECT_NAME=$(TRIVY_STACK_NAME)
trivy-compose-restart: ## Restart trivy (compose)
	$(MAKE) docker-project-restart PROJECT_NAME=$(TRIVY_STACK_NAME)
trivy-compose-recreate: trivy-compose-down trivy-compose-up ## Recreate trivy (compose)
trivy-compose-logs: ## Show trivy compose logs
	$(MAKE) docker-project-logs PROJECT_NAME=$(TRIVY_STACK_NAME)
trivy-compose-watch-logs: ## Watch trivy compose logs
	$(MAKE) docker-project-watch PROJECT_NAME=$(TRIVY_STACK_NAME)
