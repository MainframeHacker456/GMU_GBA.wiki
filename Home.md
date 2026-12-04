Welcome to the GMU_GBA wiki!

Here's a video showing how the user may interact with emulator: https://www.youtube.com/watch?v=C614mx1Gi9U

# User Story Board Diagram
<img width="712" height="637" alt="image" src="https://github.com/user-attachments/assets/f194c336-b174-4aad-bf20-e39cd0301ee3" />
<img width="1817" height="771" alt="Story Board" src="https://github.com/user-attachments/assets/ef269089-fdf6-4779-ba80-5ebabbfce424" />

# Revised Use Case Diagram Sprint 1 
<img width="258" height="500" alt="image" src="https://github.com/user-attachments/assets/635ea52b-c44a-4c8d-a54c-6ac4277b0176" />
<img width="722" height="499" alt="image" src="https://github.com/user-attachments/assets/850f5cf1-4c89-40ca-b803-a8243ed2425f" />
<img width="1920" height="1080" alt="Untitled" src="https://github.com/user-attachments/assets/3f8ef3bc-ae98-4e0e-a82c-e2c132d7282d" />


# Implementation Summary

We are using C and Win32 to implement the UI features.

***Current feature: Controller input with User Interface***
Full feature list:
* Controller input
* Save files
* pausing
* fast forwarding
* Color processing

Challenges: We had a very rough time choosing a compatible GUI that works with SDL2, but we eventually narrowed down to the Win32 API, since it works directly with the actual window and SDL can pass events to it seamlessly.

## Change log

### Requirements:
* Slight modifications to architecture as we have decided to also add keyboard remapping to our program.This occurred November 5th when we realized how uncomfortable to current keyboard mappings were and we revised our oversight. Due to how tall the task was, we had to further allocate the work to group members.

## Technologies Used
1. Win32-Our GUI and front end
2. SQLite-Database for our Keyboard mappings
3. C-Main programming language for all software
4. SDL2-Video front-end and event handler
5. SDLController-Handles controller remapping,input, and connection

## Contributions
* We divided the work into two groups: team keyboard remapping and team controller remapping
* Keyboard remapping: 50% Temuulen(on_key_remap()) 50% Donald (SQLite database and mappings storage)
* Controller Remapping: 50% Daryl (configure_controller(), on_controller_remap()) 50% Ehsanul (Menu layout, and buttons logic)
* Sarvar design decisions
## Software reuse:
We used parts from the original emulator template including, video.h, timer.h, io.h from the original author: @gdkchan
* It helped us with speeding up our development process and allowed us to work on user features rather than working on something different.
We also used tutorials for the Win32 API: https://www.youtube.com/watch?v=8GCvZs55mEM
* It helped us get started on working on our front end and how to actual take our backend and connect it to serve the user's UI needs.
#Endgame

##12/3/2026

##Change log:
*The only change we had to our architecture is that we now allocate memory for in game save states. We realized that we needed to find a way for the user to continue their game even after they close it so we developed the model for our save files and we implemented it.

## Technology used:
* No changes from previous.

## Contributions:

* Ehsanul: Full screen options.
* Daryl: Save states.
* Temuulen: Fast forwarding.
* Donald: Database.
* Sarvar: Design decisions.

## Software Reuse:
* No changes from previous.

## Agreement minutes with the GTA:
* We agreed to work on save files/states with the guidance of the TA and to allow us to fully flesh out the feature, we deciding to work on that alone. We had to abandon the AI feature to meet the sprint deadline.


<img width="1072" height="781" alt="image" src="https://github.com/user-attachments/assets/526fe309-fb17-4f0d-9463-b8d4a3269d1c" />

<img width="1076" height="783" alt="image" src="https://github.com/user-attachments/assets/e8048358-c474-4108-ac92-1fe6eef77474" />
<img width="1078" height="776" alt="image" src="https://github.com/user-attachments/assets/ece5d779-1695-470a-bce0-11da0da19bb3" />

## Takeaways from UX design, software design and implementation:
As you can see in each of the three screenshots, the game supports optional fullscreen output, controller input along with customization options in our menu. It also supports save states.It was actually during the design phase that we realized that we needed controller input and save states because we failed to to put those features that a user would expect in an emulator, so we made changes. It was during the UX design phase where we refined our software. We added straight forward menus with feedback upon success thanks to those design principles.

# What's Next?
We want to continue to work on the emulator and add many more QOL features. 

