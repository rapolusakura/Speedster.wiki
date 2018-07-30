# Speedster
SpeedTracker tracks your speed using your phone's accelerometer and determines how lawful of a driver you are based on your speed. It will also tell you how much time you saved or lost by not driving at the speed limit. 
​
## Audience
Anyone who drives or uses a ride sharing service can see how fast they are going and see how much time they saved by (probably) going faster than the speed limit. Users can make better decisions about speeding and risking a ticket by looking at the time advantage. The app is meant to give users a better sense of the consequences of speeding and hopefully discourage it. 
​
## Experience
A user opens the app and is directed to a screen with a singular button that says 'Start'. Pressing this button takes them to another view controller that shows a speedometer for the duration of their trip and has a button at the bottom of the screen that says 'End'. On that screen, there will also be a speed limit sign. The screen will turn red if the user is speeding. After they press end, they can see data relating to how frequently they sped and the time differential if they had followed the speed limit.  
​
# Technical
## Models
### Trip struct 
- maxSpeed: Double 
- minSpeed: Double
- distanceTraveled: Double 
- timeSaved: Double 
​
## Views
- Speedometer 
- Buttons for Start and End trip 
- Display page for trip data 

## Controllers
- View controller to start the journey and end the journey (on the same view): main speedometer page that has a changeable start and end button 
- Pressing end will direct user to displayTripViewController which displays trip data 
​
## Other
- need to get data from phone's accelerometer 
- need speed limit at current area (Google Maps Roads API) 
- need to track location (MapKit or Google Maps API) 

## 2.0 Features (if there's time) 
- create a save/share feature using Firebase 
- use location to figure out cost of speeding violations and make an estimate of how much a ticket would cost for that trip if the user got caught 
- Game-ify it so you can compete against your friends to get the best lawfulness rating 
​
# Weekly Milestone
## Week 4 - Usable Build
- get accelerometer to work and properly display current speed on view controller 
- get the Roads API to return a speed limit at the current location (need to figure out Maps functionality to track current location) 

## Week 5 - Finish Features
- figure out time saved
- figure out distance of trip 
- eliminate noise from accelerometer 
- get view controllers to function properly
​
## Week 6 - Polish
- create a nice UI
- use Firebase to save trips and add a 'Previous Trips' feature
- construct a User profile based on the lawfulness of the driver 