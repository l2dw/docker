coinio-setup:
	@umask 077; test -f coinio/.env || cp coinio/.env.example coinio/.env
	@set -e; file=coinio/.env; name=$$(sed -n 's/^DEFAULT_NETWORK_NAME=//p' "$$file" | tail -1); name=$${name:-coinio-network}; external=false; [ "$$name" != dokploy-network ] || external=true; if grep -q '^DEFAULT_NETWORK_EXTERNAL=' "$$file"; then sed "s/^DEFAULT_NETWORK_EXTERNAL=.*/DEFAULT_NETWORK_EXTERNAL=$$external/" "$$file" > "$$file.tmp" && mv "$$file.tmp" "$$file"; else printf '\nDEFAULT_NETWORK_EXTERNAL=%s\n' "$$external" >> "$$file"; fi
	@echo 'Configure coinio/.env: set the domain and COINIO_PUBLIC_URL for HTTPS.'
.coinio-setup: coinio-setup
coinio-stack-up: .coinio-setup
	$(MAKE) stack-deploy STACK_NAME=coinio
coinio-stack-down:
	$(MAKE) stack-rm STACK_NAME=coinio
coinio-stack-recreate: coinio-stack-down coinio-stack-up
coinio-stack-upgrade: coinio-pull-images coinio-stack-up
coinio-stack-logs:
	$(MAKE) stack-logs STACK_NAME=coinio
coinio-compose-up: .coinio-setup
	$(MAKE) docker-project-up PROJECT_NAME=coinio
coinio-compose-down:
	$(MAKE) docker-project-down PROJECT_NAME=coinio
coinio-compose-restart:
	$(MAKE) docker-project-restart PROJECT_NAME=coinio
coinio-compose-logs:
	$(MAKE) docker-project-logs PROJECT_NAME=coinio
coinio-pull-images:
	$(MAKE) docker-pull-images PROJECT_NAME=coinio
coinio-debug:
	$(DOCKER) stack ps coinio --no-trunc
coinio-debug-logs:
	$(DOCKER) service logs coinio_coinio --tail 50 --timestamps
