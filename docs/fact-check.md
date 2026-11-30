# Fact-check ledger

Every figure the home story and the rebuilt pages rely on, with where it appears in its source and the date it was
last checked. Source ids refer to `src/content/sources.json`. Figures computed from data in this repository say
which file and script produce them.

Checked 8 October 2026 unless noted. The computed figures are from the 29 November 2026 snapshot, and the rows the
eighth review changed were checked on 29 November 2026.

## The story, number by number

In reading order. "Computed" means produced by `scripts/story/build.mjs` from the pinned inputs described under
[Figures computed in this repository](#figures-computed-in-this-repository); the value and its source ids are also in
`public/data/story/stats.json`.

### Opening and map

| Claim | Figure | Source | Where |
|---|---|---|---|
| Volunteers have mapped more than 117,000 Flock cameras | 117,434 | computed | `mappedFlock` |
| Flock says its network processes more than 20 billion vehicle reads a month | 20 billion | `flock-reads-2026` | Flock blog, Feb. 6, 2026: "The network processes more than 20 billion vehicle reads each month across 49 states"; Flock's home page no longer gives the figure (checked 29 November 2026) |
| Flock is an Atlanta company | | `wikipedia-flock` | infobox; The Texas Tribune also writes "Atlanta-based Flock Safety" (`texastribune-2026`) |
| DeFlock is an anti-surveillance group that tracks the company's cameras | | `texastribune-2026` | "DeFlock, an anti-surveillance group monitoring the company"; EFF calls it an "anti-surveillance mapmaker" ([EFF, February 2025](https://www.eff.org/deeplinks/2025/02/anti-surveillance-mapmaker-refuses-flock-safetys-cease-and-desist-demand)) |
| Each dot is a mapped reader; 147,385 as of Nov. 29, 2026 | 147,385 | computed | `mappedTotal`; the map draws the 146,999 in the 50 states and D.C., the area its rates cover; the 386 elsewhere, 213 of them Flock's (the `outsideStates` the notes give) and 286 in Puerto Rico, are not drawn, as the map credit says (`meta.json`: `onMap`, `offMap`, `offMapFlock`; `states.json`) |
| Flock made about four in five | 80 percent | computed | 117,434 / 147,385 |
| The rest come from companies including Motorola Solutions, Genetec and Axis Communications | 7,959; 3,988; 2,552 | computed | the three largest other makes, `operators.json` |
| Most common in the South, 41.6 for every 100,000 residents; least common in the Northeast, 11.7 | 41.6; 11.7 (Midwest 39.6, West 34.0) | computed | `regions`, Census regions |
| None mapped in 880 counties, home to about 4 percent of Americans; Iowa, South Dakota, Kentucky and Montana have the most such counties | 880 of 3,144; 3.9 percent; 63 of 99, 54 of 66, 51 of 120, 45 of 56 | computed | `countiesNone`; `countiesNoneTop` |
| Georgia has the most per resident: 84.7 per 100,000, 2.5 times the national rate | 84.7; 2.5 | computed | `topState`; 84.7 / 34.3 |
| Georgia is where Flock is based | | `wikipedia-flock` | infobox |
| Fulton County: 1,319 Flock cameras, about 120 per 100,000, highest of any county with a million or more people | 1,319; 120.0 | computed | `topBigCounty`; the map's label for the county gives the same count of Flock cameras |
| Fulton County includes most of Atlanta | | `census-boundaries-2024` | the city's boundary lies in Fulton and DeKalb counties, mostly Fulton |

### What the map shows

| Claim | Figure | Source | Where |
|---|---|---|---|
| Oakland: 518 Flock cameras mapped inside the city line | 518 | computed | `completeness.json` |
| The Police Department reported 290 of its own | 290 | `oakland-pac-2026` | 2025 annual report, p. 7: "A total of 290 ALPR cameras were funded and deployed throughout the City of Oakland" |
| 375 of the mapped cameras are tagged as run by the California Highway Patrol | 375 | computed | `oaklandChp` |
| Published counts in the completeness chart | see the table under "Mapped against published counts" | | |

### Where the cameras are

| Claim | Figure | Source | Where |
|---|---|---|---|
| Flock says it operates in more than 6,000 communities in 49 states | 6,000; 49 | `wikipedia-flock` | attributed to Flock, July 2026 |
| 117,221 mapped Flock cameras in the 50 states and D.C., about 34 per 100,000 | 117,221; 34.3 | computed | `usFlock`, `usRate` |
| California and Texas have the most | 17,480; 16,057 | computed | `mostStates` |
| Per resident: Georgia, then Ohio, Texas, Alabama, Indiana | 84.7; 53.1; 50.6; 50.0; 49.5 | computed | `states.json`; Alabama passed Indiana in the 29 November snapshot, and the sentence follows |
| The Pew Research Center counted 109,577 Flock cameras on OpenStreetMap as of Sept. 17, 2026, and found the same three states highest per resident | 109,577 | `pew-flock-2026` | "Pew Research Center analysis of 109,577 Flock ALPR nodes from OpenStreetMap, accessed Sept. 17, 2026"; "The states with the most cameras per 100,000 people are Georgia, Ohio and Texas, followed closely by Indiana and Alabama" (Nov. 9, 2026) |
| New Hampshire has the fewest per resident: 12 cameras, 0.8 per 100,000 | 12; 0.8 | computed | `bottomStates` |
| The national total also counts 213 Flock cameras outside the states, most in Puerto Rico | 213 | computed | `outsideStates`; 153 of them in Puerto Rico |

### Who runs the cameras

| Claim | Figure | Source | Where |
|---|---|---|---|
| An operator is recorded for 16,317 mapped Flock cameras, 14 percent | 16,317; 14 percent | computed | `operatorsNamed` |
| Of those, 61 percent police or sheriffs, 20 percent retailers and shopping centers | 10,023; 3,298 | computed | `operatorsPolice`, `operatorsRetail` |
| Lowe's 1,786; Home Depot 1,197 | | computed | `topOperators`, with spelling variants grouped (`canonical` in `data/story/operator-classes.json`) |
| Shareholder proposals asked both to report on privacy risks; both boards recommended voting no | | `prospect-retail-2026` | |
| The proposals won 8.9 percent of the votes cast at Home Depot (May 21) and 9.1 percent at Lowe's (May 29) | 62,948,880 for, 645,876,261 against; 38,182,128 for, 380,809,009 against | `homedepot-8k-2026`; `lowes-8k-2026` | Form 8-K vote tables; percent of for plus against, the "votes cast" both proxies use; abstentions and broker non-votes excluded |

### What a camera records

| Claim | Figure | Source | Where |
|---|---|---|---|
| The cameras are set off by motion | | `flock-flex-datasheet` | "Motion: Passive Infrared Motion Detection"; the CEHRP teardown: "triggered by a motion detection sensor" (`cehrp-dissection`) |
| One takes a rapid series of still photographs of the rear: six to 12, Jalopnik reported, and about 28 for a typical vehicle in the logs of one camera whose files hackers released in September | 6 to 12; about 28 | `jalopnik-speed`; `wired-flock-camera-2026` | Jalopnik: "shoot 6 to 12 or so pictures of a vehicle as it passes by"; WIRED and 404 Media: "A typical passing vehicle generated about 28 images, though some produced more than 100" (checked 16 October 2026) |
| Software on the camera finds the vehicle, its plate and any people or bicycles, and crops the useful frames | | `wired-flock-camera-2026` | "software running on the device explicitly detects people as well as vehicles, license plates, and bicycles"; the camera "scans the images, selects and crops useful frames, and sends them with other data to Flock over the cellular network" |
| The plate and its state appear to be read, and the vehicle described, on Flock's servers | | `wired-flock-camera-2026` | "The camera itself does not appear to read the plate or identify the vehicle's make, model, and color. That appears to happen on Flock's servers." The read figure's note says the same |
| Lit at night by an infrared array | 850 nm | `flock-flex-datasheet` | "Night vision: 850nm Custom IR Array" |
| Vehicle Fingerprint: make, type and color; roof racks, bumper stickers, decals; rear racks; missing or covered plates | | `flock-deck-2023` | slide "Vehicle Fingerprint Technology: Capture More Than License Plates"; the ACLU quotes the same list without decals and rear racks (`aclu-2022`, "Vehicle Fingerprint" passage) |
| The diagram's trailer hitch and aftermarket wheels | | `flock-wing-2020` | "unique features like aftermarket wheels, roof rack, a trailer hitch, and more" |
| The cameras also record dents | | `texastribune-unplugged-2026` | "make, model, paint color, dents and bumper stickers" |
| The camera adds the time, its GPS position and its identifier | | `flock-lpr-policy`; `cehrp-dissection` | policy's data elements; teardown's GPS module |
| Flock's policy says the plate and vehicle images are transferred to its servers | | `flock-lpr-policy` | "License plate image" and "Vehicle image" are "transferred to the AWS Government Cloud" |

### Where the picture goes

| Claim | Figure | Source | Where |
|---|---|---|---|
| Reads travel over a cellular connection to Flock's servers on Amazon Web Services | | `flock-arch-2024` | architecture summary |
| Hot lists: NCIC and NCMEC, per Flock's policy; Amber Alerts and custom lists, per the datasheet | | `flock-lpr-policy`; `flock-flex-datasheet` | the policy names NCIC, NCMEC "or other database or hot list"; the datasheet "NCIC, AMBER Alert & Custom" |
| An alert reaches officers in 10 to 15 seconds on average | 10–15 s | `flock-flex-datasheet` | "Notifications: Average of 10-15 seconds … Includes time, location, plate, and vehicle image" |
| The F.B.I.'s list reaches the cameras only twice a day; a removed plate can alert for up to 12 hours | twice; 12 hours | `aclu-2022` | "Accuracy problems": cameras "download fresh hit lists from the NCIC only twice a day … for up to 12 hours" |
| On Aug. 13, 2026, Flock made seven days its default for new customers, down from 30; existing customers keep theirs | 7; 30 | `flock-guardrails-2026` | "updating our recommendation and default to a 7-day retention … Existing customers will keep their current, democratically approved retention periods" |
| Virginia requires deletion after 21 days unless the data is needed for an investigation | 21 | `va-code-2-2-5517` | subsection E: "System data shall be purged after 21 days of the date of its capture" |
| Washington requires deletion after 21 days unless needed as evidence | 21 | `wa-sb6002-2026` | SB 6002, signed March 30, 2026 |
| Connecticut, since Oct. 1, 2026, the same | 21 | `ct-pa-26-14` | Public Act 26-14, approved May 4, 2026, Sec. 7 (b)(2)(A): "On and after October 1, 2026 … shall not be retained for a period in excess of twenty-one days," with exceptions for warrants and evidence (checked 29 November 2026) |
| California limits its Highway Patrol to 60 days | 60 | `ca-sb34` | Legislative Counsel's Digest, para. 1, summarizing existing law (Vehicle Code 2413) |
| Evidence Mode keeps data tied to an investigation with no published limit | | `aclu-guardrails` | |

### Who can search the reads

| Claim | Figure | Source | Where |
|---|---|---|---|
| About 75 percent of law enforcement customers had joined the national lookup, Flock told Congress in August 2025 | 75 percent | `wyden-ftc-2025` | letter p. 1: "Flock informed Congress this August that approximately 75% …" |
| About half of customers in the states where it is offered had joined by October 2026, Flock told West Virginia legislators | 50 percent | `flock-wv-letter-2026` | Oct. 9, 2026, signed by Dan Haley, chief legal officer, p. 3: "Approximately 50% of customers in eligible jurisdictions are opted into the nationwide network as of October 2026"; California, where state law restricts sharing, is excluded (checked 29 November 2026) |
| The national lookup takes only searches for a full plate | | `flock-hawley-letter-2026` | Sept. 8, 2026, to Sen. Hawley: in the statewide and nationwide networks, "Permitted searches must be exact full-plate matches only—not partial plates, vehicle descriptions, or location sweeps"; the Oct. 9 letter: "enabling authorized users with a full plate number" |
| May 9, 2025: a week of reads from 17,684 cameras in 1,295 networks, then a month from 83,345 cameras in 6,809 networks; both logged the same reason | | `eff-texas-2025` | EFF's reproduction of the audit log; 404 Media reported the second search (`404-texas-2025`) |
| The three accounts: the sheriff (to 404 Media), Flock, and the records | | `eff-texas-2025`; `404-texas-2025` | the sheriff's quotation as cited by EFF |
| In 12 million searches, about one in five gave a generic reason | 12 million; one in five | `eff-protesters-2025` | "approximately 20 percent" |

### What the reads produce

| Claim | Figure | Source | Where |
|---|---|---|---|
| Oakland's 290 Flock cameras | 290 | `oakland-pac-2026` | p. 7 |
| 638,747,333 plate reads in 2025, counting a plate each time it passed | 638,747,333 | `oakland-pac-2026` | p. 2: "the same license plate can be read multiple times a day" |
| 1,099,837 alerts, about one for every 580 reads | 1,099,837; 580.8 | `oakland-pac-2026` | pp. 2–3; ratio computed |
| 653,566 for stolen plates or stolen vehicles, kept switched off for lack of staff | 620,331 + 33,235 | `oakland-pac-2026` | pp. 3–4 |
| 425 success stories; the report totals their results twice: 162 arrests, 174 vehicles and 51 guns in its summary, 162, 25 and 50 in its table by offense | | `oakland-pac-2026` | p. 11, Figure F (summary) and p. 12, Table A; the figure shows both, and the report does not explain the difference |
| Outside agencies do not always report their results; the department cannot see their records | | `oakland-pac-2026` | p. 4 |
| Los Angeles: 210.6 million reads in two months from all the department's readers | 210,568,103 | `lapd-oig-2026` | p. 2 and p. 15 |
| In-car readers produced 50,183 alerts; 337 led to recovered stolen vehicles; 68 to stops with 74 arrests | | `lapd-oig-2026` | pp. 15–16; alerts from Axon in-car data only |
| Columbia, Mo.: 5,521 alerts; 69 cases cleared by arrest | | `columbia-mo-2025` | |
| Nashville: 443 verified hits, 25 stops, 22 recoveries, 18 arrests from 117 readers in eight weeks | | `nashville-lpr-2023` | |
| Ladder title: alerts run from hundreds to tens of thousands; arrests, in the dozens | 443; 5,521; 50,183 / 18; 69; 74 | the three rows above | Nashville, Columbia and Los Angeles |

### Whether the cameras reduce crime

| Claim | Figure | Source | Where |
|---|---|---|---|
| Flock says its technology supported about a million investigations in 2025, from a survey of about 700 agencies, "directional estimates rather than audited totals" | | `flock-impact-2026` | |
| Mourtgos and Adams, University of South Carolina; deployment records from Flock | | `mourtgos-adams-2026` | title page; Data section ("Flock Safety operational records provide daily counts of live camera locations by agency") |
| Flock says it did not fund the work | | `flock-study-2026` | |
| 216 adopting agencies, 3,108 that did not; adoption from 2019 to 2024, 168 agencies before the crime data end in 2023 | 216; 3,108; 168 | `mourtgos-adams-2026` | Sample section and Table 1 |
| Vehicle thefts fell 11 percent in the year after the first camera went live | −11.0 [−17.3, −4.2] | `mourtgos-adams-2026` | abstract; Table 2 |
| The share of thefts cleared by an arrest, 7.4 percent in the year before, rose by about 16 percent of that level, roughly one more cleared theft in every 100; the rise began in the three months before, which the authors say weakens the link | +15.9 [+7.3, +25.0]; 7.4 | `mourtgos-adams-2026` | abstract and Table 2 (relative change); Table 1, treated agencies' pre-deployment arrest clearance rate, 7.4 percent; 7.4 × 0.159 = 1.2 points, computed here |
| The main estimate weights agencies by their thefts before the cameras | | `mourtgos-adams-2026` | Weighting section |
| Weighted by population, or every agency-month counted equally: no change distinguishable from zero | +4.1 [−5.0, +14.1]; +4.4 [−3.4, +13.0] | `mourtgos-adams-2026` | Table S7 |
| The main estimate describes where the thefts are, not a uniform effect | | `mourtgos-adams-2026` | robustness discussion after Table 3 |
| The Institute for Justice, a libertarian law firm, made the weighting point in September | | `reason-flock-study-2026` | Sept. 18, 2026 |
| The institute also pointed to the paper's supplementary tables, which show thefts in the adopting agencies already falling, compared with the others, in the four months before the cameras went live | | `ij-explainer-2026` | Matthew West, Sept. 17, 2026: "vehicle thefts in agencies that deployed ALPRs were already declining in the four months before deployment compared to agencies that did not deploy ALPRs, and the estimated differences in those months were statistically significant" (Table S1); checked 29 November 2026 |
| It sued Norfolk, Va., over its Flock cameras | | `ij-norfolk` | |
| As of Nov. 29, 2026, not published in a peer-reviewed journal | | `mourtgos-adams-2026` | a CrimRxiv working paper, posted Aug. 16, 2026; Crossref lists only that record for the title (searched 29 November 2026) |

### When an alert is wrong

| Claim | Figure | Source | Where |
|---|---|---|---|
| Roseville: 1,011 of 1,427 stolen-vehicle and felony alerts in 2023 and 2024 involved a misread plate | 71 percent | `sacbee-roseville-2026` | with the lieutenant's statement and Flock's response |
| Story County: 165 of 214 hits matched an entry from another state, Axon in-car readers | 77 percent | `footnote4a-hotlist`; `data/outcomes/sources/story-rows.json` | Sept. 9 to Oct. 9, 2025 |
| Los Angeles: 161 of 50,183 in-car alerts were accurate reads of cars that, it turned out, were not stolen | 0.3 percent | `lapd-oig-2026` | p. 16 ("determined that the vehicles had not been stolen"); percent computed |
| The Story County report was published by Footnote 4a, the reporting site of Have I Been Flocked, which describes its focus as license plate surveillance accountability | | `haveibeenflocked-about` | the About page; footnote4a.org calls itself the site's editorial publication |

### What it costs

| Claim | Figure | Source | Where |
|---|---|---|---|
| The yearly fee covers camera, pole, solar panel, data and software; Flock keeps ownership | | `richland-agreement-2023` | agreement terms |
| List price $3,000 per camera per year | $3,000 | `flock-catalog-2024` | Virginia Sheriffs' Association catalog, May 2024 |
| Flock raised it from $2,500 for new cameras on April 1, 2023, according to a company email quoted by WIRED | +$500 | `wired-costs-2026` | a November 2023 email to the Albany County, N.Y., sheriff's office: "on April 1st, the cost of new Falcons went from $2,500 to $3,000, which will apply for future renewal terms on existing cameras as well"; the year follows from the email's date and its past tense (checked 16 October 2026) |
| Existing customers paid the new rate when they renewed, from Jan. 1, 2024, in Grafton, Wis., unless they signed five-year terms that kept $2,500 | Jan. 1, 2024 | `grafton-2024`; `derby-2023` | Grafton memo, Nov. 29, 2023: a "price hike of $500 per camera per year, which is set to take effect on January 1, 2024," and "current customers" may keep "$2,500 per camera per year for the next five years"; Derby, Kan., council item, Nov. 14, 2023: an agreement "expiring at the end of the year" that "will increase in cost to $21,000 per year for 7 cameras ($3,000 per camera)," or $2,500 a camera on a new five-year agreement. Indio's staff report of October 2023 gives no date (`indio-2023`) |
| A July 2023 Flock proposal to a business district in Orlando, Fla., still listed $2,500 | $2,500 | `flock-deck-2023` | slide: "Subscription $2,500 per camera, per year*"; the asterisk notes that electrical work is not included |
| Contracts and quotes from 2022 and 2023: one-time installation fee of $350 to $650 a camera, or $150 on existing infrastructure | $350; $650; $150 | `richland-agreement-2023`; `indio-2023`; `flock-deck-2023` | Richland order form, signed Sept. 22–23, 2022: "Standard Implementation $350.00"; Indio order form, October 2023: "Standard Implementation Fee $650.00", "Existing Infrastructure Implementation Fee $150.00"; Flock's July 2023 Orlando proposal: "One time implementation fee per camera =$650" |
| 2026 schedule: $1,000 to $1,250 to install and $350 to $5,000 to move a camera, when a customer changes the agreed plan | | `flock-fee-schedule` | the page's introduction says the fees apply to changes "driven by a Customer's request" |
| Price chart points: Richland $2,500 (September 2022); Flock's Orlando proposal $2,500 (July 2023); Indio $2,500 (October 2023); Greenville renewal $2,500 (April 2024); catalog $3,000 (May 2024); Park Ridge $3,000 (June 2025). The new-camera step is drawn at April 1, 2023, and the renewal step at Jan. 1, 2024 | | `richland-agreement-2023`; `flock-deck-2023`; `indio-2023`; `deflocksc-greenville`; `flock-catalog-2024`; `parkridge-2025`; `wired-costs-2026`; `grafton-2024` | |
| Greenville's 2019 pilot: 11 cameras for $2,000 a year in all | | `deflocksc-greenville` | city contracts published by DeFlock SC |
| Texas Department of Public Safety approved a $26 million contract in 2025 | $26 million | `texastribune-2026` | "approved a $26 million contract with Flock last year"; separately, the state vehicle authority's $15.9 million contract with DPS funded almost 1,200 cameras (`texastribune-dps-2026`) |
| Johnson City, Tenn.: $8.1 million over 10 years | $8,063,000 | `johnsoncity-2025` | agenda summary p. 1 |
| Contracts per year: Dallas $5.7 million over three years; Houston up to $6.4 million over five; Smyrna $5.7 million over 10; Huntington $2.1 million over five; Rhode Island State Police $597,000 over three | | `govtech-dallas-2026`; `houstonchronicle-2023`; `wsbtv-smyrna-2025`; `wvwatch-huntington-2026`; `turnto10-ri-2026` | Rhode Island's is dated by WJAR's July 30 report; Houston's is a ceiling and is drawn as an outline |
| Of contracts with a known term, Dallas's costs the most per year | $1.9 million | computed | $5.7 million / 3; Texas DPS's $26 million has no reported term and is not charted |

### What changed in 2026

| Claim | Figure | Source | Where |
|---|---|---|---|
| The governor paused state funding in August | Aug. 27, 2026 | `texastribune-abbott-2026` | |
| The Texas Tribune counted at least 14 cities and counties that had switched off more than 900 cameras | 14; 900 | `texastribune-unplugged-2026` | Sept. 24, 2026; attributed, since the count includes Dallas (next row) |
| Dallas, which had said it would switch off the cameras paid for with state grants, said on Sept. 30 that they would stay on for at least 90 days; The Texas Tribune reported that Flock had paused the city's payments for them | 321 of 684 | `govtech-dallas-2026`; `texastribune-dps-2026`; `fox4-dallas-2026`; `texastribune-reprieve-2026` | Sept. 1 (a Tuesday): police said they would shut down 321 state-funded cameras; Fox 4, Sept. 15: they "will remain in operation until September 25"; Fox 4, Sept. 30: cameras "that were set to be unplugged will remain active" for 90 days after "Wednesday's meeting"; The Dallas Morning News, Oct. 1: "will instead remain online for at least another 90 days"; the Tribune, Oct. 2: Flock "paused certain agencies' payments for the devices for 90 days". Only the Tribune's Sept. 24 story says Dallas "shuttered" them. Added 29 November 2026: the Tribune, Nov. 12, that Flock offered the reprieve "with the hope that funding would be restored post-election" (`texastribune-grants-bill-2026`) |
| In October, the state comptroller barred his office's grants from paying for plate readers | Oct. 13, 2026 | `texas-comptroller-2026` | "signed an executive order … banning the use of state grant money to buy or contract for Flock cameras, automated license plate readers"; "all future grants administered by the Texas Comptroller of Public Accounts" |
| After Gina Hinojosa, who campaigned against the cameras, defeated Gov. Greg Abbott in November, the Tribune reported that the grants' return "appears unlikely"; Democratic state senators have filed a bill to end them | | `texastribune-grants-bill-2026` | Nov. 12, 2026: "with the imminent arrival of Gov.-elect Gina Hinojosa — who made opposition to Flock cameras a part of her campaign against Abbott — return of the grants appears unlikely"; Sen. Carol Alvarado's bill, with Sens. Gutierrez, Menéndez and Rehmet, Democrats, as co-authors; Texas Legislature Online lists it as SB 232, filed Nov. 9, 2026 |
| In Congress, members of both parties introduced bills against the cameras, among them a Ban Flock Act in the House in October and in the Senate in November that would bar federal money for plate readers; none had left committee | | `hr10691-2026`; `s5692-2026` | bill texts: "to prohibit the use of Federal funds to purchase automatic license plate readers"; H.R. 10691, Ocasio-Cortez, Oct. 1; S. 5692, Sanders with Merkley, Nov. 9. The Government Publishing Office's bill-status records through Nov. 20 list seven bills with Flock or plate readers in their titles, by members of both parties (Massie, Krishnamoorthi, Ocasio-Cortez, Tlaib, Harrigan, Sykes, Sanders), each still referred to committee |
| Finding Flock, an independent project that says it writes "in a neutral, data-journalism voice," lists 45 decisions to cancel, pause, deactivate, reject or not renew, August 2025 to September 2026; not complete | 23, 11, 6, 4, 1 | `findingflock-about`; `findingflock-cancellations` | "an independent, continuously updated record of automated license plate readers"; "This list is not exhaustive" |
| The A.C.L.U. said in September that more than 200 cities had ended contracts with Flock and other plate-reader companies since the start of 2026 | 200 | `aclu-hearing-2026` | Sept. 22, 2026: "Since the beginning of 2026, over 200 cities have terminated their contracts with Flock and other ALPR companies" |
| A Flock spokesperson said in August that new city partnerships had outpaced nonrenewals "by approximately seven to one" so far that year, and another put it at "approximately 10 to one" later that month | | `kare11-flock-2026`; `ars-flock-2026` | Ars Technica, Aug. 28, 2026, quoting Courtney Terlecki: "So far in 2026, new city partnerships have outpaced nonrenewals by approximately 10 to one"; KARE 11, Aug. 11, 2026: "So far in 2026, new city partnerships have outpaced nonrenewals by approximately seven to one"; no counts given. Flock's press-release boilerplate gives no rising count over the period ("more than 6,000 communities" from August 2025; "more than 12,000 customers" in 2026, the same three figures summed) |
| Sacra puts annual recurring revenue at about $450 million in October 2025 and $500 million in March 2026, within the period of the 45 decisions | | `sacra-flock` | Sacra's estimates: "$450M … October 2025", "$500M … March 2026" |
| In the week before Nov. 29, volunteers added at least 554 Flock cameras to the map | 554 | computed | `addedLastWeek`: nodes first mapped since Nov. 22 and not yet edited, a floor |
| In Windsor, Conn., where the council voted in July to keep the cameras off and they began coming down in September, a mapper deleted 14 of them from the map on Oct. 8, noting each had been removed | 14 | `osm-windsor-2026`; `patch-windsor-2026`; `ctmirror-windsor-2026` | CT Mirror, Oct. 9, 2026: the motion "was rejected on a 5-4 vote, ending Windsor's relationship with Flock. The cameras began coming down in September"; the mapper's "presumably" is no longer needed and was dropped. OpenStreetMap: 12 changesets, 190181808 to 190182106, each noting the camera "has been removed. This is presumably due to the city's cancellation of their contract"; Patch counts 16 cameras |
| Timeline entries | | each entry's own source | `src/content/timeline-2026.json`; the Texas Department of Public Safety's "at least 940" cameras are attributed to the email a lawmaker shared, as `texastribune-dps-2026` reports it; the Tribune reported on Nov. 12 that 940 were installed (`texastribune-grants-bill-2026`). Nine entries added on 29 November 2026 are listed under the eighth review |
| Sept. 16: files hackers copied from an in-use camera, "ripped down ... above a roadway," published by Distributed Denial of Secrets; WIRED and 404 Media report that its software detects people | | `ddosecrets-flock-2026`; `wired-flock-camera-2026` | DDoSecrets, "Published on 2026-09-16": "Filesystem images of the partitions on an in-use Flock ALPR camera," with its apps and "recorded media" (checked 16 October 2026) |
| Sept. 23: a Senate Judiciary subcommittee hearing, "Always Watching: Flock's Nationwide AI Surveillance Network" | | `senate-judiciary-flock-2026` | the committee's hearing page, Wednesday, Sept. 23, 2026, with five witnesses; Gray Television stations reported the hearing that day |

## Corrections, eighth review (29 November 2026)

A review before publication, on three things: the camera map, refreshed to DeFlock's archive as of Nov. 29, 2026,
with rates on the Census Bureau's Vintage 2025 population estimates; the news from Oct. 16 to Nov. 29, 2026; and
every source link. Three research passes (the Claims, Components, Data and Journey pages; Deployments, Economics and
the timeline; the home story and Outcomes) proposed changes with their sources, and each fact was then checked
against its original on Nov. 29 before it was used: court opinions and dockets, bill texts and status records, the
letters Flock sent to Sen. Josh Hawley and to the West Virginia House, Flock's own pages, and the news reports
themselves. Where a pass's wording differed from the original, the original was used (second table). Security
details stay at a high level: no exploit steps, credentials, keys or camera locations; the site that published
device locations is not named. The figures that changed with the snapshot are in the third table. The Outcomes page
keeps its July 17 snapshot; its records were edited and the page rebuilt offline, and every match is unchanged.

| What the pages said | What the record shows | Source |
|---|---|---|
| Claim 17, "Police need a warrant to search it": the Norfolk ruling "is on appeal" | Verdict unchanged. Added: the Fifth Circuit held in March 2026 that "the use of an LPR system did not invade any reasonable expectation of privacy and did not constitute a search, so no warrant was required"; the Norfolk appeal was "tentatively calendared for oral argument during the January 26-29, 2027, argument session" (Oct. 26 docket entry); on Oct. 1, 2026, Judge Sara E. Hill in the Northern District of Oklahoma held that a deputy's warrantless search of the plate-reader systems, Flock's among them, which "provided him with more than 50 individual records of Kyle's whereabouts across the country for an entire month," was "a search under the Fourth Amendment," and suppressed the evidence; the government filed an interlocutory appeal on Oct. 30 (10th Cir. No. 26-5146). | `porter-5th-2026`; `norfolk-4th-2026`; `kyle-order-2026`; `kyle-docket-2026` |
| Claim 18, "Flock has never been hacked": Flock's page on the question "says 'Flock's cloud platform has not been hacked'"; "two critical and seven high-severity flaws, all since fixed" | That page now redirects to Flock's trust center; the quotation is from "What Makes a Public Safety Platform Secure?" (published June 10, 2026). Added: in September 2026, Flock told Connecticut police of a "security incident" in which device data "was unlawfully accessed and exfiltrated from a third-party map service," limited, Flock said, "to device name, location, and device type," after an individual reported "an exposed map access key" in November 2025 (WFSB, Sept. 29); Flock's security advisories of Oct. 12 and Nov. 10, 2026, for flaws found by Flock in hosted services, one with "Read access to other organizations' data, including license plate recognition records" and one exposing "a registrant's name, email, home address and approval status," each "Fixed by Flock," with "Flock is not aware of any exploitation"; and the penetration test's 16 medium findings: "13 have already been fully remediated, 2 are currently partially remediated," and one, Android 8.1 on first-generation Falcons, not remediated. "No breach of Flock's servers" became "No breach of customer data in Flock's cloud." | `flock-secure-2026`; `wfsb-breach-2026`; `flock-advisories-2026`; `flock-bishopfox-2026` |
| Claim 5, Data stage 10, the Journey's search stop and the home story: description, natural-language and co-traveling searches "across the agency's cameras, its sharing partners, and the national lookup"; 75 percent joined | Searches by description and prompt run across an agency's own cameras and its partners'; in the statewide and national networks, "Permitted searches must be exact full-plate matches only" (Flock to Sen. Hawley, Sept. 8, 2026). The 75 percent (August 2025) now sits beside "Approximately 50% of customers in eligible jurisdictions are opted into the nationwide network as of October 2026" (Flock to the West Virginia House, Oct. 9). | `flock-hawley-letter-2026`; `flock-wv-letter-2026`; `wyden-ftc-2025` |
| Claim 10, "Drivers can opt out": "No driver-facing opt-out is documented" | Flock's FAQ: "The Flock Safety HOA Safe List is a feature available only to neighborhood customers," "not available to Law Enforcement," and it "does not preclude that same vehicle from being detected and cataloged on other Flock Safety cameras"; residents can "have any footage of your vehicle automatically deleted." The entry now says no way to opt out of police cameras is documented and describes the Safe List. Verdict unchanged. | `flock-faq` |
| Claim 20, movement profiles; claim 21, cancellations; claim 6, retention; claim 16, federal access | Added the Oklahoma ruling's count of records; Fresno's decision not to renew (Mayor Jerry Dyer, Nov. 6) and its proposed Axon contract with "88 license plate reader cameras" (ABC30, Nov. 28); Connecticut's 21-day limit from Oct. 1, 2026 (also in the home story and the ruler); "Flock says its pilot programs with CBP and HSI have ended" (NPR, Feb. 17, 2026; also on Deployments, where the federal awards were rechecked: still three, $520,050). | `kyle-order-2026`; `abc30-fresno-2026`; `ct-pa-26-14`; `npr-flock-2026` |
| Data stage 12 and the ruler: "As of Oct. 8, 2026," Flock's Myths and Facts page gives 30 days | Reread on Nov. 29: still "Flock defaults to 30-day data retention"; the Data Privacy page still "Flock recommends a 7-day default." Dates changed to Nov. 29, 2026. | `flock-myths`; `flock-data-privacy` |
| Components, LTE modem: "the Falcon has no FCC filing of its own" | fccid.io's page for grantee 2BKG8 no longer loads (a fetch on Nov. 29 returned "not found," and direct requests are refused), and the FCC's own database refuses automated requests, so the record could not be reread. The sentence now gives the date it was last read, Sept. 18, 2026, and the source keeps that check date. | `fccid-2bkg8` |
| Components, system on module: GainSec's "Android Things 8.1" | Flock's chief information security officer: "Flock has never used Android Things, in any product" (March 27, 2026). Both are given. | `flock-cyber-2026`; `gainsec-whitepaper-2025` |
| Economics, utility poles: "One telecom company stated that cameras were attached to its poles without its knowledge" | DFT Communications' statement page no longer loads. As The Post-Journal quotes it, DFT said: "We have not allowed, nor do we intend to allow, any Flock cameras to be placed on DFT poles. If a Flock camera has been installed on one, it was done so illegally without our consent or knowledge." It did not say any had been attached. The row now says so, citing the newspaper. | `postjournal-dft-2026` |
| Economics, workforce: a "Traveling Field Technician" posting, travel "up to half the time," $55,000 to $65,000 | That posting is gone (404). A current Field Technician posting (Nov. 20, 2026): "Pay: $55,000 - 65,000/year + Overtime + Stock Options"; it gives travel as "up to 25%" in two places and "up to 50% across your region" in a third, so the row says "travel across a region." | `flock-field-tech-job` |
| Outcomes, national statements and records not placed | Flock's "20 billion" now cites Flock's own post of Feb. 6, 2026 ("more than 20 billion vehicle reads each month across 49 states"; the home page no longer gives it, and the NBC News source was dropped); the Institute for Justice's database count, "more than 100," is now "more than 240" from its Senate testimony of Sept. 23, 2026; Minneapolis's 208 calls run from Nov. 6, 2025, to June 29, 2026, with none since in data through Nov. 29 (queried here); Cincinnati's dataset was withdrawn (its address returns "not found") and replaced by one beginning Jan. 1, 2023, with no LPR call type (queried here), which the entry now says. | `flock-reads-2026`; `ij-senate-2026`; `minneapolis-911`; `cincinnati-cfs`; `cincinnati-cfs-2026` |
| Outcomes, agency records | Green Bay: after its audit, "they also stopped sharing their data with any law enforcement agency outside of Brown County" (WPR, Aug. 20), and its revised policy cut retention "from 30 days to seven days" (FOX 11, Sept. 14). Lexington's page, reread: 387 stolen vehicles, 847 people charged, 2,037 charges, 43 plates, 523 warrants, 37 missing persons, 171 firearms and 236 leads (was 371, 822, 1,985, 43, 521, 32 and 166). Windsor's cameras "began coming down in September" (CT Mirror). Los Angeles: the City Council let a three-month, no-cost Axon pilot on streetlights go ahead (LAist, Oct. 27). | `wpr-greenbay-2026`; `fox11-greenbay-2026`; `lexington-lpr`; `ctmirror-windsor-2026`; `laist-lapd-2026` |
| Outcomes, court records: Sturdivant, "Suppression motion filed" | The motion was denied (N.D. Ohio, June 9, 2025, Opinion and Order, ECF 103), and the case is on appeal in the Sixth Circuit, No. 26-3426, where the A.C.L.U. and EFF filed a brief on Nov. 9, 2026; the offense is robbery. United States v. Kyle was added from the opinion itself. | `eff-sturdivant-2026`; `kyle-order-2026`; `kyle-docket-2026` |
| Home story and Deployments, Texas: the funding pause, Dallas's 90 days, the Department of Public Safety's "at least 940" | Added the comptroller's order of Oct. 13; the election of Gina Hinojosa and the Tribune's "return of the grants appears unlikely"; SB 232; Dallas's cut in outside access to 202 Texas agencies and end of federal sharing (NBC DFW, Sept. 8) and its grant-funded cameras still on as of Nov. 10 (People Newspapers); El Paso's unanimous vote of Sept. 15 to ask Flock to remove its 150 cameras within 60 days, "by Nov. 14," and removal begun by mid-October (El Paso Matters); "Ultimately, 940 Flock cameras were erected using the funds" (the Tribune, Nov. 12). The Texas figure gained two stops. | `texas-comptroller-2026`; `texastribune-grants-bill-2026`; `nbcdfw-dallas-2026`; `peoplenews-dallas-2026`; `elpasomatters-sept-2026`; `elpasomatters-oct-2026` |
| Deployments, Huntington and Rhode Island | Huntington: "The Flock contract has not yet been signed" after the council approved rules, 7 to 2, on Sept. 14 (WV MetroNews). Rhode Island: when the governor paused installation in August, "the state police had installed 24 of their 39 contracted cameras," and on Oct. 19 the pause was extended "to allow time to draft legislation" (WJAR). | `metronews-huntington-2026`; `wjar-ri-2026` |
| Home story, cancellations and growth | Added: "Since the beginning of 2026, over 200 cities have terminated their contracts with Flock and other ALPR companies" (A.C.L.U., Sept. 22) and Flock's later figure, "approximately 10 to one" (Ars Technica, Aug. 28). Finding Flock still lists 45 (updated Oct. 1). | `aclu-hearing-2026`; `ars-flock-2026`; `findingflock-cancellations` |
| Home story, crime evidence | Added the Institute for Justice's second point, from the paper's Table S1: thefts in adopting agencies "already declining in the four months before deployment"; "has not been published" now carries the date of the check. | `ij-explainer-2026`; `mourtgos-adams-2026` |
| The 2026 timeline, through Sept. 30 | Added nine entries: Connecticut's law (May 4); El Paso (Sept. 15); Henrico County, Va. (Oct. 6, with "more than 120" cameras taken down by county crews on Oct. 31; WTVR); the Texas comptroller (Oct. 13); Rhode Island (Oct. 19); League City, Texas, where "just under 54% favored removing the cameras" (Nov. 3; the Tribune and Houston Public Media); Fresno (Nov. 6); San Diego, "voted unanimously in favor of ending the city's use of Flock Safety cameras," with Flock confirming deactivation (Nov. 16; KPBS and The UCSD Guardian); and Evansville, Ind., which renewed for one year (Nov. 18; 14 News). | each entry's own source |
| The state chart's note: "Population estimates for July 1, 2024" | The rates now use July 1, 2025; the note had been missed when the population was switched. | `census-pop-2025` |
| "This year," "so far this year," "since Aug. 13" | "In 2026," "so far that year," "since Aug. 13, 2026," so the pages read correctly after 2026. | |
| Sources: FOX 4's 320 Dallas cameras beside 321 elsewhere | FOX 4: "Another 320 were set to be unplugged"; the entry's note now gives both counts. | `fox4-dallas-2026` |

Where the research passes' details differed from the originals:

| The pass said | The original says | Source |
|---|---|---|
| Pew's state rates use 2025 population estimates, as its chart credits | Pew's rates match the July 1, 2024 estimates: Georgia's 8,944 cameras give 80.0 per 100,000 with the 2024 population and 79.1 with 2025 (Ohio 50.7 and 50.6; Texas 49.0 and 48.3), computed here. The site compares Pew's ranking, not its rates. | `pew-flock-2026` |
| Flock raised $500 million at an $8.3 billion valuation in August | Fortune, Aug. 24: Flock "told Fortune in April it had raised $500 million." Not used. | |
| San Diego ended a contract for about 500 cameras | KPBS gives "at least 500" as the A.C.L.U. lawsuit's count; the timeline gives no number. | `kpbs-sd-2026` |
| Windsor "canceled" its contract | CT Mirror: the motion "was rejected on a 5-4 vote, ending Windsor's relationship with Flock"; the site says the cameras came down. | `ctmirror-windsor-2026` |
| The technician posting says travel "up to 25%" | It says both 25 and 50 percent (above). | `flock-field-tech-job` |
| Nine federal bills, including a Steube bill and Hawley's Stop Flock Abuse Act | The Steube bill's title (FLAFO Act) does not name Flock or plate readers, and no bill number for Hawley's was found in records through Nov. 20; the site names only the two Ban Flock Acts and says "members of both parties." | `hr10691-2026`; `s5692-2026` |
| Green Bay's WPR report by Beatrice Lawrence | Beatrice Lawrence is credited for a photo; the report's byline was not confirmed, and the entry gives none. | `wpr-greenbay-2026` |
| Henrico announced on Oct. 6 and terminated effective Oct. 14 | Confirmed: "Henrico announced Oct. 6 that it planned to end its relationship with Flock"; "notified Flock on Oct. 7 that its contract would be terminated effective Oct. 14." | `wtvr-henrico-2026` |

Found during the research and not used: USA Today's analysis of more than 75 million searches (its own pages refused
requests from here, and only syndicated copies were read); the Charleston Gazette-Mail's paraphrase that Flock's
case-number rule takes effect Jan. 1 (a paraphrase of testimony); the dismissal of SIREN v. Joseph in Santa Clara
County Superior Court (Oct. 2), which EFF says it will appeal; York, Maine's and other votes that do not name a
vendor; Fort Worth's and Palm Springs's outcome counts (cumulative, with the vendor mix not stated); and the Supreme
Court petition in Porter (No. 26-5121, distributed for the Sept. 28 conference, with no action on the docket by
Nov. 26).

Links: all 193 links were requested on Nov. 29, 2026, and each source added since then was opened before use.
151 answered at once; 24 more loaded on a slower second request, through a second reader or with `git ls-remote`;
14 refused automated requests (403, 429 or no answer) and were last opened on the dates their entries give. Four were dead and are handled above
(`dft-poles`, `flock-field-tech-job`, `fccid-2bkg8`, `cincinnati-cfs`); the Internet Archive's pages could not be
reached from here, and its index held a copy of only the job posting (June 6, 2026). The Sources page now says when the links were tested, apart from when each fact was confirmed.

The snapshot refresh (29 November 2026, from 8 October 2026):

| Figure | Was | Now |
|---|---|---|
| Mapped plate readers | 143,929 | 147,385 |
| Mapped Flock cameras | 115,437 | 117,434 |
| Flock cameras in the 50 states and D.C. | 115,249 | 117,221 |
| U.S. rate per 100,000 (population: Vintage 2024, now Vintage 2025) | 33.9 | 34.3 |
| Flock cameras outside the states | 188 | 213 |
| Georgia: rate, cameras, times the U.S. rate | 82.7, 9,251, 2.4 | 84.7, 9,571, 2.5 |
| State order after Georgia | Ohio, Texas, Indiana, Alabama | Ohio, Texas, Alabama, Indiana |
| Fulton County: rate, cameras | 116.4, 1,269 | 120.0, 1,319 |
| Harris County | 3,717 | 3,790 |
| Counties with none mapped | 883 | 880 |
| California; Texas | 16,919; 15,839 | 17,480; 16,057 |
| New Hampshire | 1.1 (16 cameras) | 0.8 (12 cameras) |
| Operators named; police; retail | 16,500; 10,222; 3,237 | 16,317; 10,023; 3,298 |
| Lowe's; Home Depot; California Highway Patrol | 1,767; 1,162; 441 | 1,786; 1,197; 437 |
| Mapped in Oakland tagged to the Highway Patrol | 380 | 375 |
| Added in the week before the snapshot | 1,101 (706 Flock), since Oct. 1 | 959 (554 Flock), since Nov. 22 |
| Houston, mapped; times Dallas | 2,266; 2.5 | 2,296; 2.5 |

## Corrections, seventh review (16 October 2026)

A review of the site against public coverage as of Oct. 16, 2026, on three things: the release in September of
files from one Flock camera, the date of the 2023 price rise, and four sources the site did not cite. Each fact
was checked against its original on Oct. 16 before it was used; where the review's wording differed from the
original, the original was used (second table). Security details stay at a high level: no exploit steps,
credentials, keys or camera locations. An order form from Florence, Ore., found during the research, was not
used: it is unsigned, and its terms are dated Dec. 19, 2025.

| What the pages said | What the record shows | Source |
|---|---|---|
| Claim 18, "Flock has never been hacked": the record is mixed | Not supported by the record. Hackers took down an in-use camera mounted above a roadway and copied its storage, recovering an encryption key kept on the device; on Sept. 16, 2026, Distributed Denial of Secrets published the camera's partitions, Flock apps and recorded media, and WIRED, 404 Media and Micah Lee analyzed them. Flock says its 2026 penetration test found two critical and seven high-severity flaws, since fixed. No breach of Flock's servers or of customer data in its cloud is documented, and the entry says so. | `ddosecrets-flock-2026`; `wired-flock-camera-2026`; `404-flock-firmware-2026`; `micahlee-flock-2026`; `flock-bishopfox-2026`; `flock-hacked` |
| The camera reads the plate and describes the vehicle "before anything leaves the pole" (the home story, the Components deck and system-on-module record, Data stage 2, Journey stop 1, the overview and the power diagrams) | In the one camera whose software has been analyzed publicly, the camera detects vehicles, plates, people and bicycles and crops the useful frames; "The camera itself does not appear to read the plate or identify the vehicle's make, model, and color. That appears to happen on Flock's servers." No cited source supported reading on the camera. Data stage 2 is now "Detection"; reading moved to stage 6, "Reading and indexing," with the question of other models marked not verified. | `wired-flock-camera-2026` |
| System on module: "YOLO and OpenCV pipelines on device" | None of the record's sources names the models. The row now says what the models detect. | `wired-flock-camera-2026` |
| "Six to 12 still frames" per vehicle; the camera "does not record continuous video" (Components, Data stage 1, Journey, claim 2, the home story, the field-of-view card) | Six to 12, Jalopnik reported; about 28 for a typical vehicle, and sometimes more than 100, in the released camera's logs, which also held 27,321 clips of one to two seconds, "without audio." | `jalopnik-speed`; `wired-flock-camera-2026` |
| Claims 1, 9 and 13 (facial recognition; recording and uploading everything; plates and nothing else): nothing from the released camera | Added: WIRED and 404 Media "found no evidence of any face-recognition capabilities in the camera's software beyond ones included by default in the Android operating system," which "did not appear to be enabled"; the logs recorded "about 1.6 million images" of "roughly 50,200 vehicles" over "about 21 days of activity across several periods"; the software records where a person appears "and how confident it is." Verdicts unchanged. | `wired-flock-camera-2026` |
| Components: nothing on the operating system's patch level, secure boot or storage encryption | Added: the released camera's "Android patch level is 2018-06-05"; GainSec in 2025: "LPR units have Secure Boot disabled" and "unencrypted EMMC," and "LPR devices run Android Things 8.1 (EOL 2022)"; the released camera's media in an encrypted container, "though the key to it is stored on the same partition"; Flock: Secure Boot added to "legacy ALPR cameras," and Android 8.1 on "first-generation Falcon hardware" its one finding not remediated. | `micahlee-flock-2026`; `gainsec-whitepaper-2025`; `flock-bishopfox-2026` |
| Data stage 4: nothing on keys in the camera's apps | Added, without values or names: "20 separate Flock apps, 19 of which all share a library" with "an API key, hard-coded straight into the app," and credentials for a cloud service stored "in plaintext"; GainSec found keys embedded in apps in 2025. | `micahlee-flock-2026`; `gainsec-whitepaper-2025` |
| The list price "changed from $2,500 to $3,000 per camera per year on Jan. 1, 2024" (the home story, the price chart, Economics) | Two dates, each with what it applies to: new cameras on April 1, 2023, in a Flock email quoted by WIRED; existing cameras at renewal, which in Grafton, Wis., and Derby, Kan., came at the start of 2024, unless the customer signed a five-year term at $2,500. Rows corrected in place under "What it costs." | `wired-costs-2026`; `grafton-2024`; `derby-2023` |
| Price chart: one step, on Jan. 1, 2024; a key reading "Contract or invoice" | The amber step is at April 1, 2023, for new cameras; a dashed line holds existing cameras at $2,500 to the Jan. 1, 2024, renewal in Grafton; Flock's July 2023 Orlando proposal at $2,500 is added; the key reads "Contract, quote or invoice." | `wired-costs-2026`; `grafton-2024`; `flock-deck-2023` |
| Economics: installation fees and contract terms without the WIRED documents | Added: Flock's July 2022 price sheet for the Fort Lauderdale police put installation at "between $150 and $2,750"; five-year terms were "sometimes marketed as a 'price-lock promotion'"; Alpharetta, Ga.'s 2024 contract "was $232,500 less than five one-year agreements." WIRED is also cited for the $800 camera replacement and the $3,000 price. | `wired-costs-2026` |
| Claim 16, federal access: nothing from Washington | Added: the University of Washington Center for Human Rights found that "the Border Patrol searched the ALPR data of at least 17 Washington agencies"; "at least eight appear to have enabled 1:1 sharing" with it, and "at least ten" were reached without "explicit authorization by the network owner." Also in Data stage 10. | `uwchr-washington-2025` |
| Claims 5, 6 and 16 and Data stage 12: no counts across agencies | Added counts computed from Eyes On Flock's data (see "Eyes On Flock counts" below), with its caveat that the portals are "only a fraction" of agencies. | `eyesonflock-2026` |
| The 2026 timeline: decisions only | Added Sept. 16 (the release) and Sept. 23 (the Senate hearing, held that day), with a new kind, "Hearing or security finding." A Flock notice of unauthorized access reported around Sept. 24 is not included: Flock's advisories page lists no advisory, the only copy found is a screenshot posted by a third party, and it concerns device locations taken from a third-party map service, not the camera. | `ddosecrets-flock-2026`; `wired-flock-camera-2026`; `senate-judiciary-flock-2026` |
| The errors chart, on the home page and Outcomes: "The camera misreads the plate" | "The plate is misread": where the plate is read is not established for every camera. | `sacbee-roseville-2026` |
| The home page's picture of the Journey: older stop names and titles | Recaptured from the current page (`scripts/journey.mjs`, which now hides the source chips). | |
| Every page's "Updated" date was the latest date any source had been checked | Each page carries the date it last changed (`updated` in `src/content/pages.json` and `src/content/story.json`). | |

Where the review's details differed from the originals:

| The review said | The original says | Source |
|---|---|---|
| A hacker group called stegan0gram took the camera off its pole and copied its firmware; DDoSecrets published it | DDoSecrets names no group and does not say how the camera was obtained; it published "Filesystem images of the partitions on an in-use Flock ALPR camera," its apps and "its recorded media." Micah Lee names "a collective called stegan0gram"; 404 Media and WIRED say the hackers "ripped down a Flock camera above a roadway." | `ddosecrets-flock-2026`; `micahlee-flock-2026`; `wired-flock-camera-2026` |
| "More than 1.6 million images of about 50,000 vehicles in 21 days" (SAN's summary) | "about 21 days of activity across several periods," "roughly 50,200 vehicles," "about 1.6 million images," counted from the camera's logs | `wired-flock-camera-2026` |
| GainSec: "51 findings and 22 CVEs across the Falcon, Sparrow, Raven and the compute box" | "51 findings, 22 with assigned CVEs and an additional 8 pending"; the 22 findings carry 15 distinct CVE numbers, and some findings concern apps rather than devices. The site says "51 security findings." | `gainsec-whitepaper-2025` |
| The University of Washington's three routes: direct sharing, the national lookup, and local agencies searching on federal agencies' behalf | "front door" (direct sharing), "back door" (access "without explicit authorization by the network owner") and "side door" (searches by authorized users "on behalf of other agencies"); the report offers the national lookup only as a possible cause of the back door, since "the records released to UWCHR did not reveal whether that box had been checked." | `uwchr-washington-2025` |
| WIRED says Flock raised the price for new cameras "in April 2023" | WIRED quotes an email of November 2023 that says "on April 1st"; the year follows from the email's date and its past tense | `wired-costs-2026` |
| Micah Lee's figures | Confirmed as given: Android 8.1, patch level 2018-06-05, Linux 3.18.71; 19 of 20 apps sharing a library; plaintext credentials; the media key on the same partition; Flock's statement to 404 Media and WIRED | `micahlee-flock-2026` |

## Corrections, sixth review (9 October 2026)

A second pair of fact-checks of the reference pages, after the fifth review's corrections had been applied. Each row
was fixed where it appears; the Outcomes data was rebuilt offline.

| What the pages said | What the record shows | Source |
|---|---|---|
| Flock's 2026 terms "no longer say it will not sell customer data" (Economics, Claims) | The February 2026 terms dropped "Flock does not own and shall not sell Customer Data," the A.C.L.U. and Footnote 4a found; the terms updated Aug. 21, 2026, say "Flock shall not sell Customer Data" and keep the perpetual license. | `flock-tc-2026`; `aclu-terms` |
| Disputes "go to arbitration in Georgia" | Georgia law governs; disputes go to mediation, then arbitration, both administered by the American Arbitration Association; no place is named. | `flock-tc-2026` |
| Fourteen bibliography dates, such as Flock's Privacy and Access post (2023) and 404 Media on Customs and Border Protection (October 2025) | Each document's own date: Jan. 4, 2019; Aug. 25, 2025; and so on for flock-mobile-app, flock-video-webinar, flock-statement-2025, flock-hacked, flock-deletion, flock-audio, flock-terms-update, aclu-terms, footnote4a-trust, police1-condor, footnote4a-dunwoody and 404-narrative-2025. | `src/content/sources.json` |
| The annual fee's coverage cited to the implementation guide; "site surveys and 811 locate scheduling" listed as covered | The guide does not itemize the fee; Indio's staff report and Richland's agreement do. The guide lists site surveys and locates as part of the standard implementation service, which the one-time installation fee pays for. | `indio-2023`; `richland-agreement-2023`; `flock-impl-guide` |
| "Flock states it has no contract with ICE" | 404 Media reported it in its own voice; no cited Flock statement says it. The 4,000 lookups were by local and state police, for federal agencies, as an informal favor or with a potential immigration focus. | `404-ice-2025` |
| The case-number requirement, cited to Tech Times alone | Flock's own announcement gives "by the end of the year" and the emergency bypass; now cited. | `flock-guardrails-2026` |
| Claim 18: "more than 60 of Flock's Condor video cameras … some plate readers were among them"; Flock "attributed the exposure to carrier testing" | Dozens of devices, most of them Condor cameras; Flock publicly called it "a limited, isolated configuration issue" and told police departments the units were in testing with cellular carriers. | `404-exposed-2026`; `gainsec-2026`; `wflx-condor-2026` |
| Plate covers: a verdict without its basis | The verdict rests on Flock's description of what it records; no independent test is published. | `flock-flex-datasheet` |
| Placement: Flock's product page "describes cameras for high-speed, multi-lane roadways" | The phrase describes one plate-reader model. | `flock-lpr-products` |
| The InvestigateTV report "in June 2026"; "a Flock representative said the camera was not built to track people" | The report ran June 15, 2026; asked whether the cameras are designed to track a person, Flock's chief communications officer said, "Not to track a person, no." | `investigatetv-condor-2026` |
| Deletion by an S3 lifecycle policy logged to CloudTrail, stated as fact | Flock's description, now attributed to Flock. | `flock-deletion` |
| Dallas's cameras would "stay on for at least 90 days" | For 90 days. | `fox4-dallas-2026`; `texastribune-reprieve-2026` |
| Texas: "900 cameras or more" switched off | More than 900. | `texastribune-unplugged-2026` |
| Institute for Justice: "well over 100 incidents of misuse or error" | More than 100 incidents of plate-reader abuse and misuse. | `ij-abuse-2026` |
| Cincinnati: "28 arrests" | 28 calls closed with an arrest; they count calls, not people. | `cincinnati-cfs` |
| Los Angeles: Axon readers and 298 pole cameras | The inspector general also lists 140 Motorola readers on patrol-car roofs and seven trailer cameras. | `lapd-oig-2026` |
| Fee schedule: "technician visit without reinstall" | A technician visit for any reason not listed, $350. | `flock-fee-schedule` |
| Raven: "only clips of events are uploaded"; distress detection "tried with a small number of customers" | Flock's statements, now attributed to Flock. | `flock-audio`; `therecord-distress-2026` |
| Components: "The 14 Parts Inside a Flock Camera"; a state "requires" crash-tested poles; 100 mph at 100 feet | The band clamps are outside the case; the guide says "as may be required"; the data sheet gives 100 mph at up to 90 feet. | `flock-impl-guide`; `flock-flex-datasheet` |
| Outcomes: "21 of 74 published outcome records can be tied to a mapped camera" | Within 150 meters does not tie a result to a camera: of the 21, five report a stop, a recovery or an arrest, nine report hits or calls only, and seven are Windsor camera sites with no case named. | `data/outcomes/sources/*` |

## Corrections, fifth review (9 October 2026)

Two independent fact-checks of the eight reference pages, after the fourth review's corrections. Every number, name
and date in the heads, decks, figure titles, notes and table cells was traced to its source. Each row below was
fixed where it appears. The Outcomes data was rebuilt offline, and its camera positions and matches did not change.
The home page changed in one place: the chart of mapped against published counts no longer lists Piedmont or
Lafayette.

| What the reference pages said | What the record shows | Source |
|---|---|---|
| A case number "became a mandatory field in August 2026" | Flock said in August 2026 that it would require a case number for every law enforcement search by the end of the year, with an exception for emergencies; the number is typed in, not checked. | `techtimes-casecodes-2026` |
| Cambridge, Mass., had its cameras removed when the city ended its contract (Claims, Economics) | Flock installed two cameras after the city ordered its cameras taken down; the city's discovery of them led it to end the contract. | `cambridgeday-2025` |
| Reads are stored in AWS GovCloud "US-East" with "AES-256" encryption | Flock's policy says reads are transferred to the AWS government cloud, and a company post says all its CJIS data is stored there. No independent source confirms either; the region and cipher are not published. | `flock-lpr-policy`; `flock-privacy-access` |
| Data is sent over "TLS 1.2 or higher" | HTTPS and TLS, according to Flock's architecture summary; the version is not published. | `flock-arch-2024` |
| Researchers found exposed Flock plate readers | In December 2025 and January 2026, researchers found dozens of Flock devices, most of them Condor video cameras, reachable on public addresses with an administration page that needed no password. One researcher said some plate readers were among them. Flock said only Condor cameras were affected. | `404-exposed-2026`; `gainsec-2026`; `wflx-condor-2026` |
| Flock's facial-recognition statement and a Condor test, cited to an Aug. 13, 2026, story | Flock says its system does not use facial recognition. The InvestigateTV report in which a Condor camera followed a reporter ran on June 15, 2026. | `flock-data-privacy`; `investigatetv-condor-2026` |
| Covered plates and paper plates, as the policy's attributes | The Falcon Flex data sheet lists missing, covered and paper plates, as does a 2023 sales presentation; the policy names only color and make. The verdicts rest on Flock's descriptions. | `flock-flex-datasheet`; `flock-deck-2023` |
| Jalopnik confirmed in a teardown that the cameras do not measure speed | Jalopnik noted Flock's own statement that its cameras "do not currently measure vehicle speed." Flock also sells trailers that pair a reader with a speed sign. | `jalopnik-speed` |
| Federal agencies searched the data "for immigration enforcement" | Logs obtained by 404 Media in 2025 show more than 4,000 lookups that local agencies ran for federal agencies or at their request, some listing ICE or immigration as the reason. | `404-ice-2025` |
| Canceled cities "switched to other vendors"; private cameras kept running "in several cities" | Axon took over in a few cities; Denver is the documented case of privately contracted Flock cameras that kept running. | `404-axon-2026`; `denverite-2026` |
| Cameras are placed mid-block, at highway ramps and at city limits, per the implementation guide | Flock's product page describes cameras for "high-speed, multi-lane, and off-shoulder roadways," and the company sells portable units and trailers. | `flock-lpr-products` |
| The Falcon case is "8.75 inches tall"; it covers "two lanes at 15 feet"; replacement kits from $50 to $150 | 8.75 inches long. The 100 feet, two lanes and 100 miles an hour are from the Falcon Flex data sheet, which also gives a maximum distance of 90 feet. The kits are Flex replacements in the fee schedule, so they were removed from the Falcon's records. | `flock-techspecs`; `flock-flex-datasheet`; `flock-fee-schedule` |
| Raven's distress-listening feature was "withdrawn in 2026," cited to a 2025 source | It was tried with a small number of customers and removed in July 2026. | `therecord-distress-2026` |
| 196 sources, 18 of them cited nowhere on the site | The 18 were removed. Counts by origin are computed when the site is built. | `src/content/sources.json` |
| Source dates: 404 Media on exposed cameras, January 2026; Jalopnik, 2025; The Record on Norfolk, as dated | Dec. 22, 2025; July 6, 2026; Jan. 27, 2026. | `404-exposed-2026`; `jalopnik-speed`; `therecord-norfolk-2026` |
| The claims' middle verdict, "Nuanced" | Renamed "The record is mixed," and defined on the page: the record supports part of the claim, or the answer depends on the product, its settings or which evidence is weighed. | — |
| Lexington: 125 Flock cameras, March to November 2022 | Totals since the first reader was installed in March 2022, with no end date given; the department has 125 readers now. | `lexington-lpr` |
| Los Angeles: readers "plus 50 Flock cameras donated" | The inspector general lists 298 pole cameras, 160 Motorola and 138 Flock, 50 of the Flock cameras loaned at no cost after the Palisades Fire, besides the Axon readers in patrol cars. | `lapd-oig-2026` |
| Story County: 79 percent of alerts wrong | 168 of 214 hits in the report of erroneous hits, from Axon in-car readers; no rate is printed. | `footnote4a-hotlist` |
| Piedmont: 48 cameras; Lafayette, Colo.: 30 | Neither city's report gives a camera count; both read "count not stated," and the two are no longer in the home page's chart of published counts. | `piedmont-2025`; `lafayette-co-alpr` |
| Denver: "12 months from May 2024"; "the city later ended the contract" | A one-year pilot from May 2024. After the city ended its contract, privately contracted Flock cameras kept running. | `denverite-2025`; `denverite-2026` |
| News outcomes: "Interstate 55, Jefferson City, Mo."; "Interstate 70, Platte City, Mo."; recoveries and arrests counted from the summaries | The I-55 camera was in Illinois; the I-70 pursuit ran across Missouri. The place now given is the case's, and the rows give no counts, since the reports' summaries do not state them consistently. | `lehman-tracker` |
| State v. Hagwood: conviction affirmed | Evidence admitted and conviction affirmed; the judgment was reversed in part on the sentence. | `hagwood-2026` |
| National statement, Institute for Justice: "more than 200 incidents, including 27 wrongful stops" | Well over 100 incidents of misuse or error, compiled from news reports; the 27 come from a separate review. | `ij-abuse-2026` |
| Cincinnati calls of type LPR, 2018 to 2022: 2,532 with coordinates | 2,398. | `cincinnati-cfs` |
| Outcomes: "every other camera on the map has no public outcome record"; 115,437 cameras on the map | No public outcome record tied to its location; the national map shows 115,249, the Oct. 8 snapshot's count. | `deflock-tiles-2026` |
| Federal contracts: "one-year purchases" | Three contracts totaling $520,050 as of Oct. 9, 2026: United States Park Police, $433,600, with a $202,000 option exercised Sept. 18, 2026; Veterans Affairs, $42,000, with a $21,000 option exercised Oct. 6, 2026; Veterans Affairs, $44,450, July 2, 2023, to July 2, 2025. | `usaspending-uspp-2025`; `usaspending-va-2025`; `usaspending-va-2023` |
| Federal access: "Flock states it has no contract with any DHS agency" | Not in the cited statement. 404 Media reported that Flock paused its federal pilots, including Customs and Border Protection's; Senator Wyden's letter covers Homeland Security Investigations. | `404-cbp-2025`; `wyden-flock-2025` |
| Smyrna, Ga.: 75 cameras | 75 plate readers, 70 live video cameras, a mobile security trailer and two drones, a city spokesperson said. | `mdjonline-smyrna-2025` |
| Florida "funded Flock readers" | Since September 2025, 18 agencies have asked for money for about 440 plate readers, made by Flock and others, through the State Board of Immigration Enforcement; the governor approved about $4.6 million in requests. | `wusf-florida-funding-2026` |
| Dallas: "$1.7 million" from the state; $125,000 of "UASI funds" | Nearly $1.7 million ($1,690,500) from a state grant, and $125,000 from a federal homeland security grant. | `govtech-dallas-2025`; `govtech-dallas-2026` |
| Texas Department of Public Safety: "at least 940 in use" | At least 940 installed as of Sept. 2, 2026, according to an email a lawmaker shared. | `texastribune-dps-2026` |
| Oklahoma City: term not stated | A one-year renewal through June 30, 2027. | `okgazette-okc-2026` |
| What the annual fee covers, cited to the implementation guide | The guide does not itemize it; Indio's 2023 staff report and Richland's agreement do. | `indio-2023`; `richland-agreement-2023` |
| Installation steps: carriers by name, crews, "two days," "about half and half" | Not in the implementation guide, so removed. Bucket trucks are for mounts higher than 14 feet. | `flock-impl-guide` |
| At the end of a contract, Flock removes the cameras "within six months" | Agreements from 2023 and earlier: within six months of expiration, or within "a commercially reasonable period of time" after a termination for convenience; the 2026 terms say "a commercially reasonable time." | `richland-agreement-2023`; `flock-tc-2026` |
| Fee schedule: "highway pole" replacement | "Advanced pole," $5,000, the highest replacement fee. | `flock-fee-schedule` |
| Roanoke canceled "41" cameras, cited to a June 24 article | Cited to Cardinal News, July 6, 2026, which reports it. | `cardinal-roanoke-2026` |
| Columbia, Mo.: arrests per 100 alerts | Cases cleared by arrest, which counts cases, not people. | `columbia-mo-2025` |

## Corrections, fourth review (9 October 2026)

An audit of the eight reference pages against the corrected story. Each row was fixed where it appears (Data,
Journey, Claims, Deployments, Economics, Components and Outcomes) and the Outcomes data rebuilt offline; camera
positions and matches did not change.

| What the reference pages said | What the record shows | Source |
|---|---|---|
| Plates are compared against "NCIC, NCMEC, AMBER, state and custom lists" | Flock's policy names the F.B.I.'s National Crime Information Center and the National Center for Missing and Exploited Children; its datasheet names Amber Alerts and custom lists. No state lists are documented. | `flock-lpr-policy`; `flock-flex-datasheet` |
| A hit goes "to officers' phones" in 10 to 15 seconds, per the datasheet | The datasheet gives notifications in 10 to 15 seconds on average; it does not say phones. Alerts reach officers; the app delivers them within a set radius. | `flock-flex-datasheet`; `flock-mobile-app` |
| Reads are deleted "after seven days by default" | Seven days is the default for new customers since Aug. 13, 2026; existing customers keep the periods they set. The 21-day and 60-day limits apply unless the data is needed for an investigation, and California's 60 days applies to its Highway Patrol. | `flock-guardrails-2026`; `va-code-2-2-5517`; `wa-sb6002-2026`; `ca-sb34` |
| Evidence Mode keeps data "indefinitely" | No published limit. | `flock-guardrails-2026`; `aclu-guardrails` |
| Each upload is "a set of image crops and text"; the payload is "crops, metadata" | Flock's policy says the plate and vehicle images are transferred to its cloud; no statement mentions crops. | `flock-lpr-policy` |
| The cameras download "the national lists" twice a day | The ACLU's finding covers the F.B.I.'s NCIC list. | `aclu-2022` |
| The upload, cloud and matching stops take "seconds" (Journey) | No time is published for them; only the alert's 10 to 15 seconds is. | `flock-flex-datasheet` |
| Texas "directed at least $30 million in insurance-fee grants to local Flock networks before the governor halted the program" | Grants and contracts with state and local agencies, the Department of Public Safety among them; the governor paused state funding on Aug. 27, 2026. | `texastribune-abbott-2026`; `texastribune-dps-2026` |
| The Department of Public Safety had "at least 940 installed" | At least 940 in use, according to an email a lawmaker shared; on Sept. 4 the department said it would pause installing more but keep using its own. | `texastribune-dps-2026` |
| Florida's DOT "revoked all state right-of-way permits" | It revoked permits for Flock cameras on state land next to roads. | `wusf-fdot-2026` |
| Annual recurring revenue "about $500 million by March 2026, up from $285 million at the end of 2024" | Sacra's estimates are about $450 million in October 2025 and $500 million in March 2026; the earlier figure is not on its page. | `sacra-flock` |
| Rhode Island's contract was "announced July 2026" | WJAR reported on July 30, 2026, a contract signed months earlier. | `turnto10-ri-2026` |
| Oklahoma City: 90 cameras, cited to two sources that do not give the count | The Oklahoma Gazette reports $270,000 through June 30, 2027, "to continue to operate 90 cameras"; now cited. | `okgazette-okc-2026` |
| Mourtgos and Adams: 216 agencies "from 2017 to 2023" against "about 3,100"; "theft arrests up 15.9%"; "averaged across agencies … no statistically significant change"; thefts "already falling" | Adoption 2019 to 2024 (168 before the crime data end) against 3,108; the clearance share, 7.4 percent before, rose by about 16 percent of that level, a rise that began before the cameras went live; with population or agency-month weighting the change cannot be told apart from zero. The "already falling" claim is not in the story's sources and was dropped. | `mourtgos-adams-2026`; `reason-flock-study-2026` |
| Los Angeles: "161 were correct plate reads of cars no longer stolen"; "0% of alerts wrong"; an alerts-per-read rate | The inspector general: accurate reads of cars that, it turned out, had not been stolen, from records not updated in time; 161 of 50,183 is 0.3 percent. Reads are from all readers and alerts from in-car readers, so no rate between them is printed. | `lapd-oig-2026` |
| Los Angeles "suspended its Flock agreement", cited to a Tech Times article whose headline repeats the withdrawn "one in three" reading | The department let its contract expire on July 11, 2026, suspending the agreement; now cited to FOX 11, and the Tech Times source is removed. | `foxla-lapd-2026` |
| Oakland: a recoveries rate built on 174 | The report gives 174 in its summary and 25 in its table by offense; both are in the note, and no rate is printed. | `oakland-pac-2026` |
| Story County: 168 wrong alerts, read against the story's 165 | 168 is 165 wrong-state plus three incorrect, all counted as wrong on the Outcomes page; the story's 77 percent is the wrong-state share alone. The note now says so. | `footnote4a-hotlist` |
| Windsor: "the council paused the cameras in 2026" | The cameras were switched off in February 2026; on July 6 the council voted 5 to 4 to keep them off. | `patch-windsor-2026` |
| Roseville's 71 percent, without Flock's response (Claims, Journey) | Flock called the figure a mischaracterization; added. | `sacbee-roseville-2026` |
| A 30-day "Oregon cap" in the retention list | No source cited for it; removed. | — |
| An unsourced "more than 120,000 cameras" in the overview's unused intro | Removed. | — |

## Corrections, third review (8 October 2026)

A second independent fact-check of every claim changed after the first two reviews.

| What the site said | What the record shows | Source |
|---|---|---|
| Contracts from 2021 to 2023 added a one-time installation fee of $250 to $350 | No cited document shows $250 or a 2021 contract. Richland's 2022 order form lists $350; Indio's 2023 order form $650, or $150 on existing infrastructure; Flock's 2023 Orlando proposal $650. The story, Economics and Install pages now say so. | `richland-agreement-2023`; `indio-2023`; `flock-deck-2023` |
| A range of $2,000 to $2,500 a year in 2021–23 contracts (price chart band, Economics history) | Nothing supports the low end; the band is removed and the chart shows only documented prices, now including Richland's $2,500 in September 2022. | `richland-agreement-2023` |
| The annual fee covers "installation labor" | The implementation guide does not itemize the subscription, and a separate installation fee is billed; removed. | `flock-impl-guide` |
| Dallas shut off its grant-funded cameras, then said it would turn them back on | Local reporting says they stayed on: the department said on Sept. 1 it would switch them off, and on Sept. 30 that they would stay on for at least 90 days. The Texas Tribune's Sept. 24 count of switch-offs, which includes Dallas, is now attributed. | `fox4-dallas-2026`; `texastribune-reprieve-2026`; `texastribune-unplugged-2026` |
| Timeline: Dallas's announcement on Sept. 2; its reprieve on Oct. 2 | Sept. 1 ("announced Tuesday"); Sept. 30 (after "Wednesday's meeting"). | `texastribune-dps-2026`; `fox4-dallas-2026` |
| State grants "paid for at least 3,200 cameras at local agencies" | They "helped state and local agencies install at least 3,200", the Department of Public Safety among them; the $30 million includes contracts. | `texastribune-abbott-2026`; `texastribune-dps-2026` |
| Windsor: a mapper "removed them" in changeset 190182036 | That changeset deleted one node; the same mapper deleted 14 in 12 changesets, each noting the camera had been removed, "presumably" because of the contract's cancellation. | `osm-windsor-2026` |
| "Each agency counted equally" | Each agency-month: Table S7's "Equal agency-month weighting". | `mourtgos-adams-2026` |
| "216 adopting agencies and 3,108 others, 2017 to 2023" | Adoption ran from 2019 to 2024, with 168 agencies before the crime data end; the crime data cover 2017 to 2023. | `mourtgos-adams-2026` |
| DPS "will keep using its own network of at least 940 cameras" | The count comes from an email a lawmaker shared; neither DPS nor Flock discloses it. Now attributed. | `texastribune-dps-2026` |
| Oklahoma City: "a new Flock contract" | A renewal. | `okcfox-okc-2026` |
| Washington limits use "to felonies and gross misdemeanors" | Also to vehicles that are stolen or registered to people with arrest warrants, and to missing or endangered people. | `wa-sb6002-2026` |
| Hot lists include "Amber Alerts, state lists and custom lists", cited to Flock's policy | The policy names NCIC and NCMEC; the datasheet adds Amber Alerts and custom lists. "State lists" has no source and is removed. | `flock-lpr-policy`; `flock-flex-datasheet` |
| An alert "reaches officers' phones" in 10 to 15 seconds | The datasheet names no device: "reaches officers". | `flock-flex-datasheet` |
| Los Angeles: cars "no longer stolen" | The inspector general "determined that the vehicles had not been stolen". | `lapd-oig-2026` |
| 433 counties with none "in the Plains and the Mountain West" | The count includes Iowa, Minnesota and Missouri. The step now names the four states with the most such counties. | computed, `countiesNoneTop` |
| Lowe's 1,757; The Home Depot 1,154 | 1,767 and 1,162 once spelling variants are grouped. | computed |
| Rhode Island's contract "signed earlier in the year" | "Signed the initial agreement with Flock months ago." | `turnto10-ri-2026` |
| El Paso: use "halted" | The City Council later voted to remove the 150 cameras. | `texastribune-reprieve-2026` |
| The cancellations stood alone, without a count of additions; Finding Flock's stance unstated; the shareholder votes not reported | No count of contracts added exists in the record; Flock's own ratio claim, attributed, now sits beside the 45, with Finding Flock's description of itself and the May vote results. | `kare11-flock-2026`; `findingflock-about`; `homedepot-8k-2026`; `lowes-8k-2026` |
| Revenue "over a similar period": $500 million in March 2026, up from $285 million at the end of 2024 | The 45 decisions run from Aug. 5, 2025, to Sept. 25, 2026; Sacra's estimates inside that period are $450 million (October 2025) and $500 million (March 2026). | `sacra-flock`; `findingflock-cancellations` |
| Smyrna: "75 plate readers, 70 video cameras, one trailer, two drones" | The Marietta Daily Journal reports 75 more plate readers and two drones; WSB-TV reports 70 new cameras, two of them drones. Neither readable text gives the video cameras or the trailer; both reports are now given as they stand. | `mdjonline-smyrna-2025`; `wsbtv-smyrna-2025` |

## Corrections, second review (8 October 2026)

| What the site said | What the record shows | Source |
|---|---|---|
| Oakland's police reported 293 cameras | The 2025 annual report counts 290 cameras "funded and deployed"; 293 was Oaklandside's figure. | `oakland-pac-2026`, p. 7 |
| Oakland's 638.7 million "plates read" | Reads: the same plate can be read many times a day. | `oakland-pac-2026`, p. 2 |
| Oakland: 162 arrests, 174 vehicles, 51 guns | The report's summary says so; its own table by offense totals 162, 25 and 50. Both are now shown. | `oakland-pac-2026`, pp. 11–12 |
| Outside agencies "do not report" their outcomes | They "do not always" report them, and the department cannot see their records. | `oakland-pac-2026`, p. 4 |
| Los Angeles: 210.6 million reads and 50,183 alerts, side by side | The reads are from all the department's readers; the alerts and outcomes from Axon in-car readers only. The ladder now labels each. | `lapd-oig-2026`, pp. 14–16 |
| Los Angeles's figures "as three departments count them" | They come from the Police Commission's inspector general. | `lapd-oig-2026` |
| Grafton, Mass. | The Village of Grafton, Wis. | `grafton-2024` |
| Installation rose from $250–$350 to $1,000–$1,250 | The 2026 schedule applies to changes a customer requests after the deployment plan is agreed; it is no longer compared with contract installation fees. The "2021" column of earlier fees had no source and is removed. | `flock-fee-schedule`; `flock-impl-guide` |
| Six to 12 photos, cited to the CEHRP teardown | The teardown gives no count; Jalopnik does. | `jalopnik-speed` |
| "Crops and text are sent; full frames and video are not" | No Flock statement found; replaced with the policy's own words on what is transferred. | `flock-lpr-policy` |
| Vehicle Fingerprint fields cited to Flock's policy, which lists only color and make | Flock's 2020 Wing announcement lists aftermarket wheels, a roof rack and a trailer hitch; its 2023 presentation lists type, make, color, state, missing or covered plates, bumper stickers, decals, roof racks and back racks; The Texas Tribune reports dents. Each field now cites one of these. | `flock-wing-2020`; `flock-deck-2023`; `texastribune-unplugged-2026` |
| The two Texas searches, cited to 404 Media | The one-week search and the shared reason come from EFF's records. | `eff-texas-2025` |
| Flock cut its default from 30 days to seven on Aug. 13 | For new customers; existing customers keep their periods. | `flock-guardrails-2026` |
| Alerts within about 10 to 15 seconds to nearby officers | On average, 10 to 15 seconds, per the datasheet; "nearby" is not in it. | `flock-flex-datasheet` |
| Lists are pushed to cameras twice a day | The ACLU says the NCIC lists. | `aclu-2022` |
| Virginia's 21-day cap, cited to a think tank | Cited to the statute. | `va-code-2-2-5517` |
| Timeline: State Police "announce" 39 readers on July 30 | WJAR reported it July 30; the contract was signed earlier. | `turnto10-ri-2026` |
| Timeline: "requires multifactor login" on Aug. 13; "stop spending"; grants "paid for" 3,200 | Multifactor login became mandatory at the start of August; the order paused funding; the grants helped install at least 3,200. | `flock-guardrails-2026`; `texastribune-abbott-2026` |
| Timeline rule: "a large city … decisions reported as firsts" | Rewritten to describe the selection actually made, which includes contracts added and kept. | `timeline-2026.json` |
| Finding Flock: "cancel, pause, deactivate or not renew" | Its 45 include one rejection. | `findingflock-cancellations` |
| Dallas "said it would switch off 321 cameras on Sept. 15" | Superseded by the third review: the department said on Sept. 1 it would switch them off, kept them running, and on Sept. 30 said they would stay on for at least 90 days. | `fox4-dallas-2026`; `texastribune-reprieve-2026` |
| Oklahoma City: "for 90 cameras" | The cited story gives the contract (about $270,000, 5 to 3) but no count; the count is removed from the timeline. | `okcfox-okc-2026` |
| The map's alt text: 143,595 dots; the step: 143,929 readers | Both are right and now say so: 334 are outside the map's frame. | `meta.json` |
| Mapped vs. published: Oakland 293 | 290, from the report. | `oakland-pac-2026` |

## Corrections, first pass

| What the site said | What the record shows | Source |
|---|---|---|
| LAPD: 498 alerts, 161 wrong (32%), misread plates | 50,183 in-car alerts (5,911 unique plates) on 1 Aug–30 Sep 2025, from Axon in-car readers; 161 were correct plate reads of vehicles that "had not been stolen"; 337 vehicles recovered; 74 arrests from 68 stops; 4,575 with no action recorded. "498" was 161 + 337, not a count of alerts. | `lapd-oig-2026`, pp. 2 and 15–16 |
| Story County: Flock cameras; "every wrong hot-list hit" | The sheriff's office's "Erroneous hotlist hits" report from its Axon in-car readers, 214 rows from NCIC lists: 165 wrong state, 3 incorrect, 10 correct with no action, 29 no action, 7 dismissed. Its hits are where patrol cars were, so they are no longer matched to fixed cameras. | `footnote4a-hotlist` ("an overview of Axon data"); `data/outcomes/sources/story-rows.json` |
| Texas search: April 2025; "no warrant or case number" | Two searches on 9 May 2025: one week across 17,684 cameras in 1,295 networks, then a month across 83,345 cameras in 6,809 networks. Both logged "had an abortion, search for female" and the case number of the sheriff's death investigation. | `eff-texas-2025`; `404-texas-2025` |
| "Outside agencies ran 521 searches for every local one" | ALPR Watch counted 29.3 million network-audit rows (searches by anyone in the network that touched an agency's data) against 56,230 organisation-audit rows (the agency's own searches) across the logs it obtained. Rows, not distinct searches. The story no longer uses the figure. | `alprwatch-foia-2025` |
| Oakland: "recoveries and arrests are the 425 outcomes" | 425 "success stories" logged in Flock's outcome feature; see the second review for the report's two sets of totals. Stolen-plate and stolen-vehicle notifications stayed switched off for lack of staff. | `oakland-pac-2026`, report pp. 2–4 and 11–12 |
| Roseville: 1,011 attributed to a page that only gives 71% | 1,011 of 1,427 stolen-vehicle and felony alerts in 2023–24 (71%) involved a misread plate; a lieutenant said none led to a contact or an arrest; Flock called the figure a mischaracterization and the deployment unusual. | `sacbee-roseville-2026` |
| "More than eighty jurisdictions have ended Flock contracts" | Finding Flock lists 45 verified decisions from Aug 2025 to Sep 2026: 23 cancelled, 11 not renewed, 6 paused, 4 deactivated, 1 rejected. Not exhaustive. | `findingflock-cancellations` |
| Columbia: 217 cases, six categories | 217 case outcomes; eight categories (69 cleared by arrest, 52 leads, 33 in progress, 31 unable to locate, 20 cleared otherwise, 7 no action, 3 warrants issued, 1 added to a hot list) sum to 216. | `columbia-mo-2025` |
| Outcomes coverage: 239 locations, 220 placed, 32 within 150 m | 74 records tied to fixed cameras, 55 placed, 21 within 150 m of a mapped camera on their own; 5 road-only records are placed at a camera on the named road by construction and no longer count as matches; Story County's 163 in-car hit locations are reported separately. | `scripts/outcomes/build.mjs` |
| Tucson: 12 places | 10 places; two intersections appeared with their street names in either order. | `tucson-cfs`; build script |
| Green Bay and the 140-day Nashville pilot: rates per million reads | No rates: the reads and alerts cover different time windows. | `greenbay-audit-2026`; `nashville-lpr-sampling-2023` |
| Mourtgos and Adams: finding only | The finding now sits beside the alternatives in the paper's own appendix and the Institute for Justice's reading of them; see the story table above. | `mourtgos-adams-2026`; `reason-flock-study-2026` |

## Figures computed in this repository

Produced by `scripts/story/build.mjs` from the inputs pinned in `data/story/manifest.json` (URL, size, SHA-256,
ETag and fetch time of each download; run `scripts/story/fetch.mjs` to fetch them again). The machine-readable copy
of every figure below, each with its source ids, is `public/data/story/stats.json`; `tests/data.spec.ts` checks that
the tables add up to it.

- **Camera data**: OpenStreetMap plate readers as served by DeFlock's hourly vector-tile archive
  (`deflock-tiles-2026`), read at zoom 9, where every point is kept with its tags. Snapshot: the latest edit in the
  archive, 29 November 2026 (14:47 UTC). "Mapped" means tagged in OpenStreetMap by volunteers; it is not an official count
  (see the completeness table).
- **Population**: U.S. Census Bureau Vintage 2025 estimates (`census-pop-2025`; places, `census-places-pop-2025`),
  July 1, 2025. Until 29 November 2026 the site used Vintage 2024.
- **Boundaries**: Census 2024 cartographic boundary files, counties and places, 1:500,000 (`census-boundaries-2024`).
  Connecticut uses its planning regions, as the Census Bureau now does.
- **Rates** use the 50 states and D.C.; Puerto Rico (153 Flock cameras, 4.8 per 100,000) appears in the tables only.

| Figure | Value | How |
|---|---|---|
| Mapped plate readers | 147,385 | every point in the archive's `cameras` layer (DeFlock's export of OpenStreetMap plate readers), de-duplicated by OSM id |
| Inside the map's frame | 146,999 (386 outside: Puerto Rico and elsewhere) | Albers USA projection, `cams.bin`; the 8 October figures given here before, 143,595 and 334, should have read 143,575 and 354 |
| Mapped Flock cameras | 117,434 | `brand` field equal to "Flock Safety" |
| Flock share | 80% of all mapped readers; 84% of those with a make tagged | 117,434 / 147,385; 117,434 / 140,518 |
| Other makes | Motorola Solutions 7,959; Genetec 3,988; Axis 2,552; Leonardo 1,488; Rekor 935; Axon 877; no make tagged 6,867 | `public/data/story/operators.json` |
| Never edited since first mapped | 76% | `osmVersion` equal to 1 |
| Flock cameras, U.S. | 117,221 (50 states and D.C.); 213 elsewhere, 153 of them in Puerto Rico | point in county polygon; 42 points within 1 km of a county assigned to the nearest, 20 outside every county |
| U.S. rate | 34.3 per 100,000 residents | 117,221 / 341,784,857 |
| Regions | South 41.6, Midwest 39.6, West 34.0, Northeast 11.7 per 100,000 | Census regions |
| Highest state rate | Georgia, 84.7 per 100,000 (9,571 cameras; 2.5 times the U.S. rate) | then Ohio 53.1, Texas 50.6, Alabama 50.0, Indiana 49.5 |
| Lowest state rates | New Hampshire 0.8, Vermont 2.8, Maine 3.0, Alaska 3.4, Hawaii 4.6 | |
| Most cameras | California 17,480; Texas 16,057 | |
| Counties with none mapped | 880 of 3,144 (home to 3.9% of residents) | 50 states and D.C. |
| Highest rate, counties of 1 million or more | Fulton County, Ga., 120.0 per 100,000 (1,319 cameras; population 1,098,791) | the story's zoom target, chosen by this rule |
| Most cameras, county | Harris County, Tex., 3,790 | |
| Flock cameras with an operator tagged | 16,317 (14%) | `operator` field present |
| Operator classes, among those tagged | police and sheriffs 10,023 (61%); retailers and shopping centers 3,298 (20%); Flock Safety listed 1,365; other government 629; unclear 461; business 229; residential 217; schools 95 | every name with 10 or more cameras classed by hand in `data/story/operator-classes.json`; smaller ones by keyword; all published in `operator-classes.csv` |
| Largest named operators | Lowe's 1,786; Home Depot 1,197; California Highway Patrol 437 | spelling variants grouped (`canonical` in the class file) |
| Added in the week before the snapshot | at least 959 readers, 554 of them Flock's | nodes at version 1 first mapped since Nov. 22, 2026 |

### Mapped against published counts

Flock cameras mapped inside each city's Census 2024 boundary, against the count the city or its reporting
published. Mapping includes cameras run by others inside city limits (the California Highway Patrol in Oakland,
retailers, homeowner groups), and published counts can be older than the map, so neither number is the other's
error; the table shows how far "mapped" can sit from a published figure.

| City | Mapped (police-tagged / other operator / untagged) | Published | Source |
|---|---|---|---|
| Oakland, Calif. | 518 (20 / 396 / 102); 375 of the "other" tagged to the CHP | 290 (2025 annual report) | `oakland-pac-2026` |
| Denver | 145 (1 / 7 / 137) | 111 at about 70 sites (2024–25) | `denverite-2025` |
| Lexington, Ky. | 195 (60 / 16 / 119) | 125 (December 2025) | `lexington-lpr-locations` |
| Berkeley, Calif. | 80 (40 / 6 / 34) | 52 (2025) | `berkeleyside-2025` |
| Dallas | 931 (62 / 10 / 859) | 684 (September 2026; 321 paid for by state grants) | `govtech-dallas-2026` |
| Houston | 2,296 (1 / 168 / 2,127) | 3,800 police and private (2024, per city officials) | `houstonchronicle-flock-2025` |

Piedmont, Calif., and Lafayette, Colo., were in this table until Oct. 9, 2026, with counts of 48 and 30 that
their cited reports do not give; both were removed. Counts above are from the 29 November 2026 snapshot.

The Pew Research Center made its own count from OpenStreetMap (`pew-flock-2026`, Nov. 9, 2026), pulled through the
Overpass API on Sept. 17, 2026, against nodes tagged as surveillance, ALPR and Flock Safety. Its figures sit below
this site's, as an earlier pull and a narrower filter would, and rank the states the same way at the top:

| Figure | Pew (Sept. 17, 2026) | This site (Nov. 29, 2026) |
|---|---|---|
| Flock cameras, 50 states and D.C. | 109,577 | 117,221 |
| Highest rates | Georgia 80, Ohio 51, Texas 49 per 100,000, "followed closely by Indiana and Alabama" | Georgia 84.7, Ohio 53.1, Texas 50.6, then Alabama 50.0 and Indiana 49.5 |
| Georgia; Ohio; Texas, cameras | 8,944; 6,024; 15,318 | 9,571; 6,322; 16,057 |
| Harris County; Fulton County | 3,490; 1,244 | 3,790; 1,319 |

Pew credits "U.S. Census Bureau 2025 population estimates," but its state rates match the July 1, 2024 estimates
(Georgia 80.0 with those, 79.1 with July 1, 2025; computed here); this site uses July 1, 2025. Pew's count of
transparency portals, 1,517 as of Sept. 21, 2026, comes from Eyes On Flock, below.

### Eyes On Flock counts

Eyes On Flock (`eyesonflock-2026`), an independent project that does not name its operators, collects the settings
agencies publish on their Flock transparency portals. It publishes them agency by agency, not as totals, so the
counts on the Claims and Data pages were computed here from its data feed (`https://eyesonflock.com/api/v1/data`,
downloaded 29 November 2026, `snapshot_date` 2026-11-13): 1,685 portals, most of them last updated Nov. 12 or 13,
2026. Only agencies that publish a portal are counted; the project calls them "only a fraction." The counts of
16 October 2026, from 1,603 portals, are in parentheses.

| Figure | Value | How |
|---|---|---|
| Portals that state a retention period | 1,599 of 1,685 (1,525 of 1,603) | `data_retention` is a number of days |
| 30 days / less / more | 1,249 / 307 / 43 (1,192 / 288 / 45); 102 of the 307 at seven days | the longest, 1,095 days, in three New Jersey towns |
| Portals that say how many outside organizations can search their cameras | 1,104 (1,049) | `organization_count` is a number |
| Of those, at least one | 1,015, with a median of 264 (961; 273) | `organization_count` of 1 or more |
| Portals that list a federal organization | 298; most often the U.S. Postal Inspection Service, listed by 251 (280; 234) | an entry in `organizations_shared_with` marked "[Federal]" |

### Two camera snapshots

The story's map, counts and rates use the 29 November 2026 snapshot. The Outcomes page keeps the 17 July 2026
GeoJSON snapshot (116,723 readers; `data/story/raw/cameras-us-hourly-2026-07-17.geojson`, pinned in the manifest),
because its records were matched to the cameras mapped while they were made. Windsor, Conn., shows why: its 16
cameras were switched off in February 2026, the town council voted 5–4 on July 6 not to turn them back on, and
a mapper deleted 14 of them from OpenStreetMap on 8 October 2026 (12 changesets, 190181808 to 190182106;
`osm-windsor-2026`, `patch-windsor-2026`).
