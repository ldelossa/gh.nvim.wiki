# The what and the why

`gh.nvim` is a tool for working with the GitHub platform through Neovim. 

It was invented to alleviate the need to jump between editor and browser and because its author felt performing code reviews should be done inside the editor where all your language inspection tools exist. 

`gh.nvim` is a bit different then other GitHub plugins because it favors bringing all the code to your local machine and editing it as if it was just another branch you were working on. 

This allows seamless integration with LSP tools inside the editor and allows the review to make updates to the code in a natural way. 

In order to do this, `gh.nvim` utilizes both the `gh` and `git` CLI tools extensively. 

When `gh.nvim` opens a pull request it add the pull's remote to the local git repository, fetch the branch, and check it out. As you browse the code within `gh.nvim` the plugin will be checking out commits as you do. This allows you to visualize, run, debug, and inspect the code locally at every commit.

# Getting started

`gh.nvim` requires two external CLI tools to work. 
- `gh` - https://cli.github.com/
- `git` - https://git-scm.com/docs/gitcli

Ensure that the `gh` tool is configured to use the correct `git_protocol` for your usage. 
The `git_protocol` can be either "https" or "ssh".
If "ssh" is used ensure that your ssh-agent has the correct public keys added and is configured correctly. 
This is important since `gh.nvim` must pull the code locally and will fail if the correct protocols are not being used. 

When `gh.nvim` opens a timer is started. This timer will perform no action until an Issue or a PullRequest is opened (so don't worry if you see this when you don't plan on using `gh.nvim` at the moment).

# Working with pull requests

A pull request can be opened with "GHOpenPR". If no PR number is provided a `vim.ui.select` dialogue is presented. Typically, telescope and fzf.lua will override this providing a fuzzy searcher of the PRs.

[![GHOpenPR]()](https://user-images.githubusercontent.com/5642902/170150085-a129168b-3b77-4cd4-9dfd-63657cb4aaa1.mp4)