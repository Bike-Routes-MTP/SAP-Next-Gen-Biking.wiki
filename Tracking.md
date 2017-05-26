# Feature: Start/Pause tracking

**Screen layout:**
![Start/Pause Tracking](https://github.com/Bike-Routes-MTP/SAP-Next-Gen-Biking/blob/wiki-images/Start%20Tracking%20Screen.jpg)
![Start/Pause Tracking]((https://github.com/Bike-Routes-MTP/SAP-Next-Gen-Biking/blob/wiki-images/Pause%20Tracking%20Screen.jpg))



## Procedure and elements
1. User is navigated to this screen after clicking on the Tracking button on the Dashboard screen.
2. User can start tacking by clicking on the Start Button. (1)
3. The timer starts counting when the user starts tracking (4)
4. There are labels which get incremented every 5 seconds based on the GPS tracking points and the user's progress. (3)
5. Labels are: Wheel rotations, Burgers burned (Based on calories burned), Distance covered and CO2 saved. (3)
6. User can pause tracking by clicking on the pause button. (2)
7. After clicking the Start button again, the tracking continue from the previous end point.
8. User can only go back to Home screen before starting the tracking by clicking on cancel. (5)
9. If user wants to go back after starting, he should stop tracking and then click Dismiss.

# Feature: Stop/Save tracking

**Screen layout:**

![Stop/Save tracking](https://github.com/Bike-Routes-MTP/SAP-Next-Gen-Biking/blob/wiki-images/Stop_Save_Tracking.jpg)


## Procedure and elements
1. Pressing these button, the tracking finally stops.
2. Save the route to the database.
3. Dismiss the screen and return to [Dashboard](https://github.com/Bike-Routes-MTP/SAP-Next-Gen-Biking/wiki/Dashboard) without saving the route. 
4. After saving the route you have the option to [report a location](https://github.com/Bike-Routes-MTP/SAP-Next-Gen-Biking/wiki/Add-A-New-Mark) or...
5. ... dismiss and return to [Dashboard](https://github.com/Bike-Routes-MTP/SAP-Next-Gen-Biking/wiki/Dashboard).