## libwacom ##
This section describes how to do a new [[libwacom]] release.  

0. Update <code>NEWS</code> with an outline of changes since the last version
0. Change LIBWACOM_LT_VERSION according to the directions in configure.ac
0. Change configure.ac to reflect the new version number and commit: '''git commit -sm "libwacom VERSION" configure.ac NEWS''' You ''must not'' have uncommitted changes when releasing a new version.
0. Run '''autoreconf -iv''' or '''autogen.sh''', build and install the library. Verify that ''' pkg-config --modversion libwacom''' shows the new version
0. Run '''make distcheck'''. Verify the name of the tarball (libwacom-VERSION.tar.bz2).
0. Tag the module: '''git tag -m "libwacom VERSION" -s libwacom-VERSION
0. Push to the remote: '''git push origin master''' and for the tag '''git push origin libwacom-VERSION'''
0. Scp the tarball to sourceforge. [[DealingWithSourceforge|Create a shell]] and then run '''scp libwacom-VERSION.tar.bz2 USER@shell.sourceforge.net:/home/frs/project/linuxwacom/libwacom'''
0. Generate the git shortlog with '''git log --no-merges libwacom-0.4..libwacom-0.5 | git shortlog''', then add the NEWS section you added above.
0. '''Sign off the email''' and send it to the [[Mailing lists | linuxwacom-announce list]]
0. Close all Sourceforge and Github bugs that were fixed in this release by setting the status to "closed-fixed" and posting the following message: "Fix available in libwacom <version>"

Note that it may take a while until the uploaded tarballs are available through the download links.