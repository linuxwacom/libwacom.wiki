## libwacom ##
This section describes how to do a new libwacom release.  

0. Update <code>NEWS</code> with an outline of changes since the last version
0. Change LIBWACOM_LT_VERSION according to the directions in configure.ac
0. Change configure.ac to reflect the new version number and commit: <code>git commit -sm "libwacom VERSION" configure.ac NEWS </code>. You ''must not'' have uncommitted changes when releasing a new version.
0. Run <code> autoreconf -iv </code> or <code> autogen.sh </code>, build and install the library. Verify that <code> pkg-config --modversion libwacom</code> shows the new version
0. Run <code> make distcheck </code>. Verify the name of the tarball (libwacom-VERSION.tar.bz2).
0. Tag the module: <code>git tag -m "libwacom VERSION" -s libwacom-VERSION </code>
0. Push to the remote: <code>git push origin master</code> and for the tag <code>git push origin libwacom-VERSION</code>
0. Scp the tarball to sourceforge. [[DealingWithSourceforge|Create a shell]] and then run <code>scp libwacom-VERSION.tar.bz2 USER@shell.sourceforge.net:/home/frs/project/linuxwacom/libwacom</code>
0. Generate the git shortlog with <code>git log --no-merges libwacom-0.4..libwacom-0.5 | git shortlog</code>, then add the NEWS section you added above.
0. **Sign off the email** and send it to the [mailing lists](https://github.com/linuxwacom/input-wacom/wiki/Mailing-lists-and-Support)
0. Close all Sourceforge and Github bugs that were fixed in this release by setting the status to "closed-fixed" and posting the following message: "Fix available in libwacom <version>"

Note that it may take a while until the uploaded tarballs are available through the download links.