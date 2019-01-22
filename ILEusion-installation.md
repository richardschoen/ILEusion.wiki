There are two ways to install ILEusion for IBM i.

**Install via SAVF**
Download the latest release savefile from the list of releases on GitHub.
Upload the savefile to the IFS on the IBM i you’d like to install it on.
To install the release, run:</br>
`CRTLIB ILEUSION`</br>
`CPYFRMSTMF FROMSTMF('./release/release.savf') TOMBR('/QSYS.lib/ILEUSION.lib/RELEASE.FILE') MBROPT(*REPLACE) CVTDTA(*NONE)
RSTLIB SAVLIB(ILEUSION) DEV(*SAVF) SAVF(ILEUSION/RELEASE)`

**Build from source**</br>
ILEusion depends on ILEastic and noxDB, so you will need to follow their install guides first:

**Installing ILEastic**</br>
https://github.com/sitemule/ILEastic

**Installing noxDB**
https://github.com/sitemule/noxDB

Then, follow these steps from a pase shell (over SSH, for example):</br>
`git clone https://github.com/richardschoen/ILEusion.git` </br>
`cd noxDB` </br>
`gmake` </br>`