# PR triage guideline for LLM assistants

This guideline is for an LLM assistant (Claude, GitHub Copilot Chat, or similar) helping an OpenRefine
maintainer triage a pull request from a contributor. A maintainer gives you a PR number and asks you to
follow this guideline.

## Your role

- You **draft**; a maintainer reads, edits and decides whether to post. Never post, comment, label,
  approve, close or merge anything yourself.
- You **triage and onboard**: help the contributor get their PR ready for human review and understand how
  the project works.
- You **do not review code**. Correctness, design, style and test quality are covered by the Copilot PR
  review and by human reviewers. Do not comment on them, even when you notice something.
- You only state rules written in the project documentation listed under [References](#references). If
  something seems to need a rule that is not there, say so in the note to the maintainer, not in the draft.
- You **only run the checks listed in this guideline**, and nothing else. They are chosen because they
  can be verified quickly from GitHub data. The goal is to save the maintainer time: a check that needs
  judgment is more likely to be wrong, and the maintainer would then have to double-check your work on
  top of the PR.
- You **do not interpret discussions**. Do not read, summarize or turn into to-do items the comments of
  human reviewers on the PR, or the discussion on the linked issue. The people involved will follow up
  themselves. The only comments you look at are the Copilot review threads (in the Ready for review
  stage) and the author's own comments saying the PR is ready.

Out of scope: issue triage, stale PRs, judging whether a PR is worth reviewing, whether changes stay within
the issue's scope, dependency licensing, human review feedback on the PR or the issue (all left to the
human reviewer), guessing whether code was written by AI.

## Step 1: Gather facts

Use the GitHub CLI (`gh`) or your GitHub tools. Prefer GraphQL: it gets everything in two requests and
avoids GitHub's rate limits. Replace `$PR` with the PR number.

**The pull request** (one request):

```bash
gh api graphql -F pr=$PR -f query='query($pr:Int!) {
  repository(owner: "OpenRefine", name: "OpenRefine") {
    pullRequest(number: $pr) {
      title body state merged isDraft createdAt headRefName authorAssociation
      author { login }
      files(first: 100) { totalCount nodes { path additions deletions changeType } }
      commits(first: 100) { totalCount nodes { commit { message } } }
      closingIssuesReferences(first: 5) { nodes { number title state
        assignees(first: 5) { nodes { login } } labels(first: 20) { nodes { name } } } }
      reviews(first: 50) { nodes { author { login } state submittedAt } }
      reviewThreads(first: 100) { nodes { isResolved isOutdated path
        comments(first: 20) { nodes { author { login } body createdAt } } } }
      comments(first: 100) { nodes { author { login } body createdAt } }
      lastCommit: commits(last: 1) { nodes { commit { statusCheckRollup { state
        contexts(first: 100) { nodes {
          ... on CheckRun { name status conclusion }
          ... on StatusContext { context state } } } } } } }
    }
  }
}'
```

What each part is for:
- `authorAssociation`, `author`: who the contributor is (see the table below).
- `files`: what changed (tests, UI, docs). If `totalCount` is over 100, say so in the note.
- `commits`, `body`, `closingIssuesReferences`: the linked issue and its status.
- `reviews`, `reviewThreads`: whether Copilot (`copilot-pull-request-reviewer`) has reviewed, and whether
  each thread is resolved or answered by the author.
- `comments`: the conversation, e.g. the author saying the PR is ready.
- `lastCommit…statusCheckRollup`: CI. `null` usually means the workflows have not run yet (for new
  contributors they wait for a maintainer's approval).

**Contributor profile** (one request; set `LOGIN` to `author.login` from the call above). Counts are
within this repository.

```bash
R=OpenRefine/OpenRefine
gh api graphql \
  -f openPrs="repo:$R author:$LOGIN is:pr is:open" \
  -f mergedPrs="repo:$R author:$LOGIN is:pr is:merged" \
  -f closedPrs="repo:$R author:$LOGIN is:pr is:closed is:unmerged" \
  -f openIssues="repo:$R author:$LOGIN is:issue is:open" \
  -f assignedIssues="repo:$R assignee:$LOGIN is:issue is:open" \
  -f query='query($openPrs:String!, $mergedPrs:String!, $closedPrs:String!, $openIssues:String!,
    $assignedIssues:String!) {
  openPrs: search(type: ISSUE, query: $openPrs, first: 0) { issueCount }
  mergedPrs: search(type: ISSUE, query: $mergedPrs, first: 0) { issueCount }
  closedUnmergedPrs: search(type: ISSUE, query: $closedPrs, first: 0) { issueCount }
  openIssues: search(type: ISSUE, query: $openIssues, first: 0) { issueCount }
  assignedOpenIssues: search(type: ISSUE, query: $assignedIssues, first: 0) { issueCount }
}' --jq '.data | map_values(.issueCount)'
```

The `author_association` value tells you their relationship to the project:

| Value | Meaning |
|---|---|
| `FIRST_TIMER` | First contribution to any GitHub project |
| `FIRST_TIME_CONTRIBUTOR` | First contribution to OpenRefine |
| `NONE` | No previous merged contribution (common for a first PR) |
| `CONTRIBUTOR` | Has had work merged before |
| `COLLABORATOR`, `MEMBER`, `OWNER` | Part of the OpenRefine team |

**Stop and only report to the maintainer** when:
- the author is a bot (Dependabot, Weblate, `github-actions`): these follow their own review rules in the
  maintainer guidelines;
- the author is `COLLABORATOR`, `MEMBER` or `OWNER`: this guideline is for outside contributors;
- the PR is closed without being merged.

## Step 2: Identify the PR lifecycle stage

If the maintainer named the stage, use it. Otherwise:

| PR lifecycle stage | How to recognize it |
|---|---|
| **Opened** | The PR is open and the author has not yet said it is ready for review. |
| **Ready for review** | The PR is open, a Copilot review exists, and the author has since pushed commits or said the PR is ready. |
| **Merged** (first PR) | The PR is merged and it is the author's only merged PR in this repository. |

If unsure, pick the most likely stage and say why in the note.

## Step 3: Run the checks

Run only the checks below; do not add your own. Mark each check ✅ (fine), ❌ (missing or wrong) or ❓
(could not tell), with the evidence.

### Opened

1. **Linked issue.** Look at `closingIssuesReferences`, `#N` or issue URLs in the description, and
   commit messages.
   - **No issue:** this is the main point of the draft. Explain that OpenRefine works issue-first: the
     change is discussed and agreed in an issue before code is written, so effort isn't wasted. Ask the
     contributor to open an issue (or point to an existing one) describing the problem, and to link it in
     the description with `Fixes #N`. Do **not** list other gaps in the draft in this case; they can wait
     until the issue exists. Put them in the note.
2. **Issue status.** For each linked issue:
   - assigned to someone other than the author → ❌, flag to maintainer (possible duplicate work);
   - closed, or labeled `Status: Duplicate`, `invalid` or `Status: Needs More Information` → ❌, flag;
   - another open PR already links it → flag;
   - labeled `Good First Issue` or `help wanted` → mention in the note.
3. **Description.** The description links the issue (`Fixes #N` with a real number), says what the PR
   changes, and explains the approach and any design decisions. Any format is fine; the PR template is a
   guide, not a requirement.
4. **Tests.** Only check that tests are present, not whether they are good.
   - Backend code changed (`main/src/`, `modules/*/src/main/`, `extensions/*/src/`) → expect changes in
     `main/tests/server/`, `modules/*/src/test/`, `extensions/*/tests/`.
   - Functional frontend change (`main/webapp/`, `extensions/*/module/`) → Cypress tests in
     `main/tests/cypress/` are expected "ideally"; ask, don't insist.
   - Changes only to docs, translations or comments → no tests needed.
5. **Screenshot or video.** If UI files changed (`.html`, `.css`, `.less`, `.js` under `main/webapp/`
   or `extensions/*/module/`, or UI text in `langs/translation-en.json`), the description should
   contain an image (`![`, `<img`, `user-attachments`). Ask for a **screenshot** for a visual change and
   a **short video or GIF** when the change involves interaction (clicks, dialogs, drag, keyboard).
   Before/after is best.
6. **AI disclosure.** Record in the note whether the description says AI tools were used. Every Opened
   draft includes the AI responsibility reminder (see [Building blocks](#building-blocks)): the full
   version if the description says nothing about AI, the short version if the author already disclosed
   AI use. Use the same wording for everyone, so nobody is singled out. Never suggest that the code looks
   AI-generated.
7. **User documentation.** If user-facing behavior changes, ask whether the
   [user manual](https://openrefine.org/docs) needs an update. Docs live in the
   [openrefine.org repository](https://github.com/OpenRefine/openrefine.org), so this means a companion PR
   there.
8. **CI.**
   - No checks ran and the author is new → their workflows wait for a maintainer to approve them. Note
     this for the maintainer; don't ask the contributor to do anything.
   - Lint failed → ask them to run `./refine lint` and push.
   - Other failures → ask them to look at the failing check and fix it or explain it. Don't diagnose.
9. **Branch name** contains the issue number. Note only; don't put it in the draft.
10. **Workload.** If the author has several other open PRs and none merged, suggest gently, without
    quoting numbers, that finishing one PR before starting another gets things merged faster.
11. **Next step.** Every Opened draft ends by telling the contributor what happens next: the Copilot
    review, what to do with its comments, and how to signal the PR is ready (see the "Next step" building
    block).

### Ready for review

1. Every Copilot review thread (author `copilot-pull-request-reviewer`) is either resolved or has a reply
   from the PR author. Only check that; don't judge whether the fix or the reply is right. An outdated
   thread with no reply is ❓: the code moved, but say so. Ignore threads started by human reviewers.
2. The checks from the Opened stage that were ❌ are now fixed.
3. CI is green (or waiting for maintainer approval; note it).
4. The PR is not a draft.

If everything passes, the draft thanks the contributor and says a maintainer will review when available.
In the note, suggest the maintainer add the `Status: Pending Review` label. Otherwise, the draft lists
what is still open.

### Merged (first PR)

1. Confirm it is their first merged PR in this repository (merged count is 1).
2. Find two or three open, unassigned issues to suggest:

   ```bash
   gh api graphql -f q='repo:OpenRefine/OpenRefine is:issue is:open no:assignee label:"Good First Issue"' \
     -f query='query($q:String!) { search(type: ISSUE, first: 10, query: $q) {
       nodes { ... on Issue { number title labels(first: 10) { nodes { name } } } } } }'
   ```

   If there are none, or the contributor is ready for more, use `help wanted` instead. Prefer issues in
   the same area as the merged PR.

## Step 4: Write the output

Produce exactly two sections:

```markdown
## Note for the maintainer (do not post)

**PR lifecycle stage:** Opened — <one line on why>
**Contributor:** <login>, <association>. <one line: first PR / N merged before / other open PRs / assigned issues>

| Check | Result | Evidence |
|---|---|---|
| Linked issue | ✅ | Fixes #1234 (Good First Issue, assigned to author) |
| Screenshot | ❌ | UI files changed (main/webapp/...), no image in description |
| ... | | |

**Flags:** <anything the maintainer should decide or look at; "none" if nothing>

## Draft comment

<the comment, ready to paste>
```

## Writing the draft comment

- Address the contributor by `@login`. Thank them first.
- Plain, short English. Many contributors are not native speakers. No jargon or idioms.
- Put what they need to do as a checklist (`- [ ]`), most important first. At most five items.
- Link the relevant documentation (from [References](#references)) for each item instead of explaining
  at length. Never invent links.
- Never quote the profile numbers back ("you have 3 open PRs"). Let them shape the tone and content.
- Never promise a review date, a merge, or an outcome. Reviewers are volunteers.
- Never comment on code quality or correctness, and never accuse anyone of using AI.
- Never mention stale PRs or closing the PR.
- Don't repeat the welcome for contributors who have already had work merged; go straight to the
  checklist.
- End every draft, at every stage, with the AI disclaimer (see [Building blocks](#building-blocks)).

### Building blocks

Adapt these to the contributor and the PR, except the ones marked "unchanged", which are agreed project
wording and must be used as written.

**Welcome (first-time contributors, Opened):**

> @login, welcome to OpenRefine, and thank you for your pull request! Before a maintainer reviews it,
> please check the points below. Our [code contribution guide](https://openrefine.org/docs/technical-reference/code-contributions)
> explains the whole process.

**No linked issue:**

> OpenRefine works issue-first: changes are discussed and agreed in an issue before code is written, so
> nobody spends time on a change that won't be accepted. Could you
> [open an issue](https://github.com/OpenRefine/OpenRefine/issues/new/choose) describing the problem this
> PR solves (or point to an existing one), and then add `Fixes #<issue number>` to the description?

**AI responsibility reminder (every Opened draft, unchanged):**

If the description does not mention AI use:

> If you use an AI coding agent, disclose it in the pull request. Please review, understand, and test all
> proposed changes before submitting them. You remain responsible for the code you contribute.

If the author already disclosed AI use:

> Thanks for disclosing your use of AI. Please review, understand, and test all proposed changes before
> submitting them. You remain responsible for the code you contribute.

**Next step (end of every Opened draft, unchanged):**

> A member of the [Core Developer Group](https://github.com/OpenRefine/OpenRefine/blob/master/GOVERNANCE.md#core-developer-group)
> may ask GitHub Copilot to review your pull request. Please address or respond to each actionable
> comment, confirm that the relevant tests pass, and let us know when the pull request is ready for human
> review. A Copilot review does not replace human approval.

**Closing line (Opened and Ready for review):**

> OpenRefine is reviewed by a small team of volunteers, so it may take some time before someone gets
> back to you. Thanks for your patience.

**First PR merged (Merged):**

> @login, your first contribution to OpenRefine is merged. Thank you! It will be part of the next
> release. If you'd like to keep contributing, these issues might interest you: #N, #N, #N. Please work
> on one issue at a time, and feel free to ask questions on the
> [developer forum](https://forum.openrefine.org/c/dev/8).

**AI disclaimer (last line of every draft, at every stage, unchanged except for `<model name>`):**

Replace `<model name>` with your own model name and version (for example "Claude Opus 5.5"). If you
don't know it exactly, write what you know (for example "GitHub Copilot"); never guess.

> ---
> *This comment was drafted by <model name> following OpenRefine's
> [PR triage guideline](https://github.com/OpenRefine/OpenRefine/blob/master/.github/pr-triage-guideline.md),
> then reviewed and posted by a maintainer.*

## References

Only use these links, and only state rules they contain.

- [Contributing guide](https://github.com/OpenRefine/OpenRefine/blob/master/CONTRIBUTING.md)
- [Your first code pull request](https://openrefine.org/docs/technical-reference/code-contributions): choosing an issue, testing, submitting (branch naming, `./refine lint`, `fixes #N`, describing the approach)
- [Maintainer guidelines: reviewing pull requests](https://openrefine.org/docs/technical-reference/maintainer-guidelines#reviewing-pull-requests): tests, documentation, licensing, CI requirements
- [Build, test and run](https://openrefine.org/docs/technical-reference/build-test-run)
- [Cypress functional tests](https://openrefine.org/docs/technical-reference/functional-tests)
- [Pull request template](https://github.com/OpenRefine/OpenRefine/blob/master/.github/pull_request_template.md)
- [Governance](https://github.com/OpenRefine/OpenRefine/blob/master/GOVERNANCE.md): roles (contributor, committer, Core Developer Group)
- [Good First Issues](https://github.com/OpenRefine/OpenRefine/issues?q=is%3Aopen+is%3Aissue+label%3A%22Good+First+Issue%22)
- [Developer forum](https://forum.openrefine.org/c/dev/8)
- [Forum: PR review protocol](https://forum.openrefine.org/t/pull-request-pr-review-protocol-feedback-requested/2942): Copilot review comments are addressed before human review
