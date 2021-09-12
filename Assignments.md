For (almost) every lecture there will be a weekly assignment for you to do. You always have 1 week to solve it (deadline is at midnight the night before next lecture).

### Accepting an assignment

To work on assignments you need to have a GitHub account. We will be using Github Classroom for distributing and submitting the assignments.

> **IMPORTANT!** When accepting first assignment you will be asked to authorize GitHub Classroom to access your account. You will also be asked to select your UCO from the list of students, so your GitHub account can be linked. If you don't see your UCO on the list or you somehow skip the step, please contact us so we can link it manually.

Each assignment will have an invitation link that should look like example below and you can find it in the interactive syllabus

```
https://classroom.github.com/a/foogoo
```

Accept the assignment and use the provided link to get to your repository. Instructions will be provided in `README.txt`. You should then clone the repository or you can also use Github's built in VS Code editor by pressing `.` or changing `.com` to `.dev` on repository dashboard (you can read more about this feature [here](https://docs.github.com/en/codespaces/developing-in-codespaces/web-based-editor))

### Submitting the finished assignment

After accepting the assignment, apart from starter code and instructions, your repository should contain a **Feedback** pull request merging from `master` to a `feedback` branch. Push your change to `master` branch and when you are done [label](https://docs.github.com/en/issues/using-labels-and-milestones-to-track-work/managing-labels#applying-a-label) the **Feedback** PR with a `Submitted` label. Automatic pipeline will run that will build and lint your project. If the pipeline fails, you need to fix the errors and submit again.

There should be a successful submission **before** the deadline otherwise you will be penalized. Important timestamp is of you labeling the PR as `Submitted`.

You can also resubmit your work before deadline multiple times by removing the label, pushing changes and labeling it again.

### Feedback

After submissions close we will review them using Github's PR review. Feel free to reply to the comments and ask questions about the feedback.
