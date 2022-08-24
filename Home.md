Welcome to the SotonPrototypesUpdateSite wiki!

- This will build the update site containing the latest version of the features on the *main* branch of the declared repositories on the eventB-Soton Group.

- For each repository, the script will do the following.
  + Clone the latest snapshot of the repository
  + Build the snapshot repository using maven

- Build the latest update site using maven.



 Public Lastest: A - 1.0.0
                 B <- A 1.0.0 

 Latest A - 2.0.0
        B <- A 2.0.0

 Build latest A first then build latest B