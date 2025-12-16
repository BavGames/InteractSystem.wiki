**Widget Component**

<img width="233" height="26" alt="image" src="https://github.com/user-attachments/assets/5cd18c1f-e466-473e-b4b8-1c05bf504a0b" />

***

[All features are tied to the **Interact Component**, so the first step is to add the **Interact Component** to your **character**.](https://github.com/BavGames/InteractSystem/wiki/Step-3:-Interact-Component)

**Let’s briefly talk about the Widget Component, since it is a custom component, and explain why we chose to use a custom Widget Component:**


In this project, instead of using Unreal Engine’s standard **UWidgetComponent**, we chose to implement our own custom **Interact Widget Component** system. The main reasons for this decision are performance and ease of use.

No need for an extra Collision Component

The **UWidgetComponent** itself does not include an interaction area.
If we had used it, we would have needed to create:

* A separate Sphere or Box Collision Component
* A separate Widget Component

**Our custom component:**

It combines the **Widget** and the **Interaction Component** in a single place.

It eliminates unnecessary component clutter.

It provides a cleaner overall architecture.

### Unreal Engine’s Widget Component Generates Unnecessary Draw Calls

The standard **UWidgetComponent** is a 3D UI element that is continuously drawn in the scene.
**This comes with several costs:**

* A quad/mesh that must be rendered every frame,
* Ongoing Slate/UMG updates,
* Additional draw-call overhead for world-space widgets.

Even with just 10–20 Widget in the level, these costs start to add up.

### In our custom solution:

* No widget is ever rendered directly in the scene,
* All UI updates are handled through a single widget,
* As a result, draw calls, overdraw, and render cost are completely eliminated.

This provides a significant performance advantage, especially in large maps or multiplayer projects.

### **Unreal’s Widget Component Depends on Tick**

When **UWidgetComponent** is used in screen-space mode:

* Tick cannot be disabled; if you disable it, the widget becomes invisible.
* Each widget runs its own Tick function.
* With many widgets in the level, this creates unnecessary CPU overhead.


In our custom widget system:

* Tick is not required,
* All UI updates are handled through a single event or timer within the Subsystem,
* This allows even hundreds of zones to be managed efficiently from one central point.

This results in a much more scalable structure.

### **Conclusion**

The reasons we chose to use a custom Widget Component system are:

* A single component handles both UI and interaction,
* It completely removes draw call and render overhead,
* It centralizes Tick usage, resulting in higher performance,
* It provides clean and automatic handling of multiplayer UI behavior.

As a result, we created a solution that is lighter, faster, cleaner, and fully multiplayer-friendly compared to Unreal Engine’s standard widget system.


***

<div align="center">

### **$\textcolor{yellow}{💡HOW\ TO\ USE💡}$**

</div>

***

To use the Widget Component, open your **Actor class** or **Character class** blueprint, go to the Components panel, click the **Add** button, and type **Widget Sphere** into the search box.
Then, select the component from the list to add it to your class.

<img width="700" height="316" alt="image" src="https://github.com/user-attachments/assets/5813241b-0d56-4bee-975f-9a8a8361a8d0" />

You can select the **Widget Sphere Component** and adjust its settings from the **Details** panel on the right.

### **Marker Widget Class**

The widget to be displayed. (Only the custom *“Marker Widget”* class is supported.)

### **Screen Mode**

Determines whether the widget can move off-screen.
If set to **Clamp to Screen**, the widget will remain fixed to the screen edges.

### **Visibility Mode**

Controls when the widget becomes visible:

* **Show on Overlap** – Visible only when you are close to the widget.
* **Show on Focus** – Visible only when you look directly at the widget.
* **Basic UMG** – Always visible.

### **Hide from Owner Player**

If enabled, the owning player will not see this widget.
(This mode was added for nameplates and health bars that appear above characters’ heads.)

### **Distance Visibility Mode**

Controls visibility based on distance.
For example, if **Min Distance** is set to 500 and your distance to the widget becomes 499, the widget will become hidden.

These modes also include additional advanced features, but here we only covered the basic setup.
At the bottom of the page, I will include information about the example files I prepared for this system.
Those files contain the full configuration covering every feature.

Your Widget Component setup is now complete.


<img width="700" height="387" alt="image" src="https://github.com/user-attachments/assets/66af6e15-610f-4ab2-9df0-82ca1b264d3a" />

When you add this Widget Component to an actor, the interact system will start detecting this widget instead of the default fixed interaction UI.
Because of this, the standard interaction panel that appears on the screen will no longer be triggered.

So:

* If you want to **use the default interaction UI**, **do not** add this Widget Component to your item.
* If you want to **replace the default fixed interaction UI** with this custom Widget Component, simply add the component to your actor — that’s all you need to do.

Update:
If the newly added Disable Interact System option is enabled, the InteractComponent will no longer detect this widget component, and the widget will appear in the world only as a marker or a regular widget.

<img width="700" height="321" alt="image" src="https://github.com/user-attachments/assets/1090e55b-3616-4b80-aba5-e81a4c311a71" />


If you set **Visibility Mode → Show on Overlap**, a few small adjustments are required for it to work correctly.

First, go to your **Project Settings**.

<img width="700" height="388" alt="image" src="https://github.com/user-attachments/assets/2fd678f8-cabc-4e6e-92dd-087a6eacb6cb" />


In the Project Settings, open the **Collision** panel under the **Engine** category.

<img width="700" height="350" alt="image" src="https://github.com/user-attachments/assets/67a123d8-28b6-46f8-b73d-738d544ff276" />


In the **Trace Channels** section, click the **New Trace Channel** button to create a new channel.

* **Channel Name:** `WidgetTrace`
* **Default Response:** `Ignore`

After setting these, click **Accept** to save the new channel.


<img width="700" height="268" alt="image" src="https://github.com/user-attachments/assets/f170b969-7327-485f-9c1c-5037a7829fe5" />


Now, open the **Interact System** panel from the **Plugins** section.


<img width="700" height="396" alt="image" src="https://github.com/user-attachments/assets/9374e829-4d96-4887-bcc3-12d54b624054" />


From the **Widget Interaction Channel** section, select the trace channel we just created.

<img width="700" height="425" alt="image" src="https://github.com/user-attachments/assets/cd597a95-458c-434e-a85a-bf8360a7f9fc" />


Finally, select the **Interact Component** that you added to your character and enable the **Enable Overlap Widget System** option.
At this point, all **WidgetSphere** components in your project will be included in the interaction system.


<img width="700" height="470" alt="image" src="https://github.com/user-attachments/assets/64a58ea7-d1f7-4e44-9923-a2ef34f37859" />


## **Function Descriptions for the Widget Component**

### **• On Focus Start**

> The *On Focus Start* function was developed for the Interact System.
> It calls the **On Focus Start** function inside the **UMarkerWidget** assigned to this Widget Component.

---

### **• On Focus End**

> The *On Focus End* function was developed for the Interact System.
> It calls the **On Focus End** function inside the **UMarkerWidget** assigned to this Widget Component.

---

### **• Set Visibility Widget**

> The *Set Visibility Widget* function is used to toggle the visibility of the widget assigned to the Widget Component.

---

### **• Get Widget**

> The *Get Widget* function returns the widget associated with this Widget Component.

---

### **• Set Widget Data**

> The *Set Widget Data* function updates the **DisplayText**, **IndicatorBody**, and **IndicatorArrow** properties inside the **UMarkerWidget**.
> This function is fully multiplayer-supported.

---

### **• Handle Possess for Local Player**

> The *Handle Possess for Local Player* function is used when the owner of this component is a character.
> It sets the character reference and binds to the character’s **Event Possessed** function.

---

### **• String to Color**

> The *String to Color* function returns a color based on a given string.
> For example, if the name *“BavGames”* is mapped to the color **Red**, this function will always return the same color for that string.
> This is primarily used to assign unique colors—such as **IndicatorBody** and **IndicatorArrow**—based on the player’s name when the Widget Component is added to player characters.


<img width="600" height="607" alt="image" src="https://github.com/user-attachments/assets/0ada0f70-85ec-4fad-b6d0-b3f4750e5dba" />


In the image below, we show how the **Set Widget Data** function is used.
When you create a widget blueprint based on the **Marker Widget** class and add variables or UI elements named **DisplayText**, **IndicatorBody**, and **IndicatorArrow**, the Widget Component will automatically detect them.
If you do not add these elements, the component will simply ignore them — adding them is optional and fully depends on how you want to structure your game project.

<img width="600" height="303" alt="image" src="https://github.com/user-attachments/assets/e1a8707d-d1c9-4828-adb9-569d707e03bc" />


In the image below, we added an additional feature that lets you choose where the **New Color** coming from the **Set Widget Data** function will be applied.

<img width="600" height="345" alt="image" src="https://github.com/user-attachments/assets/a28c17fe-936d-4042-a3cb-47658f0325ba" />


Additionally, the functions you can call from the **Widget Marker** blueprint are listed below:

<img width="600" height="363" alt="image" src="https://github.com/user-attachments/assets/5ea4693f-0d31-4641-8244-696e354705bc" />


> [!NOTE]
> **Keep in mind that the explanations above cover only the setup of the system and do not include all available features.
> All features of the system can be found in the example actors located in:**
> *`Plugins/InteractSystem/Content/ExampleInteractActors/WorldInteract/`*

<img width="600" height="249" alt="image" src="https://github.com/user-attachments/assets/a25f97ad-491f-4eb8-bab4-a3943adde33d" />

