Welcome to the SotonPrototypesUpdateSite wiki!

- This will build the update site containing the latest version of the features on the *main* branch of the declared repositories on the eventB-Soton Group.

- For each repository, the script will do the following.
  + Clone the latest snapshot of the repository
  + Replace the pom.xml with the pom.xml.latest (The difference is that the latest will use the latest update site rather than the releases update site).
  + Build the repository using maven

- Build the latest update site using maven.