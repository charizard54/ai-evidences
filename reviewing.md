# Westlake PR review checklist

Lessons from [WSLK-239 / PR #11](https://github.com/canonical/westlake-image/pull/11).
Read this before implementing or reviewing the next Westlake action.

## Keep the action small and readable

- Start from the working [WSLK-186 implementation](https://github.com/canonical/westlake-image/pull/10/files).
  Reuse existing commands and helpers. Extract one feature at a time; don't
  build a new framework around it.
- Give each input one meaning. `series` should mean a codename, not a
  codename in one mode and a numeric version in another. Before adding
  automatic version discovery, ask whether requiring an exact release
  `version` would be simpler. Older point releases can leave the current
  manifest: document that limitation and never silently fall back.
  [Input feedback](https://github.com/canonical/westlake-image/pull/11#discussion_r4663634186) ·
  [Pin availability](https://github.com/canonical/westlake-image/pull/11#discussion_r4674617411) ·
  [Required version suggestion](https://github.com/canonical/westlake-image/pull/11#discussion_r4675199749)
- Use multiline `if` blocks and consistent `case` formatting. Leave a blank
  line between input validation and the next logical block. Use short guards
  where clearer; don't compact real branches to save lines. Add comments to
  explain non-obvious assumptions, not to narrate commands.
  [Spacing](https://github.com/canonical/westlake-image/pull/11#discussion_r4673447019) ·
  [Case formatting](https://github.com/canonical/westlake-image/pull/11#discussion_r4673646797) ·
  [Conditionals](https://github.com/canonical/westlake-image/pull/11#discussion_r4673663582)
- Avoid regex escaping that changes between shell and awk. Use `[.]` for a
  literal dot in patterns passed through `awk -v`; check for GNU awk warnings.
  [Awk feedback](https://github.com/canonical/westlake-image/pull/11#discussion_r4674599024)
- Keep workflow YAML focused on inputs, outputs, and step order. Put shell
  setup in a nearby helper so it can also run locally. Pass caller values
  explicitly and use names that explain what a path or constant represents.

## Make download verification and cleanup obvious

- Verify the signature before trusting a manifest. Prefer standard checksum
  tooling over rewriting the signed manifest. Consider `sha256sum --check
  --ignore-missing` when the check directory is isolated: confirm the requested
  ISO exists **and is listed** in the signed manifest, and that a different
  local file cannot be checked in its place. Explain why ignoring missing
  entries is safe and test that an unlisted ISO cannot pass.
  [Checksum feedback](https://github.com/canonical/westlake-image/pull/11#discussion_r4673423898) ·
  [Comment suggestion](https://github.com/canonical/westlake-image/pull/11#discussion_r4673442192)
- If the runner already cleans `RUNNER_TEMP`, keep an `EXIT` trap only when
  early cleanup matters, such as removing a large partial download before the
  job ends. Separate scratch from output, publish only the verified file,
  and make cleanup unconditional rather than disabling it on success.
  [Cleanup feedback](https://github.com/canonical/westlake-image/pull/11#discussion_r4663648498)

## Show what actually passed

- Put one real success and one concrete failure in the PR description or
  testing reply. Give the input, result or error, and what happened to the
  output. For this action, a useful failure case is requesting an unavailable
  version and confirming the step exits nonzero without writing `iso_path`.
  Also check that signature and checksum failures cannot publish an output.
- Check upstream paths and filenames against live official manifests, not
  guesses or review summaries. Distinguish a manifest or URL probe from a
  full download, and a local script run from a hosted composite-action run.
  For new actions, use a hosted consumer smoke test to verify required runner
  tools and that the next step can use the outputs. If it hasn't run, say so.
  Document how to update an explicitly pinned signing key when it rotates.
- Prefer testing through a real consumer over adding a permanent workflow
  for every action. If validation is local only, record which commands ran
  for real and which were mocked. For setup actions, also test that invalid
  inputs or stale installations fail before changing runner state and that
  failed setup does not publish paths.
- Read the human review threads as well as the automated summary. A bot's
  “no open issues” doesn't resolve human requests. Respond with evidence
  and the concrete fix, and don't claim a review is resolved before it is.
