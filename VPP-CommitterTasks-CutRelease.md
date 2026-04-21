## Contents

* [1 Instructions for vpp release manager](#instructions-for-vpp-release-manager)
* [2 Prerequisites](#prerequisites)
* [3 Recipe to Generate the Release](#recipe-to-generate-the-release)
* [4 helpdesk template](#helpdesk-template)
* [5 Post Release Tasks](#post-release-tasks)

## Instructions for vpp release manager

It is strongly recommended you do the prerequisites the week prior to the FR Milestone and start the release process a day or two prior to release.

## Prerequisites

1. Update Wiki - Edit the following wiki pages and add/revise references for new release

   [[VPP main page|Home]]

   [[Installing VPP binaries from packages|VPP-Installing_VPP_binaries_from_packages]]

2. Review docs.fd.io

   a. On the release throttle branch (e.g. stable/1801), add release specific links to .../vpp/doxygen/test\_framework\_doc.md
   b. **pre-22.02** From workspace root, build doxygen output

    ```
        make bootstrap-doxygen doxygen
    ```
   b. **post-22.02** From workspace root, build docs

    ```
        make docs
    ```
   c. Check documentation output by opening the document index file in a browser:

    file:///<path to workspace root>/build-root/docs/html/index.html
   d. Clean up any formatting issues found.
   e. Submit patch.
   f. After patch is merged, cherry-pick it to master.

3. Update .../vpp/extras/scripts/list\_api\_changes.py with current release rc0 tag (if necessary)

4. Update release notes

   a. Edit .../vpp/RELEASE.md and add section for the current release
   b. Add number of commits by running the following command on the throttle branch (e.g. 18.01 <release rc0 tag> == v18.01-rc0)

    ```
        git rev-list <release rc0 tag>..HEAD | wc -l
    ```
   c. Add Features section from the Release Plan & git log (Hint: gitk is your friend, jira not so much)
   d. [[Add list of API changes generated using VPP|VPP-CommitterTasks-Compare_API_Changes]]
   e. Add list of patches that changed api files by running the updated list\_api\_changes.py script

5. Submit release notes patch (e.g. "18.01 Release Notes")

6. Send email to email asking for feedback on the release notes patch.

7. Merge release notes patch (which should be the patch where the release label is created).

8. Verify that all merge jobs (including docs) have completed successfully.

9. Cherry-pick release notes patch to master.

10. Review patches to the previous stable/XXXX release branch to ensure that all bug fixes in the previous release
are contained in the new release.

## Recipe to Generate the Release

WARNING: If you push the release tag before the merge jobs have completed from the release note patch, then the merge jobs will fail when you do the "remerge" step below because nexus does not allow overwriting artifacts that already exist. If this does happen, then you need to open a [helpdesk ticket](https://support.linuxfoundation.org) asking for all of the nexus release artifacts to be purged. You can also encounter this issue if the "remerge" jobs fail (keep your fingers crossed ;)

1. Send an email reminder to the VPP Committers to NOT MERGE ANY PATCHES onto the stable branch until after the completion of the release has been announced on email.

2. Lay tag for “v18.01” on patch that is “last patch in series" (see  [[Pushing and Testing a Tag|VPP-Pushing_and_Testing_a_Tag]] but note **NO -rc<#>** suffix!!!)

2a. IMPORTANT: verify in <https://git.fd.io/vpp/> that the tag has been propagated and is visible. It sometimes takes a while. If the correct tag is not there at the time of the merge job start, the artifact labelling will be wrong.

3. “remerge” patch on that commit - so it creates various artifacts.

   * Do remerge as per this [picture](https://www.dropbox.com/s/3xs09a9lnliv1za/Screenshot 2016-09-07 09.25.56.png?dl=0)

4. Once remerge jobs have successfully completed open case with LF staff to move artifacts to release repo

   * Open a [helpdesk ticket](https://support.linuxfoundation.org) using the template below, substituting ${release number} with the release number (like 18.01) and ${release number without '.'} with the release number without '.' (like 1801).

5. Wait for LF infra staff to indicate they have completed the case

6. Test install behaviour on currently supported platforms (ie Centos7.2, Ubuntu Xenial) - use instructions for  [[here|VPP-Installing_VPP_binaries_from_packages]] to install 'release' packages and make sure you get a runnable version for ${release number} using release artifacts

   a. Review the packages on PackageCloud.io (change release number in the search bar as necessary):

    [VPP 19.04.1 Centos7 Release packages](https://packagecloud.io/app/fdio/release/search?q=19.04.1-release&filter=all&dist=el/7)

    [VPP 19.04.1 Ubuntu 16.04 (xenial) Release packages](https://packagecloud.io/app/fdio/release/search?q=19.04.1-release&filter=all&filter=all&dist=ubuntu/xenial)

    [VPP 19.04.1 Ubuntu 18.04 (bionic) X86\_64 Release packages](https://packagecloud.io/app/fdio/release/search?q=19.04.1-release_amd&filter=all&filter=all&dist=ubuntu/bionic)

    [VPP 19.04.1 Ubuntu 18.04 (bionic) ARM64 Release packages](https://packagecloud.io/app/fdio/release/search?q=19.04.1-release_arm&filter=all&filter=all&dist=ubuntu/bionic)

    [VPP External Dependencies packages](https://packagecloud.io/app/fdio/release/search?q=vpp-ext-dep&filter=all&filter=all&dist=)

   b. Install binary packages and verify VPP starts on supported VMs without any prior VPP installed

7. Release the version in Jira

VPP committers should have admin access to Jira. From <https://jira.fd.io/plugins/servlet/project-config/VPP/summary> navigate to *Releases* (Or *Versions*, same thing) and under *Actions* for the release, select *Release*.

Tell Jira to move all still-open issues into the next release and set the release date appropriately.

8. Declare Victory!

* Email vpp-dev and csit-dev to announce the availability of the release artifacts on nexus.fd.io.

## helpdesk template

```
Subject: Please publish VPP ${release number} Release Artifacts

Dear [email protected],

The VPP artifacts for release ${release number} are now available on packagecloud.io and are ready to be copied into the release directories.

Please let me know when they have been published so I can test the VPP ${release number} packages from packagecloud.io/fdio/release.

Thanks,
<Your Friendly VPP Release Manager>
```

## Post Release Tasks

1. Rebuild the docs

```
make docs-venv docs
```

2. Submit the patch containing the updated docs about release version file .../docs/about.rst

   * For example, [VPP 19.04.3 docs build info](https://gerrit.fd.io/r/c/vpp/+/23047)

3. Create the tag for the next maintenance release “v19.04.4-rc0” on the patch (see  [[Pushing and Testing a Tag|VPP-Pushing_and_Testing_a_Tag]]).
This tag is required to ensure that the latest artifacts pushed to packagecloud.io/1904 get retrieved when pulling from the repo using apt or yum.

4. Merge the patch [Verified +1, Code Review +2]
