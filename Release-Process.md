# With access to TeamCity automated builds
1. Make sure version is correct in package.json
2. Make sure documentation is updated to reflect "What's new"
3. Execute "Deploy to Production" build in TeamCity (after the build/test/package) build has completed
4. In JIRA, "Release" the version with today's date.
5. Tag the code in GitHub with "vX.X.X". Push the tag to GitHub
7. In GitHub, create a new release for the tag.
   1. Download the ZIP file last produced by TeamCity's "build/test/package" build.
   2. Attach the ZIP to the release in GitHub.
   3. Go to JIRA, select the "Release" and click "Release Notes". Copy/paste the release notes HTML to the GitHub release notes.
   4. Save the release in GitHub.