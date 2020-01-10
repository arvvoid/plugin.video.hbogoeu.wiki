* Install from the Kodi add-on repository
* Follow the setup wizard at first add-on run
* *OPTIONAL: Configure additional preferences in the add-on config*
* The Add-on should download the inputstreamhelper Add-on which will handle all the DRM install for you if needed
* The add-on will auto-update from repository as soon as a stable release is available

* On OSMC/Raspbian/Debian/Ubuntu/other Debian derivates you might have to install some dependency manually from shell, but first try to run the add-on, if you get a message informing you that pycryptodomex is missing perform this steps (or consult specific pycryptodomex install instructions for your distribution/platform):*
```
sudo apt update
sudo apt install build-essential python-setuptools python-pip libnss3 libnspr4
sudo pip install wheel pycryptodomex
```

## Manual Download/Install

[![GitHub release (latest SemVer)](https://img.shields.io/github/v/release/arvvoid/plugin.video.hbogoeu)](https://github.com/arvvoid/plugin.video.hbogoeu/releases/latest)
[![GitHub release (latest by date including pre-releases)](https://img.shields.io/github/v/release/arvvoid/plugin.video.hbogoeu?color=orange&include_prereleases&label=last%20test%20release)](https://github.com/arvvoid/plugin.video.hbogoeu/releases)