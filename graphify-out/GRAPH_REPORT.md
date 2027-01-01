# Graph Report - Claude  (2026-12-26)

## Corpus Check
- Corpus is ~31,554 words - fits in a single context window. You may not need a graph.

## Summary
- 429 nodes · 1014 edges · 10 communities
- Extraction: 89% EXTRACTED · 11% INFERRED · 0% AMBIGUOUS · INFERRED: 108 edges (avg confidence: 0.87)
- Token cost: 613,054 input · 0 output

## Community Hubs (Navigation)
- Queens 45 Homepage und SEO
- BigQuery Grundlagen
- Google Ads API Quickstart
- Analytics Data API
- Analytics Admin API
- Data Manager Datenimport
- Google Ads MCP und Diagnose
- Data Manager Setup
- Admin API v1alpha Funktionen
- BigQuery Zugriff und Sicherheit

## God Nodes (most connected - your core abstractions)
1. `Google Analytics Admin API` - 23 edges
2. `Application Default Credentials (ADC)` - 20 edges
3. `Admin API v1alpha` - 19 edges
4. `Sektion 4: Räume` - 16 edges
5. `BetaAnalyticsDataClient` - 15 edges
6. `Google Ads MCP Server` - 13 edges
7. `AnalyticsAdminServiceClient` - 13 edges
8. `Quick Wins (diese Woche)` - 13 edges
9. `OAuth2 Client ID and Client Secret` - 11 edges
10. `OAuth2 Refresh Token` - 11 edges

## Surprising Connections (you probably didn't know these)
- `Goldene 20er / Berliner Ballhaus-Flair` --semantically_similar_to--> `Landingpage Geburtstag / Motto-Party 20er Jahre`  [INFERRED] [semantically similar]
  homepage-entwurf/index.html → seo/queens45-seo-audit-2026-11-16.md
- `Sektion 8: Kontakt` --conceptually_related_to--> `On-Page-Probleme der Kontaktseite`  [AMBIGUOUS]
  homepage-entwurf/index.html → seo/queens45-seo-audit-2026-11-16.md
- `Großer Saal: Bankett mit Bühne und Weihnachtsbaum` --conceptually_related_to--> `Landingpage Firmenfeier / Weihnachtsfeier`  [INFERRED]
  homepage-entwurf/bilder/grosser-saal-bankett.webp → seo/queens45-seo-audit-2026-11-16.md
- `Festtafel mit grünen Stühlen, Kronleuchtern und blauen Blumen (Champagner-Bar?)` --conceptually_related_to--> `Champagner-Bar`  [AMBIGUOUS]
  homepage-entwurf/bilder/champagner-bar.webp → homepage-entwurf/index.html
- `Festtafel mit grünen Stühlen, Kronleuchtern und blauen Blumen (Champagner-Bar?)` --conceptually_related_to--> `Grüner Salon`  [AMBIGUOUS]
  homepage-entwurf/bilder/champagner-bar.webp → homepage-entwurf/index.html

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **Data Manager Client and Utility Library Setup per Language** — claude_skills_data_manager_api_setup_references_python, claude_skills_data_manager_api_setup_references_java, claude_skills_data_manager_api_setup_references_node, claude_skills_data_manager_api_setup_references_php, claude_skills_data_manager_api_setup_references_dotnet, claude_skills_data_manager_api_setup_skill_data_manager_utility_library [INFERRED 0.95]
- **Data Manager Asynchronous Ingestion Flow** — claude_skills_data_manager_api_audience_ingestion_skill_ingestionserviceclient, claude_skills_data_manager_api_audience_ingestion_skill_destination_object, claude_skills_data_manager_api_audience_ingestion_skill_ingestaudiencemembersrequest, claude_skills_data_manager_api_event_ingestion_skill_ingesteventsrequest, claude_skills_data_manager_api_audience_ingestion_skill_validate_only_option, claude_skills_data_manager_api_audience_ingestion_skill_fieldwarning, claude_skills_data_manager_api_audience_ingestion_skill_retrieve_request_status_diagnostics [INFERRED 0.95]
- **BigQuery Real-Time Change Processing** — claude_skills_bigquery_basics_references_continuous_queries, claude_skills_bigquery_basics_references_change_history_appends_function, claude_skills_bigquery_basics_references_change_history_changes_function, claude_skills_bigquery_basics_references_continuous_queries_export_data_statement, claude_skills_bigquery_basics_references_continuous_queries_reverse_etl, claude_skills_bigquery_basics_references_continuous_queries_pub_sub [INFERRED 0.85]
- **Client Library Quickstart Tracks** — claude_skills_google_ads_api_quickstart_references_python_get_campaigns_py, claude_skills_google_ads_api_quickstart_references_java_getcampaigns_java, claude_skills_google_ads_api_quickstart_references_dotnet_program_cs, claude_skills_google_ads_api_quickstart_references_php_get_campaigns_php, claude_skills_google_ads_api_quickstart_references_ruby_get_campaigns_rb, claude_skills_google_ads_api_quickstart_references_perl_get_campaigns_pl [INFERRED 0.95]
- **Google Ads API Credential Set** — claude_skills_google_ads_api_quickstart_skill_google_cloud_project_with_google_ads_api_access, claude_skills_google_ads_api_quickstart_skill_oauth2_client_id_and_client_secret, claude_skills_google_ads_api_quickstart_skill_oauth2_refresh_token, claude_skills_google_ads_api_quickstart_skill_client_customer_id, claude_skills_google_ads_api_quickstart_skill_login_customer_id [EXTRACTED 1.00]
- **Partial Mutate Tools Using Propose-and-Confirm** — claude_skills_google_ads_api_mcp_setup_references_tools_assets_create_asset, claude_skills_google_ads_api_mcp_setup_references_tools_assets_upload_video_asset, claude_skills_google_ads_api_mcp_setup_references_tools_labels_manage_labels, claude_skills_google_ads_api_mcp_setup_references_tools_labels_manage_label_associations, claude_skills_google_ads_api_mcp_setup_references_tools_propose_and_confirm_safety_workflow [EXTRACTED 1.00]
- **Admin API Client Libraries** — claude_skills_google_analytics_admin_api_basics_references_python_google_analytics_admin_package, claude_skills_google_analytics_admin_api_basics_references_java_com_google_cloud_google_cloud_analytics_admin_package, claude_skills_google_analytics_admin_api_basics_references_php_google_analytics_admin_package, claude_skills_google_analytics_admin_api_basics_references_nodejs_google_analytics_admin_package, claude_skills_google_analytics_admin_api_basics_references_go_cloud_google_com_go_analytics_admin_apiv1beta_package, claude_skills_google_analytics_admin_api_basics_references_dotnet_google_analytics_admin_v1beta_package, claude_skills_google_analytics_admin_api_basics_references_ruby_google_analytics_admin_v1alpha_package [EXTRACTED 1.00]
- **Data API Client Libraries** — claude_skills_google_analytics_data_api_basics_references_python_google_analytics_data_package, claude_skills_google_analytics_data_api_basics_references_java_com_google_cloud_google_cloud_analytics_data_package, claude_skills_google_analytics_data_api_basics_references_php_google_analytics_data_package, claude_skills_google_analytics_data_api_basics_references_nodejs_google_analytics_data_package, claude_skills_google_analytics_data_api_basics_references_go_cloud_google_com_go_analytics_data_apiv1beta_package, claude_skills_google_analytics_data_api_basics_references_dotnet_google_analytics_data_v1beta_package, claude_skills_google_analytics_data_api_basics_references_ruby_google_analytics_data_v1beta_package [EXTRACTED 1.00]
- **Google Analytics API Setup Flow** — claude_skills_google_analytics_admin_api_basics_skill_gcloud_cli, claude_skills_google_analytics_admin_api_basics_skill_analyticsadmin_googleapis_com, claude_skills_google_analytics_data_api_basics_skill_analyticsdata_googleapis_com, claude_skills_google_analytics_admin_api_basics_skill_application_default_credentials, claude_skills_google_analytics_admin_api_basics_skill_analytics_readonly_scope [INFERRED 0.85]
- **Acht Sektionen der Startseite** — homepage_entwurf_index_hero, homepage_entwurf_index_anlaesse, homepage_entwurf_index_hochzeit, homepage_entwurf_index_raeume, homepage_entwurf_index_ausstattung, homepage_entwurf_index_geschichte, homepage_entwurf_index_anfrage, homepage_entwurf_index_kontakt [EXTRACTED 1.00]
- **Raumangebot des Queens 45 BC** — homepage_entwurf_index_grosser_saal, homepage_entwurf_index_champagner_bar, homepage_entwurf_index_gruener_salon, homepage_entwurf_index_destille, homepage_entwurf_index_kapazitaeten [EXTRACTED 1.00]
- **Im Entwurf adressierte SEO-Befunde** — seo_queens45_seo_audit_2026_11_16_meta_description_leer, seo_queens45_seo_audit_2026_11_16_title_ohne_keyword, seo_queens45_seo_audit_2026_11_16_fehlendes_open_graph, seo_queens45_seo_audit_2026_11_16_fehlende_strukturierte_daten, seo_queens45_seo_audit_2026_11_16_buttons_ohne_link, seo_queens45_seo_audit_2026_11_16_fehlende_alt_texte, seo_queens45_seo_audit_2026_11_16_zoom_sperre, seo_queens45_seo_audit_2026_11_16_ladezeit_bilder [INFERRED 0.85]

## Communities (10 total, 0 thin omitted)

### Community 0 - "Queens 45 Homepage und SEO"
Cohesion: 0.07
Nodes (72): Festtafel mit grünen Stühlen, Kronleuchtern und blauen Blumen (Champagner-Bar?), Beleuchteter Eingang bei Nacht mit rotem Teppich, Runder Tisch mit goldenen Platztellern im Großen Saal, Großer Saal von oben: Bühne, runde und eckige Tische bei Kerzenlicht, Großer Saal: Bankett mit Bühne und Weihnachtsbaum, Großer Saal: Dinner bei Kerzenlicht mit Bar im Hintergrund, Logo Queens 45 BC – Event & Tagungslocation, Divi-Code-Modul der Startseite (+64 more)

### Community 1 - "BigQuery Grundlagen"
Cohesion: 0.06
Nodes (66): Usage Attribution, CLOUDSDK_METRICS_REQUEST_ATTRIBUTION, User-Agent Attribution Suffix, BigQuery Change History, APPENDS Function, _CHANGE_IS_FOR_UPDATE Column, _CHANGE_TIMESTAMP Column, _CHANGE_TYPE Column (+58 more)

### Community 2 - "Google Ads API Quickstart"
Cohesion: 0.10
Nodes (50): metadata_get_resource_metadata, Google Ads API .NET Setup Reference, Google.Ads.GoogleAds (.NET Client Library), GoogleAdsConfig, Program.cs, Google Ads API Java Setup Reference, ads.properties, com.google.api-ads:google-ads (Java Client Library) (+42 more)

### Community 3 - "Analytics Data API"
Cohesion: 0.10
Nodes (52): analytics.readonly OAuth scope, analyticsadmin.googleapis.com, Application Default Credentials (ADC), Google Cloud CLI (gcloud), Data API .NET Client Library Installation, Google.Analytics.Data.V1Beta, Data API Go Client Library Installation, cloud.google.com/go/analytics/data/apiv1beta (+44 more)

### Community 4 - "Analytics Admin API"
Cohesion: 0.08
Nodes (45): Admin API .NET Client Library Installation, Google.Analytics.Admin.V1Beta, NuGet, Admin API Go Client Library Installation, cloud.google.com/go/analytics/admin/apiv1beta, Go Modules, Admin API Java Client Library Installation, AdminApiDemo (+37 more)

### Community 5 - "Data Manager Datenimport"
Cohesion: 0.14
Nodes (38): Create an Audience (User List), linked-account Header, login-account Header, UserListServiceClient, Format User Data, Formatter, Data Manager API Audience Ingestion Skill, ConsentStatus (+30 more)

### Community 6 - "Google Ads MCP und Diagnose"
Cohesion: 0.13
Nodes (37): Google Ads API Account Performance Diagnostics Skill, change_event Resource, Conversion and Conversion Value Loss Workflow, customer_client Resource, Fallback When MCP Tools Are Unavailable, Identifying Active Client Accounts, Low Lead Flow Diagnostics Workflow, metrics.cost_micros (+29 more)

### Community 7 - "Data Manager Setup"
Cohesion: 0.13
Nodes (31): Service Account Impersonation, .NET Client and Utility Library Installation, Google.Ads.DataManager.Util, Google.Ads.DataManager.V1, Java Client and Utility Library Installation, com.google.api-ads:data-manager, com.google.api-ads:data-manager-util, Node Client and Utility Library Installation (+23 more)

### Community 8 - "Admin API v1alpha Funktionen"
Cohesion: 0.11
Nodes (20): Access Bindings, Admin API v1alpha, AdSense Links, Audiences, BigQuery Links, Calculated Metrics, Channel Groups, Data Streams (+12 more)

### Community 9 - "BigQuery Zugriff und Sicherheit"
Cohesion: 0.27
Nodes (9): BigQuery IAM & Security, Audit Logs, Authorized Views, BigQuery Service Agent, Column-Level Security, Customer-Managed Encryption Keys (CMEK), Data Masking, Row-Level Security (+1 more)

## Ambiguous Edges - Review These
- `Sektion 8: Kontakt` → `On-Page-Probleme der Kontaktseite`  [AMBIGUOUS]
  homepage-entwurf/index.html · relation: conceptually_related_to
- `Champagner-Bar` → `Festtafel mit grünen Stühlen, Kronleuchtern und blauen Blumen (Champagner-Bar?)`  [AMBIGUOUS]
  homepage-entwurf/bilder/champagner-bar.webp · relation: conceptually_related_to
- `Grüner Salon` → `Festtafel mit grünen Stühlen, Kronleuchtern und blauen Blumen (Champagner-Bar?)`  [AMBIGUOUS]
  homepage-entwurf/bilder/champagner-bar.webp · relation: conceptually_related_to

## Knowledge Gaps
- **56 isolated node(s):** `Developer Knowledge MCP Server`, `Continuous Query Service Account Authorization`, `Supported Stateful Operations`, `Gemini in BigQuery`, `Geospatial Analysis` (+51 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 57 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `BigQuery Basics Skill` connect `BigQuery Grundlagen` to `BigQuery Zugriff und Sicherheit`?**
  _High betweenness centrality (0.071) - this node is a cross-community bridge._
- **What connects `Developer Knowledge MCP Server`, `Continuous Query Service Account Authorization`, `Supported Stateful Operations` to the rest of the system?**
  _56 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Queens 45 Homepage und SEO` be split into smaller, more focused modules?**
  _Cohesion score 0.07382039573820395 - nodes in this community are weakly interconnected._
- **Why does `BigQuery IAM & Security` connect `BigQuery Zugriff und Sicherheit` to `BigQuery Grundlagen`, `Data Manager Setup`?**
  _High betweenness centrality (0.067) - this node is a cross-community bridge._
- **Should `BigQuery Grundlagen` be split into smaller, more focused modules?**
  _Cohesion score 0.057971014492753624 - nodes in this community are weakly interconnected._

### Low-confidence Hints
_AMBIGUOUS edges — the extractor was unsure. Verify before acting on these._

- **What is the exact relationship between `Sektion 8: Kontakt` and `On-Page-Probleme der Kontaktseite`?**
  _Edge tagged AMBIGUOUS (relation: conceptually_related_to) - confidence is low._
- **What is the exact relationship between `Champagner-Bar` and `Festtafel mit grünen Stühlen, Kronleuchtern und blauen Blumen (Champagner-Bar?)`?**
  _Edge tagged AMBIGUOUS (relation: conceptually_related_to) - confidence is low._