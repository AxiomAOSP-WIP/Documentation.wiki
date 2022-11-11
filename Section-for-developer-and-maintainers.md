# Information for developers

AxiomOS is open source, so if you want to support the project somehow, do fork of the repository, add changes and create a pull request. Remember to include all comments and necessary dependencies in the PR.

# Building

**Requirements**

To be able to issue the official release, you must meet the following conditions:
- maintain the device for at least 3 months beforehand
- have all functionalities fully working
- working FBEV v1 or v2 encryption enabled by default
- SELinux enforcing
- Test your build for 3-5 days before release as official one
- UserBuild

**Preparation, actions required for officials**

1) Make sure you are added to the organization (People tab).
2) Add your public key to your github account. If you do not have such a ssh key, generate !
Details [Github Generate and add SSH keys](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account)
3) Check the connection from the place where you build the laptop, server with github.
[Github Check connection](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/testing-your-ssh-connection)

**Building**

You need to prepare DT in axiom namespace. You need to check and prepare HALS for your device and make PR if you have working hals.

`repo init --depth=1 -u https://github.com/AxiomAOSP-WIP/axiom_manifest.git -b tesla-wip-private`

`repo sync -c -j$(nproc --all) --force-sync --no-clone-bundle --no-tags`

`lunch axiom_DEVICENAME-BUILDTYPE`

`ex. lunch axiom_raphael-user`

`m bacon`
