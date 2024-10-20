### Arduino
1. Get port 13 to blink
2. Connect Ultra Sound Sensor
3. Get it to output data every 500ms 
4. Determine trigger threshold 
5. Get led to blink when triggered
6. Print out the letter when triggered
7. create a hook to do state management (triggered/not triggered)
8. calculate speed
9. print speed
10. create a threshold and if statement to block off accidental triggers

### Python
1. Drum beat
2. Organise Cox screaming script
3. group them via module
4. Record Cox screaming
5. convert to mp3 for future unity integration
6. Trigger Cox's scream via key press
7. connect two coms
8. identify threshold and triggers 
9. Use threading to allow both key press and context-based trigger
10. Use threading to allow time-based events, e.g. halfway, almost done, etc.
11. remove the drum beat and move it to unity
### Unity
1. First iteration was built based on user feedback from the co-design workshop. Design decisions such as environment, position in boat and avatar companion behavior/purpose was defined. See Figure 1 and 2. Also, the design of the visualisation took into consideration feedback from teaching staff with respect to emphasis on 'Social & Mobile' elements. This impacted the decision to include user data from a 'previous' rowing session to improve social aspects.
2. Second iteration made modifications to the movements of the avatar to make them more realistic with rower expectations. This decision was based on internal team discussion. 

![](https://github.com/jimcinbrisbane/DECO3500/blob/main/wiki_images/userFeedback.png)
Figure 1 - User Feedback example.

![](https://github.com/jimcinbrisbane/DECO3500/blob/main/wiki_images/flyingSpace.png)
Figure 2 - Example of user feedback implementation, a non-boring experience with a rowing companion for motivation.



x. Add drum beat to output line ready. I found out the animation reads off speed data, but the Arduino removes all accidental triggers; hence, it should link to the animation
y. Link them to the animation to ensure accuracy.
z. Change audio to match virtual realism
a. Experiment with the bass drop sound
b. Reverse the bass drop sound to simulate the sound of rowing.
c. attempt to move the boat via Arduino, but the camera doesn't follow 