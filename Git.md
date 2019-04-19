# Git Fundamentals

Since we are using GitHub as our main collaboration tool, it's mandatory for each of us to understand the fundamentals of Git. Please familiarize yourself with these Git operations and their fundamental concepts:

- `commit`
- `branch`
- `merge`
- `rebase`
- `reset`
- `revert`
- `clone`
- `fork`
- `bisect`

If you don't know what those Git operations mean, just ping me in the group chat so I can help you explaining them.

## Git Learning Resources

Here are a few free resources that might be useful to help you learning Git fundamentals:

- [Git Best Practices.pptx](https://drive.google.com/open?id=1UsWALDH3aDwAXNLAYLRjk2uvCE7DbS0F)\
  A presentation slide that I used to explain some of those concepts into my subordinates in my past workplace.
- [Think Like (a) Git](http://think-like-a-git.net/)\
  A website explaining the basic concepts of Git `commit` & `branch` in a simple way.
- [Learn Version Control with Git](https://www.git-tower.com/learn/git/ebook)\
  A comprehensive Git tutorial by [Git Tower](https://www.git-tower.com), a paid Git client.
  Also available in the [video format](https://www.git-tower.com/learn/git/videos).
- [GitHub Learning Lab](https://lab.github.com/)\
  An interactive tutorial by GitHub for learning basic Git operations, including `fork`.
- [Atlassian Git Tutorial](https://www.atlassian.com/git/tutorials)
  A comprehensive Git tutorial by [Atlassian](https://www.atlassian.com).
  Its [Collaborating](https://www.atlassian.com/git/tutorials) section is pretty useful to help us understand the complexity (or the simplicity 😁) of collaboration through Git.

## Git Commits Signing

Since I have never met most of the collaborators prior to this project initiation, I want to make sure that all of them are [accountable of the codes they contributed](https://nvisium.com/blog/2017/06/21/securing-github-commits-with-gpg-signing.html).

Therefore, I decided that it is mandatory for the Pull Requests to be merged to only contains commits with verified signatures.
If you accidentally committed an unsigned commit, you can try to [rewrite the Git commit history](https://www.atlassian.com/git/tutorials/rewriting-history).
Just reach out to me, I will be glad to help you if you get that kind of problem.
