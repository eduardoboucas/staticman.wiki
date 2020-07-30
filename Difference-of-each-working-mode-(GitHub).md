Staticman can be running in different mode, each mode has its pros and cons.
This page doesn't aimed to explaining how to install but a brief description only.

## Granted as GitHub App

This mode will run as a GitHub App. Site owner can add instances from Marketplace or control panel. In this mode:

* Comments will be committed by App.
* Only repo with App installed will grant the permission.
* Only minimum permissions will be granted.
* You can install and uninstall at any time.
* You can install for organization members.
* App don't need reacting to the adding-collaborator-event and won't be listed as collaborator.

On the other hand:

* You need to create new GitHub App from Developer settings.
* The webhook URL should be static. (Unless you don't need the post-merge-process)

## Granted by Personal Access Token

This mode will always granted someone's FULL permissions.

### With dedicated GitHub user

This mode will run as general GitHub user. Site owner need to invite this user as repository collaborator. In this mode:

* Comments will be committed by dedicated user.
* Only repo this user collaborate to will be granted.
* FULL collaborator user permissions granted.
* You can add or remove this user at any time.
* You need to manually add on each repository.
* App need reacting to the adding-collaborator-event and will be listed as collaborator.

And this mode require:

* You need to create a dedicated GitHub account.
* You need to provide this account's Personal Access Token, which give full control to this account.
* This user won't have access unless you call the connect API

### With existing GitHub user, i.e. yourself.

This mode is much liking to the Dedicated User mode, excepting:

* Comments will be committed by you.
* ALL repositories you have access to will ALSO be granted.
* FULL user permissions granted.
* You can't revoke authorization without losing access to those repo.
* You will be notified when someone add you as collaborator.

And this mode require:

* Only your Personal Access Token is required.

## Granted by OAuth

TBD...