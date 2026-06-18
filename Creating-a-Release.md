To create a new release of `smartmeter-datacollector` and / or `smartmeter-datacollector-configurator` a few manual steps have to be performed.

## Release commit and tag

1. Make sure you are on the `master` branch in the Git repository
2. Make sure that the software works and is ready for a new release
    1. Make sure all unit tests pass using `poetry run poe test`
    2. Make sure the following commands pass:
        * `poetry run poe format_check`
        * `poetry run poe isort_check`
        * `poetry run poe lint_check`
        * `poetry run poe license` (only for `smartmeter-datacollector`)
3. Bump the version in `smartmeter-datacollector|smartmeter-datacollector-configurator/pyproject.toml`. Make sure to follow [Semantic Versioning](https://semver.org).
4. Manually update `debian_tmpl/changelog` with an additional changelog entry. See also [debian/changelog](https://www.debian.org/doc/debian-policy/ch-source.html#s-dpkgchangelog) for more details.
5. Commit the changes using: `git commit -m "release vX.Y.Z"`
6. Create a new tag in the git repository using `git tag vX.Y.Z`
7. Push the release commit and the new tag to the Git repository's remote using `git push --tags origin master`

## Release on GitHub

Once the release commit and tag have been pushed to GitHub the GitHub Action workflows specified in the repository will be executed. Some of these workflows contain special handling for new Git tags which will result in a new draft release being automatically generated. Once all GitHub Action workflows passed go to the release overview and modify the new draft release. All you have to do is fill in the description of the release (usually a summary of new features, improvements and bugfixes) and publish the release. The GitHub Action workflows have already taken care of attaching all necessary (binary) packages to the release. In total the release should contain the following attachments:

* Debian package for `amd64`
* Debian package for `arm64`
* Python source package (`.tar.gz`)
* Python wheel package (`.whl`)

### Demo (Raspberry Pi image)

To also provide a new Raspberry Pi image for the `smartmeter-datacollector` demo follow these instructions:
1. Make sure you are on the `smartmeter-datacollector-demo` branch of the [smartmeter-datacollector-pi-gen](https://github.com/scs/smartmeter-datacollector-pi-gen) Git repository.
2. Update the version of `smartmeter-datacollector_*_armhf.deb` and / or `smartmeter-datacollector-configurator_*_arm64.deb` in `stage2/99-install-smartmeter-demo/00-run.sh` to match the new release(s). **Beware** that the version appears twice in the GitHub URL to the release artifact(s).
3. Stage the changes to `stage2/99-install-smartmeter-demo/00-run.sh` with `git` and commit them using `git commit -m "bump <smartmeter-datacollector|smartmeter-datacollector-configurator> to vX.Y.Z"`
4. Push the release commit to the Git repository's remote using `git push --tags origin smartmeter-datacollector-demo`
5. Now you need to wait for the GitHub Action workflow of [smartmeter-datacollector-pi-gen](https://github.com/scs/smartmeter-datacollector-pi-gen) to finish to get the updated Raspberry Pi image as a build artifact. 
6. Once its ready download the artifact (as a `.zip`) and extract it to get the actual `.zip` archive containing the Raspberry Pi image (`.img`).
7. Rename this `.zip` File to `smartmeter-datacollector-demo_<VERSION>_rpi_image-lite.zip`.
8. Manually edit the previously created release in the `smartmeter-datacollector` repository and attach the extracted `.zip` archive containing the Raspberry Pi image (`.img`) to the release.
