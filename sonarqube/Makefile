## —— 🐝 SonarQube commands ———————————————————————————————————
SONARQUBE_STACK_NAME := sonarqube
SONARQUBE_SERVICES_SHORT := sonarqube sonarqube-db
SONARQUBE_ENV := $(SONARQUBE_STACK_NAME)/.env
SONARQUBE_ENV_EXAMPLE := $(SONARQUBE_STACK_NAME)/.env.example
SONARQUBE_SECRET_VARS := SONARQUBE_DB_PASSWORD

sonarqube-pull-images: ## Pull images for the sonarqube stack
	$(MAKE) docker-pull-images PROJECT_NAME=$(SONARQUBE_STACK_NAME)
sonarqube-setup: ## Ensure sonarqube/.env, generate DB password, sync DEFAULT_NETWORK_EXTERNAL, warn on host sysctl / placeholder domain
	@set -e; \
	envf='$(SONARQUBE_ENV)'; \
	exf='$(SONARQUBE_ENV_EXAMPLE)'; \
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
	make_get() { \
		case $$1 in \
			SONARQUBE_DB_PASSWORD) printf '%s' '$(SONARQUBE_DB_PASSWORD)' ;; \
			SONARQUBE_DOMAIN) printf '%s' '$(SONARQUBE_DOMAIN)' ;; \
		esac; \
	}; \
	for k in $(SONARQUBE_SECRET_VARS); do \
		v=$$(make_get "$$k"); \
		[ -n "$$v" ] || v=$$(file_get "$$envf" "$$k"); \
		[ -n "$$v" ] || v=$$(file_get "$$root" "$$k"); \
		if [ -z "$$v" ]; then \
			if ! command -v openssl >/dev/null 2>&1; then \
				echo "Error: $$k is empty and openssl is not available." >&2; exit 1; \
			fi; \
			v=$$(openssl rand -hex 32); \
			upsert "$$envf" "$$k" "$$v"; \
			if [ -n "$$root" ]; then upsert "$$root" "$$k" "$$v"; chmod 600 "$$root" 2>/dev/null || true; fi; \
			echo "Generated $$k → $$envf (and $$root); value not displayed."; \
		elif [ -z "$$(file_get "$$envf" "$$k")" ]; then \
			upsert "$$envf" "$$k" "$$v"; \
			echo "Saved $$k → $$envf; value not displayed."; \
		fi; \
	done; \
	net=$$(file_get "$$envf" DEFAULT_NETWORK_NAME); \
	[ -n "$$net" ] || net=$$(file_get "$$root" DEFAULT_NETWORK_NAME); \
	[ -n "$$net" ] || net=sonarqube-network; \
	if [ "$$net" = "dokploy-network" ]; then ext=true; else ext=false; fi; \
	upsert "$$envf" DEFAULT_NETWORK_EXTERNAL "$$ext"; \
	echo "Network $$net → DEFAULT_NETWORK_EXTERNAL=$$ext ($$envf)."; \
	d=$$(make_get SONARQUBE_DOMAIN); \
	[ -n "$$d" ] || d=$$(file_get "$$envf" SONARQUBE_DOMAIN); \
	case "$$d" in \
		""|*example.com*) echo "Warning: SONARQUBE_DOMAIN=$$d is a placeholder — set the real domain in $$envf" >&2 ;; \
	esac; \
	if [ -r /proc/sys/vm/max_map_count ]; then \
		mmc=$$(cat /proc/sys/vm/max_map_count); \
		if [ "$$mmc" -lt 524288 ]; then \
			echo "WARNING: vm.max_map_count=$$mmc < 524288 — SonarQube (Elasticsearch) will fail to start. Fix on the host: sysctl -w vm.max_map_count=524288 (not changed automatically)." >&2; \
		fi; \
		fmax=$$(cat /proc/sys/fs/file-max 2>/dev/null || echo 0); \
		if [ "$$fmax" -lt 131072 ]; then \
			echo "WARNING: fs.file-max=$$fmax < 131072 — raise it on the host: sysctl -w fs.file-max=131072 (not changed automatically)." >&2; \
		fi; \
	else \
		echo "Note: cannot read /proc/sys/vm/max_map_count (non-Linux or remote Docker host). Ensure the Docker host has vm.max_map_count>=524288 and fs.file-max>=131072." >&2; \
	fi; \
	echo "SonarQube env OK ($$envf)."
.sonarqube-setup: sonarqube-setup
sonarqube-stack-up: .sonarqube-setup ## Deploy the sonarqube stack
	$(MAKE) stack-deploy STACK_NAME=$(SONARQUBE_STACK_NAME)
sonarqube-stack-down: ## Remove the sonarqube stack
	$(MAKE) stack-rm STACK_NAME=$(SONARQUBE_STACK_NAME)
sonarqube-stack-recreate: sonarqube-stack-down sonarqube-stack-up ## Recreate the sonarqube stack
sonarqube-stack-upgrade: ## Upgrade sonarqube swarm images (pull + deploy)
	$(MAKE) docker-pull-images PROJECT_NAME=$(SONARQUBE_STACK_NAME)
	$(MAKE) stack-deploy STACK_NAME=$(SONARQUBE_STACK_NAME)
sonarqube-stack-logs: ## Show logs of the sonarqube stack
	$(MAKE) stack-logs STACK_NAME=$(SONARQUBE_STACK_NAME)
sonarqube-stack-watch-logs: ## Watch logs of the sonarqube stack
	$(MAKE) stack-watch-logs STACK_NAME=$(SONARQUBE_STACK_NAME)
sonarqube-debug: ## Debug sonarqube swarm stack
	@echo "--- docker stack services ($(SONARQUBE_STACK_NAME))"
	@$(DOCKER) stack services $(SONARQUBE_STACK_NAME) 2>/dev/null || echo "(stack missing or swarm unavailable)"
	@echo
	@echo "--- docker stack ps --no-trunc ($(SONARQUBE_STACK_NAME))"
	@$(DOCKER) stack ps $(SONARQUBE_STACK_NAME) --no-trunc
sonarqube-debug-logs: ## Tail recent logs for each sonarqube service
	@for s in $(SONARQUBE_SERVICES_SHORT); do \
		echo "==================== $(SONARQUBE_STACK_NAME)_$$s ===================="; \
		$(DOCKER) service logs "$(SONARQUBE_STACK_NAME)_$$s" --tail 50 --timestamps 2>&1 || echo "(no logs or service missing)"; \
		echo; \
	done
sonarqube-compose-upgrade: ## Upgrade the sonarqube compose project
	$(MAKE) docker-project-upgrade PROJECT_NAME=$(SONARQUBE_STACK_NAME)
sonarqube-compose-up: .sonarqube-setup ## Deploy sonarqube (compose)
	$(MAKE) docker-project-up PROJECT_NAME=$(SONARQUBE_STACK_NAME)
sonarqube-compose-down: ## Remove sonarqube (compose)
	$(MAKE) docker-project-down PROJECT_NAME=$(SONARQUBE_STACK_NAME)
sonarqube-compose-restart: ## Restart sonarqube (compose)
	$(MAKE) docker-project-restart PROJECT_NAME=$(SONARQUBE_STACK_NAME)
sonarqube-compose-recreate: sonarqube-compose-down sonarqube-compose-up ## Recreate sonarqube (compose)
sonarqube-compose-logs: ## Show sonarqube compose logs
	$(MAKE) docker-project-logs PROJECT_NAME=$(SONARQUBE_STACK_NAME)
sonarqube-compose-watch-logs: ## Watch sonarqube compose logs
	$(MAKE) docker-project-watch PROJECT_NAME=$(SONARQUBE_STACK_NAME)
