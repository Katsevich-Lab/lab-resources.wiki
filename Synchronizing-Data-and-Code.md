# Synchronizing code

All code artifacts are version-controlled via `git` and synchronized to GitHub. See [this tutorial](https://kbroman.org/github_tutorial/) if you need to brush up on `git` and GitHub. Use your own GitHub account and SSH key. On Betty, clone the repositories relevant to your work from GitHub; do not treat an old HPC3 checkout as the source of truth for code.

# Synchronizing data

The shared location for active lab data is `/vast/projects/ekatsevi/wharton/data/` on PARCC Betty. Results from our projects go under `projects/`; imported external datasets go under `external/`. The relevant `.research_config` variables provide paths for portable scripts. Access is controlled by project and dataset permissions; do not assume every lab member can write every directory.

For large transfers to or from Betty, use [PARCC's Globus workflow](https://parcc.upenn.edu/training/storage/globus-data-transfer/). For smaller, scoped changes, `rsync` over SSH can be appropriate: inspect the source and destination first, use `--dry-run`, then verify the files after transfer. Do not use the old `hpcc push` or `hpcc pull` wrapper from the sample laptop `.bash_profile`; it targets Wharton HPC3, not Betty. Do not use `--delete` unless you have deliberately confirmed that the destination should exactly mirror the source.

External datasets may need to be imported or re-downloaded using their `import-*` repositories rather than copied from another person's checkout. Coordinate shared-directory changes with the people working on that project, and do not exchange research data through Slack or email.
