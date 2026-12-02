smtp-setup:
	@umask 077; test -f smtp/.env || cp smtp/.env.example smtp/.env
	@set -e; file=smtp/.env; name=$$(sed -n 's/^DEFAULT_NETWORK_NAME=//p' "$$file" | tail -1); name=$${name:-smtp-network}; external=false; [ "$$name" != dokploy-network ] || external=true; if grep -q '^DEFAULT_NETWORK_EXTERNAL=' "$$file"; then sed "s/^DEFAULT_NETWORK_EXTERNAL=.*/DEFAULT_NETWORK_EXTERNAL=$$external/" "$$file" > "$$file.tmp" && mv "$$file.tmp" "$$file"; else printf '\nDEFAULT_NETWORK_EXTERNAL=%s\n' "$$external" >> "$$file"; fi
	@v=$$(sed -n 's/^SMTP_SMARTHOST_ADDRESS=//p' smtp/.env | tail -1); [ -n "$$v" ] || echo 'WARNING: SMTP_SMARTHOST_ADDRESS is empty in smtp/.env (no upstream smarthost).'
	@grep -q '^SMTP_MAILNAME=smtp.example.com' smtp/.env && echo 'WARNING: set SMTP_MAILNAME in smtp/.env (placeholder domain).' || true
.smtp-setup: smtp-setup
smtp-stack-up: .smtp-setup
	$(MAKE) stack-deploy STACK_NAME=smtp
smtp-stack-down:
	$(MAKE) stack-rm STACK_NAME=smtp
smtp-stack-recreate: smtp-stack-down smtp-stack-up
smtp-stack-upgrade: smtp-pull-images smtp-stack-up
smtp-stack-logs:
	$(MAKE) stack-logs STACK_NAME=smtp
smtp-compose-up: .smtp-setup
	$(MAKE) docker-project-up PROJECT_NAME=smtp
smtp-compose-down:
	$(MAKE) docker-project-down PROJECT_NAME=smtp
smtp-compose-restart:
	$(MAKE) docker-project-restart PROJECT_NAME=smtp
smtp-compose-logs:
	$(MAKE) docker-project-logs PROJECT_NAME=smtp
smtp-pull-images:
	$(MAKE) docker-pull-images PROJECT_NAME=smtp
smtp-debug:
	$(DOCKER) stack ps smtp --no-trunc
smtp-debug-logs:
	$(DOCKER) service logs smtp_smtp --tail 50 --timestamps
smtp-test-send: ## Send test email (SMTP_HOST SMTP_TO … or ARGS=--to …)
	$(CURDIR)/bin/send-test-email.sh --to $(SMTP_TO) --host $(SMTP_HOST) --port $(SMTP_PUBLISHED_PORT) --from $(SMTP_FROM) $(ARGS)
