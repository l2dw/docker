renewlet-setup:
	@umask 077; test -f renewlet/.env || cp renewlet/.env.example renewlet/.env
	@set -e; file=renewlet/.env; name=$$(sed -n 's/^DEFAULT_NETWORK_NAME=//p' "$$file" | tail -1); name=$${name:-renewlet-network}; external=false; [ "$$name" != dokploy-network ] || external=true; if grep -q '^DEFAULT_NETWORK_EXTERNAL=' "$$file"; then sed "s/^DEFAULT_NETWORK_EXTERNAL=.*/DEFAULT_NETWORK_EXTERNAL=$$external/" "$$file" > "$$file.tmp" && mv "$$file.tmp" "$$file"; else printf '\nDEFAULT_NETWORK_EXTERNAL=%s\n' "$$external" >> "$$file"; fi
	@echo 'Configure renewlet/.env: domain, APP_URL and PB_ENCRYPTION_KEY (32 characters); preserve the key across upgrades.'
.renewlet-setup: renewlet-setup
renewlet-stack-up: .renewlet-setup
	$(MAKE) stack-deploy STACK_NAME=renewlet
renewlet-stack-down:
	$(MAKE) stack-rm STACK_NAME=renewlet
renewlet-stack-recreate: renewlet-stack-down renewlet-stack-up
renewlet-stack-upgrade: renewlet-pull-images renewlet-stack-up
renewlet-stack-logs:
	$(MAKE) stack-logs STACK_NAME=renewlet
renewlet-compose-up: .renewlet-setup
	$(MAKE) docker-project-up PROJECT_NAME=renewlet
renewlet-compose-down:
	$(MAKE) docker-project-down PROJECT_NAME=renewlet
renewlet-compose-restart:
	$(MAKE) docker-project-restart PROJECT_NAME=renewlet
renewlet-compose-logs:
	$(MAKE) docker-project-logs PROJECT_NAME=renewlet
renewlet-pull-images:
	$(MAKE) docker-pull-images PROJECT_NAME=renewlet
renewlet-debug:
	$(DOCKER) stack ps renewlet --no-trunc
renewlet-debug-logs:
	$(DOCKER) service logs renewlet_renewlet --tail 50 --timestamps
