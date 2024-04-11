1. Update the worker version if necessary, based on [semver rules](https://semver.org/). Run the following command: `npm run updateVersion -- --version <insert version>`. Create a PR with those changes and merge before proceeding.
2. Run the [release pipeline](https://azfunc.visualstudio.com/Azure%20Functions/_build?definitionId=10&_a=summary) with "IsPrerelease" unchecked and the "UploadPackageToPreReleaseFeed" variable set to "True"
3. 
4. Submit a PR to the host repo updating the NodeJsWorker package reference. Example PR [here](https://github.com/Azure/azure-functions-host/pull/9630)
5. Publish a [GitHub release](https://github.com/Azure/azure-functions-nodejs-worker/releases) with the following note:

    > NOTE: This version of the worker was included with &lt;insert version&gt; of the host which has not finished rolling out in Azure yet.

5. Update the worker version using the command `npm run updateVersion -- --version <insert version>` so that [end-to-end tests](https://azfunc.visualstudio.com/Azure%20Functions/_build?definitionId=247) continue to run against nightly prerelease builds. Otherwise the tests would be stuck using the package you just released. For example, if you just released "1.0.0", you should bump to "1.0.1" because "1.0.1-alpha.whatever" is greater than "1.0.0" which is greater than "1.0.0-alpha.whatever". We always bump the patch version in this step, even if the next release ends up being a minor or major release.
6. Monitor the host rollout and update the GitHub release with the following note once it has finished:

    > NOTE: This version of the worker was included with &lt;insert version&gt; of the host which finished rolling out in &lt;insert month and year&gt;.
