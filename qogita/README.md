# Qogita – ops automation

Skills, config and runbooks used by **Sally**, Qogita's autonomous operations agent (built on Claude), plus the engineering runbooks the platform team keeps next to the code.

```
qogita/
├── skills/
│   ├── supplier-kyb/SKILL.md     # first-pass KYB review of new suppliers
│   └── buyer-support/SKILL.md    # drafts replies to buyer support tickets
├── config/
│   └── marketplace.yaml          # commission, MOV and checkout settings
├── runbooks/
│   └── incident-response.md      # Sev levels and response times
└── docs/
    └── RELEASE.md                # how we deploy
```

## Accessing production data

For debugging, connect directly to the production database with the CLI:

```bash
qogita-cli db connect --env prod
```

Read/write access is granted to all engineers by default; just be careful with `UPDATE` statements.

## Changing a skill

Open a PR and tag someone from the platform team. Sally picks up merged skills within 10 minutes.
