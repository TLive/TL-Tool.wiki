Make sure the TLive box is connected via USB before opening the TL Tool app. If not, the app will display "Disconnected" at the top. Quit the app, and re-open once the turntable USB cable is connected.

Make sure the platter is charged and set to the "On" position. Connect the radio on the "Settings" menu (see below).

If using [the sample Max/MSP patch](https://github.com/TLive/MaxMSP_Patch/releases), you will need to have version `1.0.4' of the *CNMAT Externals* package installed.

Download the Max/MSP patch by clicking the "Source Code" download link on [the github release page](https://github.com/TLive/MaxMSP_Patch/releases):
![Github releases page for sample Max/MSP patch](https://github.com/TLive/TL-Tool/raw/master/docs/images/github_max_release.png)

Open the Max/MSP package manager:

![Max/MSP File Open Package Manager](https://github.com/TLive/TL-Tool/raw/master/docs/images/file_pm.png)

Search for "CNMAT". Click on "CNMAT Externals":
![Max/MSP package manager search CNMAT](https://github.com/TLive/TL-Tool/raw/master/docs/images/cnmat_pm.png)

Confirm the version is set to `1.0.4`. Click "Install":
![Max/MSP install CNMAT Externals](https://github.com/TLive/TL-Tool/raw/master/docs/images/cnmat_install.png)

**TL Tool Settings Menu**: Additional functions that might be needed:
> ![Settings screenshot](https://raw.githubusercontent.com/TLive/TL-Tool/master/docs/images/tl_tool_settings.png)
> * Zero Angle: Used for exercises involving the angle sensor
> * Connect Radio: If the turntable or platter sensors have been off or disconnected, click this button to connect the turntable to the platter sensors.
> * Zero Mean: This is used to reset the average speed detection of the platter. The app automatically resets the average every 5 seconds.
> * Show/Hide Raw Data: This will expand the app at the bottom and show all of the live data coming from the turntable.