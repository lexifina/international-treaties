# International treaties

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law. This repository holds treaties and founding instruments of international organisations that have no repository of their own, with some of the decisions they adopted. Each organisation or group of treaties has a folder.

| Folder | What it holds | Acts |
| --- | --- | ---: |
| `mercosur/` | Southern Common Market (Mercosur): treaties, protocols and decisions | 343 |
| `wto/` | World Trade Organization (WTO) | 162 |
| `council-of-europe/` | Council of Europe | 143 |
| `upu/` | Universal Postal Union | 40 |
| `wipo/` | World Intellectual Property Organization (WIPO) | 39 |
| `saarc/` | South Asian Association for Regional Cooperation (SAARC) | 37 |
| `cptpp/` | Comprehensive and Progressive Agreement for Trans-Pacific Partnership (CPTPP) | 17 |
| `eco/` | Economic Cooperation Organization | 17 |
| `pacific-islands-forum/` | Pacific Islands Forum | 14 |
| `imf/` | International Monetary Fund (IMF) | 12 |
| `aladi/` | Latin American Integration Association (ALADI) | 11 |
| `unidroit/` | UNIDROIT conventions | 9 |
| `oapi/` | African Intellectual Property Organization (OAPI) | 7 |
| `un-tourism/` | UN Tourism | 7 |
| `comesa/` | Common Market for Eastern and Southern Africa (COMESA) | 6 |
| `oas/` | Organization of American States (OAS) | 6 |
| `pacific-community/` | Pacific Community | 6 |
| `who/` | World Health Organization | 6 |
| `aripo/` | African Regional Intellectual Property Organization (ARIPO) | 4 |
| `cis/` | Commonwealth of Independent States | 4 |
| `pacer-plus/` | PACER Plus | 4 |
| `pacific-tuna-treaty/` | Treaty on fisheries between Pacific island states and the United States | 4 |
| `union-state/` | Union State of Russia and Belarus | 4 |
| `eccb/` | Eastern Caribbean Central Bank | 3 |
| `iaea/` | International Atomic Energy Agency (IAEA) | 3 |
| `oic/` | Organisation of Islamic Cooperation | 3 |
| `unesco/` | UNESCO | 3 |
| `arab-league/` | League of Arab States | 2 |
| `csto/` | Collective Security Treaty Organization | 2 |
| `nordic-cooperation/` | Nordic treaties | 2 |
| `asean/` | Association of Southeast Asian Nations (ASEAN) | 1 |
| `bimstec/` | Bay of Bengal Initiative for Multi-Sectoral Technical and Economic Cooperation (BIMSTEC) | 1 |
| `caricom/` | Caribbean Community (CARICOM) | 1 |
| `cipres/` | Inter-African Conference on Social Insurance (CIPRES) | 1 |
| `d8/` | D-8 Organization for Economic Cooperation | 1 |
| `oecs/` | Organisation of Eastern Caribbean States (OECS) | 1 |
| `sprfmo/` | South Pacific Regional Fisheries Management Organisation | 1 |
| `world-bank/` | World Bank Group | 1 |

Each act is one commit, credited to the act and dated by the day it took effect. 14 of the acts have ended: a second commit marks the day after the last day in force and leaves a short note in the folder. To read an act on a day: `python tools/on.py 2025-12-04 comesa/comesa-competition-regulations-2004`.

Language: English (499), Portuguese (272), Spanish (100), French (37), Russian (10), German (3), Dutch (3), Arabic (2), Finnish (2).

## Limits of this record

- Most texts are given as signed or adopted. Where the source publishes a text with later amendments worked in, it is recorded from the day of the latest amendment, and its page says so; the earlier wording is held only where it is a text of its own. Other amendments are separate texts where they are held.
- Whether a treaty binds a given state is not recorded here. That a treaty is in force does not mean every signatory is a party.
- A treaty whose day of entry into force the source does not give is left out, not dated by its signature, unless the text says it takes effect on signature.
- Holdings differ much from one organisation to another. A short folder does not mean the organisation has few treaties.
- Many texts come from a state's own treaty series, so the language is that state's: Portuguese for most Mercosur texts, English, French or Dutch for most Council of Europe conventions.
- 127 known acts are left out, each with the reason, in `data/pending.json`.
- 295 acts were read, whole or in part, from scans by text recognition and can hold reading errors. Each commit's `Text-source:` says so.
