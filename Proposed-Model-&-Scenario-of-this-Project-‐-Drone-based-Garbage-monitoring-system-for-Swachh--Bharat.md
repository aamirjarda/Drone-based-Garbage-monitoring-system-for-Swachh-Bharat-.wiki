# Proposed Model 

> Our PM Narendra Modi has started Swatch Bharat initiative in order to clean India, as an Indian  I wanted to take part in this initiative, so I decided to work on something that help India make  clean. India is a country where population is big problem so cleaning of streets, assisting workers  to clean the streets is very difficult, instead of controlling it manually the control should be  automatic. 

## Problems in present Scenario

1. Massive Garbage across street,  
2. Because of corruption no proper construction of road (path-hole),  
3. No proper monitoring of workers,  
4. Complains about dirtiness in streets. 

* So many diseases spread across India due to waste problem, waste is dumped in streets where no  one cared to pick up the waste and clean the streets. So this project will help municipality to  address the issues related to waste and cleansing. This project will be automated less amount or  no amount manpower will be needed, also this project will be fully accurate and efficient.

* All sorts of disease-causing bugs found in the faces of infected people find their way into our  bodies through contaminated soil handled by infected people, these problems occur due to dirty  streets. Proper disposal of solid waste helps to reduce the collection of water in discarded  articles, some of the diseases can be stamped out with improved sanitation is Cholera, Hepatitis,  Malaria, Scabies, Dengue, etc.

* Due to this project government can be able to clean the streets and reduce the risk of health  problems occurs due to this problem. It will also detect the potholes on roads so that it will be  easy for the government to look into the problems without wasting time.

> Prime Minister Narendra Modi said that India with one of the most tech-friendly populations, was best placed to leverage power of technology and leapfrog into future. He said the country is  the hot-spot of digital innovation across all sectors. It not only has a growing number of  innovative entrepreneurs but also a growing market for tech innovations, he told many things  about digital India, so it’s time we adapt these technologies and make India proud in front of the world. 

* The World Health Organization (WHO) says, “Unhygienic conditions and practices at the household level create a dangerous environment with immediate health risk to children. Also,  lack of sanitation facilities in schools helps transmit diseases. Sanitation interventions, technical  and managerial, are badly needed in all areas in houses, schools, and within the community at  large. These must be accompanied by the necessary behavioral changes in the child and adult  populations, which pose a formidable hygiene education challenge to the health sector.” 
 
> The WHO report adds: “Further work on the evidence base, specifically targeting children, is  required across the spectrum of sanitation, hygiene and behavioral interventions to reduce  infectious diseases with an environmental aetiology.
 
* Government suffers from shortages of manpower, and in such circumstances, drones can make  things easier for us. Presently, we have to rely on verbal versions of the supervisors about the  area cleaned or amount of garbage removed from various places. But by using the images of  drone we can get a clear picture and check corruption to some extent. So if we use drones to take  control over the cities and to find waste and potholes, the task will be lot easier for the  government of India. 

* The main idea is to fly the drone at particular time over the city and take the dirty photos of the  streets and we will already have the clean photos of the streets. We will set the trajectory of the  drone so it can fly automatically and after getting the desired images the other device may be  raspberry pi or drone will compare the photos and tell the level of the dirtiness by detecting the  garbage and after knowing the dirtiness of the streets the system will message to the worker to  clean the particular street. This system will have bigger impact on society as the streets will  much clean and monitoring or assisting the workers will much easy, below is the system design.

## Steps involved in this proposal is given below, 

1. Drone will fly across the street at appoint time. 
2. Fly on configured waypoint. 
3. Taking photos along with GPS location. 
4. Drone will come back at control center.
5. Feed photos into the system 
6. Analysis of the images along with tagging. 
7. Notification to concern person. 

## Drone fly across the street 

Drone will fly across the street at appoint time, as given in figure  

![](https://github.com/aamirjarda/Drone-based-Garbage-monitoring-system-for-Swachh-Bharat-/blob/main/wiki_images/Drone%20above%20Street.png)
 
## Fly on Configured Waypoint

* Drone will fly across the street with appointed waypoint generation, algorithm used in waypoint  generation is verifier bee,

* Technology involved: Global Positioning System(GPS), Global Navigation Satellite System (GLONASS).

* Trajectory planning Algorithm: Global Positioning System (GPS), Angle of Arrival(AOA), Received signal strength indication(RSSI), LOCALIZER BEE, VERIFIER BEE. 

* Main algorithm used in waypoint generation is verifier bee.

![](https://github.com/aamirjarda/Drone-based-Garbage-monitoring-system-for-Swachh-Bharat-/blob/main/wiki_images/Verifier%20bee.png)

### We have prior knowledge of the position of the nodes.
  
* We have to impose that the node is reachable by all the waypoints forming the verifiable  triangle that contains it.  
Verifier Bee operates in three phases:  
o Initial path construction  
o Iterative improvement  
o Waypoint reordering 

![](https://github.com/aamirjarda/Drone-based-Garbage-monitoring-system-for-Swachh-Bharat-/blob/main/wiki_images/Waypoint%20Generation.png)

## Taking photos along with GPS location
* Picture taken from drone DJI maverick.

![](https://github.com/aamirjarda/Drone-based-Garbage-monitoring-system-for-Swachh-Bharat-/blob/main/wiki_images/Photo%20taken%20from%20the%20drone.png)

## Notify Concern Party
* After system detects the waste, concern party is notified. Risk elements and rewards of this  project is given below, 

## Risk elements

* Drone will fly across the streets taking the photos and videos every day, but that will  create an issue of public’s privacy, drone will see the things which will breach the  privacy of person.

* There will be multiple drones flying across the streets, so the drones will collide with  each other as well as will collide with buildings, birds, people. So the accurate waypoint  mode will be needed and this features is not available in cheap drones. 

* Drones depend on shortsighted registering models that were not intended to be  profoundly secure, much like IoT gadgets, making them helpless against even normal  gauge programmers. In the event that the automaton crashes, anybody could get to the  memory component inside it and view this information. So the accurate waypoint mode  will be needed and this features is not available in cheap drones.

* Some Drones gather and store information, (for example, video) locally, and this  information is decoded in relatively every case. In the event that the automaton crashes,  anybody could get to the memory component inside it and view this information. 

## Reward Factor 

* The hyperspectral imaging can give data on the area where the waste is arranged, sort and  amount of trash with the goal that measures can be taken instantly to clean them. A  control room will be set up from where the automatons can be observed. 

* Government suffers from shortages of manpower, and in such circumstances, drones can  make things easier for us. Presently, we have to rely on verbal versions of the supervisors  about the area cleaned or amount of garbage removed from various places. But by using  the images of drone we can get a clear picture and check corruption to some extent. 

* As we use the fully automated system, utilization of man power will be more. The cost of this system compared to the cost of manpower needed every day to clean the  streets will be very less. 

* This can be one of the project which makes the city smart and can be used under the  PM’s initiative of Smart City. 

* This will help promote new technology in India, and that will encourage students for  various projects under the part of smart city.

![](https://github.com/aamirjarda/Drone-based-Garbage-monitoring-system-for-Swachh-Bharat-/blob/main/wiki_images/Proposed%20Model.png)

## References

* [1] Drone Path Planning for Secure Positioning and Secure Position Verification By Pericle  Perazzo,Francesco Betti Sorbelli,Mauro Conti 10 nov-2016-IEEE 
* [2] A moving path following approach for trajectory optimization of UAVs: An application for  target tracking of marine vehicles By Alessandro Rucco,A. Pedro Aguiar,Fernando Lobo  Pereira,João Borges de Sousa 31 august-2017 IEEE 
* [3] Optimal Dimensioning and Performance Analysis of Drone-Based Wireless Communications  By Ali Mohammad Hayajneh,Syed Ali Raza Zaidi,Des. C. McLernon,Mounir Ghogho 9 feb 2017-IEEE 
* [4] Designing of self-tuning PID controller for AR drone quadrotor By V. Madhu Babu,Kaushik Das,Swagat Kumar by – January 2017 
* [5] Special Issue on “Theory and Applications of UAV Networks” Published at Elseviar on 2017. 
* [6] Rise of Mini-Drones: Applications and Issues by Zhongli Liu, Zupei Li, Benyaun Liu, Xinwen Fu published at Pamco'15 china on 2015. 
