This page attempts to document the current release process of Ganeti

# Prepare a Pull Request with release information

## Major Release

TBD

## Minor Release

TBD

## Patch Release

All changes should be carried out on the existing `stable-X.Y` branch. First, list all commits since the last release. This example assumes that `3.0.1` was the last release off the `stable-3.0` branch:
```shell
git log --oneline v3.0.1..origin/stable-3.0
```

Create a section in the NEWS file for the new release, e.g.
```
Version 3.0.2
-------------

*(Released Mon, 28 Feb 2022)*

Changes since 3.0.1
~~~~~~~~~~~~~~~~~~~

This release contains the following bug- and compatibility fixes:

 - KVM: fix NIC hotplugging with ``vhost_net=True`` (#1651),
   ``use_chroot=True`` (#1644) and ``use_guest_agent=True`` (#1620).
 - KVM: fix asynchronous events breaking QMP handshakes (#1649)
 - KVM: handle ``disk_cache`` consistently between boot and hotplugging
   (#1645)

[...]
```

Remember, the headline needs to be preceded by two blank lines. The listed bugfixes should reference their respective Github issues (or PRs, if no issue exists).

You also need to update the patch level in `configure.ac` (`gnt_version_revision` macro).

You can test your changes locally:
```shell
LC_ALL=C make check-local
```

# Prepare / Test the release locally

Create a tag locally on the branch containing the changes from the previous steps, e.g.
```shell
git tag v3.0.2
```

Run the release script:
```shell
URL=$(pwd) LC_ALL=C ./devel/release v3.0.2
```

If all tests pass, you should see this line:
```
 The archive is at /tmp/gntrelease.mUbkTOnOLg/dist/ganeti-3.0.2.tar.gz
```

Please quickly verify if the contents of the .tar.gz look correctly:
```shell
tar tvf /tmp/gntrelease.mUbkTOnOLg/dist/ganeti-3.0.2.tar.gz
```

If everything checks out, proceed to the next step.

# Prepare the actual release

If the Pull Request has been merged to the `stable-X.Y` branch, you can create the signed tag. Please make sure you delete any tags created locally for testing before pushing, e.g.:

```shell
git tag -d v3.0.2
git tag -s v3.0.2  || git tag -u <keyid> v3.0.2    # -u might be required if GnuPG chooses the wrong key
git push --tags
```

Now navigate to the [New Releases Page](https://github.com/ganeti/ganeti/releases/new), select the correct tag/branch and create the release draft. Upload the release tar.gz you have created locally in the previous step.

Once everything looks fine, you can publish the release draft. Congratulations on your successful Ganeti release!

# Notify people

Send out a note to the Mailinglist about the new release.