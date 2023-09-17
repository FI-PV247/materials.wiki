## Team

Our tutoring team is made up of developers from FI MUNI partner company InQool a.s. Most of us are FI alumni and each week a different duo will teach.

## Communication

As a main channel for communication, we will use our discord server (not MUNI). You can also contact us via faculty emails, but there is a high chance that you will get your answers much quicker in the chat group.

To join use this link: [discord.gg/8adttD2r](https://discord.gg/8adttD2r)

## Seminars

Each seminar will consist of two parts. The first half will be dedicated to explaining the current week's topics. In the second half of the seminar, you will be solving the current week's assignments (more on those later). Also don't be afraid to ask questions, especially during the second half of the seminar.

## Attendance

Course attendance is mandatory. Each student is allowed to have:

- 2 unexcused lesson
- unlimited excused lesson

## Evaluation

Students collect points for these activities:

- Up to 20 points from tasks (10 x task for each week)
- Up to 30 points from a team project
- Extra points for active students (especially clean/smart task solutions, activity during lectures, and in the communication discord)

**Assessment:**

- Z: 35 - 50+
- N: 34 - 0

## Weekly assignments

For (almost) every lecture there will be a weekly assignment for you to do. You always have 1 week to solve it (deadline is at midnight the night before next lecture).

### Accepting an assignment

To work on assignments you need to have a GitHub account. We will be using Github Classroom for distributing and submitting the assignments.

> **IMPORTANT!** When accepting first assignment you will be asked to authorize GitHub Classroom to access your account. You will also be asked to select your UCO from the list of students, so your GitHub account can be linked. If you don't see your UCO on the list or you somehow skip the step, please contact us so we can link it manually.

Each assignment will have an invitation link that should look like example below that will be sent via email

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

## Team project

Majority of points are awarded for the team project you will be working on near the end of the course. Before 8th lecture you should all have a team and a project topic selected and accepted. Contact us with your project ideas anytime and we will put together an appropriate scope for it. Projects will be presented during the last seminar.

### Base requirements

- Team of 2-3 students
- README.md containing specification and scope of the project
- Access to source code
- Presentation of the project (~10 min)
  - project overview and demo (~5 min)
  - highlight interesting parts of your code (used libraries, custom hooks etc.) (~5 min)

### Technological requirements

- All features implemented
- Git collaboration (each student must have a contribution in the codebase)
- Responsive design
- User authentication (Firebase Auth, Github/Google/Facebook login etc.)
- Working with BE storage (Firebase Firestore, Google Drive, Github gists etc.)
- Built project hosted online (Firebase, Heroku, gh-pages etc.)

### Example projects from previous semesters

- [Brno repair](https://brno.repair/)
- [Recipe app](https://recipe-app-deploy.firebaseapp.com/)
- [Typing speed test](https://typex-8e9db.web.app/)
- [Photographer's portfolio](https://portfolio-f7ad9.web.app/)
- [MTG Collection management app](https://haaxor1689.github.io/MTGCollection/)
