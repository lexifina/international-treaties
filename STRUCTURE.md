# Structure

- The first folder is the organisation or treaty group: `council-of-europe/`, `wto/`, `mercosur/`.
- Below it, one folder per text, named by its number where it has one (`council-of-europe/ets-005/`, `mercosur/ace-35/protocol-31/`, `mercosur/cmc-decision/2019/23/`), otherwise by its title.
- Bodies with a large output of their own, such as the United Nations, have their own repositories beside this one in global-law, under `international/`.

- In an act's folder: `preamble.md`, `art-001.md` and so on, and `annexes.md`, where the act runs in numbered articles without a gap; otherwise the whole text is `text.md`.
- `data/acts.json`: every act with its folder and days. `data/paths.json`: each act's folder. `data/laws.csv`: one row per commit. `data/pending.json`: what is left out and why.
- `tools/on.py`: reads an act on a day.
- `corpus.json`: describes the record for tools that read several Lexifina repositories.
