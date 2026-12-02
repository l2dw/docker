litellm-setup:
	@umask 077; test -f litellm/.env || cp litellm/.env.example litellm/.env
	@set -e; file=litellm/.env; \
	upsert() { if grep -q "^$$1=" "$$file"; then sed "s|^$$1=.*|$$1=$$2|" "$$file" > "$$file.tmp" && mv "$$file.tmp" "$$file"; else printf '%s=%s\n' "$$1" "$$2" >> "$$file"; fi; }; \
	empty() { v=$$(sed -n "s/^$$1=//p" "$$file" | tail -1); [ -z "$$v" ]; }; \
	if empty LITELLM_DB_PASSWORD; then upsert LITELLM_DB_PASSWORD "$$(openssl rand -hex 24)"; echo 'Generated LITELLM_DB_PASSWORD'; fi; \
	if empty LITELLM_MASTER_KEY; then upsert LITELLM_MASTER_KEY "sk-$$(openssl rand -hex 24)"; echo 'Generated LITELLM_MASTER_KEY'; fi; \
	if empty LITELLM_SALT_KEY; then upsert LITELLM_SALT_KEY "sk-$$(openssl rand -hex 24)"; echo 'Generated LITELLM_SALT_KEY (never change it once models are stored)'; fi; \
	name=$$(sed -n 's/^DEFAULT_NETWORK_NAME=//p' "$$file" | tail -1); name=$${name:-litellm-network}; external=false; [ "$$name" != dokploy-network ] || external=true; upsert DEFAULT_NETWORK_EXTERNAL "$$external"; \
	if grep -q '^LITELLM_DOMAIN=litellm.example.com' "$$file"; then echo 'WARNING: set LITELLM_DOMAIN in litellm/.env (placeholder domain).'; fi
.litellm-setup: litellm-setup
litellm-stack-up: .litellm-setup
	$(MAKE) stack-deploy STACK_NAME=litellm
litellm-stack-down:
	$(MAKE) stack-rm STACK_NAME=litellm
litellm-stack-recreate: litellm-stack-down litellm-stack-up
litellm-stack-upgrade: litellm-pull-images litellm-stack-up
litellm-stack-logs:
	$(MAKE) stack-logs STACK_NAME=litellm
litellm-compose-up: .litellm-setup
	$(MAKE) docker-project-up PROJECT_NAME=litellm
litellm-compose-down:
	$(MAKE) docker-project-down PROJECT_NAME=litellm
litellm-compose-restart:
	$(MAKE) docker-project-restart PROJECT_NAME=litellm
litellm-compose-logs:
	$(MAKE) docker-project-logs PROJECT_NAME=litellm
litellm-pull-images:
	$(MAKE) docker-pull-images PROJECT_NAME=litellm
litellm-debug:
	$(DOCKER) stack ps litellm --no-trunc
litellm-debug-logs:
	@for s in litellm litellm-db; do \
		echo "==================== litellm_$$s ===================="; \
		$(DOCKER) service logs "litellm_$$s" --tail 50 --timestamps 2>&1 || echo "(no logs or service missing)"; \
	done
