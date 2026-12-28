# Releasing

1. Update `__version__` in `ac_drift/__init__.py` and `version` in
   `.claude-plugin/plugin.json`.
2. Move the entries under `## [Unreleased]` in `CHANGELOG.md` to a new
   `## [X.Y.Z] - YYYY-MM-DD` section and update the links at the bottom.
3. Merge that change to `main`, then tag it:

   ```bash
   git tag vX.Y.Z && git push origin vX.Y.Z
   ```

The `release` workflow then:

- checks that the tag matches `__version__` and runs the tests,
- builds the wheel and source archive,
- creates the GitHub release with the changelog section as notes and the files attached,
- moves the major tag (`v0`), unless a newer version exists, so `uses: neknaut/ac-drift@v0` picks up the release,
- publishes to PyPI, once that is set up (below).

Without a terminal, step 3 can be done on github.com instead: *Releases* → *Draft a new
release*, type the new tag `vX.Y.Z` with target `main`, paste the changelog section and
publish. That creates the tag and runs the same workflow, which then only attaches the files
to the existing release. If a release run stopped part way, run the `release` workflow from
the *Actions* tab (*Run workflow*) with the tag, such as `v0.4.2`.

## One-time setup

**PyPI.** Create the `ac-drift` project on PyPI as a
[pending trusted publisher](https://docs.pypi.org/trusted-publishers/creating-a-project-through-oidc/):
owner `neknaut`, repository `ac-drift`, workflow `release.yml`, environment `pypi`. Then in
the GitHub repository settings create an environment named `pypi` and a repository
variable `PUBLISH_TO_PYPI` set to `true`. No API token is stored anywhere.

**GitHub Marketplace.** Open the first release on GitHub, choose *Edit*, tick
*Publish this Action to the GitHub Marketplace* and accept the agreement. Later
releases stay listed.
