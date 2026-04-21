## Contents

* [1 VPP RC1 pre-Milestone Tasklist](#vpp-rc1-pre-milestone-tasklist)
* [2 Jira versions](#jira-versions)
* [3 Pulling a VPP Throttle Branch](#pulling-a-vpp-throttle-branch)
* [4 Marking the auto-generated release notes for later use](#marking-the-auto-generated-release-notes-for-later-use)
* [5 Historical Recipes](#historical-recipes)

## VPP RC1 pre-Milestone Tasklist

1. At least a week prior to the RC1 date, email a reminder to email about VPP RC1 Milestone. See [an example email](https://lists.fd.io/g/vpp-dev/message/7780) or [another example email](https://lists.fd.io/g/vpp-dev/topic/rc1_branch_in_one_week/16305776).

2. To be done before RC1:

:   a. Follow-up that ci-management change below is merged
:   b. Verify that packagecloud.io repository fdio/YYMM (as corresponding to the branch stable/YYMM that is being created) exists and follow up with Ed Warnicke to ensure it is created and has "lf-fdio" added as a collaborator.
:   c. Prepare "first commit of rc0 of next release" commit on master branch so it is ready for merge + tagging at the time of the RC1.

3. Resend reminder about (1) a day or two prior to the RC1 date.

## Jira versions

RC1 milestone involves a fair bit of watching the paint dry, so it is a good use of part of this time to create the next version in Jira. VPP committers should have admin access to Jira.

From <https://jira.fd.io/plugins/servlet/project-config/VPP/summary> navigate to *Releases* (or *Versions*, same thing) and fill in the empty boxes labelled *Version name* and *start date* (which should be the date that RC1 of the current release is created). Then select *Add*.

Additionally, if the previous version was not released (because the previous release manager forgot to), now is a good time to do so. Choose the *Release* action for the version and then move still-open issues to the current release. Set the release date for the previous release appropriately.

Finally, check that the dates for the current release are accurate; it is likely the release date is empty. By this point we should know the anticipated release date, so it is worth filling it in.

## Pulling a VPP Throttle Branch

**NOTE**: Steps 3 and 4 can be done any time prior to RC1 branch day. At the very least, discuss the requirements with the individuals ahead of time to set the correct expectations.

3. nexus - no longer needed.

4. Request Ed Warnicke create the package cloud repos. Send and email to Ed Warnicke (email and/or email) reminding him to create the package cloud repositories for the new release, and have lf-fdio as a collaborator.
Since 21.01RC1 the verify/merge jobs do not require the packages to be present in the deb repos.

5. **Jenkins**: (can be done and merged some days **before** the date of pulling the branch) - In the ci-management Git repo, edit `jjb/vpp/vpp.yaml`:

:   a. <https://git.fd.io/ci-management/tree/jjb/vpp/vpp.yaml#n49>

    :   add a new 'stream' for your new *YYMM*. Example for *stable/1801*:

```
- '1801':
            branch: 'stable/1801’'
            repo-stream-part: 'stable.1801'
```

:   b. <https://git.fd.io/ci-management/tree/jjb/vpp/vpp.yaml#n87>

    :   likewise add a new stream here. Exactly the same idea as the previous step.

:   c. **Example:** <https://gerrit.fd.io/r/9934/>

:   d. Similarly, edit `jjb/vpp/docs.yaml`

    :   add a new 'stream' for your new *YYMM*. Example for *stable/1904*:

```
- '1904':
            branch: 'stable/1904’'
            repo-stream-part: 'stable.1904'
```

:   e. **Example:** <https://gerrit.fd.io/r/#/c/18982/>

6. (since 22.02) On master branch, edit docs/aboutvpp/releasenotes/index.rst and remove the oldest version designator. Add this same version designator at the top of the docs/aboutvpp/releasenotes/past.rst file. This will be the commit that the next release -rc0 tag is placed on.

:   Examples:

    :   <https://gerrit.fd.io/r/c/vpp/+/34967>

6. (before 22.02) On master branch, edit vpp/RELEASE.md and add a placeholder for the next release and merge the patch on master and edit vpp/doxygen/test\_framework\_doc.md and add a new link to the next release's test framework documentation. This will be the commit that the next release -rc0 tag is placed on.

:   Examples:

    :   <https://gerrit.fd.io/r/#/c/18803/1/RELEASE.md>
    :   <https://gerrit.fd.io/r/#/c/19292/1/doxygen/test_framework_doc.md>

7. [Lay down a tag](https://wiki.fd.io/view/VPP/Pushing_and_Testing_a_Tag) for the next release RC0 (e.g. `1804-rc0`) on master, using the hash of the above commit as an explicit argument for tagging.

:   a. Verify that the tag shows up by looking for it at <https://git.fd.io/vpp/log/> - it usually takes a few minutes.
:   b. Remerge the last merged patch on master - you can see the "to be" version in the build logs for the merge jobs.
:   c. When the remerge of the last patch on master is complete, go look for package with the correct versions at packagecloud.io/fdio/master
:   d. Follow instructions on [[VPP/Installing\_VPP\_binaries\_from\_packages|VPP-Installing_VPP_binaries_from_packages]] and verify that packages with the new versions are installed on packagecloud.io

There may be existing patches from others waiting to be merged on master - then instead of a remerge of the patch from step (6), if that patch is being merged, it can be used for sanity check instead of patch from step (6).

8. Create a new branch *stable/YYMM* (example: *stable/1801*) in the Gerrit web UI and specify the hash of the commit JUST BEFORE the one you merged in step 6.

:   a. <https://gerrit.fd.io/r/#/admin/projects/vpp,branches>

9. On the new *stable/YYMM* branch (example: *stable/1801*) prepare a commit which updates the `.gitreview` to reflect the correct branch. (You will need a "git pull" in your local repo to see the ref for the newly created branch).

:   a. Examples:

    :   <https://gerrit.fd.io/r/c/vpp/+/34968>
    :   <https://gerrit.fd.io/r/#/c/1157/1/.gitreview>
    :   <https://gerrit.fd.io/r/#/c/9937/>

:   b. Merge patch onto the new stable branch

**NOTE**: Verify that this patch is in fact on the new stable branch, and not on master!

10. [Lay down a tag](https://wiki.fd.io/view/VPP/Pushing_and_Testing_a_Tag) (`v18.01-rc1`) on *stable/1801* at the point of the patch you just merged.

**NOTE:** If the verification steps in 11 & 12 don't happen by the end of the day, it is best to send an email re-opening master to commits.

11. Verify that the packagecloud.io repos have packages with the correct version and are working

:   a. Remerge the patch from step 9 after you push the tag (you can verify the to-be version of artifacts in the beginning of the VPP build log messages)

:   b. When the remerge from step 9 is complete, verify that the correct package versions have been uploaded onto the packagecloud.io/fdio/XXYY repository - if the job succeeded, the packages typically will be there. You can verify by visiting the packagecloud.io web interface and checking there.

:   c. Verify that the packages for the supported OSes are installable from the packagecloud.io/fdio/XXYY repo

:   d. Update the  [[Installing VPP Binaries from Packages|VPP-Installing_VPP_binaries_from_packages]] Wiki page with instructions for the new branch, and test that you can install packages from packagecloud.io

12. Send the all-clear message. [Example](https://lists.fd.io/g/vpp-dev/message/7811).

13. If the Jira steps from [VPP/CommitterTasks/ApiFreeze#Jira\_versions](VPP-CommitterTasks-ApiFreeze#jira-versions) didn't happen yet, do them now.

Amend as necessary with any caveats; for example the 1804 RC1 milestone opened master and stable on different days while minor issues were resolved.

## Marking the auto-generated release notes for later use

To facilitate the automated creation of the release notes, put a vXX.YY-rc1 tag onto <https://github.com/vpp-dev/vpp-release-notes> and push it there. This will allow to easily find the correct version of the release notes, as after the VPP -rc0 tag for the new release is pushed, they will be overwritten the next day!

## Historical Recipes

[Steps for cutting Master to XXYY-rc0](https://docs.google.com/document/d/1PKFUx1cRzEETOPO65PTrkXZf90ixiTpf3K9pkn2mPf8/edit?usp=sharing)

[VPP 16.09-RC0 cut punchlist](https://docs.google.com/spreadsheets/d/1hyiGLNEZwM1EW496foW7_SoNWtQQs1a2JFGybUZ97U4/edit?usp=sharing)
