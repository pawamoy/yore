# yore

[![ci](<https://github.com/pawamoy/yore/workflows/ci/badge.svg>)](<https://github.com/pawamoy/yore/actions?query=workflow%3Aci>) [![documentation](<https://img.shields.io/badge/docs-zensical-FF9100.svg?style=flat>)](<https://pawamoy.github.io/yore/>) [![pypi version](<https://img.shields.io/pypi/v/yore.svg>)](<https://pypi.org/project/yore/>)

**Manage legacy code with comments.**

> In days of yore, ancients penned scripts of eld, their legacy code a relic of arcane lore. These venerable lines, cryptic and profound, whisper the wisdom of bygone masters, shaping our digital realm's very ground.
>
> — ChatGPT the Sage

With time, the code base of your project evolves. You add features, you fix bugs, and you generally reorganize code. Some of these changes might make your project's public API incompatible with previous versions. In that case, you usually have to "deprecate" previous usage in favor of the new usage. That means you have to support both usages, and emit deprecation warnings when old usage is detected.

Sometimes, you don't change anything in an incompatible way, but you want to support multiple versions of Python which provide different, incompatible APIs, or for which libraries you depend on provide different, incompatible APIs. In that case, you have to write multiple code branches to support the different Python versions. The code branches for versions of Python older than the latest one are what we call legacy code. Ideally you'd want to only use the API and features of the latest Python version, but your users are sometimes stuck with older versions, and you want to follow the official Python release cycle, which promises support for a certain amount of time after initial release for each minor version (3.11, 3.12, etc.). At the time of writing (2024, see [Python release cycle](<https://devguide.python.org/versions/>) for up-to-date information), each minor version is supported for approximately 5 years. There's a new minor version each year, so if you follow the release cycle, you maintain support for a window of 5 minor Python versions at any time. Sometimes you will have to support much older versions...

For these use-cases, Yore comes to the rescue.

Yore was born from the will of automating comments I had added along the evolution of my projects. I was usually writing comments such as `TODO: Remove once support for Python 3.8 is dropped`, or `TODO: Remove when we are ready for v1`. One day I decided to make these comments more formal, so I designed a very simple syntax and wrote a tool that would parse them and act on them.

Yore can therefore find comments in your code base, to warn you about lifecycle dates of supported ecosystem versions, fulfilled external work items, or outdated code based on the project version. It can also apply transformations to your code, to remove legacy blocks or lines of code or update them.

**Yore is language agnostic.** It can scan comments in many languages. Its lifecycle triggers support Python and Rust.

## Quick usage

Write Yore comments:

```
# YORE: EOL 3.8: Replace block with line 4.
if sys.version_info < (3, 9):
    from astunparse import unparse
else:
    from ast import unparse
```

Yore infers Rust from Cargo files and `.rs` files. It uses Python for other files. You can name the ecosystem explicitly to override inference:

```
// YORE: EOL Rust 1.72: Remove line.
compatibility_workaround();
```

GitHub work can trigger transformations too. Trigger names are case-insensitive and can use compact tags or readable aliases: `GHI`, `gh issue`, and `github issue` are equivalent, as are `GHP`, `gh pull request`, and `github pull request`. Use `owner/repository#number` for any repository, or `#number` for the current repository:

```
# YORE: GitHub issue pawamoy/yore#123: Remove block.
legacy_issue_workaround()

# YORE: gh pull request #456: Remove line.
temporary_pr_compatibility()
```

Radicle issues (`RDI`) and patches (`RDP`) work the same way. An ID-only reference uses the current repository's `rad` remote; prefix it with a RID to name another repository:

```
// YORE: RDI 0123456789abcdef0123456789abcdef01234567: Remove line.
legacy_issue_workaround();

// YORE: RDP rad:z4TEkvLebGGXYE3pgxHGu1GGpUM94#89abcdef0123456789abcdef0123456789abcdef: Remove block.
temporary_patch_compatibility();
```

Yore reads Radicle objects from local storage with `rad cob show --format json`. Install `rad` and seed the referenced repository locally before checking its issues or patches. No HTTP server is needed.

Yore also supports GitLab issues and merge requests (`GLI`/`GLM`) and Forgejo issues and pull requests (`FJI`/`FJP`). Each compact tag has a readable form, such as `gitlab merge request` or `fj pr`. You can configure either service URL for a hosted or self-hosted instance:

```
# YORE: GitLab merge request group/project!123: Remove block.
temporary_gitlab_workaround()

# YORE: Forgejo issue owner/repository#456: Remove line.
temporary_forgejo_workaround()
```

See the [usage guide](<https://pawamoy.github.io/yore/usage/#other-work-item-services>) for reference forms, completion rules, credentials, and configuration.

Line ranges are inclusive and can omit either endpoint. `2-` selects line 2 through the end of a block or file. `-5` selects its start through line 5.

Literal and regex replacements default to the next line when the `within` clause is omitted. Use `within block` or `within file` explicitly for wider replacements.

Check your code base:

```
$ yore check --eol-within '5 months'
./src/griffe/agents/nodes/_values.py:11: Python 3.8 will reach its End of Life within approx. 4 months
```

Fix your code base:

```
$ yore fix --eol-within '5 months'
fixed 1 comment in ./src/griffe/agents/nodes/_values.py
```

```
diff --git a/src/griffe/agents/nodes/_values.py b/src/griffe/agents/nodes/_values.py
index 59bfacac..2f6eaa88 100644
--- a/src/griffe/agents/nodes/_values.py
+++ b/src/griffe/agents/nodes/_values.py
@@ -8,11 +8,7 @@ from typing import TYPE_CHECKING

 from griffe.logger import get_logger

-# YORE: EOL 3.8: Replace block with line 4.
-if sys.version_info < (3, 9):
-    from astunparse import unparse
-else:
-    from ast import unparse
+from ast import unparse

 if TYPE_CHECKING:
     from pathlib import Path
```

See the [usage documentation](<https://pawamoy.github.io/yore/usage>).

## Installation

```
pip install yore
```

With [`uv`](<https://docs.astral.sh/uv/>):

```
uv tool install yore
```

## Sponsors

**Bronze sponsors**

[![Nixtla](<https://www.nixtla.io/img/logo/full-black.svg>)](<https://www.nixtla.io/>)

---

[![tiangolo](<https://avatars.githubusercontent.com/u/1326112?u=cb5d06e73a9e1998141b1641aa88e443c6717651&v=4>)](<https://github.com/tiangolo>) [![kolenaIO](<https://avatars.githubusercontent.com/u/77010818?v=4>)](<https://github.com/kolenaIO>) [![rstudio-sponsorship](<https://avatars.githubusercontent.com/u/58949051?u=0c471515dd18111be30dfb7669ed5e778970959b&v=4>)](<https://github.com/rstudio-sponsorship>) [![BenHammersley](<https://avatars.githubusercontent.com/u/99436?u=4499a7b507541045222ee28ae122dbe3c8d08ab5&v=4>)](<https://github.com/BenHammersley>) [![samuelcolvin](<https://avatars.githubusercontent.com/u/4039449?u=42eb3b833047c8c4b4f647a031eaef148c16d93f&v=4>)](<https://github.com/samuelcolvin>) [![machow](<https://avatars.githubusercontent.com/u/2574498?u=c41e3d2f758a05102d8075e38d67b9c17d4189d7&v=4>)](<https://github.com/machow>) [![analog-cbarber](<https://avatars.githubusercontent.com/u/7408243?u=fe0e7bf2882d1c9c901a341c2502e1518466527a&v=4>)](<https://github.com/analog-cbarber>) [![trevorWieland](<https://avatars.githubusercontent.com/u/28811461?u=74cc0e3756c1d4e3d66b5c396e1d131ea8a10472&v=4>)](<https://github.com/trevorWieland>) [![femtomc](<https://avatars.githubusercontent.com/u/34410036?u=f13a71daf2a9f0d2da189beaa94250daa629e2d8&v=4>)](<https://github.com/femtomc>) [![butterlyn](<https://avatars.githubusercontent.com/u/53323535?v=4>)](<https://github.com/butterlyn>) [![livingbio](<https://avatars.githubusercontent.com/u/10329983?v=4>)](<https://github.com/livingbio>) [![NemetschekAllplan](<https://avatars.githubusercontent.com/u/912034?v=4>)](<https://github.com/NemetschekAllplan>) [![15r10nk](<https://avatars.githubusercontent.com/u/44680962?u=f04826446ff165742efa81e314bd03bf1724d50e&v=4>)](<https://github.com/15r10nk>) [![rodolphebarbanneau](<https://avatars.githubusercontent.com/u/46493454?u=6c405452a40c231cdf0b68e97544e07ee956a733&v=4>)](<https://github.com/rodolphebarbanneau>) [![RapidataAI](<https://avatars.githubusercontent.com/u/104209891?v=4>)](<https://github.com/RapidataAI>) [![theSymbolSyndicate](<https://avatars.githubusercontent.com/u/111542255?v=4>)](<https://github.com/theSymbolSyndicate>) [![cmarqu](<https://avatars.githubusercontent.com/u/360986?v=4>)](<https://github.com/cmarqu>) [![ChargeStorm](<https://avatars.githubusercontent.com/u/26000165?v=4>)](<https://github.com/ChargeStorm>) [![charmed-kubernetes](<https://github.com/charmed-kubernetes.png>)](<https://github.com/charmed-kubernetes>) [![canonical](<https://github.com/canonical.png>)](<https://github.com/canonical>) [![roboflow](<https://avatars.githubusercontent.com/u/53104118?v=4>)](<https://github.com/roboflow>) [![Cusp-AI](<https://avatars.githubusercontent.com/u/178170649?v=4>)](<https://github.com/Cusp-AI>) [![ofek](<https://avatars.githubusercontent.com/u/9677399?u=386c330f212ce467ce7119d9615c75d0e9b9f1ce&v=4>)](<https://github.com/ofek>) [![activeloopai](<https://avatars.githubusercontent.com/u/34816118?v=4>)](<https://github.com/activeloopai>) [![MarcoGorelli](<https://avatars.githubusercontent.com/u/33491632?u=7de3a749cac76a60baca9777baf71d043a4f884d&v=4>)](<https://github.com/MarcoGorelli>) [![ssbarnea](<https://avatars.githubusercontent.com/u/102495?u=c7bd9ddf127785286fc939dd18cb02db0a453bce&v=4>)](<https://github.com/ssbarnea>) [![ramnes](<https://avatars.githubusercontent.com/u/835072?u=3fca03c3ba0051e2eb652b1def2188a94d1e1dc2&v=4>)](<https://github.com/ramnes>) [![getsentry](<https://github.com/getsentry.png>)](<https://github.com/getsentry>) [![tlambert03](<https://avatars.githubusercontent.com/u/1609449?u=922abf0524b47739b37095e553c99488814b05db&v=4>)](<https://github.com/tlambert03>) [![EricJayHartman](<https://avatars.githubusercontent.com/u/9259499?u=7e58cc7ec0cd3e85b27aec33656aa0f6612706dd&v=4>)](<https://github.com/EricJayHartman>) [![square](<https://github.com/square.png>)](<https://github.com/square>) [![blakeNaccarato](<https://avatars.githubusercontent.com/u/20692450?u=bb919218be30cfa994514f4cf39bb2f7cf952df4&v=4>)](<https://github.com/blakeNaccarato>) [![block](<https://github.com/block.png>)](<https://github.com/block>) [![doublegate](<https://github.com/doublegate.png>)](<https://github.com/doublegate>) [![tiendil](<https://github.com/tiendil.png>)](<https://github.com/tiendil>) [![bsoyka](<https://github.com/bsoyka.png>)](<https://github.com/bsoyka>)

And 4 more private sponsors.

### Past sponsors

[![pydantic](<https://avatars.githubusercontent.com/u/110818415?v=4>)](<https://github.com/pydantic>) [![Quansight-Labs](<https://avatars.githubusercontent.com/u/42948208?v=4>)](<https://github.com/Quansight-Labs>) [![squidfunk](<https://avatars.githubusercontent.com/u/932156?u=0253600adee0250b25f0cca6681da25e839197b3&v=4>)](<https://github.com/squidfunk>) [![logfire](<https://avatars.githubusercontent.com/u/54740855?v=4>)](<https://github.com/logfire>) [![siemens](<https://avatars.githubusercontent.com/u/624020?v=4>)](<https://github.com/siemens>) [![github](<https://avatars.githubusercontent.com/u/9919?v=4>)](<https://github.com/github>) [![schlich](<https://avatars.githubusercontent.com/u/21191435?u=6f1240adb68f21614d809ae52d66509f46b1e877&v=4>)](<https://github.com/schlich>) [![strawberry-graphql](<https://avatars.githubusercontent.com/u/48071860?v=4>)](<https://github.com/strawberry-graphql>) [![willmcgugan](<https://avatars.githubusercontent.com/u/554369?u=1c943ad52c5b7eb8b04a217c69c1f43eeb7c915c&v=4>)](<https://github.com/willmcgugan>) [![medecau](<https://avatars.githubusercontent.com/u/59870?u=f9341c95adaba780828162fd4c7442357ecfcefa&v=4>)](<https://github.com/medecau>) [![okio-ai](<https://avatars.githubusercontent.com/u/126168518?v=4>)](<https://github.com/okio-ai>) [![laenan8466](<https://avatars.githubusercontent.com/u/21331242?v=4>)](<https://github.com/laenan8466>) [![OdinManiac](<https://avatars.githubusercontent.com/u/22727172?u=36ab20970f7f52ae8e7eb67b7fcf491fee01ac22&v=4>)](<https://github.com/OdinManiac>) [![cmclaughlin](<https://avatars.githubusercontent.com/u/1061109?u=ddf6eec0edd2d11c980f8c3aa96e3d044d4e0468&v=4>)](<https://github.com/cmclaughlin>) [![blaisep](<https://avatars.githubusercontent.com/u/254456?u=97d584b7c0a6faf583aa59975df4f993f671d121&v=4>)](<https://github.com/blaisep>) [![cdwilson](<https://avatars.githubusercontent.com/u/14631?v=4>)](<https://github.com/cdwilson>) [![Alphadelta14](<https://avatars.githubusercontent.com/u/480845?u=31105ab93bb57b93246c9f34a7cb5b7206cc3753&v=4>)](<https://github.com/Alphadelta14>) [![leodevian](<https://avatars.githubusercontent.com/u/167141781?v=4>)](<https://github.com/leodevian>) [![lovelydinosaur](<https://avatars.githubusercontent.com/u/647359?u=e576143c4bc15fc44c9bf42f04ff92f4fdc5955f&v=4>)](<https://github.com/lovelydinosaur>) [![wrath-codes](<https://avatars.githubusercontent.com/u/90050913?u=bef82e844613b6ccb314960aea632482e7726e80&v=4>)](<https://github.com/wrath-codes>) [![wu-vincent](<https://avatars.githubusercontent.com/u/8433134?u=6c5797ac4f8b471c720bdc5567ead61a29c4f4f6&v=4>)](<https://github.com/wu-vincent>) [![NyckelAI](<https://avatars.githubusercontent.com/u/78180924?v=4>)](<https://github.com/NyckelAI>) [![matankley](<https://avatars.githubusercontent.com/u/69151308?u=1e60a6427a3d3a3deb34b2f558c8baa42b1a8d68&v=4>)](<https://github.com/matankley>) [![axgkl](<https://avatars.githubusercontent.com/u/9989548?u=72369271dc6c959ac4b6fa433b12184a852a750f&v=4>)](<https://github.com/axgkl>) [![SuperCowPowers](<https://avatars.githubusercontent.com/u/6900187?v=4>)](<https://github.com/SuperCowPowers>) [![ipseitas](<https://avatars.githubusercontent.com/u/171422617?u=3d2af8f411cd195660140279be305d22b7980243&v=4>)](<https://github.com/ipseitas>) [![plotly](<https://avatars.githubusercontent.com/u/5997976?v=4>)](<https://github.com/plotly>) [![cs01](<https://avatars.githubusercontent.com/u/5715368?u=fa936e2b6e847041f343c83d2a7617c94ddc14c7&v=4>)](<https://github.com/cs01>) [![KC3ZVD](<https://avatars.githubusercontent.com/u/182820472?v=4>)](<https://github.com/KC3ZVD>) [![loopj](<https://avatars.githubusercontent.com/u/104009?u=da80977f49379090c2cc4fc906e8b2bae8442475&v=4>)](<https://github.com/loopj>) [![mmacy](<https://avatars.githubusercontent.com/u/13394541?u=249831ba65120ef578c4c94749a08830d4eece5e&v=4>)](<https://github.com/mmacy>) [![chrieke](<https://avatars.githubusercontent.com/u/12833517?u=83e50879588e6ee792bd4783cd12b89bbcbe2c0b&v=4>)](<https://github.com/chrieke>) [![squashed-migrations](<https://avatars.githubusercontent.com/u/78602249?v=4>)](<https://github.com/squashed-migrations>) [![patrick91](<https://avatars.githubusercontent.com/u/667029?u=e35958a75ac1f99c81b4bc99e22db8cd665ae7f0&v=4>)](<https://github.com/patrick91>) [![Investigamer](<https://avatars.githubusercontent.com/u/92750180?u=3fbd2ac0f30e2e27f36a02c82bc9b70594db5741&v=4>)](<https://github.com/Investigamer>) [![PGijsbers](<https://avatars.githubusercontent.com/u/15890747?u=196ad33413bb6ac3f04a1e0c51a3afd57ff625d1&v=4>)](<https://github.com/PGijsbers>) [![ma7dev](<https://avatars.githubusercontent.com/u/17136125?u=2612961eeb65d8d06125af49b27ee191a2c03d26&v=4>)](<https://github.com/ma7dev>) [![EvieePy](<https://avatars.githubusercontent.com/u/29671945?u=d4e0dbe6baacabc42d08c8d53a85b0ac0f15fb65&v=4>)](<https://github.com/EvieePy>) [![RafaelWO](<https://avatars.githubusercontent.com/u/38643099?u=56c676f024667ee416dc8b1cdf0c2611b9dc994f&v=4>)](<https://github.com/RafaelWO>) [![gamer-6969](<https://avatars.githubusercontent.com/u/78274246?v=4>)](<https://github.com/gamer-6969>) [![jonghwanhyeon](<https://avatars.githubusercontent.com/u/1588996?u=dc49a5d887be7132111b6ca3d847eff0c4c05e8a&v=4>)](<https://github.com/jonghwanhyeon>) [![karolzlot](<https://avatars.githubusercontent.com/u/11590960?v=4>)](<https://github.com/karolzlot>) [![KyleKing](<https://avatars.githubusercontent.com/u/3784339?u=59f8cc4f32bd1a7975775b985e3bee10bfc009d4&v=4>)](<https://github.com/KyleKing>) [![mqje](<https://avatars.githubusercontent.com/u/26004843?v=4>)](<https://github.com/mqje>) [![tarsil](<https://avatars.githubusercontent.com/u/11027931?u=854cfdb91508a0663fea4dfddefa31a451cac2aa&v=4>)](<https://github.com/tarsil>) [![Mai0313](<https://avatars.githubusercontent.com/u/21039366?u=289566de49000eb197676adebe4a8d49a3d2b29b&v=4>)](<https://github.com/Mai0313>) [![EdDanileyko](<https://avatars.githubusercontent.com/u/22099635?u=4adcc37fa34581a147ea00036201850ebf2a7ad6&v=4>)](<https://github.com/EdDanileyko>) [![yourkin](<https://avatars.githubusercontent.com/u/178984?u=b43a7e5f8818f7d9083d3b110118d9c27d48a794&v=4>)](<https://github.com/yourkin>) [![bskinn](<https://github.com/bskinn.png>)](<https://github.com/bskinn>) [![mega-jpg](<https://github.com/mega-jpg.png>)](<https://github.com/mega-jpg>) [![niccokunzmann](<https://github.com/niccokunzmann.png>)](<https://github.com/niccokunzmann>) [![vinogradovkonst](<https://github.com/vinogradovkonst.png>)](<https://github.com/vinogradovkonst>) [![ragingenby](<https://github.com/ragingenby.png>)](<https://github.com/ragingenby>) [![ozeranskii](<https://github.com/ozeranskii.png>)](<https://github.com/ozeranskii>) [![xerrion](<https://github.com/xerrion.png>)](<https://github.com/xerrion>) [![dabrowski-adam](<https://github.com/dabrowski-adam.png>)](<https://github.com/dabrowski-adam>) [![matias-ceau](<https://github.com/matias-ceau.png>)](<https://github.com/matias-ceau>) [![brittek](<https://github.com/brittek.png>)](<https://github.com/brittek>) [![carterperez-dev](<https://github.com/carterperez-dev.png>)](<https://github.com/carterperez-dev>) [![Kaveesha-Induwara](<https://avatars.githubusercontent.com/u/72741520?u=a96adc5e2a5b9b4b8800bb707f10ae5f2a9b7c4a&v=4>)](<https://github.com/Kaveesha-Induwara>)

And 22 more private sponsors.

*All my sponsors are displayed here. Their interest in this specific project may vary.*
