#### Welcome beta Testers!

Channel is currently migrating out of beta, so the following is no longer needed, but is left for legacy purposes.

## Intro
The [UnSupportedServicesTools.bundle](https://github.com/Twoure/UnSupportedServicesTools.bundle) (USST) is a plugin dedicated to installing and updating the [UnSupportedServices.bundle](https://github.com/Twoure/UnSupportedServices.bundle) (USS). The USS is a system _Services_ channel that contains service code for multiple host sites, just like the official [Services.bundle](https://github.com/plexinc-plugins/Services.bundle).

At the time I started creating this plugin, the official _Services.bundle_ was only updated with every Plex Media Server (PMS) release.  As of PMS `v0.9.17.2` the _Services.bundle_ is now dynamically updated independent of PMS releases.  Thus potentially making my [UnSupportedServices.bundle](https://github.com/Twoure/UnSupportedServices.bundle) unnecessary.  For now, I'm going to continue pursuing the implementation of the _UnSupportedServices.bundle_, but may someday work at getting its code integrated into the official _Services.bundle_ and phase out this plugins necessity.

> **Note:** Much of the USST code comes from the _System.bundle_

If you are here to help test the USST then continue bellow.

## Setup
Pushing ahead with testing? Great!

Currently I've tested this with my own system: Ubuntu 14.04 LTS 64bit and PMS `v0.9.16.6` & `v1.0.0.2261`.  I tried PMS `v0.9.17.x` but ran into a trascoding issue.  `v1.0.0.2261` seems to have resolved the issue.

#### What you'll need
Please download and install the USST (no PMS restart needed, unless the channel does not show up).

- Follow the install directions from [here](https://github.com/Twoure/UnSupportedServicesTools.bundle#manual)
- Alternatively you can directly clone the `master` branch with `git`

## Testing
I have restricted the USST to only allow USS management from the Plex Web client, so you will need to do all your testing through the Plex Web client.  Other clients will show the plugin, but will only list info and allow test URL input.  Clients other than Plex Web run every piece of code twice.  This can cause issues while installing and bog down PMS.

The USST is setup to track changes in either the _master_ branch or the _dev_ branch.  This can be changed from withing the channel's preferences.  Currently the USST only allows for updates, so once an update has been applied, the user cannot downgrade (plan to allow downgrades in the future).

There is a search function included with the USST that allows the input of a test video URL.  We will use this later to test the validity of the USS install.

#### Initial Install Test
The first time the USST runs it should show an option to install the new USS.

![](http://i.imgur.com/Gl7UzhM.png)

Make sure within the channel's preferences the _Repo Branch_ is set to _master_. 

![](http://i.imgur.com/QF92e1Q.png)

Next select the _Install New USS_, and wait for it to install.  A popup message should appear and tell you the status of the install (i.e. if it was successful, or failed).

If the install was successful, then continue, otherwise **STOP** testing and report the issue in the [beta-testing: Initial Install Test - Issues](https://github.com/Twoure/UnSupportedServicesTools.bundle/issues/1) thread.  Do not continue if an error occurs.

Once installed the screen should look like the following.

![](http://i.imgur.com/KriMj2A.png)

* 1st button is a placeholder to display the current version and _branch_ installed _(versions are the latest commit timestamp)_
* 2nd button _Re-Install "x" branch_: use to reinstall the current _branch_ from it's latest commit
* 3nd button _Check For Update_: will check the current version vs the latest release version on GitHub. It does not preform the update, only checks for one.
* 4th button _Supported Host_: when selected, will list the current host supported by the installed USS

If USS installed correctly, then please report your success with PMS OS and Version to the [beta-testing: Initial Install Test - Pass](https://github.com/Twoure/UnSupportedServicesTools.bundle/issues/4) thread.

#### URL Services Test
If USS reported installing correctly, then try testing the USS service code.

Open the USST channel and input the following into the search field `http://vidto.me/ku5glz52nqe1.html`

![](http://i.imgur.com/lVCt6Hw.png)

Hit the enter key, or select the _Search in UnSupported Services Tools..._ button.  If successful then the following screen should appear. 

![](http://i.imgur.com/LblIOHz.png)

Either play the video from this screen or select the video and play from the next screen.

If the video does not play, or it never showed up to begin with, then **STOP** testing and skip to [Error Reporting for URL Services Test](#error-reporting-for-url-services-test)

If your USS passed the **ULR Services Test**, then please report your success with PMS OS and Version to the [beta-testing: URL Services Test - Pass](https://github.com/Twoure/UnSupportedServicesTools.bundle/issues/6) thread.

##### Error Reporting for URL Services Test:
- If error occurs then report issue in the [beta-testing: ULR Services Test - Issues](https://github.com/Twoure/UnSupportedServicesTools.bundle/issues/3) thread, with PMS OS and Version and USS repo _branch_.

#### Updater Test
If your installation of USST and USS passed the tests above, then you are ready to test the USST updater.  To do so, first change the _Repo Branch_ to _dev_ from within the channel's preferences and press _SAVE_.

![](http://i.imgur.com/Om9U1nH.png)


Next select the _Check for Update_ button.  A popup notification should display a message that a new update was found, and its timestamp.  Go back to the channel's main menu and now it should look like the following.

![](http://i.imgur.com/H0SPSEY.png)

Note, a new menu item appeared allowing for the installation of the update.  The update button's summary will be the last commit message.

If the USST failed to find an update, then skip to [Error Reporting for Updater Test](#error-reporting-for-updater-test)

Select _date Available - Install Update_ to install update (_date_ being the latest commit date, i.e. bundle version)

If error then skip to [Error Reporting for Updater Test](#error-reporting-for-updater-test)

Once installation finishes your menu should look like the following (date may be different than in image)

![](http://i.imgur.com/6cHlV1N.png)

Next to test the update, we'll try one of the new host and make sure it plays.  Redo the [ULR Services Test](#url-services-test) but use the following URL this time: `http://vidspot.net/h144rvyo5mlz`

If error then skip to [Error Reporting for Updater Test](#error-reporting-for-updater-test)

If all Updater testing passed then please report your success with PMS OS and Version to the [beta-testing: Updater Test - Pass](https://github.com/Twoure/UnSupportedServicesTools.bundle/issues/5) thread.

##### Error Reporting for Updater Test:
- If error occurs then report issue in the [beta-testing: Updater Test - Issues](https://github.com/Twoure/UnSupportedServicesTools.bundle/issues/2) thread, with PMS OS and Version.

## Troubleshooting
- Between USST `v1.0.1` and `v1.0.2` the saved values within the channels data dictionary changed.  Before using `v1.0.2` make sure to stop PMS, then remove the USST's `Dict` from within the channels support data directory (`Dict` location info can be found [here](Data-files)).  Then install `v1.0.2` and start PMS after.