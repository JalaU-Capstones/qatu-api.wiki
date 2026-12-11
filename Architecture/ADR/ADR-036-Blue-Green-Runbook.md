---
title: ADR-036 Blue/Green Deployment Runbook
---
# ADR-036 Blue/Green Deployment Runbook

## Deploy production

```bash
bash -c 'source scripts/load-env.sh && ansible-playbook \
  -i inventories/prod/hosts.yml playbooks/deploy.yml \
  --vault-password-file ~/.vault-pass-qatu'
```

Prechecks:

- Use the approved `LTS-X.Y.Z` pin in `inventories/prod/group_vars/all/vars.yml`.
- Confirm Vault values and migration compatibility.
- Confirm the Docker network and `qatu-lb` are available.

Success indicators:

- candidate container is `running healthy`;
- candidate `/health` probe succeeds;
- `active-slot` changes only after candidate validation;
- `qatu-lb` passes `nginx -t` and reloads.

## Roll back

```bash
bash -c 'source scripts/load-env.sh && ansible-playbook \
  -i inventories/prod/hosts.yml playbooks/deploy-prod-api-rollback.yml \
  --vault-password-file ~/.vault-pass-qatu'
```

Rollback restores `previous-slot` and `previous-release.json`, validates the
prior container, and reloads `qatu-lb`. Verify:

```bash
cat /opt/qatu/api/blue-green-state/active-slot
cat /opt/qatu/api/blue-green-state/active-release.json
docker exec qatu-lb wget -q -O /dev/null http://127.0.0.1/health
docker exec qatu-lb wget -q -O /dev/null http://127.0.0.1/v1/categories
```

Database rollback is separate and is never implicit. A migration is rollback
safe only when both the old and new application versions remain compatible.
