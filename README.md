# svc-onboard

The third tenant of the Platform Factory reference build, and a placeholder.
It was offboarded in M2b's cleanup and is kept as the record of the test it
served. It existed so that C-26
([glossary](https://github.com/platform-factory/platform-factory-concept/blob/main/docs/GLOSSARY.md);
"a new tenant is still one file", on the Config Connector engine) had a real
service repo to point at. It was owned by team `checkout`, like
`svc-ledger`. The workload is a stock unprivileged nginx pulled through the
platform's Docker Hub remote (ADR-0010); there is no application code and no
database claim here.

What C-26 measured was on the platform side: one `System` file in the
`systems` repo produced this service's namespace, quota, RBAC, Argo CD
project and Applications, Google service account and registry. This `k8s/`
directory was what the tenant's Application synced, which is how "a running
workload" was checked: a Deployment admitted under the tenant's AppProject.
C-26 was graded HELD on 2026-10-31.

**Offboarded on 2026-10-29**, in M2b's cleanup
([M2b build log](https://github.com/platform-factory/platform-factory-concept/blob/main/docs/build-log/m2b-engine-swap.md)).
`systems#19` removed `tenants/svc-onboard.yaml` and put the name on the
retired list in one change. That deleted nothing by itself; a person's
`argocd app delete` then removed the namespace and Applications, and the
engine deleted the tenant's Google service account. The Artifact Registry
repository `svc-onboard` was abandoned, not deleted: at M2b's close it was
left for a person's `gcloud` delete (ADR-0015 §5, ADR-0019 §1). Straight
after, M2b's scratch tenant, `svc-scratch`, reused this repo (#3 and #4), and
#5 restored it. No tenant file names this repo now, so nothing syncs it.

## Who approves changes here

The same answer as `svc-ledger`'s README:
[`.github/CODEOWNERS`](.github/CODEOWNERS) names `@platform-factory/platform`,
because the owning team was a Google Group named once in this service's
tenant file, `systems/tenants/svc-onboard.yaml`, until `systems#19` removed it
([ADR-0012 §3](https://github.com/platform-factory/platform-factory-concept/blob/main/docs/adr/0012-system-is-the-unit-team-is-a-field.md)).
This repo has no ruleset (read on 2026-11-28), so nothing is required before
a merge here. M3 closed on 2026-11-03, after this tenant was offboarded;
`svc-ledger`'s README says what M3's approval claim, C-09, did and did not
test.

Part of the Platform Factory reference implementation; the design seed lives
at https://github.com/platform-factory/platform-factory-concept.

Platform Factory was designed and written by **Ronak Patel**
([thecloudgeek LLC](https://github.com/thecloudgeek)). Licensed Apache-2.0 —
the attribution to keep is in [NOTICE](NOTICE), and
[CITATION.cff](CITATION.cff) says how to cite it.
