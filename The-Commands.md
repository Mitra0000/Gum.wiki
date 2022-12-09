Command | Explanation
-- | --
gm init | Initialise a repository to be Gum compatible. This will delete any existing changes in the repository.
gm add [filenames…] | Adds all untracked files to Gum. Optionally, specify files to only add those. (Modifications to tracked files do not need to be added).
gm commit | Create a new commit as a child of the current commit containing all changes to tracked files.
gm amend | Update the current commit with the latest working changes. This does not create a new node in the commit tree.
gm continue | Continues an in-progress rebase. Can only be used while a rebase is in progress.
gm diff | Show changes made since the last commit/amendment.
gm fix | Automatically formats the code to comply with the Chromium style guide.
gm forget [filenames…] | Opposite of the add command. Stops tracking the given files/paths
gm patch  [--copy] cl | Locally checkout an existing Chromium CL to modify or extend. CL refers to the URL of the CL in Gerrit. By default, uploads from a patched commit will modify the original CL. To avoid this behaviour, use the --copy flag to create a new CL.
gm prune | Remove a commit from the local repository. This cannot be undone.
gm rebase -s SOURCE -d DESTINATION | Move the commit specified by SOURCE on top of the commit specified by DESTINATION.
gm revert [filenames…] | Reverts changes made to files specified in filenames. Can also take paths like “android_webview/”
gm status | Displays a list of added, modified, deleted and untracked files since the last commit/amendment.
gm sync | Sync the current commit to the newest point upstream.
gm unamend | Undoes the last amend and moves the changes back into the working directory.
gm uncommit | Undo the last commit and move the changes into the local repository.
gm update | Checkout a different commit to make changes.
gm uploadchain/uc | Upload the currently checked out commit along with any direct ancestors to Gerrit. A commit cannot be uploaded to Gerrit unless its ancestors have also been uploaded.
gm uploadtree/ut | Upload the currently checked out commit along with any children to Gerrit.
gm xl | Display the current commit tree.

</div></b>