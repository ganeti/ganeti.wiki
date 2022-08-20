# Git Preparations

Fork the upstream Repository into your own account: https://github.com/ganeti/ganeti

Clone the upstream repository locally:
```shell
git clone git@github.com:ganeti/ganeti
```

Change to the ganeti directory and add your fork as a second remote:
```shell
cd ganeti
git remote add <yourname> git@github.com:<yourname>/ganeti
```

# Docker Preparations

Clone the `ci-images` repository:
```shell
git clone git@github.com:ganeti/ci-images
```

This repository contains multiple Dockerfiles, you need to choose what you want to build/test against (e.g. `Dockerfile.bullseye`).

Build a local testing image:

```shell
docker build -f Dockerfile.bullseye -t ganeti-bullseye .
```

# Development Cycle

1. Move yourself to the current master
```shell
git checkout master
git pull origin master
# if you run into problems, you can also force-reset:
git reset --hard origin/master
```
2. Create a working branch
```shell
git checkout -b my_simple_fix
```
3. Make changes using your favorite IDE
4. Test locally in docker
```shell
docker run -v /path/to/your/local/ganeti/git/directory:/usr/src/ganeti -ti ganeti-bullseye /bin/bash

cd /usr/src/ganeti
./autogen.sh
./configure
make py-tests   # or whatever you would like to do/test
```
5. Repeat steps 3 & 4 until satisfied
6. Commit and push to your fork (don't forget to sign!)
```shell
git add [...]
git commit -s
git push <yourname> my_simple_fix
```
7. Navigate to https://github.com/ganeti/ganeti/pulls - Github should show an overlay prompting you to open a PR for the branch you just have pushed

# Change Open Pull Requests

If your are requested to change your PR, please do not add more commits (unless you are adding an entirely separate change). Instead, you can change whatever is needed on your local branch and add that to your existing commit:
```shell
<carry out changes>
git add [...]
git commit --amend
git push --force <yourname> my_simple_fix
```

Your PR will automatically show your force-push and re-run all tests. If you add more commits (instead of altering an existing commit), you **do not** need to force-push.