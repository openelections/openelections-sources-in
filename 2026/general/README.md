# 2026 Indiana General Election (Nov 3, 2026) source files

Collected 2026-12-05 from official county clerk / election board websites (and fallbacks noted per county). All files verified by `file` signature.

Convention: `2026 <County> County, IN precinct-level results.<ext>` and `2026 <County> County, IN summary results.<ext>`. Format is whatever the county officially publishes (PDF, HTML report, CSV, JSON, XLSX).

Key notes:
- **[merged]** = county publishes one file per precinct; those official PDFs/HTML pages were downloaded and concatenated (losslessly) in county order. All were county-official files.
- **[Wayback]** = site blocks automated clients (Cloudflare); file retrieved via archive.org Save-Page-Now of the official URL.
- **[state ENR]** = county posts no downloadable file; precinct-level data extracted verbatim from the official Indiana Secretary of State election-night-reporting export (enr.indianavoters.in.gov/site/download/AllOfficeResults.csv + AllRefResults.csv, Nov 2026 General, final) — official statewide certified data, not a county-published document.
- Several county files are scanned image PDFs with no text layer (needs OCR): Adams, Benton, Brown, Clark (summary), Jackson, Marshall (both), Posey, Scott (both), Miami, Montgomery.

| County | Files | Sources |
|---|---|---|
| Adams | precinct | https://www.co.adams.in.us/DocumentCenter/View/48119/2026-General-Election-Precinct-Summary-Report---Final |
| Allen | precinct, summary | https://in-allencounty.civicplus.com/DocumentCenter/View/15476/2026-General-Certified-Office-Detail-Report-PDF ; summary: https://in-allencounty.civicplus.com/DocumentCenter/View/15475/2026-General-Final-Results-PDF |
| Bartholomew | summary, precinct | summary: ES&S Election Summary Report HTML embedded in https://bartholomew.in.gov/index.php/government/voting-elections/voter-registration-office (extracted, image srcs rewritten) ; precinct: [state ENR] |
| Benton | precinct [merged], summary | 15 per-precinct PDFs via https://www.bentoncounty.in.gov/sample-ballots (Wix CDN) ; summary: https://3f7b7403-237b-4e7e-b745-d54981035e27.usrfiles.com/ugd/918579_cd317957369c4da697911e5abcc0d13f.pdf |
| Boone | precinct, summary | https://boonecounty.in.gov/wp-content/uploads/2026/11/Precinct-report-general-2026.pdf ; summary: https://boonecounty.in.gov/wp-content/uploads/2026/11/26-General-Summary-Results-Final.pdf |
| Brown | precinct, summary | https://www.browncounty-in.gov/DocumentCenter/View/1013 ; summary: https://www.browncounty-in.gov/DocumentCenter/View/1014 |
| Cass | precinct, summary | https://www.in.gov/dA/88efa64760/fileAsset/OFFICIAL%20Precinct%20Results-11-13-2026%2012-40-41%20PM.pdf ; summary: https://www.in.gov/counties/cass/files/OFFICIAL%20Cumulative%20Results-11-13-2026%2012-38-53%20PM.pdf |
| Clark | summary, precinct | summary: https://www.in.gov/counties/clarkcountyclerkofcourts/voting-and-elections/files/2026%20Official%20General%20Election%20Results%20Summary.pdf (county precinct report not posted 2026-12-05; recount delayed) ; precinct: [state ENR] |
| Clay | summary only | https://www.in.gov/counties/clay/files/GEN26ElectionSummaryAFTERProvisional.pdf |
| Daviess | precinct, summary | https://daviess.org DocumentCenter /1516/2026-Election-Results → docs 3026 (summary), 3027 (precinct); fetched via Save-Page-Now [Wayback] |
| Decatur | precinct, summary | https://decaturcounty.in.gov/download/2026-general-election-precinct-summary/ (wpdmdl=9340) ; summary: same page, wpdmdl=9343 |
| DeKalb | precinct [merged], summary | 39 per-precinct PDFs: https://www.co.dekalb.in.us/egov/apps/document/center.egov?view=item&id=10223 through id=10261 |
| Delaware | precinct, summary (HTML) | http://dcelectionday.com/20262General/Html/Delaware_PrecSumm_NN.htm (77 precinct pages merged) ; summary: http://dcelectionday.com/20262General/Html/Delaware_ElecSumm_All.htm |
| Dubois | precinct [merged], summary | 40 per-precinct PDFs under cms7files1.revize.com/dubois/Departments/Clerk/Election Results/2026 Election Results/November Results 2026/ ; summary: "2026 Gen Summary Report" on same folder |
| Elkhart | precinct, summary | https://clerk.elkhartcounty.com/documents/14775/2026_OFFICIAL_GENERAL_RESULTS_PRECINCT_LEVEL.pdf?download=True ; summary: https://clerk.elkhartcounty.com/documents/14774/2026_OFFICIAL_GENERAL_SUMMARY.pdf?download=True [Wayback] |
| Fayette | summary only | https://co.fayette.in.us/wp-content/uploads/2026/11/General-Election-Results-2026.pdf |
| Floyd | precinct, summary | https://floydcountyclerk.org/images/2026/PDF/2026-General-Precinct-Summary-Official.pdf ; summary: https://floydcountyclerk.org/images/2026/PDF/2026-General-Election-Summary-Official.pdf |
| Fulton | precinct, summary | https://www.co.fulton.in.us/DocumentCenter/View/1863/2026-Official-General-Election-Precinct-Results-PDF ; summary: https://www.co.fulton.in.us/DocumentCenter/View/1862 (cumulative) |
| Grant | precinct, summary (HTML) | http://clerk.grantcounty27.us/custom/00000127/elections/elections/GRANT_precSumm_-1.htm ; summary: GRANT_elecSumm_all.htm (same path) |
| Greene | precinct, summary | https://www.co.greene.in.us/egov/apps/document/center.egov?id=6308&view=item ; summary: https://www.co.greene.in.us/egov/documents/1793753647_63591.pdf |
| Hamilton | precinct, summary | https://www.hamiltoncounty.in.gov/DocumentCenter/View/33529/2026-General-Election-Certified-Final-Office-Detail-Report-PDF ; summary: https://www.hamiltoncounty.in.gov/DocumentCenter/View/33531 |
| Hancock | precinct, summary | https://www.hancockin.gov/DocumentCenter/View/3533/precinct ; summary: https://www.hancockin.gov/DocumentCenter/View/3532 |
| Hendricks | precinct, summary | https://www.co.hendricks.in.us/egov/apps/document/center.egov?view=item&id=13209 ; summary: https://www.co.hendricks.in.us/egov/apps/document/center.egov?view=item&id=13211 |
| Henry | summary only | https://www.henrycounty.in.gov/DocumentCenter/View/952/2026-General-Election-Official-Results-PDF (image PDF) |
| Howard | precinct, summary | https://www.in.gov/counties/howard/files/upl/elections/2026/general/unofficial-precinct-summary-G26.pdf ; summary: .../unofficial-election-summary-G26.pdf |
| Jackson | summary only | https://www.jacksoncounty.in.gov/Color0021.pdf?t=202611032015080 |
| Jasper | precinct, summary | https://www.jaspercountyin.gov/government/forms/department-documents/county-clerk/voting-elections/election-results/2026/988-2026-general-election-precinct-by-precinct-report/file ; summary: .../987-2026-general-election-results-summary-report/file |
| Jay | precinct only | [state ENR] — county portal domain (results.openelect.com) was resold after the election |
| Jefferson | precinct | https://jeffersoncounty.in.gov/DocumentCenter/View/2806/Precinct-Summary-Report |
| Johnson | precinct, summary | https://johnsoncounty.in.gov/egov/documents/1793761524_64163.pdf ; summary: https://johnsoncounty.in.gov/egov/documents/1793761624_9609.pdf |
| Huntington | precinct only | [state ENR] — county site relaunch deleted its results pages (~Nov 30), no archive captures exist |

| Knox | summary, precinct | summary: https://cdn.prod.website-files.com/679a8e8b7ced4573d58ead2f/6aea81ccfb15cd53f47b20bb_Gen%202026%20-%20Final%20Results.pdf ; precinct: [state ENR] |
| Kosciusko | precinct | https://www.kosciusko.in.gov/egov/documents/1793763531_24347.pdf |
| LaGrange | summary, precinct | summary: https://www.lagrangecounty.org/egov/apps/document/center.egov?view=item&id=2285 (county's precinct PDFs were removed from the site) ; precinct: [state ENR] |
| Lake | precinct (folder, 330 files), summary | per-precinct PDFs under https://lakecountyin.gov/departments/voters/2026-ELECTION/2026-General-Election-Results/<City>/ ; summary: .../Lake-County-Totals/INLAKG26_ElecSummary_ProvFinal.pdf |
| LaPorte | precinct, summary | https://laporteco.in.gov/wp-content/uploads/2026/11/PRECINCT-RESULTS-2026-General.pdf ; summary: https://laporteco.in.gov/wp-content/uploads/2026/11/20261104043654.pdf |
| Harrison | — | not posted on in.gov/counties/harrison as of 2026-12-05 |
| Madison | precinct, summary | https://cffce161-c07a-4573-944b-2069f71e80cc.filesusr.com/ugd/918579_7dc395e66dd14d26beddfc35c62d188b.pdf ; summary: same host, ugd/918579_3e81bb2a41e34acb9c90bebffd0649cb.pdf (county page: madisoncounty.in.gov/election-results) |
| Marion | precinct (xlsx), summary (zip) | indy.gov/api/v1/workflow/1ad07ec1-3a45-4212-b253-1a0a50861df7 → isaapi.indy.gov/ElectionNightReportingAPI/Document/DownloadC and DownloadS (certified 11/16/2026) |
| Marshall | precinct, summary | https://www.co.marshall.in.us egov Document Center: id 1761 (precinct), id 1755 (summary) |
| Miami | summary only | https://www.miamicountyin.gov/DocumentCenter/View/2486 |
| Monroe | precinct (csv) | ArcGIS FeatureServer 0: https://services1.arcgis.com/nYfGJ9xFTKW6VPqW/arcgis/rest/services/Join_Features_to_MonroeCountyGeneralElection2026_Precincts_inner_view/FeatureServer/0 (clerk dashboard backing data; co.monroe.in.us cert expired) |
| Montgomery | summary only | https://www.montgomerycounty.in.gov/DocumentCenter/View/1655 |
| Noble | precinct, summary (HTML) | https://www.in.gov/counties/noble/election-info/historical-election-info/2026-general-election-by-precinct/ ; summary: .../2026-general-election/ |
| Newton | precinct, summary | https://www.newtoncounty.in.gov/egov/apps/document/center.egov?view=item&id=1216 ; summary: ...&id=1217 |
| Ohio | precinct [merged], summary | https://ohiocountyin.gov/wp-content/uploads/2026/11/2026-General-Election-Precinct-{1-3,4-6,7-9,10-11}-Results.pdf ; summary: .../2026-General-Election-Cumulative-Results.pdf |
| Pike | precinct, summary (HTML) | official ENR portal https://centelect.com/cent/election/electionResults.php?election_id=kMHxTGTcbgqJCJ226HeO&unq=pikeingov — server-rendered per-contest pages merged |
| Porter | precinct, summary (json) | https://app.enhancedvoting.com/results/public/porter-county-in/elections/GeneralNov032026/data (+ /data/ballot-item/{id} API) |
| Posey | summary only | https://www.poseycountyin.gov/wp-content/uploads/2026/11/2026-Posey-County-General-Election-Unofficial-Results-110526.pdf |
| Pulaski | — | not posted on pulaskionline.org as of 2026-12-05 |
| Putnam | precinct, summary (HTML) | official ENR portal https://centelect.com/cent/election/electionResults.php?election_id=ZzSKfGQzW925IJafcPtM&unq=puingov — per-contest pages merged |
| Ripley | summary only (HTML) | https://ripleycounty.in.gov/wp-content/uploads/election/results-1.html (Verity cumulative report) |
| Rush | precinct | https://rushcounty.in.gov/wp-content/uploads/2026/11/2026-results-by-PRECINCT-Summary.pdf |
| Scott | precinct, summary | https://scottcounty.in.gov/DocumentCenter/View/1370 ; summary: https://scottcounty.in.gov/DocumentCenter/View/1366 |
| St. Joseph | precinct, summary | https://www.sjcindiana.gov DocumentCenter View/73110 (unofficial by precinct) and View/73081 (official results); fetched via Save-Page-Now [Wayback] |
| Starke | precinct [merged], summary | 21 per-precinct PDFs: https://starke.in.gov/wp-content/uploads/2026/11/2026-General-Election-<Township>-<NN>.pdf ; summary: https://starke.in.gov/.../2026MidtermFINAL.pdf |
| Steuben | precinct, summary | https://cms2.revize.com/revize/steubencountyin/2026%20General%20LONG.pdf ; summary: .../2026%20general%20short1.pdf (clerk page: steubencounty.in.gov/departments/clerk/election_results.php) |
| Switzerland | precinct, summary | https://in.gov/counties/switzerland/files/clerk-files/Precinct%20Results-11-17-2026.pdf ; summary: https://in.gov/counties/switzerland/files/SWITZERLAND-RESULTS-BY-PRECINCT.pdf |
| Tippecanoe | precinct, summary | https://www.tippecanoe.in.gov/DocumentCenter/View/54760/... ; summary: https://www.tippecanoe.in.gov/DocumentCenter/View/54689/... |
| Tipton | summary, precinct | summary: https://www.tiptongov.com DocumentCenter item 3387 ; precinct: [state ENR] |
| Vanderburgh | precinct, summary | https://evansvillegov.org/egov/documents/1794599748_20207.pdf ; summary: https://evansvillegov.org/egov/documents/1794599488_36625.pdf |
| Vermillion | precinct [merged], summary | per-precinct PDFs: https://vermilliongov.us/wp-content/uploads/2026/11/*.pdf ; summary: .../2026-Final-Results2.pdf |
| Vigo | precinct, summary | https://www.vigocounty.in.gov egov document center: id 6925 (precinct), id 6924 (summary) |
| Wabash | precinct, summary (HTML) | https://clerk.wabashcounty85.us/custom/00000185/elections/election2026g/WABASH_PRECSUMM_-1.HTM ; summary: .../Wabash_ElecSumm_all.htm |
| Warrick | precinct [merged], summary | 50 per-precinct PDFs from county's Google Drive folder https://drive.google.com/drive/folders/1rrZObpzUTZnpfyEp-cByP5lnfNOnHLVc (linked from warrickcounty.gov/2026-midterm-election-results) ; summary: https://drive.google.com/uc?id=142RnmOw1-xIZzf5o2jJOY8oQAeMNaBHn |
| Wayne | precinct, summary (HTML) | https://co.wayne.in.us/clerk/election/PrecinctResults/reports/{1..64}.html (merged) ; summary: https://wayneco.us/clerk/election/Cumulative.html |
| Wells | precinct, summary | https://wellscounty.org/wp-content/uploads/2026/11/Precinct-Summary-Report-Final.pdf ; summary: .../Summary-Report-2.pdf |
| White | summary, precinct | summary: https://results.whitecountyin.us/ (official county results system, HTML) ; precinct: [state ENR] |
| Whitley | precinct, summary | https://whitleycounty.in.gov/egov/documents/1794597042_57559.pdf ; summary: https://whitleycounty.in.gov/egov/documents/1794596879_60676.pdf |

## Counties with no 2026 general files collected (checked twice on 2026-12-05; nothing posted)

Blackford, Carroll, Clinton, Crawford, Dearborn, Franklin, Gibson, Harrison, Jennings, Lawrence, Morgan, Orange, Owen, Parke, Perry, Pulaski, Randolph, Shelby, Spencer, Sullivan, Union, Warren, Washington

(23 counties with nothing at all, plus several counties listed as summary-only above. Huntington's precinct-level data exists only via [state ENR] because a site relaunch deleted its results pages; Union/Warren/Washington/Harrison pages still list only primary and 2024 files. Jay/Fountain summaries do not exist — the county portal was sold / old document-center links died in a site migration.)
