1. Commit all changes in a package (do not update version manually in files);

2. Open the iszolea packages publisher app;
2.1 Select the package you want to publish;
2.2 Select new version;
2.3 Click the 'Publish, please' button;

3. The app will perform the following steps:
3.1 The files project files (csproj for NuGet or package.json for npm packages) will be updated with a new version;
3.2 The new commit in git repository will be created with changes (see 3.1) and with a version tag;
3.3 The package will be built and pushed to the NuGet or npm repository;