# 2026 Indiana Primary Election (May 5, 2026) source files

Collected 2026-12-05 from official county clerk / election board websites and state sources (details per county). All files verified by `file` signature. Counties rotated many primary files off their sites, so provenance varies more than for the general collection.

Key notes:
- **[state ENR]** = county posts no downloadable file; data extracted verbatim from the official Indiana SOS election-night-reporting archive export: https://enr.indianavoters.in.gov/archive/2026Primary/download/AllOfficeResults.csv (43 MB, certified, `DataEntryLevelName=Precinct` rows for most counties). Official statewide certified data, not county-published documents. Two forms: `<county> primary precinct-level results.csv` (precinct rows) or `primary summary results.csv` where the export only carries countywide (Locality) rows for that county.
- **[Wayback]** = file was deleted/removed from the site; obtained via a web.archive.org capture of the official URL.
- **[merged]** = county publishes one file per precinct, downloaded and concatenated in county order (all county-official files).
- **[split]** = county posted one combined PDF; saved here as separate summary/precinct files cut from it.
- Several files are scanned image PDFs with no text layer (OCR needed): Blackford, DeKalb (all), Franklin, Hancock, Marshall (both), Morgan (summary), Ohio (both), Posey, Pulaski, Rush (both), Scott, Steuben (both), Wells (both), Vermillion, Henry (summary), Jackson (summary), LaGrange (summary).

| County | Files | Sources |
|---|---|---|
| Adams | precinct, summary | co.adams.in.us/DocumentCenter/View/48012/2026-Primary-Election-Precinct-Summary-Report ; summary: View/48011 |
| Allen | precinct, summary | allencounty.in.gov/DocumentCenter/View/14326/2026-Primary-Office-Detail-Report-PDF ; summary: View/14300 (Cloudflare site; fetched with http1.1 + browser headers) |
| Bartholomew | summary only | ES&S Election Summary Report [Wayback] from barthomew.in.gov/election-results.html capture (20260608170934); county rebuilt site and removed its 2026 primary files |
| Benton | summary only | [state ENR] (Locality-level only — no precinct detail exists in the state export; county site shows only general results) |
| Blackford | precinct only | blackfordcounty.com/DocumentCenter/View/370/2026-Primary-Election-Precinct-Summary (361 pp scanned) |
| Boone | precinct, summary | boonecounty.in.gov/wp-content/uploads/2026/05/precinctx2-2026.pdf ; summary: …/2026-primary-final.pdf |
| Brown | summary only | [state ENR] (Locality-level rows) |
| Carroll | precinct | [state ENR] (834 precinct rows) |
| Cass | precinct, summary | in.gov/counties/cass/files/Cass-County-2026-Primary-Official-Precinct-Level-Results.pdf ; summary: …/2026-Primary-Certified-Cumulative-Results.pdf (signed canvass scan) |
| Clark | precinct | [state ENR] (4,430 precinct rows) |
| Clay | precinct | in.gov/counties/clay/files/2026PRIPrecinctSummaryReportAFTERProv.pdf |
| Clinton | precinct | [state ENR] (2,027 precinct rows) |
| Crawford | precinct | [state ENR] |
| Daviess | precinct, summary | daviess.org/DocumentCenter/View/2826/2026-Primary-Precinct-Summary-Report ; summary: View/2825 (certified) (Cloudflare site; http1.1 + browser headers) |
| Dearborn | summary only (party-hosted) | dearborncountygop.com/wp-content/uploads/2026/05/2026-Official-Primary-Results.pdf — ⚠️ the county government posts nothing; this is the official Electionware results document hosted on the county REPUBLICAN PARTY site |
| Decatur | precinct, summary | decaturcounty.in.gov Download Manager: /download/2026-primary-precinct-summary-report/ and /download/2026-election-results/ (session-tokened; fetch via /election/results/ page) |
| DeKalb | precinct [merged = 39 files kept individually: `…results <Precinct>.pdf`], summary | co.dekalb.in.us Document Center ?view=item&id=9954-9992, 10004-10008 (per-precinct scans, kept as 39 individual files rather than merged) ; summary: co.dekalb.in.us/egov/documents/1778025666_6813.pdf |
| Delaware | precinct [78 per-precinct HTML files `…results <NN>.html`], summary | official results site dcelectionday.com/20261Primary/HTML/ (county main site 403s bots) |
| Dubois | precinct [40 per-precinct PDFs `…results <Precinct>.pdf`], summary | www.duboiscountyin.org "Departments/Clerk/Election Results/2026 Election Results/" folder |
| Elkhart | summary only | CEB-24 canvass PDF [Wayback] via existing web.archive.org capture (clerk.elkhartcounty.com is Cloudflare-blocked to all clients incl. Save-Page-Now); no precinct-level primary file was published |
| Fayette | summary only | co.fayette.in.us summary PDF (image PDF; vote-center county, no precinct report) |
| Floyd | precinct, summary | precinct: [Wayback] capture 20260508105550 of floydcountyclerk.org (file since removed); summary: official final on clerk site download-file?path= endpoint |
| Fountain | precinct, summary | www.fountaincounty.net/DocumentCenter/View/623 and /624 (county migrated CMS mid-year; old egov links dead) |
| Franklin | precinct only | franklincounty.in.gov/wp-content/uploads/2026/05/doc00128220260506071242.pdf |
| Fulton | summary only | co.fulton.in.us/DocumentCenter/View/1380 (official cumulative, countywide rows only — county posted no 2026 primary precinct file) |
| Gibson | precinct, summary | gibsoncounty-in.gov/wp-content/uploads/2026/06/ (official canvass per-precinct + cumulative) |
| Grant | precinct (PARTIAL: 22 of 63), summary | clerk.grantcounty27.us deleted all 2026 files; recovered [Wayback] from July 2026 crawl (per-precinct HTML pages, `…results <NN>.html`; precints 14 and 57 were only captured with stale 2022 content and discarded) |
| Greene | precinct only | co.greene.in.us/egov/documents/1778026619_4047.pdf (separate results doc id 6161 exists but is not served by the site) |
| Hamilton | precinct, summary | hamiltoncounty.in.gov/DocumentCenter/View/32134 (certified final office detail) ; summary: View/32132 |
| Hancock | precinct, summary | hancockin.gov/DocumentCenter/View/3118 (official post-canvass precinct report) |
| Harrison | precinct, summary | in.gov/dA/1c9732f5ad/Precinct-Results-5-15-2026-03-24-02-PM.pdf?language_id=1 ; summary: in.gov/dA/7dbe733901/Canvass-Results-5-15-2026-03-24-25-PM.pdf |
| Hendricks | precinct, summary | co.hendricks.in.us/egov/documents/1779119930_95185.pdf (MicroVote office detail by precinct) ; summary: …/1779119861_26718.pdf (unlinked from site; URLs via Wayback of county doc set) |
| Henry | precinct, summary | precinct: [state ENR] (41 precincts) ; summary: henrycounty.in.gov/DocumentCenter/View/920 (scan) |
| Howard | precinct, summary | in.gov/counties/howard/files/upl/elections/2026/primary/Official-Precinct-Summary.pdf ; summary: Official-Results-Summary.pdf (same dir) |
| Huntington | precinct, summary (vote-center level) | precinct: [state ENR] (county deleted its results tree) ; summary: [Wayback] 20260506085503 capture of huntington.in.us primary ElectionSummary page (per vote center, not per precinct — per-precinct pages were never archived) |
| Jackson | precinct, summary | precinct: [state ENR] (30 precincts) ; summary: https://www.jacksoncounty.in.gov/Unofficial%20Results%20-%20Final.pdf (scan; linked page 404s, file at site root) |
| Jasper | precinct, summary | jaspercountyin.gov election-results/2026/596-precinct-by-precinct-report-2026/file ; summary: …/595-election-summary-final-2026-1/file |
| Jay | precinct [portal-derived], summary | centelect.com official ENR portal, election_id=CX2HwqDvVhh1Vuyz5fxP&unq=jayingov — precinct tables scraped from per-position pages into CSV; summary: portal landing page HTML |
| Jefferson | precinct, summary (election-night) | jeffersoncounty.in.gov/DocumentCenter/View/2702 ; summary: View/2701 (no canvass version was ever posted) |
| Jennings | precinct | [state ENR] (22 precincts) |
| Johnson | precinct, summary | johnsoncounty.in.gov egov document center: view=item;id=4752 (office detail) ; summary: id=4763 (post-cure version) |
| Knox | precinct, summary (election-night) | precinct: [state ENR] (26 precincts) ; summary: cdn.prod.website-files.com/679a8e8b7ced4573d58ead2f/69fa794e8fd6cebf495a7481_Final.pdf (county Webflow site; only the election-night version was ever posted) |
| Kosciusko | precinct, summary | kosciusko.in.gov egov document center: view=item&id=4182 (Results by Precinct – Final) ; summary: id=4183 |
| LaGrange | precinct, summary | precinct: [state ENR] (state spells it "Lagrange") ; summary: lagrangecounty.org/egov/apps/document/center.egov?view=item&id=2111 (scan) |
| Lake | precinct [state ENR], summary | precinct: [state ENR] (342 precincts — county's 92 per-precinct HTML pages were removed from the live site) ; summary: [Wayback] 20260507082933 capture of lakecountyin.gov Lake_ElecSumm_all.htm (per vote center) |
| LaPorte | precinct [portal-derived], summary | CSV parsed from the county's 92 still-live official PrecinctSummary HTML pages: laporteco.in.gov/Elections/ElectionResults/2026Primary/ (menu.htm lists all) ; summary: laporteco.in.gov/wp-content/uploads/2026/05/INLAPP26_ElectionSummary.pdf |
| Lawrence | summary only | [state ENR] (Locality-level only — no precinct detail exists in the state export; vote-center county) |
| Madison | precinct, summary | madisoncounty.in.gov/_files/ugd/5a2bef_6a7cf809073f4beea5e96736d2bf5b12.pdf ; summary: …5a2bef_017334634a8f44d8986e4b2fddfcf5a0.pdf (unlinked from live page; URLs via Wayback of the county results page, files fetched live) |
| Marion | precinct | official IndyGIS Portal CSV: gis.indy.gov/portal/sharing/rest/content/items/51db465946dd477183f0181a2c4f4d8f/data (indy.gov election API serves only the November general) |
| Marshall | precinct, summary | co.marshall.in.us egov document center: view=item&id=1655 (precinct report) ; summary: id=1650 (both image scans) |
| Miami | precinct, summary (HTML) | miamicountyin.gov/DocumentCenter/View/2429 ("PrecinctSummaryAll") ; summary: View/2430 (CivicPlus serves these as PDF-rendered HTML only) |
| Monroe | precinct | [state ENR] (83 precincts; co.monroe.in.us unreachable — TLS cert expired) |
| Montgomery | precinct | [state ENR] (27 precincts; county retired its old results site) |
| Morgan | precinct, summary | precinct: [state ENR] (46 precincts) ; summary: morgancounty.in.gov/DocumentCenter/View/637 (scan) |
| Newton | precinct [state ENR], summary | precinct: [state ENR] (19 precincts) ; summary: newtoncounty.in.gov/egov/apps/document/center.egov?view=item&id=1133 (contest-level "Unofficial Final") |
| Noble | precinct (HTML) | in.gov/counties/noble/election-info/historical-election-info/2026-primary-election-by-precinct/ (report embedded in page) |
| Ohio | precinct [merged], summary | 3 county PDFs: ohiocountyin.gov/PDF/2026%20Primary%20Election%20Election%20Results%20Precincts%20{1-5,6-8,9-11}.pdf ; summary: …/2026/05/2026-Primary-Election-Election-Results-Cumulative.pdf (both scans) |
| Orange | precinct | [state ENR] (22 precincts) |
| Owen | summary only | [state ENR] (Locality-level only — no precinct detail exists in the state export) |
| Parke | precinct | [state ENR] (17 precincts) |
| Perry | precinct | [state ENR] (19 precincts) |
| Pike | precinct (HTML) [portal-derived], summary | centelect.com election_id=VXMkDBe9Umci75cIjTgG&unq=pikeingov — 40 per-contest server-rendered pages merged; summary: pikecounty.in.gov/Documents/Elected%20Official%20Offices/Clerk/Election%20Results/2026%20Primary%20Election%20Results.pdf |
| Porter | precinct, summary (json) | official EnhancedVoting API: app.enhancedvoting.com/results/public/api/elections/porter-county-in/PrimaryMay052026 (+ /data/ballot-item/<id>) |
| Posey | summary only | poseycountyin.gov/wp-content/uploads/2026/05/2026-Posey-County-Primary-Election-Results-050526.pdf (scan; no precinct file published) |
| Pulaski | summary only | pulaskionline.org/wp-content/uploads/2026/05/2026-Primary-Final0001.pdf (page now 404; URL recovered via Wayback CDX, file fetched live) |
| Putnam | precinct (HTML) [portal-derived], summary | centelect.com election_id=SWQHKWNqdS07UgVwmq0c&unq=puingov — 46 per-contest pages merged; summary: portal landing page (co.putnam.in.gov just links the portal) |
| Randolph | summary only | [state ENR] (Locality-level only — no precinct detail exists in the state export; old county domain is dead) |
| Ripley | — | nothing found (live site lists only the general; no Wayback captures of a primary results file) |
| Rush | precinct, summary | rushcounty.in.gov/wp-content/uploads/2026/05/Precinct-Summary-Report.pdf ; summary: …/Election-Summary-7.pdf (both scans; unlinked from results page, URLs via Wayback CDX) |
| Scott | summary only | scottcounty.in.gov/DocumentCenter/View/1157 ("2026-Primary-Election-Night-Results") |
| Shelby | summary only | [state ENR] (Locality-level only — no precinct detail exists in the state export; county posts no election docs) |
| Spencer | precinct | [state ENR] (24 precincts) |
| St. Joseph | precinct, summary | sjcindiana.gov/DocumentCenter/View/71641/2026-Primary-Official-Results-by-Precinct-?bidId= ; summary: View/71597 [Wayback] (site 403s all automated clients) |
| Starke | precinct [merged], summary | 21 per-precinct PDFs: starke.in.gov/wp-content/uploads/2026/05/2026-Primary-Election-<Precinct>.pdf ; summary: …/2026-Primary-Election-Summary-Report.pdf |
| Steuben | precinct, summary | co.steuben.in.us/2026%20PRIMARY%20LONG.pdf ; summary: /2026%20PRIMARY%20SHORT.pdf (clerk page: steubencounty.in.gov/departments/clerk/election_results.php) |
| Sullivan | precinct | [state ENR] (20 precincts; county posts nothing) |
| Switzerland | precinct, summary | in.gov/counties/switzerland/files/SWITZERLAND-RESULTS-BY-PRECINCT.pdf ; summary: …/SWITZERLAND-UNOFFICIAL-2026-PRIMARY-RESULTS.pdf |
| Tippecanoe | precinct, summary | tippecanoe.in.gov/DocumentCenter/View/53338 (certified Results by Precinct) ; summary: View/53339 |
| Tipton | precinct [split], summary [split] | one combined official PDF: tiptongov.com/egov/documents/1778183739_29616.pdf (DocumentCenter item 3306) — split: pages 1-8 = Election Summary Report (summary), pages 9-70 = Precinct Summary Report (precinct) |
| Union | summary only | in.gov/dA/e6d1981112/2026-Primary-Election-Results.pdf (county-hosted on its in.gov state pages; no precinct file) |
| Vanderburgh | precinct, summary | evansvillegov.org/egov/documents/1778764383_58888.pdf (391 pp, 135 precincts) ; summary: …/1778764295_24025.pdf |
| Vermillion | summary only | vermilliongov.us/wp-content/uploads/2026/05/2026-Final-Results.pdf (scan) |
| Vigo | summary only | vigocounty.in.gov/egov/apps/document/center.egov?view=item&id=6639 (unofficial final canvass) |
| Wabash | precinct, summary (HTML) | clerk.wabashcounty85.us/custom/00000185/elections/election2026p/WABASH_PRECSUMM_-1.HTM ; summary: …/Wabash_ElecSumm_all.htm |
| Warren | — | nothing found (no 2026 primary results ever posted; no Wayback captures) |
| Warrick | precinct [merged], summary | 53 per-precinct PDFs: warrickcountymeetings.vivabove.com/warrickcountyelectionresults/2026%20Spring/<Precinct>.pdf ; summary: irp.cdn-website.com/f8f2d6dc/files/uploaded/2026PrimaryFINAL_CERTIFICATION.pdf (both linked from warrickcounty.gov/2026-election-results/) |
| Washington | — | nothing found (site lists only 2023/2024 files; no Wayback captures) |
| Wayne | precinct (HTML) [merged], summary | 59 clerk report pages merged: co.wayne.in.us/clerk/voters_archive/primary2026/PrecinctResults/reports/<n>.html (stale 2022 pages interleaved in that folder were filtered by Run Date=05/05/2026) ; summary: co.wayne.in.us/clerk/voters_archive/primary2026/Cumulative.html |
| Wells | precinct, summary | wellscounty.org/wp-content/uploads/2026/05/Precinct_Report_P26.pdf ; summary: …/Final-Election-Results-26-primary.pdf (both scans) |
| White | precinct, summary | in.gov/counties/white/files/2026-primary-results/WC91-P26-Precinct-Summary.pdf ; summary: …/Election_Summary_Report_743.pdf |
| Whitley | precinct, summary | whitleycounty.in.gov/egov/apps/document/center.egov?view=item&id=7983 ; summary: id=7976 |

## Counties with no 2026 primary files at all
Ripley, Warren, Washington

## Coverage summary
- 71 counties have precinct-level files (incl. Grant's 22-of-63 partial from the only surviving capture); 21 are summary-only; 3 have nothing.
