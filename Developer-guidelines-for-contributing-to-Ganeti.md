# Developer guidelines for contributing to Ganeti

This page details the rules that need to be followed when contributing code or
documentation to the Ganeti project.

# Contributor License Agreement (CLA)

When Google released the Ganeti project to the Ganeti community, we decided to drop the requirement of a signed CLA. This section is merely a reminder  that a CLA _used_ to be in place.

# Code

Since migrating the source code repository to [Git](http://git-scm.com/) (see
SourceCode for details), only a limited number of people have commit access.
Please send your pull requests to the [github repository](https://github.com/ganeti/ganeti) to have them reviewed.

## Github repositories

You can find all Ganeti related repositories at http://github.com/ganeti.

You can find a tutorial on creating pull requests [here](https://help.github.com/articles/using-pull-requests/#before-you-begin).

## Source tree organization

Development of new features for the next major or minor version goes on in the
`master` branch. Bug fixes and small changes in earlier versions are done on the `stable-x.y` branch, and gradually merged all the way into master.

Please read the README or INSTALL files on how to build from source code.
ReleaseProcess describes how to build new releases.

Also, [please follow our code style guides](http://docs.ganeti.org/ganeti/master/html/dev-codestyle.html).

## Preparing patches for submission

### Checking patches

If you have more than a trivial fix it's better to make sure that the static checks are fine before sending the patches. This can be done by running the command:

```
make commit-check
```

For this, you need to have `pylint` and `hlint` installed.
The output of these tools can change significantly from one version to the other, and some errors might happen to be signalled only by some versions, so we had to standardize on a specific version as the official one Ganeti has to be validated against. You can find the version number (for Ganeti's current master branch) at: http://docs.ganeti.org/ganeti/master/html/devnotes.html

### Commit messages

Commit messages should be informative and well-worded. Example:

```
Short summary line (60 characters long at most, no period at end)

Detailed explanation if necessary, wrapped at ~72 chars/line. Can also be in multiple paragraphs.
If the commit modified more than four lines of code, the explanation is required and must contain at least 20 characters.
 * Use itemized list if several things were done in the same patch
 * But consider doing them in different patches
```
## Constants

If you are contributing code that depends on (global) constants or
that depends on values which other people might find interesting to
configure easily then it is important to make these constants
available globally.  Since Ganeti 2.10, the proper way of adding
constants to Ganeti is to add them in Haskell, even if these constants
will only be used in Python.

The reason for this is that, at compile time, Ganeti will typecheck
the constants and it will convert them to Python, just like, before
Ganeti 2.10, Python constants were converted to Haskell.  You can find
the Haskell to Python generated constants in `lib/_constants.py`._

Then, if the constants you have added are used in Python, and not just
in Haskell, you should add an entry in 'lib/constants.py' to re-export the
desired constants to the Python codebase.  You can follow the other
entries in 'lib/constants.py' as a guideline.


# Useful git repository config snippet

This snippet might be useful when working with the Ganeti git repo and
shall be added to `.git/config` of the cloned repository.

```
[branch]
  autosetuprebase = always
[sendemail]
  chainreplyto = false
  to = ganeti-devel@googlegroups.com
  thread = false
  confirm = compose
  suppressfrom = true
[format]
  signoff = true
  thread = shallow
```

For further details what each of this options does have a look at `git help
config`.

# Testing / Debugging Ganeti

To run a single python test, run it as:

```sh
PYTHONPATH=`pwd` python test/py/ganeti.utils.process_unittest.py TestRunCmd.testTimeoutOutputAfterTerm
```

To get logging output, set the `LOGTOSTDERR` environment variable. For example:

```sh
LOGTOSTDERR=1 PYTHONPATH=`pwd` python test/py/ganeti.utils.process_unittest.py TestRunCmd.testTimeoutOutputAfterTerm
```