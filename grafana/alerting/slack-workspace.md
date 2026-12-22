# Route Grafana alerts to a new Slack workspace

This procedure sends Sovereign Grafana alerts (http://grafana.sov-obs.xyz:3000, Grafana 11.6)
to channels in a new Slack workspace.

It only adds configuration, in the same way as `celestia-pagerduty.md`. Each existing Slack
integration gets a Slack integration next to it for the new workspace. Notification policies,
alert rules, and the old Slack and PagerDuty integrations stay as they are. Until you cut over,
every alert reaches both workspaces.

## Mapping

Four contact points hold a Slack integration, all of them incoming webhooks. Current state is
in `grafana-export/alerting/contact-points-export.yaml`.

| Contact point (existing)      | What reaches it today                                                                      | Old Slack integration uid | Extra setting             |
|-------------------------------|--------------------------------------------------------------------------------------------|---------------------------|---------------------------|
| `Sovereign Slack`             | Default route: everything without a more specific route, plus every `relay-devnet-01` alert (route with `continue`) | `df6km6vpdxj40d`          | username `grafana-alert`  |
| `PagerDuty Alerts (Critical)` | `deployment_name=relay-mainnet-01`, and folder Sovereign Rollups with no `deployment_name` | `cf6kmfzk65l34c`          | none                      |
| `PagerDuty (Warning)`         | `relay-mainnet-01` + `severity=warning`, and the Sovereign Infra disk rule                 | `ef6kmfcv8v20wf`          | none                      |
| `PagerDuty Relay Devnet`      | `deployment_name=relay-devnet-01`                                                          | `cg33imfi5eoe8f`          | none                      |

Grafana redacts webhook URLs, so the export doesn't show which channel each one posts to.
To find out, click **Test** on each old Slack integration and see which old channel receives
the test message. Then pick or create the matching channel in the new workspace.

Devnet alerts currently post twice: once through `Sovereign Slack` and once through
`PagerDuty Relay Devnet`. If you mirror both integrations, the new workspace gets the same
duplicate.

## 1. Create the webhooks in the new workspace

1. Go to https://api.slack.com/apps, click **Create New App**, choose **From scratch**, name the
   app `grafana-alert`, and pick the new workspace.
2. Open **Incoming Webhooks** and turn on **Activate Incoming Webhooks**.
3. Click **Add New Webhook to Workspace** once per target channel. Each webhook is tied to one
   channel. Copy each `https://hooks.slack.com/services/...` URL.

App webhooks ignore Grafana's **Username** and icon overrides; Slack shows the app's name and
icon instead. That is why the app is named `grafana-alert`.

## 2. Add the new Slack integration to each contact point

Do this for each of the four rows in the mapping table. You need Editor or Admin in Grafana.

1. Go to **Alerting > Contact points** and click **Edit** on the contact point.
2. Click **Add contact point integration**. Leave the existing integrations untouched.
3. Set **Integration** to `Slack`.
4. Set **Webhook URL** to the new channel's webhook URL. Leave **Recipient** and **Token**
   empty.
5. Optionally copy the extra setting from the table. For **Username**, see the note in step 1.
6. Leave **Disable resolved message** unchecked, so the channel also shows when an alert
   resolves, as it does today.
7. Click **Save contact point**.

## 3. Test

1. On the contact point edit page, click **Test** next to the new Slack integration. The test
   message should arrive in the new channel.
2. Don't press the contact point-wide **Test**. It would also hit the PagerDuty integrations on
   the `PagerDuty ...` contact points and open incidents.
3. Open **Alerting > Contact points**. Each new integration should show no delivery error. A
   revoked or mistyped webhook shows up there as an error.

## Rollback

Edit the contact point, delete the Slack integration you added, then save.

## Cutover (later)

When the old workspace is retired, delete the old Slack integration from each of the four
contact points. The UI hides webhook URLs, so if you can't tell the two Slack integrations
apart, click **Test** on each and see which workspace receives the message. This step doesn't
change routing.
