## Steps to deploy static react app to github pages.

1. Create a git repo the same as the project name and copy its URL.
2. Use the above URL and run the following command to attach github remote origin to your local project folder.
		git remote add origin https://github.com/singvis-dev/demo-react-app.git
3. Add github pages dependencies in your project
		yarn add gh-pages
4. Modify package.json file and below parameter before running the build
		"homepage": "https://singvis-dev@github.io/<project-repo-name>",
5. Add these two params under scripts section
		"predeploy": "yarn build",
		"deploy": "gh-pages -d build"
6. Run the build using:  yarn deploy ( yarn/npm both executes pre- script before running executing any script)
7. Once the build is completed, push everything to git remote origin
		 * git add -A
* 		 git commit -m "meaningful commit message"
*  		 git push origin master
8. Refresh the git hub repo in the web browser, go to settings and make sure the selected branch is gh-pages instead of master.
9. Go to the homepage link to verify your deployment.
