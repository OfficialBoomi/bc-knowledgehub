# Open questions — bc-knowledgehub wireframe

Items that are unclear or contradicted between sources. Nothing here is resolved. Discuss before treating any as fact.

Sources:
- **Docs** = help.boomi.com KnowledgeHub pages (`https://help.boomi.com/md/docs/Atomsphere/KnowledgeHub/...`)
- **Ref** = Benjamin Frank's reference plugin (`references/bc-knowledgehub-plugin-2026-08-23.zip`)

## Docs vs Ref

- **Top-K range.** Ref `kh-retrieve.sh` enforces `top_k` 1–100. Docs `managing-knowledge-bases/configuring-retrieval-settings.md` say KB default 5, maximum 50. Docs do not state a per-request API cap.
- **Agentstudio default Top-K.** Docs Agentstudio page (`Platform/ai-Connecting_knowledge_bases.md`) says default 10 chunks. KH retrieval settings page says KB default 5.
- **Archived status.** Ref lists `archived` in KB and source status enums (served by the API's OpenAPI per Ref). Docs `reference/asset-states-reference.md` say archiving is not supported for any asset.
- **Source status names.** Ref uses `active`. Docs use `Enabled`. Unknown whether these are UI vs API labels for the same state.
- **Repository disable.** Docs `asset-states-reference.md` describe Enable/Disable for repositories. Docs `managing-repositories/managing-repository-lifecycle.md` say repositories have no Disable action. Ref lists repository status `draft|enabled|archived`.
- **Repository type.** Ref `repository_type` = `owned|managed`. Docs say storage is Managed, with Owned "Coming Soon".
- **Load mode values.** Docs (DI target page) list UI labels "Upsert - Merge", "Append Only", "Overwrite". Ref API values are `merge|append|overwrite`, and Ref says the accepted set differs per DI host and was measured changing over time.
- **Publish preconditions.** Docs `publishing-a-knowledge-base.md`: KB in Draft, at least 1 enabled source, at least 1 successful ingestion run. Ref states a 6-step enablement contract (kb_schema → mapping fields → mapping active → source active → KB enabled). Not checked whether these agree.
- **Chunking units.** Docs `managing-source-lifecycle.md` say max size in characters, strategy e.g. "Structural". Docs `key-concepts.md` say size in tokens, strategy "fixed-size or sentence-aware".
- **Supported sources.** Docs list S3, Azure Blob, GCS, SFTP, Confluence, Jira, Salesforce, SAP. Ref supports Jira, S3, SharePoint, Salesforce, Intercom, GCS. SharePoint and Intercom are not on the Docs list. Azure Blob, SFTP, Confluence, SAP are not in Ref.
- **GCS.** Docs list it as supported. Ref reports GCS blocked at the run step by a File Zone error (`custom_fz`), not resolved.
- **Role for creating a repository.** Docs `creating-a-repository.md` says Administrator. Docs `permissions-reference.md` says Administrator and Developer. Docs also say only Administrator is active in Early Access.
- **API documentation.** Docs name no API hosts, endpoints, or schemas. Every endpoint we use comes from Ref (and from each host's `/openapi.json`, per Ref).

## Inside Ref

- **MCP proxy.** Ref `template/.env.example` and `template/README.md` say `boomi-mcp-proxy` is a prerequisite. Ref `CLAUDE.md` and `STATUS.md` say no MCP is used. Ref script code uses no proxy.
- **Env var names.** Ref template uses `DI_ACCOUNT_ID`/`DI_ENVIRONMENT_ID`. Ref code uses `BDI_ACCOUNT_ID`/`BDI_ENVIRONMENT_ID`. Template omits `BOOMI_USER`, `BOOMI_ACCT`, `BOOMI_API_TOKEN`, `BDI_API_TOKEN`, which the code requires.
- **JWT required where.** Ref template says `KH_JWT` only needed on sandbox. Ref README says every env needs a token. Ref code mints it automatically.
- **Auth host for non-prod.** Ref code mints sandbox/qa/preprod JWTs against `qa.boomi.com`. Ref marks this "probed 2026-08-11". Not re-verified.
- **Cross-environment pairing.** Ref says DI's `knowledge_hub` connector mints against prod `platform.boomi.com`, so only prod DI + prod KH activates. Ref pipeline `SKILL.md` marks some pairings "not measured".
- **`connections/links` route.** Ref says present on `api.qa2.rivery.in`, absent on `api.rivery.io` as of 2026-08-23. Fallback is a console endpoint Ref says "was never public API surface".
- **Load-mode read-back.** Ref says the public DI API cannot set or read a `knowledge_hub` river's load mode, and also notes QA2 later served `merge|append|overwrite`. Ref marks this a hypothesis to re-measure.
- **Embed vs stored chunk body.** Ref leaves unsettled how `query_order` (embedded fields) relates to the stored chunk body.
- **Eval.** Ref `boomi-kh-eval` has no live run.

## Gaps between Ref and boomi-bdi

DI calls Ref makes that `boomi-bdi` scripts do not cover:
- `DELETE rivers/{id}`
- `POST connections/links` and console `share_creation_link`
- `connections/source_names`
- `river_source/metadata` and `connections/{id}/schemas`
- Console pickers `api/pull/buckets`, `get_projects`, `get_groups`

## Annotations: BDI gaps — where should each live?

Decide per item: add to bc-bdi if it applies beyond Knowledge Hub, else add to this skill. Today the skill tells the user to do these in the console.

- `DELETE rivers/{id}` — general flow delete. bc-bdi currently treats deletion as console-by-design. Likely bc-bdi if added at all.
- `POST connections/links` — mint a link so the user creates a connection in the console without credentials entering chat. General to any connection. Ref says it exists on some DI hosts and not `api.rivery.io`.
- Console `share_creation_link` — fallback for the above. Ref says it is not public API surface.
- `connections/source_names` — the source discriminator catalog. bc-bdi has `source-types` (`data_source_types`); not compared.
- `river_source/metadata` and `connections/{id}/schemas` — schema discovery. bc-bdi discovers columns via `pull_requests`; not compared.
- Console pickers `api/pull/buckets`, `get_projects`, `get_groups` — S3 bucket and Jira project browsing. Console transport. Laws §12.4 argues against browse scripts that substitute for API gaps.

## Lost capabilities vs Ref (review later)

Ref features not carried into the MVP. Each is a decision to revisit, not a rejection.

- **Pipeline orchestrator** (`kh-pipeline.sh`): 10-step build with resume, offline dry-run, per-step timings, manifest-based cleanup. MVP: agent follows the 10-step sequence in `references/knowledge_hub_target.md`.
- **Corpus leaves**: 48 harvested river bodies per connector and file type, with provenance and errata. MVP: agent authors the flow body from bc-bdi's authoring guide plus the KH target block. Ref argues hand-authored bodies fail silently (wrong delimiter, wrong `file_type`). Largest risk of the slim approach.
- **Pre-deploy guard** (`kh-guard.sh`): 10 offline rules (load mode, warehouse settings, missing KB binding, unsupported connector, plan/body shape mismatch, Jira report mixing, etc.). MVP: 3 of these are prose in `knowledge_hub_target.md`.
- **Assertions** (`kh-assert.sh`): body conformance to leaf, applied-mapping-equals-designed, provenance, chunk shape. MVP: prose step "read mapping back and compare; run a hit and a miss query".
- **RAG plan tooling** (`kh-rag.sh propose|lint|reground`, `kh-knowledge-base.sh create --from-rag`): plan JSON → `kb_schema` derivation, linting. MVP: agent designs mapping with the user.
- **Mapping set convenience**: Ref's `set` auto-disabled, PUT, restored status, and injected `ensure_target_fields`. MVP: three explicit calls, and the agent includes the flag in the body. Rationale: laws §12 narrow operations. Revisit if agents get it wrong.
- **Client-side enum checks**: Ref refused bad status values, `top_k` outside 1–100, query length. MVP sends values through and lets the API answer. Avoids baking in disputed enums (see Docs vs Ref).
- **Unknown-filter guard**: MVP refuses unlisted flags generically rather than naming the silent-ignore behavior per call.
- **`kh-oas.sh`** (paths/op/schema/enum with `$ref` expansion): MVP is `kh-catalog.sh openapi` raw document only. Expansion needs jq.
- **Eval scripts** (`kh-eval.sh`, ~3k lines, never run live per Ref): harvest, golden-set validation with paraphrase guard, blinded judge input, 13 rules, HTML report. MVP: `references/retrieval_evaluation.md` method only.
- **DI-side scripts** (`khp-*.sh`): replaced by agent handoff to boomi-bdi. Gaps listed above.
- **Plugin extras**: 3 commands (env-setup-guide, configure-template-workspace, tidy-up), `knowledge-base-architect` agent, workspace template with `.claude/settings.json`. Dropped per laws §2.8 / §5.3. env-setup-guide content folded into `references/getting_started.md`.
- **Tests**: ~2,600 Ref assertions. MVP has none.
- **Playwright UI checks**: dropped.

## Claims in the MVP that come only from Ref (need runtime validation)

Every API fact in the skill is from Ref code/docs, not public docs. Highest-value to validate first:

- Endpoint paths and hosts for all `kh-*.sh` scripts, including the default prod hosts and `platform.boomi.com` auth host.
- JWT mint call (`GET {auth}/auth/jwt/generate/{account}`, Basic `BOOMI_TOKEN.user:token`) and its lifetime/refresh at 240s.
- `/health` and `openapi.json` at the service root.
- `kb_schema` required in practice (`422 stale_mapping` otherwise).
- `ensure_target_fields` behavior and silent failure without it.
- `409 mapping_not_editable` on an active mapping.
- Source schema immutable; deleting a source cascades its mappings.
- Unknown list query params ignored silently.
- `knowledge_hub` target block shape; `additional_target_settings` rejected; load-mode field name/values vary by host.
- `[RVR-KH-200] This source is disabled` when running before enabling.
- S3 folder-scope, SharePoint regex `file_pattern`, Jira one-source-per-report, Salesforce empty `modified_columns`, staging fields on file chunks.
- Cross-environment `401` at activation.
- Retrieval: response shape, flat error envelope, `403 kb_inactive`, top_k always filled, scores not comparable across modes, no chunk identity, no list-chunks endpoint.
- Default mapping on file sources already carrying `query_order`.

Claims sourced from help.boomi.com: entity hierarchy, embedding model fixed after first ingestion, mode/Top-K no re-ingestion, config changes don't update chunks, publish preconditions, delete effects, ingestion failure causes, prerequisites, hybrid uses RRF.

## Deferred / follow-ups

- **User-Agent / usage tracking.** Scripts send `boomi-companion/boomi-knowledgehub/<version>` per laws §11.3. Usage strategy beyond that is TBD.
- **Default environment.** Production hosts by default (confirmed). Ref defaulted to `qa`.
- **Internal hosts.** Not shipped. `KH_ENV` was removed; non-prod use sets `KH_MGMT_URL`, `KH_RETRIEVE_URL` and `KH_AUTH_URL`. Internal host values belong in each dev's CLAUDE.local.md.
- **Mirror repos and pipeline.** Deferred. `bitbucket-pipelines.yml` names repos and a `BOOMI_KNOWLEDGEHUB_TOKEN` variable that do not exist yet.
- **bc-integration glossary** (laws §5.6) needs a Knowledge Hub entry pointing here.
- **bc-bdi SKILL.md** may want a reciprocal pointer for `knowledge_hub` targets.
- **`settings.json` deny on `.env`** (laws §8.2) — bc-bdi and bc-integration-slim ship none at plugin level. Follow family precedent.
- **No live test yet.** Teammates to run: env-check, each list/get, a full S3 or Jira build, one retrieval.
