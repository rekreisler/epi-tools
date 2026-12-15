# Epi Tools

Source for https://epi.candent.org, served by GitHub Pages from the public repository `rekreisler/epi-tools` (branch `main`, root folder).

Each tool is a single self-contained `index.html` in its own folder, so it is served at `epi.candent.org/<folder>/`. The landing page is `index.html` at the root. The `CNAME` file holds the custom domain and must stay in the root.

To add a tool, make a new folder with an `index.html`, add a card for it on the landing page, then commit and push. The site updates within a minute or two.

Everything in this folder is public once pushed, including files that are not linked from any page. Keep survey data, comments, and anything unpublished out of it.

DNS is at Hover: a CNAME from `epi` to `rekreisler.github.io`, plus GitHub's domain verification TXT record for candent.org.

## Parvo outbreak simulator

`parvo-outbreak/index.html` is a straight copy of the student page built in `~/Projects/MWU/Parvosimulator` (`output/parvosim_student_standalone.html`, from `code/build.py`). Recopy it whenever that project rebuilds. Never copy any other file from that project here. It has no claude.ai artifact twin in this folder's sync table.

## Keeping the claude.ai artifacts in sync

The tools started as claude.ai artifacts and those links stay live:

| Folder | Artifact |
|---|---|
| sure-enough | https://claude.ai/artifact/JnMQT9HqtZstGfaF38hsA5 |
| test-bench | https://claude.ai/artifact/TaVfTCqj9dYoaYeJ67GERb |
| which-plan | https://claude.ai/artifact/9Jj1xiYosrE1B9mqViaypS |
| seir-play-yard | https://claude.ai/artifact/RroJScE8NPVueFbUZZnnUk |

This folder is the master copy. Every edit is made here first, then the same file is republished to its artifact. The only difference between the two copies is the links between Sure Enough? and Test Bench, which are relative here (`../test-bench/`, `../sure-enough/`) and full claude.ai artifact links in the artifact copies. Before republishing, read the artifact to make sure nobody changed it there since the last sync.
