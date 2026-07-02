## Agenda

- [GitHub issues/PRs](#GitHub-issuesPRs)
- [New items](#New-items-for-discussion)
- [Updates](#Updates-from-last-time)
- [Other business](#other-business)
- [notes](#meeting-notes)

***
Attendees: Michael Kavulich, Dom Heinzeller, Dustin Swales, Jordan Powers, RhaeSung Kim, Courtney Peverley

## GitHub [issues](https://github.com/NCAR/ccpp-framework/issues), [PRs](https://github.com/NCAR/ccpp-framework/pulls), [discussions](https://github.com/NCAR/ccpp-framework/discussions)

### PRs

 - [Replace ccpp-prebuild and ccpp-capgen v0 with ccpp-capgen v1 #762](https://github.com/NCAR/ccpp-framework/pull/762) 🎉

### Issues

 - [ccpp-capgen v1: a unified successor to ccpp-prebuild and ccpp-capgen v0](https://github.com/NCAR/ccpp-framework/issues/759)

### Drafts/On Hold

 - *none*

## [Capgen project board](https://github.com/orgs/NCAR/projects/110/views/1)

## New items for discussion

## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2026-06-25)

## Other business

## Meeting notes
capgen-ng updates from Dom (now capgen-v1!)
  - PR is open (#762)
    - Won’t be merged until all the models are ready
    - feature/capgen-v1 is long-lived branch as we go
      - Can make mods via PR (need to do so if mods to capgen-v0 are made)
    - Need to wait for CAM-SIMA to complete its deliverables this fiscal year
    - Dustin - do we go UFS first, or SCM first?
      - UFS has heavy testing
      - Dustin will open draft PRs (and issues) for UFS soon
      - Dom noted that there is a merge conflict in the TEMPO submodule (for SCM)
        - Should go to UFS first if it’s got the latest TEMPO mods
    - Need to discuss with larger UFS CCPP group to ensure we’re not moving too fast
      - Tests are passing b4b and only adds functionality, so hopefully it’s ok
    - Dom will de-verbosify the files in the interim
- Should the feature/capgen-v1 branch be static, or evolve as Dom does his cleanup?
  - General consensus that it would be annoying to have the PR changing while you’re reviewing
  - Proposed compromise: static while UFS does its review/testing; then Dom opens PR with accumulated clean-up changes
    - General agreement
- NEPTUNE now using capgen-v1
- Documentation
  - General plan is to use what we have, and modify with new capgen features (using Dom’s generated documentation as a reference)
  - TBD on process (who does what?)
- Hope to avoid feature creep going forward! Dom - we should be conservative about what features we add and how magical capgen becomes
