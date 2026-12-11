# liteastra.com — 2-project-factory dataset

Factory dataset for the Day-1 workload projects under `teams/milkrun`.

| Resource | Result |
| --- | --- |
| Folder | `teams/milkrun` (+ `Nonprod` / `Production`) |
| `milkrun-nprd-app-0` | Shared VPC service → `$project_ids:net-nprd-0` (`milkrun-nprd-net-0`) |
| `milkrun-prod-app-0` | Shared VPC service → `$project_ids:net-prod-0` (`milkrun-prod-net-0`) |

Defaults: billing `010A7C-BFFF89-675940`, prefix `milkrun`, regions ase2/ase1, admin `group:gcp-organization-admins@liteastra.com`.

```hcl
factories_config = {
  dataset = "datasets/liteastra"
}
```

Requires prior stage outputs: `0-org-setup` (`folder_ids.teams`, prefix/billing/principals) and `2-networking` (host project ids). Apply after net hosts exist.
