# Grafana export (read-only snapshot of http://grafana.sov-obs.xyz:3000)

Taken with a service account token that lacks admin rights. Not captured (HTTP 403):
org preferences/users, teams, service accounts, server settings, folder & dashboard
permissions, dashboard version history. Secrets are redacted by Grafana
(contact point URLs/keys, datasource passwords/tokens): re-supply them in your IaC.

- alerting/*.yaml  : provisioning-format exports (rules, contact points, policies, mute timings)
- alerting/*.json  : same data via the provisioning API, plus raw alertmanager config
- dashboards/      : full dashboard JSON (`dashboard` + `meta.folderUid`); _search.json maps folders
- datasources/     : full datasource definitions (jsonData, secureJsonFields = which secrets exist)
- folders/, library-elements/, misc/, org/ : the rest
