# ALBERT-Documentation

# CAD STATUS
Albert is a 14-servo animatronic consisting of 12 standard-size servos and 2 micro servos. While Albert is past its first prototype and is fully assembled, certain parts of the current CAD model require updates due to minor feature, sizing, and alignment issues. These tweaks will be addressed in time; meanwhile, any STL files with known issues are marked with "WIP" in the file name. 

Albert's most recent features include his monkey ears and tail. These do not have a standard method of attachment like the other parts of this assembly. Currently, I have Albert's ears glued to the front of the speaker holders on both sides of his head. The tail's "spine" consists of thick wire recycled from a clothes hanger and bent with a bench vise. The tail parts are currently strung onto the wire like beads and glued in place. I will be working on better integrating these parts in the future, along with making Albert more monkey-like. Right now, my focus has been on just creating a functional proof of concept from multiple angles (mechanical, electrical, sofware... lots to do!).

<p align="center">
  <img src="Media/Albert_Looking_Sleepy.jpeg" alt="Albert" width="400">
</p>

# Electrical Architecture
The following diagram illustrates Albert's electrical system. While Avery's is unlikely to change drastically anytime soon, Albert's is still in development. I do have a few interesting notes on progress with Albert as I have been able to get him fully up and moving several times. So far testing has been done in an animatronic control software called "Bottango", but I am looking to move over to Gazebo as I get better at using ROS2. Albert's screen face also works with a simple facial expression node. 

![The Brain(s)](Electrical%20Diagram/Block_Diagram%20(File%20Types)/ALBERT_Electrical.jpg)

# COMMUNITY-ONLY PROJECT NOTICE 

[License: CC BY-NC-SA 4.0](https://creativecommons.org)

This repository is licensed under the **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License**.

*   **Community Use:** You are fully welcome to download, 3D print, modify, and build this robot for personal, educational, or hobby use.
*   **No Selling / No Corporate Use:** No individual may sell kits or parts of this robot, and no corporate entities may manufacture or use these design files for commercial gain.
*   **ShareAlike:** Any remixes or modifications you share must be released under this exact same license.

