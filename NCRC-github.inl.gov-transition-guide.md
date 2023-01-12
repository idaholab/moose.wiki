The NCRC at INL is transitioning all protected, distributed software to [github.inl.gov](https://github.inl.gov). This service is public and will not require a proxy through INL HPC or hpcondemand to access resources remotely.

## Signing into github.inl.gov

Proceed to [github.inl.gov](https://github.inl.gov).

### Internal (INL) users

- If in the office or on VPN: Enter your INL e-mail address at the login screen. 
- If not on the VPN (home network): Sign in with your badge (click "Sign in with PIV / CAC card" as you would with signing into the GlobalProtect VPN).

### External (non-INL) users

Enter your HPC e-mail address, next, your HPC password, next, and then your HPC RSA PIN + token.

For the instructions that follow, you will need to know your username on github.inl.gov. This username can be found by clicking on the profile button in the top right corner after signed in.

## Setting up SSH keys

Proceed to [github.inl.gov/settings/keys](https://github.inl.gov/settings/keys) to add your keys for SSH access. If you need assistance, you can view the GitHub article [here](https://docs.github.com/en/enterprise-server@3.6/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) for generating and adding a key using this interface.

Verify that the SSH key works by running the following:

```
ssh git@github.inl.gov
```

You should see something like:

```
Hi <YOUR USERNAME>! You've successfully authenticated, but GitHub does not provide shell access.
```

If you don't see such a message, your SSH keys have not been setup properly.

## Copying your application forks

If you are a developer, you likely "forked" applications in order to develop in your own repository before creating merge requests. If you would like to move these forks, you may do so with the instructions that follow. Note that all forks on hpcgitlab.hpc.inl.gov will remain archived for your access in the future as needed.

First, proceed to [github.inl.gov/ncrc](https://github.inl.gov/ncrc), find the repo you want to fork, go to it, and click "Fork" in the top right corner.

Set the following environment variables based on your case, where `<HPC_USERNAME>` should be set to your INL HPC username, `<GITHUBINL_USERNAME>` should be set to your github.inl.gov username, and `<REPO_NAME>` should be set to the name of the repo:

```
HPC_USERNAME=<HPC_USERNAME>
GITHUBINL_USERNAME=<GITHUBINL_USERNAME>
REPO_NAME=<REPO_NAME>
```

For example, if my HPC username was `billb`, my GitHub username was `billy-bob`, and I wanted to port my `bison` fork, I would run the following:

```
HPC_USERNAME=billb
GITHUBINL_USERNAME=billy-bob
REPO_NAME=bison
```

After setting the variables, copy and run the following (with no need to change anything as you have set the variables above):

```
mkdir ~/move_fork
cd ~/move_fork
git clone --mirror git@hpcgitlab.hpc.inl.gov:${HPC_USERNAME}/${REPO_NAME}.git
cd ${REPO_NAME}.git
git push --mirror git@github.inl.gov:${GITHUBINL_USERNAME}/${REPO_NAME}.git
rm -rf ~/move_fork
```

## Updating cloned repos

Updating a currently cloned repository is quite situational. To see how your current remotes are setup in a cloned repo, run the following in the repo:

```
git remote -v
```

- [foo](#With-origin-and-upstream)

### With origin and upstream
