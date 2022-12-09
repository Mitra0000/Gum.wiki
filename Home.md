Welcome to the Gum wiki!

To see information about the available commands, [click here.](https://github.com/Mitra0000/Gum/wiki/The-Commands)

## What is Gum?
Gum is a wrapper around Git. It sits as a layer of abstraction above Git to make some more complex actions slightly easier. It has a large focus on maintaining a tree of related changes letting you work on multiple dependent changes with ease. Gum is purpose built for Chromium and integrates with the Git CL tool to communicate with Gerrit.

The idea of Gum came about when I switched from a Google3 team to the Chromium team. I had little to no prior Git experience and had used Fig exclusively at Google. I found the concepts of Fig, which is based on Mercurial, much easier to understand and for everyday operations, I was using a much smaller subset of commands when compared to those needed to work with Git. My immediate solution was to map Fig-like aliases to their corresponding Git commands. Gum takes this one step further by maintaining the entire repository with a Fig-like interface.
## How does it differ from Git?
First things first, the command for Gum is `gm`. Although Gum sits on top of Git, a Gum enabled Git repository differs from a standard Git repository on some fundamental concepts. Luckily, this seems to align more closely with the Chromium guidelines for using Git.
### Branches
In Git, you can have multiple branches and each branch may have many commits. As a Chromium developer, you have the option of uploading your commits on a single branch to Gerrit as one CL or as multiple. The majority of people choose to upload as one CL. 

With Gum, branches are treated more like commits themselves. Given that branches in Git are simply pointers to a commit, each commit in a Gum repository should be pointed to by exactly one branch. By extension, each branch should have only one commit. As the developer, you don’t need to maintain the repository’s branches as this is managed by Gum (explained in the next section).
### Commits
When you run `git commit`, you append a new commit to your current branch. In Gum however, the commit command acts slightly differently. Whenever you’re working on code, you’ll be checked out at a commit in your repository. This is the base of your changes and can be either somebody else’s CL or your own existing changes. Then, if you run `gm commit`, you’ll create a new branch containing your commit with the base commit as the parent. This sounds complex but is actually quite intuitive: you move to the changes you want your code to sit on top of, make new changes and commit to create a new child commit. The `gm xl` command can be used to see the state and shape of your commit tree.
### Referencing
Due to the differences with regards to branches and commits, Gum does not refer to changes by their branch but rather by their commit hash. Commit hashes tend to be long so Gum creates unique prefixes for each commit that you care about. These prefixes (shown underlined in `gm xl`) can be used to reference a commit for commands like `update`, `prune` and `rebase`.
## Where to file bugs?
If you encounter an issue with Gum or want to make a feature request, you can use the Github Issues page at https://github.com/Mitra0000/Gum/issues. Remember that Git commands still work on a Gum enabled repository but while some commands are harmless, others may modify the state of the repository breaking the assumptions Gum has made so try to use Gum commands as much as possible.
## How do I install Gum?
Gum lives at https://github.com/Mitra0000/Gum. To install Gum, clone the repository on your machine (a good location for workstations would be /usr/local/google/code/Gum). Once the repository is checked out, run the linux installer. This will set up the `gm` alias so that you can run commands. Once the installer has run, test that it has worked by running `gm -h`. This should show a help menu. If you get a message saying that `gm` is not recognised, you may need to run `source ~/.bashrc`. If this still doesn’t work, you may need to set up an alias manually.
