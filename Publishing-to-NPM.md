Its simple to automatically publish an update to windows-ip-config through git + github. 

First, edit the version number in package.json appropriately. For this example pretend that the version we're putting in the package.json is 1.1.1
When it comes time to bump the version, create the tag in your local repository by doing:

```
git tag v1.1.1
```

Where v1.1.1 is the version that is being created.

Then push this tag to github
```
git push origin v1.1.1.
```

Finally, access the releases on the master branch and select the "Tabs" window. Select the v1.1.1.1 tag and select "Create a release".
Add any important release notes to this page and save the release.

Once the release saves, github, using github actions, will automatically attempt to publish to NPM.