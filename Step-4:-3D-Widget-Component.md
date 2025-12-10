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