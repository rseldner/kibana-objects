# kibana-objects

Just a place to toss saved searches, visualizations, alerts, etc...

|filename|description|comment|tested version|
|---|---|---|---|
|Crawl Logs Discover.ndjson| Saved Search + Index Pattern for viewing Enterprise Search App Search Crawler Logs| Import, jump over to Discover, Open "Crawl Logs - 1"| 8.0.0|
|Crawl Logs Dashboard.ndjson| Dashboard Enterprise Search App Search Crawler Logs|Import, jump over to Dashboards, Open "Crawl Dashboard - 1"| 8.3.0|
|ilm_rollover_dates.ndjson|ILM Rollover Rates |Data view and example heatmap showing rollover frequency per alias/datastream [source gist](https://gist.github.com/rseldner/57517403ca9255576a0651e91a83fff8)|8.8+|
|kibana_analytics_field_usage.ndjson|Kibana Analytics Field Usage|data view and example dashboard field usage per saved object [source gist](https://gist.github.com/rseldner/ce239132959946888e790818104a5da8). see [kibana_analytics_field_usage.md](https://github.com/rseldner/kibana-objects/blob/main/kibana_analytics_field_usage.md) for details.  |8.19+|
|ece_disk_io_dashboard.ndjson|ECE Disk IO Dashboard v0.5|Allocator disk I/O (`system.diskio.iostat.*`, CPU iowait, load) from the ECE logging-and-metrics cluster, split per `agent.hostname`. Legacy line visualizations with a single threshold line each; Lens conversion and revised warning/critical thresholds still pending. Import, then open "ECE - Disk IO Dashboard v0.5". [source gist](https://gist.github.com/rseldner/870f52515fd41eb8838f50caa3842158)|7.17 (ECE 3.7.3 L&M); untested on ECE 3.8+ / 8.x|
|ece_disk_io_dashboard_lens.ndjson|ECE Disk IO Dashboard v0.6 (Lens)|Lens version of the v0.5 dashboard above: 13 Lens charts, same layout, warning and critical reference lines (proposed ECE allocator thresholds), updated threshold table. Legacy input controls and markdown panels unchanged. Import, then open "ECE - Disk IO Dashboard v0.6 (Lens)". Needs `system.diskio.iostat.*` collected by Metricbeat (not present on the ECE 4.x / 8.19 system cluster; use the counters version below). [source gist](https://gist.github.com/rseldner/870f52515fd41eb8838f50caa3842158)|8.19.23 (imported and rendered with synthetic data)|
|ece_disk_io_dashboard_lens_counters.ndjson|ECE Disk IO Dashboard v0.7 (Lens, diskio counters)|Same layout and thresholds as v0.6, but computes await, utilization, queue size, service time, IOPS, throughput and request size from the raw cumulative `system.diskio.*` counters (`counter_rate`), so it does **not** need `system.diskio.iostat.*`. Series are split per host and device (runtime field `host_device`) using `host.name`. Import, then open "ECE - Disk IO Dashboard v0.7 (Lens, diskio counters)". [source gist](https://gist.github.com/rseldner/870f52515fd41eb8838f50caa3842158)|8.19.23 (synthetic counters with known rates; values checked against ground truth)|
|api_keys_security_index.ndjson|API Keys from the `.security` index (KB [Option 2](https://support.elastic.co/knowledge/31b8fa98))|Data view on `.security` (`creation_time`), saved search "API Keys (.security)" and dashboard "API Keys - state from .security". Adds runtime fields `key_status` (active / active (no expiry) / expired / invalidated) and `days_until_expiry`, and hides `api_key_hash`. **Unsupported workaround:** `.security` is an internal system index. Needs `read` + `view_index_metadata` on `.security` with `allow_restricted_indices: true`. Dashboard time range is the last 5 years because `creation_time` is the time field.|8.19.23 (superuser and a least-privilege role)|
|transform_notifications_monitoring.ndjson|Transform monitoring across local + remote clusters (KB [243eb275](https://support.elastic.co/knowledge/243eb275))|Data view on `.transform-notifications-read` plus `remote-*:` (CCS), saved search of non-info events, and dashboard "Transform monitoring (local + remote clusters)": errors/warnings over time and by cluster, and a per-transform state table (cluster, latest level, last event, error and warning counts). Runtime field `remote_cluster` labels local docs `(local)` (the KB script labels them with the index name when the local cluster is included). **Internal alias, subject to change.** Edit the `remote-*` pattern to match your cluster aliases. Shows event history, not live state; use the transform stats/health APIs for that.|8.19.23 (local + 1 remote via CCS, synthetic failing transforms)|

# Screenshots

<details>
  <summary>
Crawl Logs Dashboard
  </summary>
  
![image](https://user-images.githubusercontent.com/19536095/176765041-8eacb5d4-e0da-4a07-99e5-7a8180818d95.png)
  
</details>



<details>
  <summary>
Kibana Analytics Field Usage
      </summary>
  
<img width="1814" height="825" alt="image" src="https://github.com/user-attachments/assets/aa4ab3cd-a8bd-477a-a6ac-1fea92b704ff" />

</details>

    
<details>
  <summary>
ILM Rollover Rates:
      </summary>

  
<img width="1098" height="523" alt="image" src="https://github.com/user-attachments/assets/a7924dfb-f652-417a-8a3b-16e1d72e7225" />

</details>

<details>
  <summary>
ECE Disk IO Dashboard v0.6 (Lens) (synthetic data, Kibana 8.19.23)
      </summary>

![ECE Disk IO Dashboard v0.6 (Lens)](images/ece_disk_io_dashboard_lens.png)

</details>

<details>
  <summary>
API Keys from the .security index
      </summary>

![API Keys dashboard](images/api_keys_security_index.png)

</details>

<details>
  <summary>
Transform monitoring (local + remote clusters)
      </summary>

![Transform monitoring dashboard](images/transform_notifications_monitoring.png)

</details>

<details>
  <summary>
ECE Disk IO Dashboard v0.7 (Lens, diskio counters)
      </summary>

![ECE Disk IO Dashboard v0.7](images/ece_disk_io_dashboard_lens_counters.png)

</details>
