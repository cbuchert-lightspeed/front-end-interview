## No private details, in files or on GitHub
- Nothing in the repository names a test machine, an account, a home or scratch path, an agent session link, a worker
  name, or a tool vendor's credit status: write "the Windows test machine", "a measurement script (not shipped)".
- Issue and pull request bodies, comments and commit messages are public too.
- Commit messages carry no session or tool trailers besides `Co-Authored-By` and the sign-off.
- No secret-looking literals anywhere: tests build fake credentials from fragments at run time and never print them.
- Never dump the environment in a test or a debug hook.
- Read before you commit, push or post: every changed line, every new file, the commit message and the PR or issue text.
