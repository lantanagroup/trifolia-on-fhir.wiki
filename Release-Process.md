# With access to Lantana's DEVOPS and JIRA

1. Generate help documentation from HND (HelpNDoc) file and update the code. Make sure the HND file's options have the correct version.
2. Merge the changes from "development" into "master" branch
3. Tag the master branch's merge with "vX.Y.Z" for version number. Push all commits/tags to GitHub. This tag will cause DEVOPS to automatically build the git tag and tag the docker image with the same git tag.
4. Edit the release in GitHub
   1. Copy the release notes from JIRA
   2. Compile everything using --prod flag `ng build server --prod` and `ng build client --prod` and `ng build tools --prod` (the dist directory now has everything compiled)
   3. Delete any local configs from the dist/apps/server/config directory
   4. ZIP everything up in the dist directory
   5. Upload the ZIP to the GitHub release
   6. Publish the release in GitHub
4. In JIRA:
   1. Create a new version (if one hasn't been created already) for the next release.
   3. Release the version. Don't forget to set the date of the release.
5. In DEVOPS, select the "Releases" pipeline, and create a new "Release to PROD", specifying the tag in GitHub to release (ex: "v1.8.0").

# Without access to TeamCity automated builds

1. Make sure version is correct in package.json
2. Make sure documentation is updated to reflect "What's new"
3. Build and package the app from source code
   1. Run `npm install`
   2. Run `ng build --prod`
   3. Run `./node_modules/.bin/gulp --gulpfile gulpfile-package.js`
   4. ZIP up everything in the "dist" directory as "dist.zip"
   5. Manually deploy the distribution zip to the public server.
4. In JIRA, "Release" the version with today's date.
5. Tag the code in GitHub with "vX.X.X". Push the tag to GitHub
7. In GitHub, create a new release for the tag.
   1. Download the ZIP file last produced by TeamCity's "build/test/package" build.
   2. Attach the ZIP to the release in GitHub.
   3. Go to JIRA, select the "Release" and click "Release Notes". Copy/paste the release notes HTML to the GitHub release notes.
   4. Save the release in GitHub.