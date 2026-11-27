# Graphify setup log

This is a record of how Graphify was set up for this repository (November 27, 2026).

## Steps

1. **Connected the Graphify MCP server.** It was added to Claude Code at
   `https://api.graphify.com/mcp` and signed in. The workspace is `duc-s-workspace-d68f09`.
2. **Installed the Graphify GitHub app.** Graphify's `setup_status` tool reported
   `needs_github`, so the Graphify Labs GitHub app was installed on the GitHub account.
3. **Created this repository.** There was no repository to connect yet, so
   `my-first-project` was created on GitHub with a README.
4. **Gave the GitHub app access to this repository.**
5. **Turned the repository on in Graphify** at https://app.graphify.com (Repositories).
6. **Checked that it was ready.** `setup_status` then reported:

   ```json
   {
     "state": "ready",
     "repositories": [
       { "repository": "leducanhngs-cmyk/my-first-project", "index": "ready" }
     ]
   }
   ```

## Using Graphify

Once there is code in this repository, an agent connected to Graphify can answer questions such as:

- Where is a symbol defined? (`graphify_find`)
- How does a feature work? (`query_graph`)
- Who calls this function? (`graphify_callers`)
- What does this change affect? (`graphify_impact`)
- Which tests cover this code? (`graphify_tests_for`)

Graphify re-indexes the repository as new commits are pushed.

## Troubleshooting

- **`needs_github`**: install the Graphify GitHub app from the link `setup_status` gives.
  The link works once and expires after a few minutes.
- **`needs_repository`**: turn on a repository at https://app.graphify.com/onboarding. If you
  installed the app with "Only select repositories", give it access to that repository first.
- **Still indexing**: wait a few minutes, then call `setup_status` again.
