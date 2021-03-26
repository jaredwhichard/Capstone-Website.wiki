💡 This is our second sprint of the projects implementation. Over the course of the Spring semester, we will have 4 iterative sprints that will help us meet our projects goals of creating a prototype medical device that can ingest vitals, **store them**, and securely transmit them.

# 2nd Sprint Description - App Development
During this sprint we will be further developing the sensor programs into services that can be accessed through the MediBuddy app. Our sensors are connected to a Raspberry Pi and in our [[ 1st Sprint ]] we got them to print data to a terminal. This is the information that want to capture but it can be refined for users through a visual interface. This app will use the sensor programs as individual services to be called on and visualized. For visualization we are using a 7" touch screen.
***
* [Milestone](https://github.com/jaredwhichard/Capstone-Website/milestone/4) 
  * [ Push Existing Code to repo ](https://github.com/jaredwhichard/Capstone-Website/issues/51) 
  * [ Refine Max30102 Program as Service ](https://github.com/jaredwhichard/Capstone-Website/issues/52)
  * [ Refine MLX90614 Program as Service ](https://github.com/jaredwhichard/Capstone-Website/issues/53)
  * [ Initiate GUI Interface using Kivy ](https://github.com/jaredwhichard/Capstone-Website/issues/54)
  * [ Create Basic Service link for Pulse ](https://github.com/jaredwhichard/Capstone-Website/issues/55) 
  * [ Create Basic Service link for SP02 ](https://github.com/jaredwhichard/Capstone-Website/issues/56)
  * [ Create Basic Service link for Temperature ](https://github.com/jaredwhichard/Capstone-Website/issues/57)
* Documentation
  * [[ Programmer Consultation Notes  ]]
  * [[ Programing the Kivy Application ]]
  * [[ Sprint Reflection and Chronological Journal  ]]
  * [[ Sprint 1 Demo ]] Video link upon completion

***
### References
While diving into Kivy we have found Codemy.com's YouTube playlist on the subject to be a great resource. Much thanks to them for putting together a high quality free course. [Python GUI's With Kivy](https://youtube.com/playlist?list=PLCC34OHNcOtpz7PJQ7Tv7hqFBP_xDDjqg)

Doug Barnells adaption of the MAX10102 sensor code continues to be a huge asset to us as there is just a degree of computation to interpret data from the sensor that we are thankful we don't need to develop. Their GitHub repository on the subject can be found here: [max30102](https://github.com/doug-burrell/max30102)

Sbbean has also built great code for us to interact with our mlx90614 sensor for collecting temperature. Their GitHub repository on the subject can be found here: [mlx90614](https://github.com/sbbean/mlx90614) 