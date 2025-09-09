# ⚠️ Migration Risk Register

| Risk                         | Impact | Likelihood | Mitigation Strategy                     |
|------------------------------|--------|------------|-----------------------------------------|
| Data loss during migration   | High   | Medium     | Full backup + dry-run validation        |
| Downtime exceeds window      | Medium | High       | Off-peak scheduling + rollback plan     |
| Incompatibility with target  | High   | Low        | Pre-migration testing + schema mapping  |
| Stakeholder misalignment     | Medium | Medium     | Weekly syncs + clear success criteria   |