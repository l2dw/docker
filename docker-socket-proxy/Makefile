## —— 🐝 DOCKER_SOCKET_PROXY commands ———————————————————————————————————
DOCKER_SOCKET_PROXY_STACK_NAME := docker-socket-proxy
DOCKER_SOCKET_PROXY_SERVICES_SHORT := docker-socket-proxy
DOCKER_SOCKET_PROXY_ENV := $(DOCKER_SOCKET_PROXY_STACK_NAME)/.env
DOCKER_SOCKET_PROXY_ENV_EXAMPLE := $(DOCKER_SOCKET_PROXY_STACK_NAME)/.env.example
docker-socket-proxy-pull-images: ## Pull images for the docker-socket-proxy stack
	$(MAKE) docker-pull-images PROJECT_NAME=$(DOCKER_SOCKET_PROXY_STACK_NAME)
docker-socket-proxy-setup: ## Ensure docker-socket-proxy/.env, sync DEFAULT_NETWORK_EXTERNAL (true only for dokploy-network); no secrets needed
	@set -e; \
	envf='$(DOCKER_SOCKET_PROXY_ENV)'; \
	exf='$(DOCKER_SOCKET_PROXY_ENV_EXAMPLE)'; \
	if [ ! -f "$$exf" ]; then echo "Error: missing $$exf" >&2; exit 1; fi; \
	if [ ! -f "$$envf" ]; then cp "$$exf" "$$envf"; echo "Created $$envf from .env.example"; fi; \
	upsert() { \
		_f=$$1; _k=$$2; _v=$$3; \
		tmp=$$(mktemp); \
		awk -v k="$$_k" -v v="$$_v" 'BEGIN{done=0} index($$0,k"=")==1 {print k"="v; done=1; next} {print} END{if(!done) print k"="v}' "$$_f" > "$$tmp" && mv "$$tmp" "$$_f"; \
	}; \
	net=$$(sed -n 's/^DEFAULT_NETWORK_NAME=//p' "$$envf" | head -n 1); \
	[ -n "$$net" ] || net=docker-socket-proxy-network; \
	if [ "$$net" = "dokploy-network" ]; then ext=true; else ext=false; fi; \
	upsert "$$envf" DEFAULT_NETWORK_EXTERNAL "$$ext"; \
	echo "docker-socket-proxy env OK ($$envf, network=$$net external=$$ext)."
.docker-socket-proxy-setup: docker-socket-proxy-setup
docker-socket-proxy-stack-up: .docker-socket-proxy-setup ## Deploy the docker-socket-proxy stack
	$(MAKE) stack-deploy STACK_NAME=$(DOCKER_SOCKET_PROXY_STACK_NAME)
docker-socket-proxy-stack-down: ## Remove the docker-socket-proxy stack
	$(MAKE) stack-rm STACK_NAME=$(DOCKER_SOCKET_PROXY_STACK_NAME)
docker-socket-proxy-stack-upgrade: ## Upgrade swarm images (pull + deploy)
	$(MAKE) docker-pull-images PROJECT_NAME=$(DOCKER_SOCKET_PROXY_STACK_NAME)
	$(MAKE) stack-deploy STACK_NAME=$(DOCKER_SOCKET_PROXY_STACK_NAME)
docker-socket-proxy-stack-recreate: docker-socket-proxy-stack-down docker-socket-proxy-stack-up ## Recreate the docker-socket-proxy stack
docker-socket-proxy-stack-logs: ## Show logs of the docker-socket-proxy stack
	$(MAKE) stack-logs STACK_NAME=$(DOCKER_SOCKET_PROXY_STACK_NAME)
docker-socket-proxy-stack-watch-logs: ## Watch logs of the docker-socket-proxy stack
	$(MAKE) stack-watch-logs STACK_NAME=$(DOCKER_SOCKET_PROXY_STACK_NAME)
docker-socket-proxy-debug: ## Debug docker-socket-proxy swarm stack: services and tasks
	@echo "--- docker stack services ($(DOCKER_SOCKET_PROXY_STACK_NAME))"
	@$(DOCKER) stack services $(DOCKER_SOCKET_PROXY_STACK_NAME) 2>/dev/null || echo "(stack missing or swarm unavailable)"
	@echo
	@echo "--- docker service ls (${DOCKER_SOCKET_PROXY_STACK_NAME}_*) ---"
	@$(DOCKER) service ls --filter label=com.docker.stack.namespace=$(DOCKER_SOCKET_PROXY_STACK_NAME) 2>/dev/null \
		|| $(DOCKER) service ls | grep '$(DOCKER_SOCKET_PROXY_STACK_NAME)_' \
		|| echo "(could not filter services)"
	@echo
	@echo "--- docker stack ps --no-trunc ($(DOCKER_SOCKET_PROXY_STACK_NAME))"
	@$(DOCKER) stack ps $(DOCKER_SOCKET_PROXY_STACK_NAME) --no-trunc
docker-socket-proxy-debug-logs: ## Tail recent logs for each docker-socket-proxy service (e.g. services at 0/1)
	@for s in $(DOCKER_SOCKET_PROXY_SERVICES_SHORT); do \
		echo "==================== $(DOCKER_SOCKET_PROXY_STACK_NAME)_$$s ===================="; \
		$(DOCKER) service logs "$(DOCKER_SOCKET_PROXY_STACK_NAME)_$$s" --tail 50 --timestamps 2>&1 || echo "(no logs or service missing)"; \
		echo; \
	done
docker-socket-proxy-compose-upgrade: ## Upgrade the docker-socket-proxy stack
	make docker-project-upgrade PROJECT_NAME=$(DOCKER_SOCKET_PROXY_STACK_NAME)
docker-socket-proxy-compose-up: .docker-socket-proxy-setup ## Deploy the docker-socket-proxy stack
	make docker-project-up PROJECT_NAME=$(DOCKER_SOCKET_PROXY_STACK_NAME)
docker-socket-proxy-compose-down: ## Remove the docker-socket-proxy stack
	make docker-project-down PROJECT_NAME=$(DOCKER_SOCKET_PROXY_STACK_NAME)
docker-socket-proxy-compose-restart: ## Restart the docker-socket-proxy stack
	make docker-project-restart PROJECT_NAME=$(DOCKER_SOCKET_PROXY_STACK_NAME)
docker-socket-proxy-compose-recreate: docker-socket-proxy-compose-down docker-socket-proxy-compose-up ## Recreate the docker-socket-proxy stack
docker-socket-proxy-compose-logs: ## Show logs of the docker-socket-proxy stack
	make docker-project-logs PROJECT_NAME=$(DOCKER_SOCKET_PROXY_STACK_NAME)
docker-socket-proxy-compose-watch-logs: ## Watch logs of the docker-socket-proxy stack
	make docker-project-watch PROJECT_NAME=$(DOCKER_SOCKET_PROXY_STACK_NAME)
