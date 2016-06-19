#### Welcome beta Testers!

## Intro
The [UnSupportedServicesTools.bundle](https://github.com/Twoure/UnSupportedServicesTools.bundle) (USST) is a plugin dedicated to installing and updating the [UnSupportedServices.bundle](https://github.com/Twoure/UnSupportedServices.bundle) (USS). The USS is a system _Services_ channel that contains service code for multiple host sites, just like the official [Services.bundle](https://github.com/plexinc-plugins/Services.bundle).

At the time I started creating this plugin, the official _Services.bundle_ was only updated with every Plex Media Server (PMS) release.  As of PMS `v0.9.17.2` the _Services.bundle_ is now dynamically updated independent of PMS releases.  Thus potentially making my [UnSupportedServices.bundle](https://github.com/Twoure/UnSupportedServices.bundle) unnecessary.  For now, I'm going to continue pursuing the implementation of the _UnSupportedServices.bundle_, but may someday work at getting its code integrated into the official _Services.bundle_ and phase out this plugins necessity.

> **Note:** Much of the USST code comes from the _System.bundle_

If you are here to help test the USST then continue bellow.

## Setup
Pushing ahead with testing? Great!

Currently I've tested this with my own system: Ubuntu 14.04 LTS 64bit and PMS `v0.9.16.6`.  I tried PMS `v0.9.17.2` but ran into a trascoding issue, and since most of the USS code needs the transcoder, I down graded back to `v0.9.16.6` for now.  From what I read, this is an issue with Linux based machines so others may find the USS to work with `v0.9.17.2` for other platforms.

#### What you'll need
Please download and install my developer version of PrimeWire, as it is currently the only channel with integrated support for the USS.  If you already have PrimeWire installed, then you will need to first delete the current installation before installing my `dev` version. If for some reason you do not want PrimeWire installed, then skip the install and use [Opt 2](#opt-2) when doing the [PrimeWire Test](#primewire-test).

- Developer version of PrimeWire: https://github.com/Twoure/lmwt-kiss.bundle/tree/dev
- Current `dev` branch download: https://github.com/Twoure/lmwt-kiss.bundle/archive/dev.zip
- Get the download from the link above
  - Unzip and rename the folder to **lmwt-kiss.bundle**
  - Copy **lmwt-kiss.bundle** into the PMS [Plug-ins](https://support.plex.tv/hc/en-us/articles/201106098-How-do-I-find-the-Plug-Ins-folder-) directory
  - Restart PMS
- You can also directly use `git` to checkout the `dev` branch.  Make sure to restart PMS after switching branches.

Next download and install the USST (no PMS restart needed this time, unless the channel does not show up).

- Follow the install directions from [here](https://github.com/Twoure/UnSupportedServicesTools.bundle#manual)
- Alternatively you can directly clone the `master` branch with `git`

## Testing
I have restricted the USST to only allow USS management from the Plex Web client, so you will need to do all your testing through the Plex Web client.  Other clients will show the plugin, but will only list info.  Clients other than Plex Web run every piece of code twice.  This can cause issues while installing and bog down PMS.

#### Initial Install Test
The first time the USST runs it should show an option to install the new USS.

![](http://i.imgur.com/Gl7UzhM.png)

Select the _Install New USS_, and wait for it to install.  A popup message should appear and tell you the status of the install (i.e. if it was successful, or failed).

If the install was successful, then continue, otherwise **STOP** testing and report the issue in the [beta-testing: Initial Install Test - Issues](https://github.com/Twoure/UnSupportedServicesTools.bundle/issues/1) thread.  Do not continue if an error occurs.

Once installed the screen should look like the following.

![](http://i.imgur.com/nDmF5vW.png)
- The first button is a placeholder to display the current version installed.
- 2nd button _Check For Update_: will check the current version vs the latest release version on GitHub. It does not preform the update, only checks for one.
- 3rd button _Supported Host_: when selected, will list the current host supported by the installed USS

If USS installed correctly, then please report your success with PMS OS and Version to the [beta-testing: Initial Install Test - Pass](https://github.com/Twoure/UnSupportedServicesTools.bundle/issues/4) thread.

#### PrimeWire Test
If USS reported installing correctly, then try testing the USS service code.

##### Opt 1:
- Open PrimeWire and navigate to a popular Movie or TV Show
- Drill down to the page where the host are listed for the selected Movie/Episode
- If only `VidBull` displays as a source
  - First check and make sure the primewire.ag site actually has more host other than `VidBull` and the _Premium Links_ for the selected video
  - If main site has more links, then the USS did not fully install.
  - **STOP** testing and skipt to [Error Reporting for PrimeWire Test](#error-reporting-for-primewire-test)
- If multiple host are displayed, then select one that returns a video
  - **Note:** not all links return videos, and as such will give an error message, this is normal and not an issue
- If the selected host returns a video but does not play the video, then try a few more host before reporting an issue
- If no host (that returns a video) is able to play, then **STOP** testing and skip to [Error Reporting for PrimeWire Test](#error-reporting-for-primewire-test)
  - This error is an indication that the USS installed but did not successfully register.

##### Opt 2:
Some of the code within the new USS includes global search support.  Instead of using PrimeWire as a test, you can do a global search and test the video host supported by USS. Current Search support list can be found [here](https://github.com/Twoure/UnSupportedServices.bundle/wiki/Host-list#host-list).
- If the video does not play, then try a couple more from different sources
- If videos still do not play, then skip to [Error Reporting for PrimeWire Test](#error-reporting-for-primewire-test)

If your USS passed the PrimeWire Test ([Opt 1](#opt-1) OR [Opt 2](#opt-2)), then please report your success with PMS OS and Version to the [beta-testing: PrimeWire Test - Pass](https://github.com/Twoure/UnSupportedServicesTools.bundle/issues/6) thread.

##### Error Reporting for PrimeWire Test:
- If search error, then title first line with "[Search]"
- If error occurs then report issue in the [beta-testing: PrimeWire Test - Issues](https://github.com/Twoure/UnSupportedServicesTools.bundle/issues/3) thread, with PMS OS and Version.

#### Updater Test
If your installation of USST and USS passed the tests above, then you are ready to test the USST updater.  We need to first trick the updater into thinking there is a new release by manually downgrading our current version of USS.
- Open the following file `UnSupportedServices.bundle/Contents/Info.plist`
- Change line **8** version number from `1.0.x` to `1.0.0`
  - This is located below the `CFBundleVersion` line
- Save and close file, then restart PMS
- Open USST and check that the first line says `v1.0.0 Installed`
  - If not `v1.0.0`, then make sure the correct `Info.plist` file was edited
  - If the downgraded version does not display, then skip to [Error Reporting for Updater Test](#error-reporting-for-updater-test)
- Select _Check For Update_
  - A message will popup saying `v1.0.x` is available (`v1.0.1` is the current version)
  - If the message says "No Update Available", then check and make sure the correct `Info.plist` file was edited
  - If an error, or "No Update Available" message continues, then skip to [Error Reporting for Updater Test](#error-reporting-for-updater-test)
- After the update is found, go back to the USST's main menu
  - There should be a new menu item _v1.0.x Available - Install Update_
  - Will look like the following

![](http://i.imgur.com/IySQgPv.png)

- Select _v1.0.x Available - Install Update_ to install update
- If error then skip to [Error Reporting for Updater Test](#error-reporting-for-updater-test)
- Once installation finishes your menu should look like the following

![](http://i.imgur.com/nDmF5vW.png)

There is nothing more to test, since the update did not add new code.

If willing to do a more thorough test of the updater, then download and replace the current version of USS with [v1.0.0](https://github.com/Twoure/UnSupportedServices.bundle/releases/tag/v1.0.0) (make sure to restart PMS after downgrading).  From `v1.0.0` to `v1.0.1` ([comparison](https://github.com/Twoure/UnSupportedServices.bundle/compare/v1.0.0...v1.0.1)) XVIDSTAGE search host was added.  You can do the Search test with `v1.0.0` (from [PrimeWire Test: **Opt 2**](#opt-2)) and then install the update via USST.  Then do the Search test again with `v1.0.1` and test that the XVIDSTAGE videos play.

If all Updater testing passed then please report your success with PMS OS and Version to the [beta-testing: Updater Test - Pass](https://github.com/Twoure/UnSupportedServicesTools.bundle/issues/5) thread.

##### Error Reporting for Updater Test:
- If error occurs then report issue in the [beta-testing: Updater Test - Issues](https://github.com/Twoure/UnSupportedServicesTools.bundle/issues/2) thread, with PMS OS and Version.

## Troubleshooting
- Placeholder for adding help info later as needed