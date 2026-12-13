# Working on the Tiziano AI plugin catalog

This repository owns the public `tiziano-ai` marketplace for native Codex and
Claude Code clients. It is a catalog, not a plugin monorepo: each plugin keeps
its code, guide, version and releases in its own repository.

## Keep the catalog thin

- Maintain native manifests at `.agents/plugins/marketplace.json` for Codex
  and `.claude-plugin/marketplace.json` for Claude Code. Both use the permanent
  marketplace name `tiziano-ai`.
- Point entries at their actual source repositories. Do not copy skills,
  credentials, MCP configuration or plugin version metadata into this catalog.
- List a plugin only for hosts it supports. Preserve matching plugin identity
  and repository across the two catalogs when it supports both hosts.
- A catalog entry makes source eligible for installation; it does not prove
  installed behavior, authenticate services or authorize live qualification.
- Do not publish private projects or list another plugin without the user's
  authority. This catalog is public even when a local consumer has private
  accounts or configuration.

Read the current native marketplace contracts before changing source types or
install policy. Test catalog structure and perform isolated native installation
when it can settle a real packaging question. Never modify live user homes,
grant access or launch agents as a catalog test.

## Publication

Preserve concurrent changes and stage only owned files. Public pushes to
`Tiziano-AI/plugins` and new listings require the user's approval for those
changes. No other remote or collaborator is authorized.

## Release convention

**One approval can cover the whole specified release.** Each public push, tag,
catalog pin, artifact upload and installation must be authorized for its
destination. Do not ask again for actions already covered. Before delivery,
fix defects within scope and requalify the corrected candidate. A different
commit, version or digest alone is not a new decision unless the user limited
approval to that exact artifact. Respect all other limits, including account,
host and audience. Review the full outgoing history; exclude unrelated commits.

Never repeat a completed action. If the tag is public but a catalog push
failed, verify both destinations and finish only the authorized work still
missing. Resolve an uncertain outcome at its destination before any retry.
Neither a completed publication nor a failed installation authorizes another
publication, a new destination or the next release.

For every listed product, a release is one immutable annotated Git tag named
`v<version>` at its qualified release commit. The version in every shipped
native plugin manifest and the same product's package metadata must agree.
Both catalogs pin the tag's **peeled commit SHA**, never the annotated tag
object, a branch or a moving tag. Products that ship several plugins together
use one version and one release tag for that commit; host support stays explicit.
GitHub Release pages are optional, not another release authority.

1. Qualify the exact product commit through its release gate. Publish that
   commit and tag, then verify the remote commit and peeled tag.
2. Before publishing a catalog pin, qualify compatibility with supported
   consumers and complete required runtime prerequisites through their owners.
   Native clients can refresh as soon as the pin is public, even if a managed
   rollout is on hold. Read back the published pin.
3. Use each installation owner's route ([native plugin updates](README.md#update)).
   Check its selected version and source commit against the pin. A separate
   CLI or application has its own install route; installing the plugin does
   not update it. Check the actual consumer: installed files do not establish
   what an open session loaded.

Once published, a version and its tag are spent. Never move or replace the tag,
or publish different product bytes under that version. A release with changed
shipped payload needs a new version, including changed plugin instructions.
Commits after the pinned release are **unreleased development**, even if a
development manifest still carries the last version. Editing documentation
does not force a release or a catalog change. Do not promote HEAD merely
because its version matches the pin. Never replace an accepted installation
with development work under the old version.

When backfilling a missing tag, resolve the version from the existing catalog's
exact commit, verify that commit's identity and that the tag is absent locally
and remotely, and annotate that commit. This records already-published bytes;
it does not retroactively establish product acceptance or qualify a later HEAD.
Keep older valid tags unchanged.

The agent home's existing surface doctor owns local release-chain checks:
catalog agreement, pinned manifests, release tags and declared installed
provenance. Its offline result is a snapshot, not proof of remote publication
or session loading. A deliberately absent plugin is not an installation gap.

Use English for source, documentation and commit messages. Keep private account
identities, local workstation paths, credentials and runtime captures out of
this repository.
