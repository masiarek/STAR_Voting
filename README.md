# STAR_Voting · Adam's first experiments, 2021–2025

**This repository is no longer maintained.** Everything current is in the [STAR Voting Hub](https://masiarek.github.io/star-voting-library/hub/).

- **New to STAR?** [Meet the ballot](https://masiarek.github.io/star-secure-spec/phase1/levels.html?level=1), then try the [STAR Voting Lab](https://masiarek.github.io/star-secure-spec/phase1/play.html?scenario=first).
- **Looking for examples and explanations?** [STAR Voting Library](https://masiarek.github.io/star-voting-library/)
- **Running a real poll?** [BetterVoting](https://bettervoting.com/)
- **Official sites:** [STAR Voting](https://www.starvoting.org/) and the [Equal Vote Coalition](https://www.equal.vote/)

## What is still here, and what to use now

| Here | What it does | Use now |
|---|---|---|
| [STAR_Voting_Arend_Adam_.py](STAR_Voting_Arend_Adam_.py) | Counts one file of ballots with STAR, RCV-IRV and Plurality. Mostly by Arend Peter Castelein ([credits](#credits)). It has no tie rules, so don't rely on it when candidates tie. | [star-tabulation](https://github.com/masiarek/star-tabulation) in Rust, or Larry Hastings's [starvote](https://github.com/larryhastings/starvote) in Python |
| [Converters](Converters/instructions.md) | Turns rankings such as `A > B = C` into 0–5 scores | It still works. First read [what gets lost between ranks and scores](https://masiarek.github.io/star-voting-library/07_Concepts/scores_and_ranks/fidelity_ladder.html): a ranking doesn't say how much a voter likes each candidate. |
| [FileFormat](FileFormat/PositiveFileFormatTestCases) | Early ideas for a ballot file | [Shared election format](https://masiarek.github.io/star-voting-library/07_Concepts/tabulation_engines/shared_election_format/) |
| [Process_Flows](Process_Flows/Real_mode_vs_Play_mode) | A diagram from 2021 with a "real" and a "play" mode for a voting website. Open it in [diagrams.net](https://app.diagrams.net/#Hmasiarek%2FSTAR_Voting%2Fmain%2FProcess_Flows%2FReal_mode_vs_Play_mode). | [BetterVoting](https://bettervoting.com/) for real polls, the [Lab](https://masiarek.github.io/star-secure-spec/phase1/play.html?scenario=first) for practice |

## Credits

- **[Arend Peter Castelein](https://github.com/ArendPeter)** wrote most of the counting script: the [table of head-to-head preferences](https://github.com/masiarek/STAR_Voting/commit/e7a66135551020f3819136886be163b7b0f4960d) in October 2021, and the [simple ballot format and the script's present structure](https://github.com/masiarek/STAR_Voting/commit/a5e775aff69c678c9354738f5bc0c0a7d6160f01) in November 2021.
- **[Larry Hastings](https://github.com/larryhastings)** wrote [starvote](https://github.com/larryhastings/starvote), a Python library that counts STAR elections. Until December 2026 most of this page was text from its README, without credit. That text is copyright 2023–2024 by Larry Hastings, under [starvote's license](https://github.com/larryhastings/starvote/blob/master/LICENSE).
- **Adam Masiarek** started this repository in May 2021 and wrote the first version of the counting script.

[License](LICENSE)
