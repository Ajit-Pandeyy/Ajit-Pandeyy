# Install the profile redesign

This pack targets Ajit-Pandeyy/Ajit-Pandeyy, the public profile repository.

1. Extract this ZIP, then copy README.md, assets/banner.svg and .github/workflows/snake.yml into the root of your existing profile repository. Preserve the folder paths. INSTALL.md is just for your reference.
2. On a Mac, Finder hides folders starting with a dot: press Command + Shift + . to reveal .github.
3. Preview the README, then commit and push the three files to the default branch.
4. In GitHub, open the Actions tab, select "Update contribution snake", and click Run workflow. Select the default branch and confirm.
5. Once the workflow succeeds, the profile-snake branch will contain both animations. The README links point to that branch. The animation updates daily. No GitHub Pages site or separate personal access token is needed.

If the workflow is missing, make sure it was committed to the default branch. If permissions fail, verify Actions are enabled and the repository/organization permits the workflow to write repository contents. The workflow itself requests contents: write. The profile-snake branch is reserved for generated assets, not project code. Don't reuse it for unrelated files; publishing overwrites the branch's generated content.

The snake images will not exist until the first successful run. The live streak and skill logos use external services; these may occasionally be unavailable. The animated header is stored locally and has a static fallback. Stats are not hardcoded.

Sources:
- https://github.com/Platane/snk
- https://github.com/crazy-max/ghaction-github-pages
- https://github.com/tandpfun/skill-icons
- https://github.com/DenverCoder1/github-readme-streak-stats

Review the skill list before publishing. Remove or add icons according to your actual experience.
