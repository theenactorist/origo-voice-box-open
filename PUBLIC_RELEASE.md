# Updating the public release

The public repository is `theenactorist/origo-voice-box-open`. Its main branch contains reviewed releases. The separate development history stays private.

## Prepare the next update

1. Start a branch from the public repository’s latest main commit. Review the changes in the private source locally. Copy only the intended source and assets into this branch. Keep the existing public history and never push a private branch, mirror, tag or Git directory to this remote.
2. Apply the project-specific rules below. Inspect the staged diff and file list, including deletions. Review binary metadata, images, audio, fixtures, example configuration and generated files for personal data and credentials.
3. Run the relevant project checks. Scan the exact candidate in a clean directory. After committing locally, use the following commands from the public checkout. The temporary export includes only the committed files.

```sh
set -eu
review_dir=$(mktemp -d)
git archive -o "$review_dir/snapshot.tar" HEAD
mkdir "$review_dir/files"
tar -xf "$review_dir/snapshot.tar" -C "$review_dir/files"
gitleaks dir --redact "$review_dir/files"
gitleaks git --redact --log-opts="origin/main..HEAD" .
git diff --stat origin/main...HEAD
git remote get-url --push origin
```

4. Resolve findings before pushing. If a secret entered a local candidate commit, replace that commit before publishing. A later deletion leaves earlier contents readable. Confirm the destination is the public repository above, push the reviewed branch, and merge after checking the public diff.

## Project-specific release rules

Keep the upstream license and attribution. Allow only source, public upstream resources and empty data-directory placeholders. Exclude generated speech, cloned voice profiles, recordings, models, local audition reports, signing material, publisher workflows and runtime databases. Keep the container model cache at /app/model-cache with HF_HOME configured and use generic connection examples.
