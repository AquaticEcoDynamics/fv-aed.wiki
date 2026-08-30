First clone the fv-aed repo:

```
git clone --recurse-submodules https://github.com/AquaticEcoDynamics/fv-aed.git
```
Then enter the fv-aed directory, update and push:
```
cd fv-aed
git submodule update --remote
git add .
git commit -m 'updating submodule X and X'
git push
```
Note that this will require appropriate authentication for the push to be successful.

> [!IMPORTANT]
> Updating the sub-modules moves them to the latest commit on their tracking branch, which may not
> be a released state. The sub-module commits recorded on `main` are pinned deliberately so that the
> repository builds a known version of the plugin — only update them if you intend to change which
> version this repository builds.
