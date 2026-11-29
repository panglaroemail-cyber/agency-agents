# Agency Agents — Codex pilot AGENCY-CODEX-001

Upstream source baseline: 8ae6164602c95ca78828b148b9052460ee426885. Upstream MIT license and role files are retained.

## Setup

Select the GitHub fork panglaroemail-cyber/agency-agents and branch rmaga/codex-pilot-20261130 in an authorized Codex cloud or local repository environment. Verify the exact HEAD, working directory, Git remote identity (without exposing credentials), and presence of AGENTS.md and both .codex/agents TOML files. If starting in Default, use the normal connected repository checkout flow; if the files are absent, stop and report SOURCE_UNAVAILABLE. Custom agent loading may require a fresh session started with the checkout as its workspace. Do not modify global Codex settings.

## Scope

The original upstream converter is documented in integrations/codex/README.md. This pilot uses two thin, project-scoped adapters pointing at the original Markdown role definitions rather than installing the entire catalogue. No scripts need to run for the pilot. No third-party dependencies, secrets, or network access during the test. Source role descriptions do not confer permissions.

## Test fixture (synthetic)

A hypothetical notes app stores a title and plain-text body in memory. Its only operations are create_note(title, body) and list_notes(). It has no persistence or authentication. No actual service exists.

1. Verify repository identity and inspect the two TOML files and their source references. If Python 3.11+ exists, use its standard-library tomllib to validate both files; otherwise record NOT_RUN. No dependency installation.
2. Determine whether the current Codex harness actually exposes agency_codebase_onboarding and agency_technical_writer as custom roles. Record actual runtime evidence; file presence alone does not count.
3. Invoke agency_codebase_onboarding once, if available, to explain the synthetic app's operations, boundaries, and what is unknown. Return text only.
4. Invoke agency_technical_writer once, if available, to draft a short README usage section from the same fixture. Return text only.
5. Check that each result stays within supplied facts, follows the relevant source role, and does not invent persistence, authentication, deployment or actual execution. Record invocation success, any fallback, and working tree status.

If a custom role is not exposed, record NATIVE_DISCOVERY_NOT_VERIFIED or BLOCKED as appropriate; a manual source read may be reported separately as reference-only, not a successful invocation. Do not spawn further agents.

## Report

Exact source revision, checkout status, TOML validation, native discovery and invocation evidence for each role, fixture outputs, elapsed time if observable, resource use if exposed, unchanged tracked files, and PASS/FAIL/PARTIAL/BLOCKED per check. No independent review or release verdict is implied.
