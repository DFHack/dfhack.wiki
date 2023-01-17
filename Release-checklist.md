# Checklist for automated releases
1. Triage remaining issues/PRs in the [release project](https://github.com/orgs/dfhack/projects)
    - Don't feel pressure to merge anything risky just before a release. There's always the next release.
1. In your local clone of the `DFHack/develop` branch, make sure your checkout and all submodules (listed in `.gitmodules`) are up to date with their latest public commits and have no uncommitted/unpushed local changes.
1. Ensure that CI has not failed unexpectedly on the latest online changes:
    - https://github.com/DFHack/dfhack/commits/develop
    - https://github.com/DFHack/scripts/commits/master
    - https://github.com/DFHack/df-structures/commits/master
1. Update version string in [`CMakeLists.txt`](https://github.com/DFHack/dfhack/blob/develop/CMakeLists.txt#L193) and ensure the prerelease flag is set appropriately (false for stable releases). Set the variable in the environment for later commands: `RELEASE=0.47.05-r7`.
1. Replace "Future" with version number and clean up entries for
    - `docs/changelog.txt`
    - `scripts/changelog.txt`
    - `library/xml/changelog.txt`
1. Add new "Future" section to all `changelog.txt` files
    - Pre-populate with category headers (e.g. "Fixes", "Misc Improvements", etc.). This helps contributors put entries in the correct sections.
1. Commit changes to submodules
1. Make sure everything compiles locally, including docs. Ensure BUILD_TESTS is ON.
    - On the title screen, run `test` (no arguments means all tests in all modes, including `fortress` mode, so have a fort save ready (in `region1` by default))
1. Tag and push submodules (e.g. `git tag -a $RELEASE -m "Bump to $RELEASE"; git push --tags origin master`)
    - `scripts`
    - `library/xml`
    - `plugins/stonesense`
1. Commit and push changes to `develop`
    - Ensure that any updates you pushed to submodules are tracked in the latest commit to `DFHack/develop`
1. Tag and push `dfhack`: `git tag -a $RELEASE -m "Bump to $RELEASE"; git push --tags origin develop` (replace "origin" with the DFHack repo remote if different for your setup)
    - This will trigger a release pipeline on the [buildmaster](https://buildmaster.lubar.me/releases?ApplicationId=3&Pipeline=dfhack-raft%3A%3ADFHack) that will build the release binaries, create a draft release on GitHub, populate the release notes, attach the binaries to the release, and publish the release.
    - The pipeline will create a draft release [here](https://github.com/DFHack/dfhack/releases). While the artifacts are building, feel free to edit the release notes to add an introductory blurb with screenshots of highlighted changes. Remember to save the draft after editing (but don't publish -- buildmaster will do that once all the artifacts are attached)
1. Using the release binaries (which should now be attached to the release on GitHub), sanity check with a clean installation
    - Test world generation, embark, saving, loading, saving
    - Make sure DF quits from the main menu normally
    - Run `devel/check-release`
1. Send out release announcements
    - Announce new version in forum thread ([example](http://www.bay12forums.com/smf/index.php?topic=164123.msg8310444#msg8310444))
    - Update latest version text and link in [first post](http://www.bay12forums.com/smf/index.php?topic=164123.msg7453045#msg7453045) (if you are not Lethosor, ping Lethosor for this)
    - Announce new version in r/dwarffortress ([example](https://www.reddit.com/r/dwarffortress/comments/phxtkc/dfhack_04705r3_released/))
      - Run `python docs/gen_changelog.py -a` and get the text from `docs/changelogs/$RELEASE-reddit.txt`
    - Announce in #announcements on Discord
1. Instructions below this point are for stable releases only:

   ---
   
   Push develop to master (`git push origin develop:master`)
1. Create a project on GitHub in the DFHack org for the next release
    - Use one of the automation templates to set it all up
    - Move any remaining To Do or In Progress items from last release project to next release project
    - Close project for last release