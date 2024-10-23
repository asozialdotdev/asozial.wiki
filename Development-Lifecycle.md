# 1. Create a branch off of main and dev

The main is the branch that should be deployed. However, dev is the default branch. All pull requests should be made to dev. By the end of the day, dev branch will be merged into main through a pull request too.

Name the branch with the feature and the number in sequence (if it's the case). Do not use spaces, but - to separate words. 

```
cool-feature

cool-feature-2
```

# 2. Writing code

Write clear and concise code, while working ensure that the code you are writing is understandable and can be followed by other developers, or yourself in the future.

- For more detailed information, visit the link below:

[Engineering Guidelines](https://tree.taiga.io/project/benjamindotdev-asozial/wiki/engineering-guidelines)

# 3. Create a Pull Request on GitHub

When your code changes are ready, create a pull request (PR) on GitHub to merge your branch into the dev branch.

- Make sure your PR description is clear and detailed. There's a template that includes:
  - A concise summary of the changes made.
  - The purpose and context behind these changes.
  - Any relevant details, such as the impacted areas or files, potential side effects, and specific points for review.
- Include the Taiga task link in your PR description to directly connect the code changes with the related task or user story. This helps reviewers understand the context and track the progress of the work more effectively.

# 4. Submit for Review

- After creating the pull request, submit it for review by assigning it to the appropriate reviewer in Taiga.
- Find the task in Notion that corresponds to your pull request and change the task's assignee to the person responsible for reviewing your code.
- You can also tag a person on the Taiga page by typing @ followed by their name, ensuring the reviewer is notified and has easy access to the task details.

Ensure to provide any additional context or notes that might help the reviewer understand your code and the rationale behind your changes.

# 5. Issue Flow in GitHub and Taiga

## Create an Issue in GitHub:

- When a new task, bug, or feature request arises, create a corresponding issue in the GitHub repository.
- Provide a clear description of the issue, including relevant details such as the problem statement, expected outcome, steps to reproduce (if applicable), and any related files or code snippets.
- Assign the issue to the appropriate team member, set its priority level, and label it (e.g., bug, feature, enhancement) for easy identification and tracking.

## Link the Issue to Taiga:

- For every issue created in GitHub, create a corresponding task or user story in Taiga to integrate it into the project management workflow.
- Include a link to the GitHub issue in the Taiga task or user story description for seamless reference and context.
- Ensure that the Taiga task or user story reflects the same details as the GitHub issue, including the assignee, priority, and any relevant context.

## Synchronize Progress Across Platforms:

- As work progresses, keep both the GitHub issue and the corresponding Taiga task or user story updated.
- When the issue is resolved and the related pull request is merged, close the GitHub issue and mark the corresponding task or user story in Taiga as complete.
- Regularly review both GitHub and Taiga to ensure all tasks, bugs, and features are properly tracked and managed across both platforms.

By maintaining this issue flow, the team can ensure transparency, coordination, and effective management of all development tasks using GitHub and Taiga.