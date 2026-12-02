## —— 🐝 Wazuh commands ———————————————————————————————————
WAZUH_STACK_NAME := wazuh
WAZUH_SERVICES_SHORT := wazuh-indexer wazuh-manager wazuh-dashboard
WAZUH_ENV := $(WAZUH_STACK_NAME)/.env
WAZUH_ENV_EXAMPLE := $(WAZUH_STACK_NAME)/.env.example
WAZUH_SECRET_VARS := WAZUH_INDEXER_PASSWORD WAZUH_DASHBOARD_PASSWORD WAZUH_API_PASSWORD

wazuh-pull-images: ## Pull images for the wazuh stack
	$(MAKE) docker-pull-images PROJECT_NAME=$(WAZUH_STACK_NAME)
wazuh-certs: ## One-shot: generate the TLS certs into wazuh/certs (skips when present; WAZUH_CERTS_FORCE=1 regenerates)
	@set -e; \
	d='$(WAZUH_STACK_NAME)'; \
	envf="$$d/.env"; [ -f "$$envf" ] || envf="$$d/.env.example"; \
	cdir=$$(sed -n 's/^WAZUH_CERTS_DIR=//p' "$$envf" | head -n 1); [ -n "$$cdir" ] || cdir=./certs; \
	case "$$cdir" in /*) host="$$cdir" ;; *) host="$$d/$${cdir#./}" ;; esac; \
	if [ "$${WAZUH_CERTS_FORCE:-0}" != "1" ] && { [ -r "$$host/root-ca.pem" ] || { [ -d "$$host" ] && [ ! -x "$$host" ]; }; }; then \
		echo "Wazuh certs already present in $$host (set WAZUH_CERTS_FORCE=1 to regenerate; recreate the stack afterwards)."; exit 0; \
	fi; \
	mkdir -p "$$host"; \
	echo "Generating Wazuh certs into $$host (generator downloads the certs tool: Internet required)..."; \
	$(DOCKER_COMPOSE) -p $(WAZUH_STACK_NAME)-certs -f "$$d/generate-certs.yml" --env-file "$$envf" run --rm generator; \
	echo "Wazuh certs generated in $$host."
wazuh-setup: ## Ensure wazuh/.env, generate passwords + internal_users.yml hashes + certs, sync DEFAULT_NETWORK_EXTERNAL, warn on vm.max_map_count / placeholder domain
	@set -e; \
	d='$(WAZUH_STACK_NAME)'; \
	envf='$(WAZUH_ENV)'; \
	exf='$(WAZUH_ENV_EXAMPLE)'; \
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
			WAZUH_INDEXER_PASSWORD) printf '%s' '$(WAZUH_INDEXER_PASSWORD)' ;; \
			WAZUH_DASHBOARD_PASSWORD) printf '%s' '$(WAZUH_DASHBOARD_PASSWORD)' ;; \
			WAZUH_API_PASSWORD) printf '%s' '$(WAZUH_API_PASSWORD)' ;; \
			WAZUH_DOMAIN) printf '%s' '$(WAZUH_DOMAIN)' ;; \
		esac; \
	}; \
	for k in $(WAZUH_SECRET_VARS); do \
		v=$$(make_get "$$k"); \
		[ -n "$$v" ] || v=$$(file_get "$$envf" "$$k"); \
		[ -n "$$v" ] || v=$$(file_get "$$root" "$$k"); \
		if [ -z "$$v" ]; then \
			if ! command -v openssl >/dev/null 2>&1; then \
				echo "Error: $$k is empty and openssl is not available." >&2; exit 1; \
			fi; \
			v="Wz1-$$(openssl rand -hex 24)"; \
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
	[ -n "$$net" ] || net=wazuh-network; \
	if [ "$$net" = "dokploy-network" ]; then ext=true; else ext=false; fi; \
	upsert "$$envf" DEFAULT_NETWORK_EXTERNAL "$$ext"; \
	echo "Network $$net → DEFAULT_NETWORK_EXTERNAL=$$ext ($$envf)."; \
	dom=$$(make_get WAZUH_DOMAIN); \
	[ -n "$$dom" ] || dom=$$(file_get "$$envf" WAZUH_DOMAIN); \
	case "$$dom" in \
		""|*example.com*) echo "Warning: WAZUH_DOMAIN=$$dom is a placeholder — set the real domain in $$envf" >&2 ;; \
	esac; \
	if [ -r /proc/sys/vm/max_map_count ]; then \
		mmc=$$(cat /proc/sys/vm/max_map_count); \
		if [ "$$mmc" -lt 262144 ]; then \
			echo "WARNING: vm.max_map_count=$$mmc < 262144 — the Wazuh indexer will fail to start. Fix on the host: sysctl -w vm.max_map_count=262144 (not changed automatically)." >&2; \
		fi; \
	else \
		echo "Note: cannot read /proc/sys/vm/max_map_count (non-Linux or remote Docker host). Ensure the Docker host has vm.max_map_count>=262144." >&2; \
	fi; \
	$(MAKE) --no-print-directory wazuh-certs; \
	mkdir -p "$$d/appdata"; \
	udir=$$(file_get "$$envf" WAZUH_INTERNAL_USERS_FILE); [ -n "$$udir" ] || udir=./appdata/internal_users.yml; \
	case "$$udir" in /*) users="$$udir" ;; *) users="$$d/$${udir#./}" ;; esac; \
	if [ -f "$$users" ]; then \
		echo "Indexer users file $$users already present — not regenerated (see README to rotate passwords)."; \
	else \
		if ! command -v htpasswd >/dev/null 2>&1; then \
			echo "Error: htpasswd (apache2-utils / httpd-tools) is required to render $$users." >&2; \
			echo "Manual procedure: hash each password with hash.sh from the indexer image (see $$d/README.md), then copy $$d/config/wazuh_indexer/internal_users.yml.template to $$users and replace __ADMIN_HASH__ / __KIBANASERVER_HASH__." >&2; \
			exit 1; \
		fi; \
		hash_of() { printf '%s' "$$1" | htpasswd -niBC 12 x | cut -d: -f2 | tr -d '\r\n'; }; \
		ap=$$(file_get "$$envf" WAZUH_INDEXER_PASSWORD); \
		kp=$$(file_get "$$envf" WAZUH_DASHBOARD_PASSWORD); \
		AH=$$(hash_of "$$ap"); KH=$$(hash_of "$$kp"); \
		if [ -z "$$AH" ] || [ -z "$$KH" ]; then echo "Error: bcrypt hashing failed." >&2; exit 1; fi; \
		( umask 022; AH="$$AH" KH="$$KH" awk '{gsub(/__ADMIN_HASH__/, ENVIRON["AH"]); gsub(/__KIBANASERVER_HASH__/, ENVIRON["KH"]); print}' "$$d/config/wazuh_indexer/internal_users.yml.template" > "$$users" ); \
		chmod 644 "$$users"; \
		echo "Rendered $$users (bcrypt hashes; passwords not displayed)."; \
	fi; \
	echo "Wazuh env OK ($$envf)."
.wazuh-setup: wazuh-setup
wazuh-stack-up: .wazuh-setup ## Deploy the wazuh stack
	$(MAKE) stack-deploy STACK_NAME=$(WAZUH_STACK_NAME)
wazuh-stack-down: ## Remove the wazuh stack
	$(MAKE) stack-rm STACK_NAME=$(WAZUH_STACK_NAME)
wazuh-stack-recreate: wazuh-stack-down wazuh-stack-up ## Recreate the wazuh stack
wazuh-stack-upgrade: ## Upgrade wazuh swarm images (pull + deploy)
	$(MAKE) docker-pull-images PROJECT_NAME=$(WAZUH_STACK_NAME)
	$(MAKE) stack-deploy STACK_NAME=$(WAZUH_STACK_NAME)
wazuh-stack-logs: ## Show logs of the wazuh stack
	$(MAKE) stack-logs STACK_NAME=$(WAZUH_STACK_NAME)
wazuh-stack-watch-logs: ## Watch logs of the wazuh stack
	$(MAKE) stack-watch-logs STACK_NAME=$(WAZUH_STACK_NAME)
wazuh-debug: ## Debug wazuh swarm stack
	@echo "--- docker stack services ($(WAZUH_STACK_NAME))"
	@$(DOCKER) stack services $(WAZUH_STACK_NAME) 2>/dev/null || echo "(stack missing or swarm unavailable)"
	@echo
	@echo "--- docker stack ps --no-trunc ($(WAZUH_STACK_NAME))"
	@$(DOCKER) stack ps $(WAZUH_STACK_NAME) --no-trunc
wazuh-debug-logs: ## Tail recent logs for each wazuh service
	@for s in $(WAZUH_SERVICES_SHORT); do \
		echo "==================== $(WAZUH_STACK_NAME)_$$s ===================="; \
		$(DOCKER) service logs "$(WAZUH_STACK_NAME)_$$s" --tail 50 --timestamps 2>&1 || echo "(no logs or service missing)"; \
		echo; \
	done
wazuh-compose-upgrade: ## Upgrade the wazuh compose project
	$(MAKE) docker-project-upgrade PROJECT_NAME=$(WAZUH_STACK_NAME)
wazuh-compose-up: .wazuh-setup ## Deploy wazuh (compose)
	$(MAKE) docker-project-up PROJECT_NAME=$(WAZUH_STACK_NAME)
wazuh-compose-down: ## Remove wazuh (compose)
	$(MAKE) docker-project-down PROJECT_NAME=$(WAZUH_STACK_NAME)
wazuh-compose-restart: ## Restart wazuh (compose)
	$(MAKE) docker-project-restart PROJECT_NAME=$(WAZUH_STACK_NAME)
wazuh-compose-recreate: wazuh-compose-down wazuh-compose-up ## Recreate wazuh (compose)
wazuh-compose-logs: ## Show wazuh compose logs
	$(MAKE) docker-project-logs PROJECT_NAME=$(WAZUH_STACK_NAME)
wazuh-compose-watch-logs: ## Watch wazuh compose logs
	$(MAKE) docker-project-watch PROJECT_NAME=$(WAZUH_STACK_NAME)
