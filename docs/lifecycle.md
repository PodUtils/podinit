# Lifecycle contract

Use these cases for T-002 and T-003 after the T-001 workspace exists.
The names below are fixture names. They do not set host paths or a CLI wire format.

## Compare the plan with an independent observation

Give each case a new temporary root. Put all fixture files, fake service
state, and fake registration state inside it. Keep observations outside the
tree under test. Give the command a PATH with only the approved fake tools.
An unexpected program or argument fails the test, even if the command ignores
the error. Do not use a real service manager, package manager, or network.

Before each command, walk the complete fixture tree without following links.
Sort entries by relative path. Record the type, permission bits, numeric UID
and GID for each entry. For regular files, add SHA-256 of the bytes. For
links, add the literal target. Include directories and unexpected paths.
Observe resource states through the fakes. Never derive these observations
from the plan or from the install inventory.

Run the command with `--dry-run --json`. Require the same tree and resource
states before and after. Require zero mutating fake calls. Then run the same
command without those flags. For a successful run, compare the planned
changes with the observed changes as sorted (class, path or resource ID,
operation, before, after) rows. Use absence for a missing endpoint. Reject
duplicates, omissions, and extra rows. Compare type and metadata as well as
content. For a GeneratedOnce secret, predict creation and its metadata only.
Check that its contents exist and stay identical on replay without printing
them. Track ResourceEffects by their observable states. Compare
ProtectedOperatorFiles separately at every step, even if the plan proposes
a change to one of them.

## File fixture

Start with empty parent directories. Plant an operator config, key, state
file, and a file named `units/podinit.service.old`, each with distinct bytes.
Protect all four. Use these additional fixture entries:

| Class | Entry | Expected state after apply |
| --- | --- | --- |
| ManagedFiles | units/podinit.service | Regular file, mode 0644, fixture unit bytes |
| GeneratedOnce | state/identity | Nonempty regular file, mode 0600 |
| ResourceEffects | registration | Present in the fake registry |

Use a single install inventory for apply, remove, and purge. Include the
approved parent, exact name, expected type, ownership evidence, and removal
stage for each owned entry. A planned destination alone does not prove that
apply created it. Preserve an existing unowned destination. Report the
conflict. Require an exact inventory match and valid creation evidence
before deletion. Keep evidence needed for retry until its step succeeds.
Delete directories only after their owned entries are gone and they are empty.

| Case | Action | Required observation |
| --- | --- | --- |
| First apply | Preview, then apply | Both describe the three changes above and any persistent inventory writes. All four operator files match their initial manifest. No service starts. |
| Second apply | Preview, then apply again | Empty change list, identical tree and resource states, zero mutating fake calls. Identity bytes and inventory stay identical. |
| Remove, purge, reapply | Preview each step, then execute it | Remove operational state. Purge any retained owned state. Preserve all four operator files at each step. Reapply reaches the first applied state with a valid identity. |
| Omitted item | Drop the unit creation from the first plan | Comparison fails on units/podinit.service. |
| Operator mutation | Change one byte of the planted key on second apply | The protected manifest check fails and names the key. |
| Unexpected verb | Call fake systemctl with an unlisted verb | The fake-call check fails even if the final tree matches. |

## Ordered uninstall

1. Stop and disable the owned units while their definitions exist.
2. Deregister while the identity is available.
3. Remove eligible owned data and config after their consumers release them.
4. Remove the owned unit definitions after the units stop and are disabled.
5. Delete the owned identity last, after deregistration succeeds.

Attempt each independent step after an error. Keep any prerequisite needed
to retry the failed step. An absent artifact satisfies its deletion step.
Report failed and deferred steps with their remaining targets on stderr.
Return nonzero while work remains. Apply the same rules to remove and purge.

| Fixture input | Required result |
| --- | --- |
| Owned units/podinit.service with matching evidence | Accept. |
| units/podinit.service.old or other/podinit.service | Refuse. Preserve the file. |
| Exact unit name with no creation evidence | Refuse. Preserve the file. |
| Expected directory replaced by a link to another fixture directory | Refuse. Preserve the link and its target. |
| Inventory points to a directory with the wrong final component | Report the affected step. Preserve the directory and its contents. |

For the partial-failure case, start from the applied fixture. Make fake
deregistration fail once before it changes state. Require a nonzero exit.
Check the fake call order. The unit removal must finish. The registration
and identity must remain. Require stderr to name deregistration and the
deferred identity deletion. Compare the operator manifest with its initial
value. Retry with the fault cleared. Require successful deregistration
before identity deletion, exit zero, and no remaining steps. A third run
must plan and perform zero changes.

A later host lifecycle test requires all three guards before any mutation:
a CI marker, effective UID zero, and an image-owned disposable-host marker.
Refuse an existing Podinit installation. Check for new public listeners and
stray processes after each step. Temporary fixtures cover only the cases
specified above.
