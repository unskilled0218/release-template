# Plan

1. Use the existing locked Bash entry point, validated Git destination, and release inventory. For a fresh release, select the preceding published version and generate deterministic Markdown from commits after its tagged commit (all reachable commits for the first release).
2. With the operator's approval, commit and push the notes and `scripts/release.json` pointer to `main`. Build and tag that exact committed source. Preserve historical notes and the existing publication checks.
3. After final package and publication verification, commit and push the next minor `VERSION` with patch zero. Recognize a completed bump on retry; do not publish again without new commits. Fail closed on dirty/divergent source or incomplete publication.
4. Update operator documentation and verify using real temporary Git repositories and fake Docker/Gitea. Cover preparation, both push boundaries, previous release history, failure and retry.
5. Ship schema 2 for automatic source pushes; keep schema 1 manual for existing configurations that have not authorized them. Construct metadata commits without editing the checkout, push only a direct child of the verified remote tip, and check the tip even after a lost response before fast-forwarding locally.
