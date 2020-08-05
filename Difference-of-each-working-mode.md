Staticman can be running in different modes, each mode has its pros and cons.

This page aims to provide a brief overview of each modes, with pros and cons.

## Mode 1: GitHub App (GitHub only)

This mode will run as a GitHub App. The site owners can add instances from Marketplace or control panel. In this mode:

* Comments will be committed by App.
* Only repo with App installed will grant the permission.
* Only minimum permissions will be granted.
* You can install and uninstall at any time.
* You can install for organization members.
* App doesn't need reacting to the adding-collaborator-event and won't be listed as a collaborator.

You need to create a new GitHub App from Developer settings, and provide AppID and private key to make this App working.

## Mode 2: Personal Access Token

This mode will always be granted someone's FULL permissions. Can work with any service that has Personal Access Token mechanism.

### Mode 2.1: Dedicated user account

This mode will require creating a new user account which will be used to access a repository for storing staticman data. The site owner needs to invite this user as a repository collaborator. In this mode:

* Comments will be committed by the dedicated user.
* Only the repository for storing staticman data will be accessible to the dedicated user.
* FULL collaborator user permissions granted.
* You can add or remove this user at any time.
* You need to manually add the dedicated user as a collaborator on each repository.
* App need reacting to the adding-collaborator-event and will be listed as a collaborator.

Some of the concerns are:

* You need to create a dedicated account.
* You need to provide this account's Personal Access Token, which gives full control of this account.
* This user won't have access unless you call the staticman connect API.

### Mode 2.2: With your own user account

This mode is much liking to the Dedicated User mode, except:

* Comments will be committed **by you**. You can't distinguish yourself easily.
* **ALL** repositories you own/have access to will *ALSO* be accessible.
* FULL user permissions granted.
* You can't revoke authorization without losing access to those repos.
* You will be notified when someone adds you as a collaborator.

Your Personal Access Token is required, which gives full control of YOUR account.
