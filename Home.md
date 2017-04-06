The Messaging Groups API (MGAPI) is hosted on Heroku.

## Deployments

We use [gitflow](http://nvie.com/posts/a-successful-git-branching-model/#creating-a-release-branch) to maintain a `develop` branch and a `master` branch, like we do on [Gambit](https://github.com/DoSomething/gambit/wiki/Development#branching).

**All deployments are done from `master`** -- making it easy to see current code on production. We manually deploy the `master` branch via Heroku.
