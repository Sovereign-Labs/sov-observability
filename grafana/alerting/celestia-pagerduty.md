# Route Grafana alerts to Celestia's PagerDuty

This procedure sends Sovereign Grafana alerts (http://grafana.sov-obs.xyz:3000, Grafana 11.6)
to the Sovereign team's services in Celestia's PagerDuty account. Those services are defined
in `celestiaorg/infrastructure` under `terraform/environments/pagerduty/sovereign`.

It only adds configuration. Each existing PagerDuty contact point gets a second PagerDuty
integration for the Celestia service that matches it. Notification policies, alert rules, Slack
integrations, and the sovlabs PagerDuty integrations stay as they are. Until you cut over, every
alert reaches both PagerDuty accounts.

We add integrations to the contact points instead of adding policy routes for two reasons:

- It keeps the current routing, including the nested `severity=warning` route under
  `relay-mainnet-01`.
- It covers alerts that skip the policy tree. "Low Free Disk Space on root" (folder
  Sovereign Infra) uses simplified routing straight to `PagerDuty (Warning)`, so a new policy
  route would never see it.

## Mapping

Current state is in `grafana-export/alerting/` (contact points, notification policies).

| Contact point (existing)      | What reaches it today                                                                  | Add Celestia service          | Routing key (`alertmanager_routing_keys`) | Severity   |
|-------------------------------|----------------------------------------------------------------------------------------|-------------------------------|--------------------------------------------|------------|
| `PagerDuty Alerts (Critical)` | `deployment_name=relay-mainnet-01`, and folder Sovereign Rollups with no `deployment_name` | Relay Mainnet - Emergency     | `relay-mainnet-emergency`                  | (default)  |
| `PagerDuty (Warning)`         | `relay-mainnet-01` + `severity=warning`, and the Sovereign Infra disk rule (`environment=sov-infra`) | Relay Mainnet - Non-emergency | `relay-mainnet-non-emergency`              | `warning`  |
| `PagerDuty Relay Devnet`      | `deployment_name=relay-devnet-01`                                                      | Relay Devnet - Non-emergency  | `relay-devnet-non-emergency`               | `warning`  |
| `Sovereign Slack`             | everything else                                                                        | none (Slack only)             | n/a                                        | n/a        |

Celestia services use a fixed urgency, so the routing key alone decides whether someone gets
paged: Emergency services page, Non-emergency services do not. The Grafana `severity` setting
only fills the PagerDuty event field. This mapping assumes the sovlabs integrations behave like
their names: Critical is Relay Mainnet high urgency, Warning is Relay Mainnet low urgency,
Devnet is Relay Devnet. Grafana redacts the keys, so before step 2, confirm in the sovlabs
PagerDuty UI (Service > Integrations) that each sovlabs service has exactly one Grafana
integration.

No Grafana rule routes to Relay Oracle or Relay Hyperlane Bridge today. The Hyperlane rules
are paused and go only to Slack. Their Celestia keys exist, but this procedure doesn't need
them.

## 1. Get the routing keys

Option A: from the Terraform state, with AWS credentials for the `tf-state-scw` bucket
(read-only):

```fish
cd infrastructure/terraform/environments/pagerduty/sovereign
terragrunt output -json alertmanager_routing_keys
```

Option B: in the Celestia PagerDuty UI (EU account), open each service, go to
**Integrations**, select **Alertmanager**, and copy the **Integration Key**.

## 2. Add the Celestia integration to each contact point

Do this for each of the three rows in the mapping table. You need Editor or Admin in Grafana.

1. Go to **Alerting > Contact points** and click **Edit** on the contact point.
2. Click **Add contact point integration**. Leave the existing integrations untouched.
3. Set **Integration** to `PagerDuty`.
4. Set **Integration Key** to the routing key from the table.
5. Set **Severity** as shown in the table: leave it empty for Critical, or use `warning`.
6. Open **Optional PagerDuty settings** and set **URL** to
   `https://events.eu.pagerduty.com/v2/enqueue`. This setting is mandatory. Grafana's default
   endpoint is the US one (`events.pagerduty.com`), which answers `202` for an EU key and then
   silently drops the event.
7. Leave **Disable resolved message** unchecked. The Celestia services have no auto-resolve
   timeout, so PagerDuty incidents close only when Grafana sends a resolve.
8. Click **Save contact point**.

## 3. Test

Each integration on the contact point edit page has a **Test** button. The test sends a firing
alert and no resolve, so it opens a real incident.

1. Test the two Non-emergency integrations (Warning and Devnet) first. Each should open a
   low-urgency incident on the matching Celestia service, which notifies but does not page.
2. Test the Emergency integration (Critical) only after warning the Relay Mainnet on-call,
   because it pages the L1 on-call.
3. Resolve every test incident by hand in PagerDuty.
4. Open **Alerting > Contact points**. Each new integration should show no delivery error.
   A `202` to the wrong region does not count as an error, so the incidents from steps 1 and 2
   are the real proof that delivery works.

## Rollback

Edit the contact point, delete the PagerDuty integration whose URL is the EU endpoint, then
save.

## Cutover (later)

When the sovlabs account is retired, delete the integration without a URL (the sovlabs one)
from each of the three contact points. This step doesn't change routing.
