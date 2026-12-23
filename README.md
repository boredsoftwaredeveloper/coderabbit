# coderabbit

Central [CodeRabbit](https://coderabbit.ai) configuration for the boredsoftwaredeveloper organization.

CodeRabbit applies the `.coderabbit.yaml` in this repository to **every repository in the organization that does not
have its own `.coderabbit.yaml`**. One file, one place to tune reviews, and no config-only commits in the service
repos (which would trigger a deploy).

## Requirements

- This repository must keep the name `coderabbit`.
- The CodeRabbit GitHub app must have access to this repository as well as the ones it reviews
  (automatic when the app is installed on "All repositories").
- Keep the repository public: it only holds review preferences, no secrets, and public repositories are eligible
  for CodeRabbit's free plan.

## What it does

- Reviews pull requests into `master` automatically. Drafts, `WIP` titles and Dependabot PRs are skipped.
- `chill` profile: fewer, higher-signal comments. Switch `reviews.profile` to `assertive` for stricter reviews.
- Does not request changes (`request_changes_workflow: false`), so it never blocks a merge. Merge blocking is done by
  the required SonarQube Cloud check on each repository.
- Ignores build output, lock files and the Gradle wrapper.
- Review guidance per area: Spring Boot code, tests, GitHub workflows, SQL migrations and the Angular app.

## Changing it

Edit `.coderabbit.yaml` here and merge to `master`; it applies to the next review in every repository.
To give one repository different rules, add a `.coderabbit.yaml` to that repository: it replaces this file for it.

Reference: https://docs.coderabbit.ai/reference/configuration

## Checking it works

Open a pull request in any repository. CodeRabbit posts a walkthrough comment, and the configuration source shown in
its status should be `coderabbit/.coderabbit.yaml`. A configuration error is reported as a comment on the PR.

## Related

Code quality: SonarQube Cloud (automatic analysis) is required on every repository's `master` branch protection.
