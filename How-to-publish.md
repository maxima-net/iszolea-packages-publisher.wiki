1. Commit required changes in a package repo (**do not update** version in files manually. This is our job);
![](https://github.com/maxima-net/iszolea-packages-publisher/blob/master/media/how-to-publish/repo-before-pulishing.png)
***

2. Open the iszolea packages publisher app;
3. Select the package you want to publish;
4. Select new version;
5. Click the 'Publish, please' button;
![](https://github.com/maxima-net/iszolea-packages-publisher/blob/master/media/how-to-publish/app-before-publishing.png)
***

6. The app will perform the following steps:
7. The files project files (csproj for NuGet or package.json for npm packages) will be updated with a new version;
8. The package will be built and pushed to the NuGet or npm repository;
9. The new commit in git repository will be created with these changes and with a version tag; Then you can push this commit to a remote branch;
![](https://github.com/maxima-net/iszolea-packages-publisher/blob/master/media/how-to-publish/repo-after-publishing.png)
***

10. This view will be displayed after publishing where you will be able to close it or to reject (cancel) operations 7-9; 
![](https://github.com/maxima-net/iszolea-packages-publisher/blob/master/media/how-to-publish/app-after-pulishing.png)