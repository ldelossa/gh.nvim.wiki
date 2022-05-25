# The what and the why

`gh.nvim` is a tool for working with the GitHub platform through Neovim. 

It was invented to alleviate the need to jump between editor and browser and because its author felt performing code reviews should be done inside the editor where all your language inspection tools exist. 

`gh.nvim` is a bit different then other GitHub plugins because it favors bringing all the code to your local machine and editing it as if it was just another branch you were working on. 

This allows seamless integration with LSP tools inside the editor and allows the review to make updates to the code in a natural way. 

In order to do this, `gh.nvim` utilizes both the `gh` and `git` CLI tools extensively. 

When `gh.nvim` opens a pull request it add the pull's remote to the local git repository, fetch the branch, and check it out. As you browse the code within `gh.nvim` the plugin will be checking out commits as you do. This allows you to visualize, run, debug, and inspect the code locally at every commit.

# Getting started

## CLI dependencies

`gh.nvim` requires two external CLI tools to work. 
- `gh` - https://cli.github.com/
- `git` - https://git-scm.com/docs/gitcli

Ensure that the `gh` tool is configured to use the correct `git_protocol` for your usage. 
The `git_protocol` can be either "https" or "ssh".
If "ssh" is used ensure that your ssh-agent has the correct public keys added and is configured correctly. 
This is important since `gh.nvim` must pull the code locally and will fail if the correct protocols are not being used. 

When `gh.nvim` opens a timer is started. This timer will perform no action until an Issue or a PullRequest is opened (so don't worry if you see this when you don't plan on using `gh.nvim` at the moment).

## litee.nvim

`gh.nvim` is implemented with help of [litee.nvim](https://github.com/ldelossa/litee.nvim) and is a Neovim plugin depedency. It must be installed for `gh.nvim` to work. 

`litee.nvim` provides the implementation of a unified "panel" similar to VSCode's and JetBrains panels. These panels allow components to be "registered" into them and can display multiple tools at once. 

This allows `gh.nvim` to work along side other `litee.nvim` plugins such as [litee-calltree.nvim](https://github.com/ldelossa/litee-calltree.nvim) and others. 

Therefore, `gh.nvim`'s panel is configured via `litee.nvim`'s configuration, just like all the other plugins. If you're looking at `gh.nvim` and wondering "how can I make the panel open on the top instead of right" then you'll want to look at `litee.nvim`'s configuration. Maybe a little confusing, but this allows the panel code to be shared between multiple plugins. 

# Working with pull requests

## Opening a Pull Request

A pull request can be opened with "GHOpenPR". 

If no PR number is provided a `vim.ui.select` dialogue is presented. 

Typically, telescope and fzf.lua will override this providing a fuzzy searcher of the PRs.

## Browsing Commits

Once a PR is opened the PR panel will toggle itself visible. 

Within this panel there will be a "commits" tree. 

By hitting (default) <CR> on a commit object the "Commits" panel will now open and `gh.nvim`'s diff-view will be presented with the first changed file of that commit. The underlying filesystem is also checked out to this commit so that running the code locally produces the exact functionality of the code at this commit. 

You can access the commit message by pressing (default) "d" on the commit node in the tree. 

## Browsing files changed

If you prefer to browse at a higher level, a "Files Changed" tree exists as well. 

Anytime a file is opened the underlying repo is checked out to the HEAD of the pull request, providing an aggregated diff view of what has changed in the pull request. 

## Working with review comments

The "Conversation" tree holds threads of conversations about areas of the code. 

By hitting (default) <CR> on a thread node the diffview will be toggled open and the thread will be displayed on the opposite side in which the thread refers to. 

From there you can use the opened thread window to perform actions on the conversation. 

You can close the thread window by issuing "GHToggleThread" on the same line as the open thread or on a blank line.

If multiple threads exist on a line you can use "GHNextThread" to cycle through them.

You can create your own thread on any line with a "+" sign in the sign column, using "GHCreateThread" 

You may hit (default) <Ctrl-r> to resolve the thread if you have permissions to do so.
