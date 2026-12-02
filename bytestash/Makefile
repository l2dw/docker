## —— 🐝 ByteStash commands ———————————————————————————————————
BYTESTASH_STACK_NAME := bytestash
BYTESTASH_SERVICES_SHORT := bytestash
BYTESTASH_ENV := $(BYTESTASH_STACK_NAME)/.env
BYTESTASH_ENV_EXAMPLE := $(BYTESTASH_STACK_NAME)/.env.example
BYTESTASH_SECRET_VARS := BYTESTASH_JWT_SECRET
NETWORK_DRIVER ?= overlay
# Env file written by setup: always <project>/.env (override only with an explicit BYTESTASH_ENV=...).
# The root ENV_FILE (default $(CURDIR)/.env or $(INFRA_DIR)/.env) is intentionally NOT read or written here.

bytestash-pull-images: ## Pull images for the bytestash stack
	$(MAKE) docker-pull-images PROJECT_NAME=$(BYTESTASH_STACK_NAME)
bytestash-setup: ## Ensure bytestash/.env, generate a missing BYTESTASH_JWT_SECRET (CSPRNG, never printed), create the network, sync DEFAULT_NETWORK_EXTERNAL (never touches the root ENV_FILE)
	@set -e; \
	envf='$(BYTESTASH_ENV)'; \
	exf='$(BYTESTASH_ENV_EXAMPLE)'; \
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
	for k in $(BYTESTASH_SECRET_VARS); do \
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
	[ -n "$$net" ] || net=bytestash-network; \
	if [ "$$net" = "dokploy-network" ]; then ext=true; else ext=false; fi; \
	upsert "$$envf" DEFAULT_NETWORK_NAME "$$net"; \
	upsert "$$envf" DEFAULT_NETWORK_EXTERNAL "$$ext"; \
	echo "DEFAULT_NETWORK_NAME=$$net -> DEFAULT_NETWORK_EXTERNAL=$$ext"; \
	if [ "$$ext" = false ] && ! $(DOCKER) network ls --format '{{.Name}}' | grep -qx "$$net"; then \
		$(DOCKER) network create "$$net" --driver $(NETWORK_DRIVER); \
		echo "Created network $$net (driver=$(NETWORK_DRIVER))."; \
	fi; \
	d=$$(file_get "$$envf" BYTESTASH_DOMAIN); \
	case "$$d" in *example.com*) echo "Warning: BYTESTASH_DOMAIN=$$d still a placeholder - set it in $$envf" >&2 ;; esac; \
	echo "ByteStash env OK ($$envf)."
.bytestash-setup: bytestash-setup
bytestash-stack-up: .bytestash-setup ## Deploy the bytestash stack
	$(MAKE) stack-deploy STACK_NAME=$(BYTESTASH_STACK_NAME)
bytestash-stack-down: ## Remove the bytestash stack
	$(MAKE) stack-rm STACK_NAME=$(BYTESTASH_STACK_NAME)
bytestash-stack-recreate: bytestash-stack-down bytestash-stack-up ## Recreate the bytestash stack
bytestash-stack-upgrade: ## Upgrade bytestash swarm images (pull + deploy)
	$(MAKE) docker-pull-images PROJECT_NAME=$(BYTESTASH_STACK_NAME)
	$(MAKE) stack-deploy STACK_NAME=$(BYTESTASH_STACK_NAME)
bytestash-stack-logs: ## Show logs of the bytestash stack
	$(MAKE) stack-logs STACK_NAME=$(BYTESTASH_STACK_NAME)
bytestash-debug: ## Debug bytestash swarm stack
	@echo "--- docker stack services ($(BYTESTASH_STACK_NAME))"
	@$(DOCKER) stack services $(BYTESTASH_STACK_NAME) 2>/dev/null || echo "(stack missing or swarm unavailable)"
	@echo
	@echo "--- docker stack ps --no-trunc ($(BYTESTASH_STACK_NAME))"
	@$(DOCKER) stack ps $(BYTESTASH_STACK_NAME) --no-trunc
bytestash-debug-logs: ## Tail recent logs for each bytestash service
	@for s in $(BYTESTASH_SERVICES_SHORT); do \
		echo "==================== $(BYTESTASH_STACK_NAME)_$$s ===================="; \
		$(DOCKER) service logs "$(BYTESTASH_STACK_NAME)_$$s" --tail 50 --timestamps 2>&1 || echo "(no logs or service missing)"; \
		echo; \
	done
bytestash-compose-up: .bytestash-setup ## Deploy the bytestash stack (compose)
	$(MAKE) docker-project-up PROJECT_NAME=$(BYTESTASH_STACK_NAME)
bytestash-compose-down: ## Remove the bytestash stack (compose)
	$(MAKE) docker-project-down PROJECT_NAME=$(BYTESTASH_STACK_NAME)
bytestash-compose-restart: ## Restart the bytestash stack (compose)
	$(MAKE) docker-project-restart PROJECT_NAME=$(BYTESTASH_STACK_NAME)
bytestash-compose-recreate: bytestash-compose-down bytestash-compose-up ## Recreate the bytestash stack (compose)
bytestash-compose-logs: ## Show logs of the bytestash stack (compose)
	$(MAKE) docker-project-logs PROJECT_NAME=$(BYTESTASH_STACK_NAME)
bytestash-compose-watch-logs: ## Watch logs of the bytestash stack (compose)
	$(MAKE) docker-project-watch PROJECT_NAME=$(BYTESTASH_STACK_NAME)
