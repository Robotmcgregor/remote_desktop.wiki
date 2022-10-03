# Logging into the PGB-BAS14 server for the first time.

Follow the following four steps to set up your PGB-BAS14 connection and environment

1. Set up your [ADM password](https://github.com/Robotmcgregor/remote_desktop/wiki/Troubleshooting#adm-password)
2. Linking the [Remote Desktop Connection](https://github.com/Robotmcgregor/remote_desktop/wiki/Remote-desktop-access#map-network-drives) application to the PBG-BAS14 server
3. [Map network drives](https://github.com/Robotmcgregor/remote_desktop/wiki/Remote-desktop-access#map-network-drives)
4. Set  [Google Chrome](https://github.com/Robotmcgregor/remote_desktop/wiki/Remote-desktop-access#set-google-chrome-as-your-default-web-browser) as your default browser

## Set up your ADM Password
Follow instructions [ADM password](https://github.com/Robotmcgregor/remote_desktop/wiki/Troubleshooting#adm-password)

## Linking the Remote Desktop Connection application to the PBG-BAS14 server
1. Sign in to your computer with your standard NTG ID (NOT your adm account)
2. Open the Remote Desktop Connection application (figure 1).

![](https://github.com/Robotmcgregor/remote_desktop/blob/main/images/find_remote_desktop_connection.jpg)

Figure 1. locate the Remote Desktop application from your NTG networked computer

3. Expand the Show options from the General Tab
4. Enter PGB-BAS14 the the Computer field
5. Enter your ADM user account in the User name filed after "PROD\" (i.e. PROD\admname) (figure2)

![](https://github.com/Robotmcgregor/remote_desktop/blob/main/images/remote_desktop_connection.jpg)

Figure 2. Remote Desktop connection setup.

## Map network drives

1. Open “File Explorer”
2. Right click “This PC”
3. Click “Map network drive…”
4. Map the following drives to the stated Drive and Folder (Table 1), DO NOT click “Browse”, click “Finish”

Table 1. Network drive mapping requirements.
| Drive | URL - Folder | Access|
| ----- | --- | ------|
| U | [\\pgb-bas01\BAS_DATA\Spatial\Working\Rangelands](file://pgb-bas01/BAS_DATA/Spatial/Working/Rangelands)| Read and write |
| R | [\\pgb-bas01\BAS_DATA\Spatial\LIB_Corporate](file://pgb-bas01/BAS_DATA/Spatial/LIB_Corporate)| Read only |
| S | [\\pgb-bas01\BAS_DATA\Spatial\LIB_Common](file://pgb-bas01/BAS_DATA/Spatial/LIB_Common)| Read only |
| Z | [\\pgb-bas01\DENR_Satellite_Imagery$](file://pgb-bas01/DENR_Satellite_Imagery$)| Read and write |

**Note:** any deviation from the table may result in pipeline failures.

## Set Google Chrome as your default web browser

Jupyter notebooks will work but will be less intuitive on Microsoft Internet Explorer:
1. Open settings
2. Selects Apps/Default Apps
3. Under Web browser choose Google Chrome
**Note:** DO NOT press Reset
You are now properly set up, if you were unable to complete any of the following steps, contact your business unit manager.


### You are now properly set up to work on the NTG Remote Desktop (PGB-BAS14).