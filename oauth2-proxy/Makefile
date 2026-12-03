## —— 🐝 OAuth2 Proxy commands ———————————————————————————————
OAUTH2PROXY_STACK_NAME := oauth2-proxy
OAUTH2PROXY_SERVICES_SHORT := oauth2-proxy
oauth2-proxy-pull-images: ## Pull images for the oauth2-proxy stack
	$(MAKE) docker-pull-images PROJECT_NAME=$(OAUTH2PROXY_STACK_NAME)
oauth2-proxy-setup: ## Ensure oauth2-proxy/.env, generate cookie secret, sync DEFAULT_NETWORK_EXTERNAL
	@echo "Setting up the oauth2-proxy stack..."
	@cd oauth2-proxy && { [ -f .env ] || { cp .env.example .env && chmod 600 .env; }; }
	@cd oauth2-proxy && if ! grep -Eq '^OAUTH2PROXY_COOKIE_SECRET=.+' .env; then \
		s=$$(openssl rand -base64 32 | tr -- '+/' '-_' | tr -d '\n'); \
		grep -v '^OAUTH2PROXY_COOKIE_SECRET=' .env > .env.tmp; \
		echo "OAUTH2PROXY_COOKIE_SECRET=$$s" >> .env.tmp; \
		mv .env.tmp .env; chmod 600 .env; \
		echo "Generated OAUTH2PROXY_COOKIE_SECRET"; \
	fi
	@cd oauth2-proxy && n=$$(grep -E '^DEFAULT_NETWORK_NAME=' .env | cut -d= -f2-); n=$${n:-oauth2-proxy-network}; \
		if [ "$$n" = "dokploy-network" ]; then e=true; else e=false; fi; \
		grep -v '^DEFAULT_NETWORK_EXTERNAL=' .env > .env.tmp; echo "DEFAULT_NETWORK_EXTERNAL=$$e" >> .env.tmp; mv .env.tmp .env; chmod 600 .env
	@cd oauth2-proxy && for k in OAUTH2PROXY_OIDC_ISSUER_URL OAUTH2PROXY_CLIENT_ID OAUTH2PROXY_CLIENT_SECRET; do \
		grep -Eq "^$$k=.+" .env || echo "WARNING: $$k is empty in oauth2-proxy/.env"; \
	done
	@cd oauth2-proxy && grep -q 'example.com' .env && echo "WARNING: placeholder domain (example.com) still present in oauth2-proxy/.env" || true
.oauth2-proxy-setup: oauth2-proxy-setup
oauth2-proxy-stack-up: .oauth2-proxy-setup ## Deploy the oauth2-proxy stack
	$(MAKE) stack-deploy STACK_NAME=$(OAUTH2PROXY_STACK_NAME)
oauth2-proxy-stack-down: ## Remove the oauth2-proxy stack
	$(MAKE) stack-rm STACK_NAME=$(OAUTH2PROXY_STACK_NAME)
oauth2-proxy-stack-recreate: oauth2-proxy-stack-down oauth2-proxy-stack-up ## Recreate the oauth2-proxy stack
oauth2-proxy-stack-upgrade: ## Upgrade oauth2-proxy swarm images
	$(MAKE) docker-pull-images PROJECT_NAME=$(OAUTH2PROXY_STACK_NAME)
	$(MAKE) stack-deploy STACK_NAME=$(OAUTH2PROXY_STACK_NAME)
oauth2-proxy-stack-logs: ## Show logs of the oauth2-proxy stack
	$(MAKE) stack-logs STACK_NAME=$(OAUTH2PROXY_STACK_NAME)
oauth2-proxy-debug: ## Debug oauth2-proxy swarm stack
	@echo "--- docker stack services ($(OAUTH2PROXY_STACK_NAME))"
	@$(DOCKER) stack services $(OAUTH2PROXY_STACK_NAME) 2>/dev/null || echo "(stack missing or swarm unavailable)"
	@$(DOCKER) stack ps $(OAUTH2PROXY_STACK_NAME) --no-trunc
oauth2-proxy-debug-logs: ## Tail recent logs for each oauth2-proxy service
	@for s in $(OAUTH2PROXY_SERVICES_SHORT); do \
		echo "==================== $(OAUTH2PROXY_STACK_NAME)_$$s ===================="; \
		$(DOCKER) service logs "$(OAUTH2PROXY_STACK_NAME)_$$s" --tail 50 --timestamps 2>&1 || echo "(no logs or service missing)"; \
		echo; \
	done
oauth2-proxy-compose-up: .oauth2-proxy-setup ## Deploy the oauth2-proxy stack (compose)
	$(MAKE) docker-project-up PROJECT_NAME=$(OAUTH2PROXY_STACK_NAME)
oauth2-proxy-compose-down: ## Remove the oauth2-proxy stack (compose)
	$(MAKE) docker-project-down PROJECT_NAME=$(OAUTH2PROXY_STACK_NAME)
oauth2-proxy-compose-restart: ## Restart the oauth2-proxy stack (compose)
	$(MAKE) docker-project-restart PROJECT_NAME=$(OAUTH2PROXY_STACK_NAME)
oauth2-proxy-compose-recreate: oauth2-proxy-compose-down oauth2-proxy-compose-up ## Recreate the oauth2-proxy stack (compose)
oauth2-proxy-compose-logs: ## Show logs of the oauth2-proxy stack (compose)
	$(MAKE) docker-project-logs PROJECT_NAME=$(OAUTH2PROXY_STACK_NAME)
oauth2-proxy-compose-watch-logs: ## Watch logs of the oauth2-proxy stack (compose)
	$(MAKE) docker-project-watch PROJECT_NAME=$(OAUTH2PROXY_STACK_NAME)
