# Shared CodeRabbit review policy

Public central V2 configuration for repositories owned by Sathvik1533.

The .coderabbit.yaml file defines a language-independent, assertive reviewer focused on
correctness, security, data integrity, regression evidence and operational recovery.
Reviewers must distinguish demonstrated defects from missing evidence and suggestions.
A passing automated review never proves production readiness.

## Activation

Install the CodeRabbit GitHub App on this repository and on each repository it should
review. Repositories without their own configuration use this central policy.
Existing local configuration replaces the central file unless it enables
inheritance: true. Repositories under other GitHub owners require their own setup.
Draft PRs are reviewed when ready. Reviews depend on service availability and plan limits.

Verify on a real PR with the comment `@coderabbitai configuration`. Confirm that its
reported source is Sathvik1533/coderabbit and record the reviewed commit.
The central policy is published, but account installation and actual adoption
have not yet been verified.

## Fixes and merges

Review suggestions can be handed to CodeRabbit Coding Agent using
`@coderabbitai fix comments` where supported. Validate changes against the project's
acceptance criteria and rerun relevant CI on the resulting commit.

Automatic fixes and merges use separate CodeRabbit PR Automations. This YAML file
does not enable those automations or grant repository write permissions.
Account access, available entitlements and Agent spending must be verified first.
Automatic approvals remain disabled in the reviewer policy.

Before enabling a merge automation, define the eligible repository set, required
successful checks for the latest commit, required review/conversation resolution,
and risk exclusions. A skipped, rate-limited or failed review is not sufficient
review evidence. Do not bypass branch protection or required human approval.
Changes to authentication, permissions, billing, migrations, infrastructure and
public contracts require the repository's explicit acceptance and release gates.

No paid usage or account automation has been enabled by publishing this file.

## Maintenance

Edit this central file through reviewed PRs, validate against the official V2
schema and verify resolved settings on a real PR. Keep domain-specific requirements
in project configuration. Never add customer records, tokens or private context here.

Official references:
- https://docs.coderabbit.ai/configuration/central
- https://docs.coderabbit.ai/triage/rules
- https://docs.coderabbit.ai/code/access-and-billing
