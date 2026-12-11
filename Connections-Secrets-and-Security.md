# Connections, Secrets and Security

> **Level:** intermediate → advanced. How Airflow reaches external systems and how to run it safely.

## 1. Connections, hooks, variables
| Object | Purpose |
|---|---|
| **Connection** | stored endpoint + credentials for an external system (host, login, schema, extras) |
| **Hook** | Python interface that uses a connection (database, cloud API) |
| **Variable** | small configuration value |
| **Secrets backend** | external store that supplies connections/variables (Vault, cloud secret managers, …) |

Never read Variables or Connections in **top-level DAG code**: each parse performs a database/secrets call per file (see [Performance](Performance-Theory-and-Capacity-Planning)); read them inside tasks or via templated arguments.

## 2. Where to keep secrets
```mermaid
flowchart LR
  A["Airflow UI / metadata DB"] -->|"simple, stored in DB (encrypted with a Fernet key)"| OK1["acceptable for dev"]
  B["Environment variables AIRFLOW_CONN_*"] --> OK2["good for containers"]
  C["Secrets backend: Vault · AWS Secrets Manager · GCP Secret Manager · Azure Key Vault"] --> OK3["best for production: rotation, audit, central policy"]
```
Airflow masks values of known secrets in task logs; do not rely on masking alone — never print credentials.

## 3. Trust and isolation model
- **DAG authors are trusted** with the permissions of the environment their code runs in. Shopify's engineers note that letting users upload DAGs directly gives them a lot of power and recommend guardrails (DAG policies, per-team namespaces, deploy only via CI for production).
- **Airflow 3** reduces blast radius: tasks authenticate to the **Execution API** with short-lived tokens signed by a shared secret (the lab sets a CI-only JWT secret) and do not access the metadata database directly.
- **Kubernetes/containers** add per-task isolation (service accounts, network policies, resource limits).

## 4. Access control
| Concern | Approach |
|---|---|
| Authentication | pluggable *auth manager* (a simple one for development; enterprise SSO/LDAP via provider-based managers) |
| Authorisation | role-based access; per-DAG permissions (e.g. Adyen integrates LDAP groups so that only owning teams can edit a DAG while all colleagues can read) |
| Network | TLS for API/UI, private networking for database and broker |
| Audit | event log, DAG versions, CI history |

## 5. Hardening checklist
- [ ] Unique Fernet key and JWT secret per environment, rotated
- [ ] Secrets in a backend; none in code or logs
- [ ] Least-privilege service accounts per DAG/team
- [ ] Production DAGs deployed only from CI
- [ ] DAG policies (naming, queues, pools, owners) enforced at parse time
- [ ] Database/broker not publicly reachable; TLS enabled
- [ ] Resource limits and pod security for task pods

## 6. Numericals
**N1 — secret lookups at parse time.** 800 DAG files each call `Variable.get()` at module level; each lookup costs 8 ms against the database; the DAG processor re-parses every file every 30 s. Extra database calls per hour and added serial parse time per cycle?

<details><summary><b>Solution</b></summary>

**Step 1 — extra parse time per cycle**
- 800 files × 8 ms = **6,400 ms = 6.4 s**

**Step 2 — extra database calls per cycle**
- **800 calls**

**Step 3 — cycles per hour**
- 3,600 / 30 = 120

**Step 4 — calls per hour**
- 800 × 120 = **96,000 calls/hour** (≈ 27 per second)

**Conclusion:** all of it is avoidable by reading the Variable inside the task (executed only when the task runs).
</details>

## Questions and answers

<details><summary><b>[Basic]</b> Why not hard-code credentials in DAG files?</summary>

They leak via version control and logs and cannot be rotated centrally; use connections/secrets backends.
</details>
<details><summary><b>[Basic]</b> What is a hook?</summary>

A reusable client interface to an external system that reads credentials from a connection.
</details>
<details><summary><b>[Intermediate]</b> Why is reading <code>Variable.get</code> at top level an anti-pattern?</summary>

It runs on every parse (database/secrets call per file per cycle) and couples parsing to external availability; move into tasks or Jinja templates.
</details>
<details><summary><b>[Intermediate]</b> How does Airflow 3 reduce the impact of a compromised task?</summary>

Tasks lack direct database credentials and use scoped, short-lived Execution API tokens, so they can only act on their own task instance state.
</details>
<details><summary><b>[Advanced]</b> Design multi-team access in one deployment.</summary>

SSO/LDAP groups map to roles; per-DAG access tied to team ownership; DAG policies enforce namespaces/queues/pools; CI-only production deploys; separate environments or instances for strict isolation requirements (as large adopters do).
</details>
<details><summary><b>[Advanced]</b> What are the limits of log masking?</summary>

It only masks values it knows are secret and patterns it recognises; derived values, encoded forms or secrets in exception text may leak — treat logs as sensitive and avoid printing secrets.
</details>

## References
- Security overview — <https://airflow.apache.org/docs/apache-airflow/stable/security/index.html>
- Secrets backends — <https://airflow.apache.org/docs/apache-airflow/stable/security/secrets/secrets-backend/index.html>
- Adyen: Airflow at Adyen — <https://www.adyen.com/knowledge-hub/apache-airflow-at-adyen>
- Shopify Engineering — <https://shopify.engineering/lessons-learned-apache-airflow-scale>
