## Installation

To install latest ddtrace version: 

```
pip install --find-links=https://s3.amazonaws.com/pypi.datadoghq.com/trace/index.html ddtrace
``` 

Or, inside a `requirements.txt` file:

```
# Whatever my other dependencies are
mock==1.0.1
# ddtrace dependency with special wheelhouse
--find-links=https://s3.amazonaws.com/pypi.datadoghq.com/trace/index.html
ddtrace
```

`pip install -r requirements.txt`.

## Documentation

- [Public documentation](http://pypi.datadoghq.com/trace/docs/)
- [Dev documentation](http://pypi.datadoghq.com/trace-dev/docs/)

## Release process

We use CircleCI to manage our versions and deploy wheels automatically.
The built wheels are pushed to our S3 repo. These are usable as wheelhouses thanks to `mkwheelhouse`. As a result, a single URL has to be added to the pip config/CLI to find `ddtrace`.

Here is the organisation.


### "Dev" versions

Any push to `master` or `develop` trigger a build, then a deploy if it succeed.
The version of such a wheel is `__version__+$BRANCH$BUILD_NUM`. For example: `0.2.0+master123` or `0.2.1+develop142`.
These are the packages we will use in dogweb. The idea would be to use `develop` as a way to tests branches on `staging`, not yet ready to be merged to `master`.
dogweb `prod` would use `master` versions of `ddtrace`.

For both staging and dogweb, we will need to manually update the dogweb's `setup.py` to upgrade `ddtrace`. Since ddtrace versions used by staging and prod might evolve independently, I'd suggest to ship the version changes independently (different commit / branch), and to push the `develop` versions only to the `staging` branch.

To keep the repo "not-too-public" (`pypi.datadoghq.com` is a way too common name), put all these wheels in the dir `trace-dev`.

To install the wheel from the version I just pushed.

`pip install --find-links=https://s3.amazonaws.com/pypi.datadoghq.com/trace-dev/index.html ddtrace==0.2.0+develop93` 

### "Public" versions

A "public" version is a version that we will officially tag and "release" to our first used. It allows us to run versions on dogweb prod without pushing them to our users.

To release a new version:

- Checkout and update the `master` branch
- Bump the version number
    - `rake version:bugfix` for an incremental release (preferred)
    - `rake version:minor` for something else (talk to matt before you increase)
- Commit
- Push it (`git push ; git push --tags`)

CircleCI will automatically build and push it to a different directory `trace`. This way there is no risk for our "dev" packages to break our users.

To install it (example):

`pip install --find-links=https://s3.amazonaws.com/pypi.datadoghq.com/trace/index.html ddtrace==0.2.1` 


- Update the changelog:

https://github.com/DataDog/dd-trace-py/releases

