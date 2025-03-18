What is Source Control?
Source control, also known as version control, is a system that helps manage and track changes to the codebase over time. It allows multiple developers to collaborate on the same project without overwriting each other's work, and it keeps a history of changes made to the code.

For the EasyRide project, we use Git, a popular version control system, to handle changes and updates in the code. Git allows us to work on different features in separate branches, and then merge them when they are ready.

Why Git?
Here’s why we use Git for source control in the EasyRide project:

Track Changes: Git helps track every change made in the project. If something goes wrong, we can easily go back to an earlier version of the project.
Collaboration: Multiple developers can work on different features without interfering with each other’s code.
Backup: The code is backed up in the GitHub repository, making it easy to recover the code if something happens to our local files.
How Git Works in the EasyRide Project
Clone the Repository:
This command copies the entire EasyRide project to your local machine.

bash
Copy code
git clone https://github.com/your-username/easyride.git
cd easyride
Create a Branch:
Each new feature or bug fix is worked on in a separate branch. This prevents conflicts in the main project code (called main or master branch).

bash
Copy code
git checkout -b feature-branch-name
Make Changes:
After making the necessary changes in your branch, you can stage and commit them using the following commands:

bash
Copy code
git add .
git commit -m "Describe the changes made"
Push Changes to GitHub:
After committing the changes, you can push them to the remote repository on GitHub.

bash
Copy code
git push origin feature-branch-name
Create a Pull Request:
After pushing the changes, you can go to GitHub and create a pull request (PR). This allows team members to review and merge your changes into the main branch.

Merge Changes:
Once the pull request is approved, the changes are merged into the main branch.

Git Workflow in the EasyRide Project
Here’s a simple workflow that we follow for EasyRide:

Clone the repository to your machine using git clone.
Create a new branch for the feature or bug fix you’re working on using git checkout -b feature-name.
Make changes, stage them, and commit them.
Push your changes to GitHub.
Create a pull request (PR) to merge your feature into the main branch.
Review and merge the PR once everything is verified.
Conclusion
Using Git for source control in the EasyRide Ride-Sharing App helps us keep our project organized, ensures multiple developers can work together smoothly, and provides a backup of all the changes made over time. This workflow keeps everything in order and makes the project easy to manage