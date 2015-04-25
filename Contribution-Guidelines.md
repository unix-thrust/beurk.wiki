# Contribution Guidelines

We'd love for you to contribute to the source code of BEURK, and make it
even better than it is today.
Here are the guidelines we'd like you to follow:


## Got a Question or Problem ?

It you have any questions about BEURK, please direct these to the
project's [Gitter Channel].


## Found an Issue ?

If you find a bug in the source code or a mistake in the documentation,
you can help us by submitting an issue to our [GitHub Repository].
Even better, you can submit a Pull Request with a fix.

**Please see the Submission Guidelines below**.

## Want a Feature?

You can request a new feature by submiting an issue to our
[GitHub Repository].

If you would like to implement a new feature, they can be submited
as a [Pull Request].

> See [Using Pull Requests]

[Using Pull Requests]: https://help.github.com/articles/using-pull-requests


## Submission Guidelines


### Submitting an Issue

Before you submit your issue, search the archive, maybe your question
was already answered.

If your issue appears to be a bug, and hasn't been reported, open a new issue.

Help us to maximize the effort we can spend fixing issues and adding new
features, by not reporting duplicate issues.

Providing the following information will increase the chances of your issue
being dealt with quickly:

* **Title** - a short description of the issue.
* **Labels** - add the correct [Issue Labels].
* **Motivation for or Use Case** - explain why this is a bug for you.
* **Impacted Version(s)** - is it a regression?
* **Target and/or attacker system** - is this a problem with all GNU/Linux
  distributions or a located one?
* **Reproduce the Error** - provide a set of steps leading to the error.
* **Related Issues** - has a similar issue been reported before ?
* **Suggest a Fix** - if you can't fix the bug yourself, perhaps you can
  point to what might be causing the problem (line of code or commit)

**If you get help, help others. Good karma rulez!**


### Submitting a Pull Request

Before you submit your pull request consider the following guidelines:

* Search for an open or closed [Pull Request] that relates to your submission.
  You don't want to duplicate effort.

* Make your changes in a new [Feature Branch]:
    > git checkout -b my-feature-branch master

* Create your patch, **including appropriate test cases**.

* Follow our [Coding Rules](#rules).

* Run the full BEURK [Test Suite] and ensure that all tests pass.

* Commit your changes using a descriptive commit message that
  **passes our commit presubmit hook**.
  Adherence to our [Commit Conventions] is required because release notes
  are automatically generated from these messages.
  > git commit -a

  **Note:** the optional commit `-a` command line option will automatically
  `add` and `rm` edited files.

* Build your changes locally to ensure all the tests pass:
  > ./test/run.sh

* Push your branch to GitHub:
  > git push origin my-feature-branch

* In GitHub, send a pull request to `BEURK:master`.

* If we suggest changes then:
  * Make the required updates.
  * Re-run the BEURK [Test Suite] to ensure tests are still passing.
  * Rebase your branch and force push to your GitHub repository
    *(this will update your Pull Request)*:
    ```shell
      git rebase master -i
      git push origin my-feature-branch -f
    ```

That's it ! Thank you for your contribution !


#### After your pull request is merged

After your pull request is merged, you can safely delete your branch and
pull the changes from the main (upstream) repository:

* Delete the remote branch on GitHub either through the GitHub web UI or
  your local shell as follows:
  ```shell
    git push origin --delete my-feature-branch
  ```

* Check out the master branch:
  ```shell
    git checkout master -f
  ```

* Delete the local branch:
  ```shell
    git branch -D my-feature-branch
  ```

* Update your master with the latest upstream version:
  ```shell
    git pull --ff upstream master
  ```

## <a name="rules"></a> Coding Rules
To ensure consistency throughout the source code, keep these rules in
mind as you are working:

* All changes impacting usage must be documented in the [Wiki].

* Please be mindful of existing coding style before contributing.


-------------------------------------------------------------------------------
[Gitter Channel]: https://gitter.im/unix-thrust/beurk
[Github Repository]: https://github.com/unix-thrust/beurk
[Pull Request]: https://github.com/unix-thrust/beurk/pulls
[Issue Labels]: https://github.com/unix-thrust/beurk/labels
[Feature Branch]: https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow
[Test Suite]: https://github.com/unix-thrust/beurk/wiki/Test-Suite
[Commit Conventions]: https://github.com/unix-thrust/beurk/wiki/Commit-Guidelines
