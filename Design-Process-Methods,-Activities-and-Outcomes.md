## Ideation Notes
At the beginning of our project, we laid the foundation for the design proposal through an extensive literature review. The literature review focused on how social and mobile technologies can motivate exercise and physical activity. We examine social networks, wearables, and gamification elements in fitness apps and how these technologies can help users maintain long-term fitness motivation. 
 
We identified vital design implications through literature analysis, such as cross-cultural differences in social network interactions and the need for technology personalization. Based on these insights, we gradually determined the direction of the research. We began to design research programs to better understand the needs and challenges of the target users in the actual training. 
 
The research program, which included user interviews and workshops, helped us further identify design needs and improvements. From these initial studies, we adopted a virtual coxswain system that combined sound feedback and projection technology to enhance the team's synchronization and training experience.
![Ideation Notes](https://github.com/jimcinbrisbane/DECO3500/blob/main/img_wiki_page/Brainstorming%20Notes.jpg)

## Scenario Development
### Audio Cox
***

**1. Stroke Rate (if too fast or too slow):**
1.1"Slow down, keep it steady!" above 50 for 3
1.2"Maintain your momentum"  above 50 for 3
1.3."Great pace! Keep it steady"  above 50 for 3
1.4"You're dropping! You need to pick it up to maintain that rhythm!" 
**2. Power **
2.1"Great power, Keep pushing."  “30-50 for 3”
2.2"Drive harder with each stroke!" “under 30 for 3”
2.3"Keep pushing, keep that energy up, maximum efficiency!" “under 30 for 3”
2.4"Your power's dropping; engage your legs; I need you to do a stronger pull."
**3 Stroke Length: **
3.1"Reach all the way forward to get the most out of each pull."
3.2"Your strokes are getting shorter; extend and drive through the legs."
**Split Time **
4.1 "Good pace! You're on track."
4.2 "Bring it down on the next push!"
4.3 let's keep that momentum going."
**Technique Feedback: **
5.1"Keep your back straight and drive through your legs."
5.2"Engage your core, and let your arms finish the stroke."
**Motivation: **
6.1"You're halfway through! Keep pushing; you're doing great!" 
6.2"Final stretch—let's power through!"
**Heart Rate (if integrated with a heart rate monitor):**
7.1"Keep it up" “Above 30 for 10”
7.2"ease up, you're going too fast."
7.3 You’re doing well! Keep this pace." 
7.4"Ease off, Back it down."
**Distance Covered:**
8.1"You're halfway through—stay strong and focus on consistent strokes."
8.2" Last 200 meters! Power through! Keep Going"
**Stroke Length:
9.1"You’re shortening your stroke; I need you to reach all the way forward and drive with your legs."  
9.2"Very Good! Great stroke length! Keep extending fully and power through." 
**Motivation: **
10.1"Power 10! Maximum effort for the next ten strokes!"
10.2"Keep pushing, you're stronger than this!"
**Form and Technique: **
11.1"Watch your form—keep your back straight and drive through your legs, not just your arms."
11.2"Engage your core; let your arms finish the stroke cleanly."
Recovery: 
12.1"Okay, we’ll ease off on the next 20 strokes."

***

## Inspiration
<img width="574" alt="image" src="https://github.com/user-attachments/assets/7e35fd30-52dc-46a7-bbbd-7565a5ca7fcc">
Virtual coxs are designed to provide personalized feedback, enhance motivation, and bring the feeling of outdoor rowing into an indoor environment. The goal is to create an immersive and collaborative boating experience that makes gym training more engaging and effective, making boaters feel like they are rowing on water. It's both collective and social at the same time.
Scene simulation shows: 
When training, the screen will show different boating scenes, such as a calm lake, a fast-flowing river, a night under the stars, and even the coastline at sunrise. These realistic visual effects enhance the user's immersion, making them feel like rowing in these environments.
Real-time interaction with the virtual helmsman: 
Users will receive real-time commands, synchronous prompts and motivational feedback from the virtual coxswain as if they were rowing with the natural helmsman on the boat.

**Teamwork: **
A virtual coxswain coordinates the efforts of multiple rowers, making sure they paddle in sync on the rowing machine, just as they would on a real boat.
Rowing machine data display: （Show after training）(Not Sure until)
Users can view important performance data, such as stroke frequency, distance and synchronization status, through the display and improve it with feedback from the virtual coxswain

## Interaction Storyboards
<img width="646" alt="image" src="https://github.com/user-attachments/assets/a3badbb5-e841-400f-8500-75c2c550d871">
<img width="670" alt="image" src="https://github.com/user-attachments/assets/bcd11c4e-adad-4254-b0f3-9011e7ddca73">
<img width="259" alt="image" src="https://github.com/user-attachments/assets/69005840-f79a-461d-9a50-a7b84e6fbb8f">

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
y. Could you link them to the animation to make sure it's correct?
z. Change audio to match virtual realism
a. Experiment with the bass drop sound
b. Reverse the bass drop sound to simulate the sound of rowing.
c. attempt to move the boat via Arduino, but the camera doesn't follow 

## UX goals
1. Create a context-aware Cox and immersive environment that facilitates the collaborative rowing experience. The environment and the Cox should adapt to both rowers in real-time, ensuring social presence and motivation beyond using a mobile app, a personal V.R. game, or reading numbers from the rowing machine. The collective user's rowing speed triggers situational cues to ensure an adaptive and responsive experience. The Cox should dynamically add feedback based on the rower's speed, pace, and surroundings.

2. Reduce cognitive overload by removing the effort required to read and process their performance data, allowing rowers to focus on the training, the pace, the flow, and teammates. Present important information using audio cues and ambient visualizations instead of charts, text, and numbers on the screen. Remove distracting visualizations that require excessive attention and complex interpretation.

3. Shift from instructional feedback and visualization of performance metrics and focus on shared experiences among rowers. Promote relatedness in motivation, "in the same boat together." Incorporate audio feedback like drum beat/ BGM to match the rowing pace and create synchronization cues to improve rhythm. Create visual elements that drastically respond to the user's synchronization and speed to enhance the sense of movement in the virtual environment to deepen engagement and immersion.



