## libwacom ##
This section describes how to do a new libwacom release.  

0. Update `NEWS` with an outline of changes since the last version
0. Change `LIBWACOM_LT_VERSION` according to the directions in configure.ac
0. Change `configure.ac` and `meson.build` to reflect the new version number and commit: <code>git commit -sm "libwacom VERSION" meson.build configure.ac NEWS </code>. You ''must not'' have uncommitted changes when releasing a new version.
0. Run <code> autoreconf -iv </code> or <code> autogen.sh </code>, build and install the library. Verify that <code> pkg-config --modversion libwacom</code> shows the new version
0. Run <code> make distcheck </code>. Verify the name of the tarball (libwacom-VERSION.tar.bz2).
0. Tag the module: <code>git tag -m "libwacom VERSION" -s libwacom-VERSION </code>
0. Push to the remote: <code>git push origin master</code> and for the tag <code>git push origin libwacom-VERSION</code>
0. Use the [release.sh script from xf86-input-wacom](https://github.com/linuxwacom/xf86-input-wacom/) to copy the tarball to github. <code> ./release.sh --github github_username:github_token . </code>. See the other release procedures at linuxwacom's github for more information about the github token.
  - To create a token with API and package write access, go [here](https://github.com/settings/tokens)
0. Add the NEWS section you added above to the release description on Github.
0. Close all Github bugs that were fixed in this release by setting the status to "closed-fixed" and posting the following message: "Fix available in libwacom <version>"

Note that it may take a while until the uploaded tarballs are available through the download links.
