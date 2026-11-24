# plannotator-tui reviews

Every review runs in `plannotator-tui` when the agent is inside Rex, which means `REX_BLOCK` is set. Outside Rex, use the caller's web Plannotator fallback unchanged. Run the commands yourself; never ask the user to run them or paste feedback.

## Commands

| Review                         | Command                                                                   |
| ------------------------------ | ------------------------------------------------------------------------- |
| Spec or proposal with approval | `plannotator-tui rex open <absolute-path> --gate`                         |
| Tour or other artifact         | `plannotator-tui rex open <absolute-path>`                                |
| Code changes before a push     | `plannotator-tui rex review [--staged \| --base <ref> \| --commit <sha>]` |

Code review scopes match what will be pushed: no flag for uncommitted work, `--staged` for the index, `--base <base>` once committed on the branch (for a stacked layer, the branch below), and `--commit HEAD` for a single follow-up commit. It reviews the block's repository and takes no folder.

## Protocol

The launcher opens a pane and returns at once. The reviewer's result arrives as your next message.

1. Run the caller's prose cleanup first when the artifact is agent-written prose.
2. Launch the command, say the review is open, and end the turn. Do not poll.
3. Read the next message as the result:
   - `The user approved.` is a bare approval.
   - `# Approved with Notes` is approval. Carry the notes forward as non-blocking guidance and do not revise over them.
   - Numbered feedback is a set of change requests. Revise, rerun cleanup, and reopen for another round.
4. A review opened without `--gate`, including every `rex review`, has no Approve. Treat it as feedback only and wait for the user's explicit approval in conversation before acting on an approval-gated step such as a push.
5. If the reviewer closes the pane with no message, say so and ask how to proceed. Silence is not approval.
6. If the launch exits non-zero, report the error once and use the caller's web Plannotator fallback. An unavailable review is not an approval.
