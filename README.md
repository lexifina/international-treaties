# International treaties

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law. This repository holds treaties and founding instruments of international organisations that have no repository of their own, with some of the decisions they adopted. Each organisation or group of treaties has a folder.

| Folder | What it holds | Acts |
| --- | --- | ---: |
| `mercosur/` | Southern Common Market (Mercosur): treaties, protocols and decisions | 219 |
| `council-of-europe/` | Council of Europe | 140 |
| `wto/` | World Trade Organization (WTO) | 93 |
| `wipo/` | World Intellectual Property Organization (WIPO) | 31 |
| `upu/` | Universal Postal Union | 30 |
| `saarc/` | South Asian Association for Regional Cooperation (SAARC) | 22 |
| `eco/` | Economic Cooperation Organization | 13 |
| `cptpp/` | Comprehensive and Progressive Agreement for Trans-Pacific Partnership (CPTPP) | 12 |
| `imf/` | International Monetary Fund (IMF) | 11 |
| `unidroit/` | UNIDROIT conventions | 8 |
| `un-tourism/` | UN Tourism | 7 |
| `who/` | World Health Organization | 6 |
| `oapi/` | African Intellectual Property Organization (OAPI) | 5 |
| `aripo/` | African Regional Intellectual Property Organization (ARIPO) | 4 |
| `comesa/` | Common Market for Eastern and Southern Africa (COMESA) | 4 |
| `iaea/` | International Atomic Energy Agency (IAEA) | 3 |
| `pacific-tuna-treaty/` | Treaty on fisheries between Pacific island states and the United States | 3 |
| `unesco/` | UNESCO | 3 |
| `cis/` | Commonwealth of Independent States | 2 |
| `csto/` | Collective Security Treaty Organization | 2 |
| `pacific-community/` | Pacific Community | 2 |
| `aladi/` | Latin American Integration Association (ALADI) | 1 |
| `asean/` | Association of Southeast Asian Nations (ASEAN) | 1 |
| `bimstec/` | Bay of Bengal Initiative for Multi-Sectoral Technical and Economic Cooperation (BIMSTEC) | 1 |
| `d8/` | D-8 Organization for Economic Cooperation | 1 |
| `oas/` | Organization of American States (OAS) | 1 |
| `oecs/` | Organisation of Eastern Caribbean States (OECS) | 1 |
| `pacer-plus/` | PACER Plus | 1 |
| `sprfmo/` | South Pacific Regional Fisheries Management Organisation | 1 |
| `union-state/` | Union State of Russia and Belarus | 1 |
| `world-bank/` | World Bank Group | 1 |

Each act is one commit, credited to the act and dated by the day it took effect. 10 of the acts have ended: a second commit marks the day after the last day in force and leaves a short note in the folder. To read an act on a day: `python tools/on.py 2025-12-04 comesa/comesa-court-justice-rules-procedure-2016`.

Language: English (360), Portuguese (168), Spanish (66), French (25), Russian (5), German (3), Dutch (3).

## Limits of this record

- Each text is given as signed or adopted. Later amendments are separate texts where they are held, and are not worked into the earlier ones.
- Whether a treaty binds a given state is not recorded here. That a treaty is in force does not mean every signatory is a party.
- A treaty whose day of entry into force the source does not give is left out, not dated by its signature, unless the text says it takes effect on signature.
- Holdings differ much from one organisation to another. A short folder does not mean the organisation has few treaties.
- Many texts come from a state's own treaty series, so the language is that state's: Portuguese for most Mercosur texts, English, French or Dutch for most Council of Europe conventions.
- 420 known acts are left out, each with the reason, in `data/pending.json`.
- 178 acts were read, whole or in part, from scans by text recognition and can hold reading errors. Each commit's `Text-source:` says so.
