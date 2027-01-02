# International treaties: law history in git

<picture>
<source media="(prefers-color-scheme: dark)" srcset="data/effort-dark.svg">
<img alt="International treaty law in this repository: what it holds, changes by the year they took effect, completeness against the official sources, and the correctness of what is held" src="data/effort-light.svg" width="880">
</picture>

International treaty law as a git history: one file per article where an act runs in numbered articles and one file for the rest, one commit per act on the day it took effect, and the act itself as the commit’s author. `git blame` names the act behind every line; `git log` lists every change; picking a date gives the text in force that day.

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country’s law: this is the treaties and founding acts of international organisations that have no repository of their own, which global-law reads at `international/treaties/acts/`.

**What is in it now:** treaties and founding instruments of international organisations that have no repository of their own, with some of the decisions they adopted. Each organisation or group of treaties has a folder.

| Folder | What it holds | Acts |
| --- | --- | ---: |
| [`mercosur/`](mercosur/) | Southern Common Market (Mercosur): treaties, protocols and decisions | 343 |
| [`wto/`](wto/) | World Trade Organization (WTO) | 162 |
| [`council-of-europe/`](council-of-europe/) | Council of Europe | 143 |
| [`upu/`](upu/) | Universal Postal Union | 40 |
| [`wipo/`](wipo/) | World Intellectual Property Organization (WIPO) | 39 |
| [`saarc/`](saarc/) | South Asian Association for Regional Cooperation (SAARC) | 37 |
| [`cptpp/`](cptpp/) | Comprehensive and Progressive Agreement for Trans-Pacific Partnership (CPTPP) | 17 |
| [`eco/`](eco/) | Economic Cooperation Organization | 17 |
| [`pacific-islands-forum/`](pacific-islands-forum/) | Pacific Islands Forum | 14 |
| [`imf/`](imf/) | International Monetary Fund (IMF) | 12 |
| [`aladi/`](aladi/) | Latin American Integration Association (ALADI) | 11 |
| [`unidroit/`](unidroit/) | UNIDROIT conventions | 9 |
| [`oapi/`](oapi/) | African Intellectual Property Organization (OAPI) | 7 |
| [`un-tourism/`](un-tourism/) | UN Tourism | 7 |
| [`comesa/`](comesa/) | Common Market for Eastern and Southern Africa (COMESA) | 6 |
| [`oas/`](oas/) | Organization of American States (OAS) | 6 |
| [`pacific-community/`](pacific-community/) | Pacific Community | 6 |
| [`who/`](who/) | World Health Organization | 6 |
| [`aripo/`](aripo/) | African Regional Intellectual Property Organization (ARIPO) | 4 |
| [`cis/`](cis/) | Commonwealth of Independent States | 4 |
| [`pacer-plus/`](pacer-plus/) | PACER Plus | 4 |
| [`pacific-tuna-treaty/`](pacific-tuna-treaty/) | Treaty on fisheries between Pacific island states and the United States | 4 |
| [`union-state/`](union-state/) | Union State of Russia and Belarus | 4 |
| [`eccb/`](eccb/) | Eastern Caribbean Central Bank | 3 |
| [`iaea/`](iaea/) | International Atomic Energy Agency (IAEA) | 3 |
| [`oic/`](oic/) | Organisation of Islamic Cooperation | 3 |
| [`unesco/`](unesco/) | UNESCO | 3 |
| [`arab-league/`](arab-league/) | League of Arab States | 2 |
| [`csto/`](csto/) | Collective Security Treaty Organization | 2 |
| [`nordic-cooperation/`](nordic-cooperation/) | Nordic treaties | 2 |
| [`asean/`](asean/) | Association of Southeast Asian Nations (ASEAN) | 1 |
| [`bimstec/`](bimstec/) | Bay of Bengal Initiative for Multi-Sectoral Technical and Economic Cooperation (BIMSTEC) | 1 |
| [`caricom/`](caricom/) | Caribbean Community (CARICOM) | 1 |
| [`cipres/`](cipres/) | Inter-African Conference on Social Insurance (CIPRES) | 1 |
| [`d8/`](d8/) | D-8 Organization for Economic Cooperation | 1 |
| [`oecs/`](oecs/) | Organisation of Eastern Caribbean States (OECS) | 1 |
| [`sprfmo/`](sprfmo/) | South Pacific Regional Fisheries Management Organisation | 1 |
| [`world-bank/`](world-bank/) | World Bank Group | 1 |

Each act is a folder: `caricom/revised-chaguaramas-treaty/art-001.md` is Article 1 of the Revised Treaty of Chaguaramas. [`STRUCTURE.md`](STRUCTURE.md) gives the full layout.

The text is in the language the publisher gives it in: English (499), Portuguese (272), Spanish (100), French (37), Russian (10), German (3), Dutch (3), Arabic (2), Finnish (2). No translation is made.

## Questions as git commands

| Question | Command |
| --- | --- |
| Every change to Article 1 of the Revised Treaty of Chaguaramas | `git log -p --word-diff -- caricom/revised-chaguaramas-treaty/art-001.md` |
| Which act wrote each line of Article 1 of the Revised Treaty of Chaguaramas? | `git blame caricom/revised-chaguaramas-treaty/art-001.md` |
| The Revised Treaty of Chaguaramas, with the day it took effect and its author | `git log --format="%h %(trailers:key=In-force,valueonly,separator=) %an" -- caricom/revised-chaguaramas-treaty` |
| Everything that took effect in 2006 | `git log --grep="^In-force: 2006" --format="%(trailers:key=In-force,valueonly,separator=) %s"` |
| Article 1 of the Revised Treaty of Chaguaramas as it stood on 1 January 2010 | `python tools/on.py 2010-01-01 caricom/revised-chaguaramas-treaty/art-001.md` |

**Host it yourself easily.** All it takes is git and Python, and the tools run on your machine:

```sh
git clone --depth 1 https://github.com/lexifina/global-law && cd global-law
python3 tools/countries.py add international/treaties/acts
python3 tools/law.py show 2026-01-01 international/treaties/acts/caricom/revised-chaguaramas-treaty/art-001.md
```

Opened in Claude Code, Cursor, VS Code or Codex, the clone also starts a local MCP server with the same tools ([MCP.md](https://github.com/lexifina/global-law/blob/main/MCP.md)).

## Dates

Each commit is dated by the day the act took effect, and carries it in its `In-force:` trailer; `In-force-basis:` says how that day was found, and the day of adoption is a trailer too where the source gives it.

- A treaty is dated by its entry into force, as given by the publisher: in general, or for the state whose treaty series printed it. Other instruments are dated by their adoption.
- git cannot store a date before 1970: the 46 commits in force earlier are dated 1 January 1970, with the real day in `In-force:`.
- 14 acts have ended. A second commit marks the day after the last day in force and leaves a short note in the folder.

Each commit is credited to the act that made it. Lexifina’s own commits are marked `Kind: documentation` or `Kind: correction`.

## How it is checked

- global-law’s `tools/check_corpus.py --strict` reads the history: every commit’s trailers parse, the dates are real days, and the folder layout is the standard one. Result: pass, 0 problems.
- Every commit that holds text names where it came from in `Source:` and how it was read in `Text-source:`; [`data/laws.csv`](data/laws.csv) lists them.
- Corrections to a text are commits of their own, so the earlier reading stays in the history: 397 so far.
- [`REPRODUCE.md`](REPRODUCE.md) says how the text was read and split, and how each day was chosen.
- global-law’s detectors of drafting mistakes ([vulnerabilities](https://github.com/lexifina/global-law/tree/main/vulnerabilities)) have not been run on it yet.

## What it does not show

- Most texts are given as signed or adopted. Where the source publishes a text with later amendments worked in, it is recorded from the day of the latest amendment, and its page says so; the earlier wording is held only where it is a text of its own. Other amendments are separate texts where they are held.
- Whether a treaty binds a given state is not recorded here. That a treaty is in force does not mean every signatory is a party.
- A treaty whose day of entry into force the source does not give is left out, not dated by its signature, unless the text says it takes effect on signature.
- Holdings differ much from one organisation to another. A short folder does not mean the organisation has few treaties.
- Many texts come from a state's own treaty series, so the language is that state's: Portuguese for most Mercosur texts, English, French or Dutch for most Council of Europe conventions.
- 127 known acts are left out, each with the reason, in [`data/pending.json`](data/pending.json).
- 295 acts were read, whole or in part, from scans by text recognition and can hold reading errors. Each commit’s `Text-source:` says so.

## Sources

| Source | Site | Texts |
| --- | --- | ---: |
| Ministry of Foreign Affairs of Brazil (Concordia) | concordia.itamaraty.gov.br | 307 |
| World Trade Organization | wto.org, goods-schedules.wto.org | 156 |
| Treaty Series of the Kingdom of the Netherlands | zoek.officielebekendmakingen.nl | 155 |
| Official Gazette of Uruguay (IMPO) | impo.com.uy | 43 |
| World Intellectual Property Organization | wipo.int | 40 |
| SAARC Secretariat | saarc-sec.org | 35 |
| United Kingdom Treaty Series | assets.publishing.service.gov.uk | 34 |
| New Zealand Ministry of Foreign Affairs and Trade | mfat.govt.nz | 21 |
| Economic Cooperation Organization | eco.int | 17 |
| Official State Gazette of Spain (BOE) | boe.es | 14 |
| Pacific Islands Forum Secretariat | forumsec.org | 14 |
| Swedish Treaty Series, through lagen.nu | lagen.nu | 10 |
| United States Government Publishing Office | govinfo.gov | 7 |
| Pacific Community | spc.int | 6 |
| Ministry of Trade of Tunisia | commerce.gov.tn | 5 |
| General Secretariat of the Government of the Congo | sgg.cg | 5 |
| Commonwealth of Independent States | e-cis.info | 4 |
| COMESA Court of Justice | comesacourt.org | 4 |
| Government of Montserrat | gov.ms | 4 |
| Union State of Russia and Belarus | soyuz.by | 4 |
| International Trade Administration of Taiwan | trade.gov.tw | 4 |
| Ministry of Foreign Trade and Tourism of Peru | acuerdoscomerciales.gob.pe | 3 |
| German Bundestag | dserver.bundestag.de | 3 |
| Australian Treaty Series and Federal Register of Legislation | legislation.gov.au | 3 |
| Government of Brazil | gov.br | 2 |
| Rwanda Law Reform Commission | rlrc.gov.rw | 2 |
| Business Registrations and Licensing Agency of Tanzania | brela.go.tz | 2 |
| Ministry of External Affairs of India | mea.gov.in | 2 |
| COMESA Competition Commission | comesacompetition.org | 2 |
| Official Gazette of Italy | gazzettaufficiale.it | 2 |
| lagen.nu, a law library | lagen.nu | 2 |
| Collective Security Treaty Organization | odkb-csto.org | 2 |
| Finlex, Ministry of Justice of Finland | finlex.fi | 2 |
| Costa Rican legal information system (SINALEVI) | sinalevi.go.cr | 2 |
| Canada Treaty Information | treaty-accord.gc.ca | 2 |
| Ministry of Trade of Trinidad and Tobago | tradeind.gov.tt | 1 |
| General Secretariat of the Government of Benin | sgg.gouv.bj | 1 |
| Parliament of Austria | parlament.gv.at | 1 |
| Official Gazette of Portugal | files.diariodarepublica.pt | 1 |
| Bangladesh Trade Portal | bangladeshtradeportal.gov.bd | 1 |
| State Office for Nuclear Safety of Czechia | sujb.gov.cz | 1 |
| Ministry of Commerce of India | commerce.gov.in | 1 |
| Publications Office of the European Union | publications.europa.eu | 1 |

[`SOURCES.md`](SOURCES.md) also counts how the texts were read.

## Licence

See [`LICENSE`](LICENSE). The texts are treaties and official acts of international organisations, taken from official publications.

- United Kingdom Treaty Series: contains public sector information licensed under the Open Government Licence v3.0.
- New Zealand Ministry of Foreign Affairs and Trade, Federal Register of Legislation of Australia, and WIPO: Creative Commons Attribution 4.0.
- Official State Gazette of Spain: source of the data, Agencia Estatal Boletín Oficial del Estado.
- Publications Office of the European Union: reuse allowed with the source named (Decision 2011/833/EU).
- World Trade Organization: official legal texts.
- The treaty series and gazettes of the other states and the organisations' own sites: official texts, published without a statement on reuse.
 That file grants no rights in the texts themselves. No publisher endorses this repository. For anything that matters, read the official text.

Lexifina’s arrangement, commit messages, tables and tools are CC0 1.0.

## Visualisations

Charts drawn from this repository are not made yet; those across the world’s law are in [global-law](https://github.com/lexifina/global-law/tree/main/visualisations).

## More

From [lexifina/global-law](https://github.com/lexifina/global-law):

- [FEATURES.md](https://github.com/lexifina/global-law/blob/main/FEATURES.md): every feature, and what every corpus must support (`git blame`, `law.py`, the MCP tools)
- [FAQ.md](https://github.com/lexifina/global-law/blob/main/FAQ.md): questions and answers · [CONTRIBUTING.md](https://github.com/lexifina/global-law/blob/main/CONTRIBUTING.md): proposing changes · [MCP.md](https://github.com/lexifina/global-law/blob/main/MCP.md): the MCP server · [REPRODUCE.md](https://github.com/lexifina/global-law/blob/main/REPRODUCE.md): how it was built · [CHANGELOG.md](https://github.com/lexifina/global-law/blob/main/CHANGELOG.md)
- [FRESHNESS.md](https://github.com/lexifina/global-law/blob/main/FRESHNESS.md): how current each corpus is · [Monitoring](https://github.com/lexifina/global-law/tree/main/monitoring): whether updates are running · [WATCHING.md](https://github.com/lexifina/global-law/blob/main/WATCHING.md): how each official source is watched for changes
- [performance/](https://github.com/lexifina/global-law/tree/main/performance): how fast the tools are, measured
- [visualisations/](https://github.com/lexifina/global-law/tree/main/visualisations): charts and bridges across the world's law
- [Vulnerabilities](https://github.com/lexifina/global-law/tree/main/vulnerabilities): mistakes in legislation as published
