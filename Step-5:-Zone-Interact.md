**Zone Interact System**


***

The Zone Interact System in this project was inspired by the games **ARC Rider** and **7 Days to Die**.

In *7 Days to Die*, when you approach certain special houses, the game displays information such as the difficulty level of the building and who it belongs to.
A similar mechanic exists in *ARC Rider*: when you enter a region, a notification appears on the left side of the screen informing you that you have entered area **A**, or a similar message.


By adding my own ideas, I adapted the system to be suitable for any game project.

This Zone Interact system can notify the player when a region has been discovered.
It can trigger a save action, grant one-time XP to the player entering the zone, or be expanded with many different mechanics such as timed teleport activation, defending an area for a set duration, and more.

We also added options such as whether the zone should be triggered **only by the server** or **by any player**, giving developers full flexibility in how they want to use the system.

Let's start by looking at the setup.

We have already included a sample actor for you.

<img width="650" height="291" alt="image" src="https://github.com/user-attachments/assets/6f3bfc37-34fb-4b9c-a7da-a71cef738abd" />

But if you want to create your own custom actor, right-click in the **Content** browser and select **Blueprint Class**.

<img width="650" height="382" alt="image" src="https://github.com/user-attachments/assets/a804854d-2597-49e9-bf28-6b58341d54b4" />

In the **All Classes** search box, type **ZoneInteract** and select the ZoneInteract class that appears.

<img width="650" height="356" alt="image" src="https://github.com/user-attachments/assets/28e8b951-ab02-46b8-8e62-9546984fb0bb" />

Open the Zone Interact actor you created and go to the **Class Settings** panel.

Here you can configure:

### **Collision Component Class**

Determines the collision shape of the zone.
You can choose whether this region will use a **Box Collision** or a **Sphere Collision**.

### **Size**

Allows you to adjust the size of the zone.

### **Zone Row Handle**

From this section, you can configure all settings related to this zone.

<img width="650" height="327" alt="image" src="https://github.com/user-attachments/assets/713b2213-6193-46df-b715-72901f3ed75d" />

We have provided a sample Data Table structure for configuring zone settings.
To keep things simple, you can create a separate Data Table for each map if you prefer.
However, all Data Tables must be created using the **ZoneData** class.

<img width="650" height="403" alt="image" src="https://github.com/user-attachments/assets/7baea186-9ce3-4a2e-ac97-e00e0bde98f7" />


The Zone Interact setup is now complete, so let's talk about the **DT_InteractZoneData** settings.

### **Zone Name**

Allows you to give the zone a name.
Example: *Swamp Area*

### **Behaviour**

Defines the type of the zone.
There are 3 main behavior types.

### **Start Authority**

A multiplayer-specific option.
Determines whether the zone can be triggered **only by the server** or **by any player**.

### **Zone Audio**

Plays a sound when the player enters the zone.

### **Zone Icon**

Allows you to assign an icon representing the zone.

### **XPPoint**

Grants the player a **one-time XP reward** upon entering the zone (if your game supports XP progression).

### **Zone Difficulty Level**

Allows you to set the difficulty level of the zone.

### **Discovery Message**

The message shown to the player when they enter the zone.
Example: *You have entered the Swamp Area…*

### **Remove Mode**

Controls whether the zone should be removed after it is triggered.
You can choose whether it:

* Cannot be removed,
* Is removed for **everyone**,
* Is removed **only for the player who triggered it**.

If the zone is removed **only for the triggering player**, then the zone actor **must not be replicated**.

### **Zone Reset Delay**

If the zone is not removed after activation, this determines how long it must wait before it can be triggered again.

* **0.0** → The zone can be triggered repeatedly without delay.
* **10 seconds** → After triggering, the zone cannot be triggered again for 10 seconds by any player who enters it.

### **Cooldown Duration**

If the zone is triggered using a countdown, this value determines how many seconds must pass before activation occurs.

### **Active UI**

Specifies whether the zone should send messages to the UI.
If disabled, the zone will not display any UI messages.

### **Cooldown Start Message**

The message shown to the player when the countdown begins.
Example: *Defend the Swamp Area.*

### **Cooldown End Message**

The message shown to the player after the countdown finishes.
Example: *You have successfully defended the Swamp Area.*

### **Leave Reset Delay**

Allows you to define a timer that resets the zone after the player leaves it.
Example: If the player does not re-enter the zone within **10 seconds**, the zone will reset.

### **Leave Warning Start Message**

The message shown when the player leaves the zone and the reset timer begins.
Example: *If you do not return to the zone within 10 seconds, it will reset.*

### **Leave Warning Timeout Message**

The message shown when the reset timer expires and the zone is reset.
Example: *You failed — the zone was not successfully defended.*

<img width="650" height="685" alt="image" src="https://github.com/user-attachments/assets/20d1f0f9-2129-4737-8973-215c97d3d30d" />

The setup of the Zone Interact System is simple, and if you have any questions, feel free to contact us.

