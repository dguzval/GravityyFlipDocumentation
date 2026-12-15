# Publishing your Level to Gravity Flip

Now that you’ve finished designing, developing and testing your level. It’s time to publish it to Gravity Flip’s repository. Now you won’t automatically be able to publish it, the owners will have to review your design before letting you push it to development. However, the process for you should be straightforward.

This section will go over how you can set up your level for review by owners

1. Open the terminal, command prompt, or powershell on your desktop
2. Find the path to your local repository and type in the following command into the terminal:

   ```bash
   cd YOUR_LOCAL_PATH
   ```

3. In your repository, type in the following command in the terminal to check any changes stored on your computer. You should see files that are labeled as untracked files. These should be files that you’ve added within the project.

   ```bash
   git status
   ```

4. Type in the following command to name your branch

   ```bash
   git branch level_24
   ```

   > **Note:** You can name the branch whatever you want however keeping the title focused on what you’ve worked on is the best format

5. Type in the following command to switch to the branch that you just created

   ```bash
   git switch level_24
   ```

6. For each of the files that were labeled untracked, do the following until all files are added:

   ```bash
   git add FILE_PATH
   ```

7. If all files are added you should now add a commit message to your branch by doing the following:

   ```bash
   git commit -m "added new level"
   ```

8. Type in the following to push the changes to the repository branch

   ```bash
   git push --set-upstream origin new_level
   ```

9. Open up github, and click on the **compare & pull request** to write a summary of your added files and changes and make a pull request for the owners to review

   ![GitHub Compare and Pull Request](images/github_pull_request.png)