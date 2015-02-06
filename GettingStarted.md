This page will provide all necessary steps to get started with development. For now all steps are oriented for PC.

TODO:

  Add an option for using Aptana rather than command line for everything.

  Add sources used to create steps so it is easier to deconstruct when errors happen.

  Add further steps, or own page, on how to add new files to src.

  Buy more giant paper.

Steps:

1) Install [GitHub for windows](https://windows.github.com/).

2) Open GitHub (the application) and sign in.

3) Fork the gh-pages (main) repository.

4) Publish this fork.

5) Open Git Bash.

6) Navigate to the repository.

   - %USERPROFILE%\Documents\GitHub\AboveTheIronCurtain

7) Install [Node.js](http://nodejs.org/).

8) In Git Bash, run the npm script which will run automatic building and local server hosting.

  - npm start

9) In your browser of choice (chrome, firefox, etc.) go to http://localhost9000 to test that the local server is running.

10) Open files from the src folder in your IDE of choice and edit them. Save changes and refresh your browser to test them.

11) When ready to make a commit, open GitHub, create your commit, synch changes.

12) When ready to merge your changes to the gh-pages branch, open the branch, synch changes, and merge branches so that the resultant is gh-pages.

13) Go to [here](http://press-x-to-pay-respects.github.io/AboveTheIronCurtain/dist/) to see your changes live!