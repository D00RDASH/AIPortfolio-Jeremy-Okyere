Problem: My team and I needed to ensure our robot could move without falling, walk, change direction, sit, stand, stop on command, and show that at least one sensor works during a live demonstration in front of the class.

Approach: We chose programs listed under Section 3 - Fun Python Project from the docs.sunfounder.com website that we felt meet the requirements for the live demonstration. We chose commands 11, 7, and 4 for the live demonstration. We ran command 11, Play PiDog with Keyboard, to make it sit, stand, walk forward and backwards. Afterwards, we ran command 7, which is face tracking, and command 4, which is called ‘Response’. In response, if you put your hand behind the robot’s head and scratch it, the PiDog makes a happy sound. On the other hand, if you put your hand in front of the robot, it will back away from the hand and make an angry sound. Last, we ran command 11, so we could make the robot do a handshake with us, shake its head, and high-five us.

Results (metrics/visuals): https://drive.google.com/drive/folders/1zftODJbhJv21-n04yq4Tw_IkqAQDTCo1?usp=sharing

How to run (e.g., requirements.txt or environment.yml, commands): You will need your computer terminal and raspberry Pi Software. First, download the software to the robot using a USB-C cord. Afterwards open your computer terminal and connect the computer to the robot wirelessly using SSH@user<#>< your assigned IP Address>. After that you can run commands on it or download your code to the robot and execute it.  

Data access notes: N/A

What you learned / next steps: I learned about how the Raspberry PiDog uses the camera to detect its surroundings and objects including human faces and got to see the robot do certain actions I tell it to using my keyboard from an already-made program.
