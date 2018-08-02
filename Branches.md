# Information about git branches in the docs repo

* [3.0.x][] - 3.0 line of docs, published automatically to <http://rundeck.org/3.0.x-SNAPSHOT/>
* [3.0.0-maint][] - 3.0.0 published docs, published only when tagged to <http://rundeck.org/3.0.0>

# tagging

Pushing to 3.0.x branch, or pushing a version Tag, will cause docs to deploy, via the ci-deploy.sh script

* branch: `3.0.x` deploys automatically when pushed to
* version tag:
    * `v3.0.0` - "GA tag" - deploys to `3.0.0` docs dir, and `docs/` subdir
    * `v3.0.0-xyz` - "custom tag" (any tag not matched like below) - deploys to `3.0.0-xyz` docs dir on rundeck.org
    * `v3.0.0-maint123` - "maintenance tag" - deploys to `3.0.0` docs dir only
    * `v3.0.0-maint123-latest` - "latest maintenance tag" - deploys to `3.0.0` and `docs` dirs, similar to GA tag.

TODO: update ci-deploy.sh to deploy `3.0.0-maint` branch directly to `3.0.0` docs


[3.0.x]: https://github.com/rundeck/docs/tree/3.0.x
[3.0.0-maint]: https://github.com/rundeck/docs/tree/3.0.0-maint