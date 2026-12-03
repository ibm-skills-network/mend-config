# mend-config

## Mend Renovate's schedule is coupled to Mend auto-remediation

`repo-config.json` `remediateSettings.schedule` (weekdays 00:00-07:59 and 18:00-23:59
Toronto, all weekend) is what the remediation tool in
`ibm-skills-network/security-compliance-automation` is scheduled around: its remediate job
runs at `0 14 * * 1-5` in UTC, which is 09:00 EST / 10:00 EDT, at least an hour after this
window. Do not change this schedule or `timezone` without checking that cron (see that
repository's `CLAUDE.md`).

Why: Renovate and the remediation tool edit the same `package.json` and lockfiles in the
same repositories.

- Remediation running after Renovate writes its overrides against the base Renovate's
  upgrades already moved, so fewer are written and fewer later become obsolete.
- Overlapping runs push branches that conflict with each other, which leaves remediation
  drafts stale and blocks them from merging.

The override entries the remediation tool writes are caret ranges on purpose, so Renovate
can keep them current within the range. `:disableMajorUpdates` in `extends` is also relied
on elsewhere: the org's `dependency-auto-merge.yml` has no major-version gate for Renovate
because of it.

## Renovate waits 3 days before taking an npm or PyPI release

Renovate holds a new npm or PyPI release for 3 days before it opens a pull request. The
malicious npm releases of 2025 (chalk and debug, Shai-Hulud, nx) were found and removed
within hours to a couple of days, so the wait keeps them out.

- npm: `security:minimumReleaseAgeNpm`. It is not in this repository. It comes from the
  IBM config this one inherits (`ibm-mend-config/mend-config`, see `settingsInheritedFrom`),
  whose `extends` Mend merges with ours.
- PyPI: `security:minimumReleaseAgePypi` in `remediateSettings.extends` here.
- Renovate has no such preset for RubyGems or Go modules, so those are not held.

Both presets leave out the update types Renovate cannot date: lock file maintenance, pins,
replacements, `bump`, `lockfileUpdate` and `rollback`. Weekly lock file maintenance
therefore still runs and can pick up a release younger than 3 days. Do not set
`minimumReleaseAge` at the top level of `remediateSettings` instead: it covers every
datasource and update type. Lock file maintenance for Pipfile.lock and Gemfile.lock, and
any update from a source with no release times (git tags, some private registries), would
then wait for a time that never comes. Those updates never get a PR, and nothing reports
an error.

The wait covers Mend's CVE-fix pull requests too. Mend opens them through its own
remediation, not Renovate's `vulnerabilityAlerts`, so setting `minimumReleaseAge: null`
under `vulnerabilityAlerts` does not exempt them. Mend's CVE PRs for `next` 16.3.6 opened
3.2 days after it was published. The remediation tool in `security-compliance-automation`
covers the gap: it applies the fix Mend names on its next weekday run, without the wait.

That tool holds the versions it chooses, and anything its installs add to a lockfile, to
the same 3 days (`MINIMUM_RELEASE_AGE` in `mend_remediation/registry.py`). Change both
together.

Dependabot is not covered. `dependency-auto-merge.yml` in `ibm-skills-network/.github`
approves and auto-merges every Dependabot PR. A repository with Dependabot version updates
needs `cooldown` in its `dependabot.yml` for the same protection.
