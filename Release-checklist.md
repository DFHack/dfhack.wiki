# Feedback release

This process pushes a pre-release build to the Steam beta tester pool. It is intended to be low-toil and higher frequency than the stable release process and allows us to facilitate frequent public testing and feedback without compromising the stability of our "stable" releases. These releases will bypass the GitHub release page and will not be tagged in the source.

1. Run the [Update submodules](https://github.com/DFHack/dfhack/actions/workflows/update-submodules.yml) GitHub action on the `develop` branch to ensure that all submodules are up to date.
1. Update version strings in [`CMakeLists.txt`](https://github.com/DFHack/dfhack/blob/develop/CMakeLists.txt#L193) as appropriate. Set `DFHACK_RELEASE` to the *next* stable release version with a "rc#" suffix. For example, if the last stable release was "r1" then set the string to "r2rc1". If we do a second feedback release before the final stable "r2" then the string would be "r2rc2".
1. Ensure the `DFHACK_PRERELEASE` flag is set to `TRUE`.
1. Commit and push to `develop`
1. Run the [Deploy to Steam](https://github.com/DFHack/dfhack/actions/workflows/steam.yml) GitHub action with the latest commit hash, the full version string (e.g. "50.07-r2rc2"), and the "beta" release channel.
1. Post to beta channel subscribers on Steam
    - Go to the [announcement creation page](https://steamcommunity.com/games/2346660/partnerevents/create)
    - Select "A game update"
    - Select "Small update / Patch notes"
    - Set the release version as the "Event title" (e.g. "DFHack 50.07-r2rc2")
    - Click "Link to build" and select the beta branch (be sure the build has been deployed to the branch first)
    - Add patch notes and requests for feedback to the "Event description" field
1. Monitor for beta channel subscriber feedback (on the Steam community page? process for this TBD)
1. *Maybe* also post to Reddit and other announcement channels if we feel like we need to recruit more beta testers into the pool, but we should avoid posting so often that it is annoying for those who don't use Steam or just want announcements for stable releases.

# Stable release

This process creates a stable DFHack release meant for widespread distribution. Stable releases come in two forms: straight from `develop` or from a point release branch.

During "normal" times, we will test out new features in feedback releases until we reach a point of stability. Then, after the `develop` branch is feature frozen while we polish and fix bugs, we tag a release directly from `develop` `HEAD`.

However, if we have already started committing beta features to `develop` and it becomes necessary to put out a bugfix release for a problem in an already-released stable release, then we will create a new branch from the stable tag, cherry-pick fixes from `develop` onto that branch, and spin a release from there. After the point release is published, we'll update the changelog in `develop` to reflect the existence of the point release, moving bugfix line items to a new section dedicated to that point release.

1. Triage remaining issues/PRs in the [release project](https://github.com/orgs/dfhack/projects)
    - Don't feel pressure to merge anything risky just before a release. That's what feedback releases are for.
1. In your local clone of the `DFHack/develop` branch, make sure your checkout and all submodules (listed in `.gitmodules`) are up to date with their latest public commits and have no uncommitted/unpushed local changes.
1. Ensure that CI has not failed unexpectedly on the latest online changes:
    - https://github.com/DFHack/dfhack/commits/develop
    - https://github.com/DFHack/scripts/commits/master
    - https://github.com/DFHack/df-structures/commits/master
1. Update version strings in [`CMakeLists.txt`](https://github.com/DFHack/dfhack/blob/develop/CMakeLists.txt#L193) as appropriate. Set `RELEASE` in your environment for the commands below (e.g. `RELEASE=50.07-r1`)
1. Ensure the `DFHACK_PRERELEASE` flag is set to `FALSE`.
1. Replace "Future" with the version number and clean up changelog entries:
    - `docs/changelog.txt`
    - `scripts/changelog.txt`
    - `library/xml/changelog.txt`
1. Add new "Future" section to all `changelog.txt` files
    - Pre-populate with category headers (e.g. "Fixes", "Misc Improvements", etc.). This helps contributors put entries in the correct sections.
1. Commit changes to submodules
1. Make sure everything compiles locally, including docs. Ensure `BUILD_TESTS` is `ON`.
    - On the title screen, run `test` (no arguments means all tests in all modes, including `fortress` mode, so have a fort save ready (in `region1` by default))
1. Tag and push submodules (e.g. `git tag -a $RELEASE -m "Bump to $RELEASE"; git push --tags origin master`)
    - `scripts`
    - `library/xml`
    - `plugins/stonesense`
1. Commit and push changes to `develop`
    - Ensure that any updates you pushed to submodules are tracked in the latest commit to `DFHack/develop`
1. Tag and push `dfhack`: `git tag -a $RELEASE -m "Bump to $RELEASE"; git push --tags origin develop` (replace "origin" with the DFHack repo remote if different for your setup)
    - This will re-trigger GitHub build actions for the commit, producing a build artifact that knows that it comes from a tagged commit (so `devel/check-release` will pass on this build).
1. Download and test the release artifact
    - Download the build artifact from the [MSVC build action](https://github.com/DFHack/dfhack/actions?query=event%3Apush) for the tagged commit
    - Rename it to `dfhack-$RELEASE-Windows-64bit.zip`
    - Install to a local clean DF folder
    - Test world generation, embark, saving, loading, saving
    - Make sure DF quits from the main menu normally
    - Run `devel/check-release`
    - If something goes wrong, fix it, delete the tag both from [GitHub](https://github.com/DFHack/dfhack/tags) and locally (`git tag -d $RELEASE`), re-tag, and re-push
1. Push develop to master (`git push origin develop:master`)
    - This will start the documentation build process and update the published "stable" docs
1. Create and publish the GitHub release
    - Go to the GitHub [Releases](https://github.com/DFHack/dfhack/releases) page
    - Click "Draft a new release"
    - Choose the tag you just pushed
    - Give the release a title that matches the version (e.g. "DFHack 50.07-r1")
    - Add demo videos, announcements, highlight blurbs, etc. to the description (copy the formatting from earlier releases)
    - Run `python docs/gen_changelog.py -a` in your local dfhack clone, copy the text from `docs/changelogs/$RELEASE-github.txt`, and paste it in to the bottom of the release description
    - Upload the renamed build artifact you downloaded to attach it to the release
    - Click on "Publish"
1. Run the [Deploy to Steam](https://github.com/DFHack/dfhack/actions/workflows/steam.yml) GitHub action With the tagged commit hash, the full version string (e.g. "50.07-r2"), and the "beta" release channel.
1. Post release notes on Steam
    - Go to the [announcement creation page](https://steamcommunity.com/games/2346660/partnerevents/create)
    - Select "A game update"
    - Select "Regular update"
    - Set the release version as the "Event title" (e.g. "DFHack 50.07-r2")
    - Click "Link to build" and select the beta branch (be sure the build has been deployed to the beta branch already)
        - the release notes will travel with the build when we promote it to the default branch
    - Add patch notes to the "Event description" field
    - Add demo videos to the "Artwork" field
1. Go to the [Steam builds page](https://partner.steamgames.com/apps/builds/2346660) and promote the build to the "default" branch
    - For the build that you just pushed to "beta", click the "-- Select an app branch --" drop-down and select "default"
    - Click on "Preview Change"
    - Commit the change
1. Send out release announcements
    - Announce new version in r/dwarffortress ([example](https://www.reddit.com/r/dwarffortress/comments/127x7pr/dfhack_5007beta2_released/))
    - Announce new version in forum thread ([example](http://www.bay12forums.com/smf/index.php?topic=164123.msg8461792#msg8461792))
    - Update latest version text and link in [first post](http://www.bay12forums.com/smf/index.php?topic=164123.msg7453045#msg7453045) (if you are not Lethosor, ping Lethosor for this)
    - Announce in [#announcements](https://discord.com/channels/793331351645323264/807444616731295755) on DFHack Discord
    - Announce in [#mod-releases](https://discord.com/channels/329272032778780672/1066180550114680853) on Kitfox Discord
    - Change the name of the release thread on Kitfox Discord to match the release version (if you are not Myk, ping Myk for this)
1. Monitor all announcement channels for feedback and respond to questions/complaints
1. Create a project on GitHub in the DFHack org for the next release
    - Copy the previous project (3 dot menu, "Copy project"), set DFHack as the owner
    - In the new project, select settings and set the visibility to Public
    - Move any remaining To Do or In Progress items from last release project to next release project
    - Close project for last release