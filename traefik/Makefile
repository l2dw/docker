traefik-setup:
	@umask 077; test -f traefik/.env || cp traefik/.env.example traefik/.env
	@set -e; file=traefik/.env; name=$$(sed -n 's/^DEFAULT_NETWORK_NAME=//p' "$$file" | tail -1); name=$${name:-dokploy-network}; external=false; [ "$$name" != dokploy-network ] || external=true; if grep -q '^DEFAULT_NETWORK_EXTERNAL=' "$$file"; then sed "s/^DEFAULT_NETWORK_EXTERNAL=.*/DEFAULT_NETWORK_EXTERNAL=$$external/" "$$file" > "$$file.tmp" && mv "$$file.tmp" "$$file"; else printf '\nDEFAULT_NETWORK_EXTERNAL=%s\n' "$$external" >> "$$file"; fi
	@grep -q '^TRAEFIK_EMAIL=admin@example.com' traefik/.env && echo 'WARNING: set TRAEFIK_EMAIL (ACME contact) in traefik/.env.' || true
	@grep -q '^TRAEFIK_DOMAIN=example.com' traefik/.env && echo 'WARNING: set TRAEFIK_DOMAIN in traefik/.env (placeholder domain).' || true
	@v=$$(sed -n 's/^TRAEFIK_BASIC_AUTH_CREDENTIALS=//p' traefik/.env | tail -1); [ -n "$$v" ] || echo 'WARNING: TRAEFIK_BASIC_AUTH_CREDENTIALS is empty (basic-auth middleware has no user).'
.traefik-setup: traefik-setup
traefik-stack-up: .traefik-setup
	$(MAKE) stack-deploy STACK_NAME=traefik
traefik-stack-down:
	$(MAKE) stack-rm STACK_NAME=traefik
traefik-stack-recreate: traefik-stack-down traefik-stack-up
traefik-stack-upgrade: traefik-pull-images traefik-stack-up
traefik-stack-logs:
	$(MAKE) stack-logs STACK_NAME=traefik
traefik-compose-up: .traefik-setup
	$(MAKE) docker-project-up PROJECT_NAME=traefik
traefik-compose-down:
	$(MAKE) docker-project-down PROJECT_NAME=traefik
traefik-compose-restart:
	$(MAKE) docker-project-restart PROJECT_NAME=traefik
traefik-compose-logs:
	$(MAKE) docker-project-logs PROJECT_NAME=traefik
traefik-pull-images:
	$(MAKE) docker-pull-images PROJECT_NAME=traefik
traefik-debug:
	@$(DOCKER) stack services traefik 2>/dev/null || echo "(stack missing or swarm unavailable)"
	@$(DOCKER) stack ps traefik --no-trunc
	@$(DOCKER) service inspect traefik_traefik --format '{{json .Endpoint.Ports}}' 2>/dev/null || echo "(inspect failed)"
traefik-debug-logs:
	@for s in traefik traefik-certs-dumper; do \
		echo "==================== traefik_$$s ===================="; \
		$(DOCKER) service logs "traefik_$$s" --tail 50 --timestamps 2>&1 || echo "(no logs or service missing)"; \
	done
