---
published: 2026-12-11
category: tech
preview: |-
  Dependabot kept leaving me with too many PRs, or no useful PRs at all. Here's the
  Composer update workflow I use instead: one rolling PR, a readable dependency
  report, and a clear signal when the current lock file has a security advisory.
---

# Ideal "Dependabot" for Symfony/PHP Projects

Every few years, I give [Dependabot](https://github.com/dependabot) another shot.
I set it up as advertised, hoping for easy dependency updates. Then the PRs
start arriving. One after another... after another... I can't keep up, and
eventually I stop looking.

My latest attempt was even less exciting: it just... didn't work. No helpful
updates at all.

Meanwhile, AI-assisted security research is uncovering vulnerabilities in the
PHP packages we depend on at a pace I can't keep up with by hand.

New advisories can turn yesterday's `composer.lock` into a security problem
without a single change to my app. I need regular, automated updates without
another mountain of PRs. So I wrote my own GitHub Actions workflow.

The goal is simple: **one rolling PR for Composer updates**. Every week, update the
dependencies allowed by `composer.json`, show me what changed, and let my usual CI
checks do their job. If the *current* `composer.lock` has a known vulnerability,
put a `Security` label on any resulting PR so it doesn't get lost in the shuffle
and optionally ping us in Slack.

This builds on the [scheduled Composer security audit from my ideal GitHub Actions
post](https://symfonycasts.com/blog/ideal-github-actions-symfony-apps#a-scheduled-composer-security-audit).
That workflow told me when something was wrong. This one also opens the PR that
could fix it.

> [!TIP]
> I use it in my Symfony apps, but it works for any PHP project with a
> `composer.lock` file.

If you copied the old audit workflow, replace it with this one. It still audits
the locked dependencies, so running both would just double the noise.

## A Little Setup First

Create a [fine-grained personal access token](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens#creating-a-fine-grained-personal-access-token)
for this repository with **Contents: read and write** and **Pull requests: read and
write**. Save it as a repository Actions secret named `GH_PERSONAL_ACCESS_TOKEN`.
The token needs Contents access to push the update branch and Pull requests access
to open or update the PR and add its label. Limit it to this repository, and give
it an expiration you'll remember to renew. The PR will appear under the account
that owns the token. If you'd rather use a bot account, you can [create a GitHub
App installation token](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/making-authenticated-api-requests-with-a-github-app-in-a-github-actions-workflow)
with the same permissions and pass it to the PR step instead.

> [!TIP]
> Why not just use `GITHUB_TOKEN`? PRs it creates can trigger `pull_request`
> checks, but [GitHub makes you approve those checks first](https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/trigger-a-workflow#triggering-a-workflow-from-a-workflow).
> A personal access token lets the PR trigger CI automatically. The workflow's
> own `GITHUB_TOKEN` only needs `contents: read`; the secret token is used by
> the PR step.

Also create a label named **`Security`** in your repository's *Issues > Labels*
page. The spelling matters because the workflow uses that exact name. If your
project downloads private GitHub packages, you'll also need a Composer
authentication token. I'll point out where it goes below.

## The Workflow

Save this as `.github/workflows/composer-update.yml`:

```yaml
name: Update Composer dependencies

on:
  schedule:
    - cron: '0 12 * * 1' # Every Monday at noon UTC
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: composer-update
  cancel-in-progress: false

jobs:
  update:
    runs-on: ubuntu-latest
    timeout-minutes: 20

    steps:
      - name: Checkout default branch
        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          ref: ${{ github.event.repository.default_branch }}

      - name: Setup PHP
        uses: shivammathur/setup-php@eb7c497e18156a6bbabfef1d3a82760b9eda3962 # 2.40.0
        with:
          php-version: '8.5'
          # extensions: imagick
          tools: composer:v2
          coverage: none
          # github-token: ${{ secrets.COMPOSER_OAUTH_TOKEN }}

      - name: Audit current dependencies
        id: audit
        run: |
          audit_status=0
          composer audit --locked --abandoned=ignore --format=json > "$RUNNER_TEMP/composer-audit.json" || audit_status=$?
          cat "$RUNNER_TEMP/composer-audit.json"

          if [[ "$audit_status" -gt 1 ]]; then
            exit "$audit_status"
          fi

          jq -e '.advisories | type == "array" or type == "object"' "$RUNNER_TEMP/composer-audit.json" > /dev/null
          vulnerable="$(jq -r '.advisories | length > 0' "$RUNNER_TEMP/composer-audit.json")"

          if [[ "$audit_status" -ne 0 && "$vulnerable" != true ]]; then
            exit "$audit_status"
          fi

          echo "vulnerable=$vulnerable" >> "$GITHUB_OUTPUT"

      - name: Update dependencies
        uses: ramsey/composer-install@65e4f84970763564f46a70b8a54b90d033b3bdda # v4.0.0
        with:
          dependency-versions: highest # Runs composer update.
          composer-options: --prefer-dist --no-scripts

      - name: Generate dependency report
        id: composer_diff
        uses: IonBazan/composer-diff-action@e2022e8718d05cc6e4e5990a06fc928c75837f76 # v2.0.0
        with:
          base: HEAD
          target: composer.lock
          format: pr
          with-links: true

      - name: Check dependency report
        if: steps.composer_diff.outputs.composer_diff_exit_code == '1'
        run: exit 1

      - name: Create or update pull request
        id: pull_request
        uses: peter-evans/create-pull-request@3ffccacd46053766916f087ce41d627c0b8cf2d1 # v8.1.3
        with:
          token: ${{ secrets.GH_PERSONAL_ACCESS_TOKEN }}
          branch: automation/composer-update
          delete-branch: true
          title: Update Composer dependencies
          commit-message: Update Composer dependencies
          labels: ${{ steps.audit.outputs.vulnerable == 'true' && 'Security' || '' }}
          body: |
            Runs `composer update` with Composer scripts skipped, including any plugin-generated changes.

            ${{ steps.composer_diff.outputs.composer_diff || 'No package version changes.' }}

      - name: Flag unresolved advisory
        if: steps.audit.outputs.vulnerable == 'true' && steps.pull_request.outputs.pull-request-url == ''
        run: |
          echo "The current lock file has a security advisory, but Composer produced no update PR."
          exit 1

      # Optional: send a Slack message when an advisory is found or the workflow fails.
      # - name: Notify Slack
      #   if: failure() || steps.audit.outputs.vulnerable == 'true'
      #   uses: slackapi/slack-github-action@dcb1066f776dd043e64d0e8ba94ca15cc7e1875d # v4.0.0
      #   with:
      #     errors: true
      #     method: chat.postMessage
      #     token: ${{ secrets.SLACK_TOKEN }}
      #     payload: |
      #       channel: <CHANNEL_ID>
      #       username: "Composer Update"
      #       icon_emoji: ":rotating_light:"
      #       text: |
      #         ${{ steps.audit.outputs.vulnerable == 'true' && 'Vulnerable Composer dependencies detected.' || 'Composer update failed.' }}
      #         Repo: ${{ github.repository }}
      #         ${{ steps.pull_request.outputs.pull-request-url && format('<{0}|Review dependency update>', steps.pull_request.outputs.pull-request-url) || 'No dependency update PR is available.' }}
      #         <${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}|View workflow run>
```

That's a chunk of YAML, but each piece has a job. Let's walk through it.

### When and Where It Runs

The `schedule` runs every Monday at noon UTC, and `workflow_dispatch` gives you a
*Run workflow* button so you can try it right away. Scheduled workflows run from
the repository's default branch, so the file needs to be there before the weekly
run starts. The `concurrency` setting prevents two runs from editing the same
update branch at once; the 20-minute timeout stops a stuck update from running
forever.

> [!NOTE]
> Weekly is my pick, but nightly works too. The workflow updates the same branch
> and PR each time, so a nightly run still leaves you with one rolling PR.

> [!WARNING]
> In public repositories, [GitHub disables scheduled workflows after 60 days
> without repository activity](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/disable-and-enable-workflows).
> If your project is quiet, check that this workflow is still enabled in the
> *Actions* tab. You can re-enable it there if GitHub has stopped the schedule.

`permissions: contents: read` applies to the built-in `GITHUB_TOKEN`, which
checks out the code. The separate secret token does the writing at the end. The
checkout explicitly selects the default branch, so the manual run starts with
the code you actually want to update.

### PHP and the Existing Lock File

`Setup PHP` installs PHP and Composer 2. Change `php-version` to the version your
project uses. If Composer needs an extension to resolve your dependencies, add it
under `extensions` - `imagick` is just an example. If you download private GitHub
packages, create a separate `COMPOSER_OAUTH_TOKEN` secret with read access to
those packages and uncomment `github-token`. That's **Composer authentication**;
it's separate from the token that creates the PR.

The audit checks the versions already in `composer.lock` with
[`composer audit --locked`](https://getcomposer.org/doc/03-cli.md#audit), before
changing anything. No project dependencies need to be installed first. We ask
for JSON so `jq` can detect actual advisories and set the `vulnerable` step
output. `--abandoned=ignore` keeps an abandoned-package warning from being
mistaken for a security advisory. An audit can return a failure code *because*
it found a vulnerability; the shell code lets that case continue so we can
open a fix PR. Invalid output or an unrelated audit failure still stops the
job. The JSON also goes into the workflow log, so you can see what was found.

### The Actual Update

[`ramsey/composer-install`](https://github.com/ramsey/composer-install) runs
`composer update` when `dependency-versions` is `highest`, refreshing packages
within your `composer.json` constraints. It also caches Composer downloads
between runs, so we don't need separate cache steps. The action adds
`--no-interaction` and `--no-progress`; we pass `--prefer-dist` to prefer
archives and `--no-scripts` to skip project scripts. Composer plugins can still
run and change files. Your normal CI checks should test the resulting PR, just
like any other code change.

Composer [blocks package versions with known advisories](https://getcomposer.org/doc/06-config.md#advisories)
during an update by default. If no safe version fits your `composer.json`
constraints, the update fails and no PR is created. That's intentional: the
failed run tells me this needs a human, often to widen a version constraint.

Next, [`composer-diff-action`](https://github.com/IonBazan/composer-diff-action)
compares the original `composer.lock` at `HEAD` with the updated file and
generates a readable package report with links. Its exit code `1` means the
report failed, so the following step stops the job. Codes indicating package
changes are *expected* - that's the whole point!

Finally, [`create-pull-request`](https://github.com/peter-evans/create-pull-request)
pushes the changes to `automation/composer-update` and opens a PR. On later
runs it updates that same PR instead of filling your inbox with more of them.
When there is no diff, it doesn't open a PR; `delete-branch: true` also lets a
later run clean up an obsolete update branch. The PR body gets the dependency
report, and `Security` is applied when the *pre-update* audit found an advisory.
If the audit found an advisory and Composer updates successfully but no PR
results, the unresolved advisory step fails the run instead of quietly going
green.

The commented Slack step is optional. If you want an extra nudge for advisories
or failed runs, create `SLACK_TOKEN`, replace `<CHANNEL_ID>`, and uncomment it.
It links to the update PR when one exists and always links to the workflow run.

## One PR to Review

That's my ideal dependency-update rhythm: one PR with everything Composer can
update, my regular CI checks, and a big `Security` sign when the current lock
file needs attention. If a fix needs a wider version constraint, the workflow
can't invent that change for you - but the failed run makes the problem
visible. Fewer PRs, more signal. I'll take it!
