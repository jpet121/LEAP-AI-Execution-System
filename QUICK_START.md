# LEAP folder build

Open [LEAP/AGENTS.md](LEAP/AGENTS.md) and download the raw file. Put it in a writable folder called `LEAP`. Use an account with access to Codex and a working local installation of Python and the signed-in Codex CLI. Each person uses their own account.

## Compile once

Open the folder in Codex and try the [library sign example](README.md#quick-start). Use only information you may share with your AI account. LEAP compares a draft with an independent reading of the request. A separate session reads the XML alone before a final comparison.

Answer clarification questions in the same chat. Wait for `COMPILE_RELEASED` and save `contract.xml`. If the host provides a file link, use it to save the original bytes. You may rename the file. Editing or reformatting it can invalidate its checks.

## Run in a fresh chat

Open the LEAP folder again. Attach your saved XML and type **Run**. No original conversation, release ID or separate compiler receipt is needed for this portable format. Supply any external inputs the task requires and confirm permissions for the current run.

For the sign example, look for `RUN_COMPLETE` and open `result.txt`. The local text runner checks the result in a separate model session. It saves `receipt.json` alongside the result. Folder operations create `LEAP-work` next to `LEAP`, so the parent directory must be writable.

- **Missing tools or verification pending**. Check Codex sign-in, Python access, network access and folder permissions. An unchecked draft is not a release.
- **Run held**. Resolve the stated gap. Review any partial work before retrying. Never repeat an uncertain external action.
- **Changed XML**. Retrieve the original download or compile again. An embedded checksum cannot authenticate the author.
- **Other formats or external actions**. These depend on host tools, current authority and any required human approvals.
