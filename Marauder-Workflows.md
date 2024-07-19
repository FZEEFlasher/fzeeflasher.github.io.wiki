![fzeeflasher_banner](https://github.com/FZEEFlasher/fzeeflasher.github.io/assets/44716085/eaeba799-a4de-4ac0-adf5-928b950840ea)

# Targeted Deauth Attack (PMKID/PCAPS) Workflow

(Work In Progress)
<br>

_**This attack is intended to target only specific stations connected to a targeted access point rather than sending deauth frames to broadcast. Multiple stations and access points can be specified for a single attack. While it is possible to select many stations even when they are associated with different access points, only selected stations associated with selected access points will be targeted. If a station is selected but its associated access point is not, it will not be attacked.**_

_**The following describes the order of operations necessary to properly execute this attack.**_

1. Build list of target access points
2. Display list of available access points
3. Select a target access points from the list. Multiple access points may be specified
4. Verify access points 0 and 1 have been selected with list
5. Build list of target stations
6. Display list of available stations
7. Select target stations from the list. Multiple stations may be specified 
8. Execute deauthentication flood against the targeted access points
<br>

# Evil Portal Workflow.

_**The following describes the process for configuring and executing Marauder Evil Portal with Flipper Zero.**_ 

1. Open ESP32 WiFi Marauder app
2. Go to SSID and change it to <add name>
3. Add the name you wish after the "ssid -a -n" then save
4. Go back to main menu and got to load evil portal HTML file
5. Browse to your saved html files and select the html you want to use.
6. You will get a screen that shows html set.
7. Back to the menu
8. Go the evil portal option and start.

* At this point you should find the SSID that you set in step 3 on wireless networks and attaching to it should open the portal you set in step 5
* In order to change the name of the SSID you will need to remove it SSID <remove> you may need to do this a few times as its stacks them sometimes
* Make sure you are on the latest marauder firmware and companion app if you are on a custom firmware check what they support.