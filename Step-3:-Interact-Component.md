**Interact Component**

<img width="186" height="26" alt="image" src="https://github.com/user-attachments/assets/46bb8391-8d04-4978-b723-e33200567fe4" />

***

All features are tied to the **Interact Component**, so the first step is to add the **Interact Component** to your **character**.

To add the **Interact Component**, open your character’s Blueprint, go to the **Components panel**, click **Add**, and type **Interact** into the search bar.

Select the **Interact** Component from the list and add it to your character.

<img width="451" height="308" alt="image" src="https://github.com/user-attachments/assets/8c1d6ea3-d967-4e91-a568-904b5e384dde" />

Now, right-click inside your character’s **Event Graph** and type **“Possessed”** into the search bar. Select the **Event Possessed** node.

If you connect this logic to **Event Begin Play**, it may not work correctly after respawn events.
The safest and most reliable method is to start the setup from **Event Possessed**.


<img width="570" height="521" alt="image" src="https://github.com/user-attachments/assets/4eb8a047-6c62-4ad7-8ab0-2f068c06efd3" />

Now drag the **Interact Component** into the Event Graph and call the **Set Owner Character** function from it.

<img width="700" height="332" alt="image" src="https://github.com/user-attachments/assets/ad0da67d-30b9-4435-ab2a-e50f2647491f" />

Connect the function you just called to the **Event Possessed** node.

<img width="700" height="344" alt="image" src="https://github.com/user-attachments/assets/54fd2243-b7c6-45ff-aaf8-98f0453d21dc" />

To set up your interaction key, go to your character’s Event Graph, right-click, and search for F Keyboard (or any key you prefer).
Then select the event for the key you want to use.

<img width="700" height="320" alt="image" src="https://github.com/user-attachments/assets/fbfd2977-9f82-44f5-a3ec-55d413000a96" />

Drag the **Interact Component** into the Event Graph again, then search for **Interact Action** in the function list and select it.

<img width="700" height="364" alt="image" src="https://github.com/user-attachments/assets/c83a9327-160d-4d9a-b58b-c4d4f47fdc03" />

Finally, connect the **Interact Action** function to the key event.

<img width="700" height="294" alt="image" src="https://github.com/user-attachments/assets/ae25143c-006c-4dd7-8370-68e7abe79e3b" />

The component setup is now ready.
Now let’s configure the component settings.

***

> [!TIP]  
> **Component Settings**

Click on the **Interact Component** once from your character’s Components panel.

<img width="600" height="370" alt="image" src="https://github.com/user-attachments/assets/4f3d421c-57ad-43a8-b02a-58182679177a" />

In the right-side **Details** panel, locate the **Interact System** category and find the **Interact Widget Class** section.
Search for **WBP_HUD_Interact**, select the widget that appears, and save your blueprint.

Your **Interact Component** is now fully set up and ready to use.

<img width="600" height="372" alt="image" src="https://github.com/user-attachments/assets/c07d1d86-8fbd-4cf6-a2d8-973cf6fc193c" />

If you wish, you can adjust the other settings to fit your needs:

* **Trace Distance (600):** The interaction range.
* **Trace Interval:** Interaction update frequency (recommended: **0.12**).
* **Trace Channel:** The collision channel used for detecting interactable actors.
  If you have a custom channel, you may select it as well.

If you want to visualize the interaction system, you can enable **Debug Trace**.

***

> [!TIP]  
> **Settings for actors you want to make interactable**

To make an actor interactable, open the blueprint of your actor and click the **Class Settings** button.

<img width="600" height="486" alt="image" src="https://github.com/user-attachments/assets/f8f896a1-81d6-4897-b959-6ac236d6ce9b" />

In the **Details** panel that appears, locate the **Interfaces** section.
Under **Implemented Interfaces**, click **Add**, then type **InteractInterface** into the search box.
Select the **InteractInterface** from the results.

<img width="600" height="294" alt="image" src="https://github.com/user-attachments/assets/3350b4c2-0c75-4ae8-8702-65310d3cc5a5" />

Under the **Functions** section on the left side of your actor’s blueprint, a new **Interfaces** category will appear containing the functions of the Interaction System.

* **Yellow functions** are event functions that will be triggered by the system.
* **Gray functions** are callable functions that provide information to the system.

<img width="600" height="585" alt="image" src="https://github.com/user-attachments/assets/1db74de0-8524-4cf7-8c53-12789854821d" />

The first thing you need to do is double-click the **Can Interact** function and enable the interaction state.

<img width="600" height="448" alt="image" src="https://github.com/user-attachments/assets/2aed1865-0f1e-4c85-9620-5198aa9f5203" />

Now, double-click the **Get Interact Display Info** function so you can fill in the actor’s interaction data.

First, drag off from the **Return Value** pin and create a **Make Interact Display Info** node.
(You can also right-click anywhere in the graph and create it manually.)

<img width="600" height="479" alt="image" src="https://github.com/user-attachments/assets/e0979925-51ba-498c-b36f-2117cc38fd52" />

If your actor is an inventory item, you can pull its inventory data here and connect it to the fields.

You can assign an **item icon**; if there is no item icon, you can also use a **key icon** instead — the visual design is entirely up to you.
You can also set the **item name** and **a short description** about the item.

If you set the **Interact Type** to **“Press”**, the actor will use a quick interaction.
If you set the **Interact Type** to **“Hold”**, `WBP_HUD_Interact` will detect this and automatically enable a **progress bar** for the interaction.

<img width="600" height="532" alt="image" src="https://github.com/user-attachments/assets/a07bcbc9-0850-4d75-9b23-fa0fea504046" />

Now let’s move on to the **Events**.
If you double-click the yellow events, they will automatically be added to your Event Graph.

* **Interact Event** → This is the counterpart of the **“Interact Action”** function you connected on your character.
* **On Focus Start** → Fires when the player looks at the actor.
* **On Focus End** → Fires when the player stops looking at the actor.

You can use these however you want depending on your game design.

**Important (Multiplayer Note):**
`On Focus Start` and `On Focus End` are **only triggered for the local player**. They do **not** send information to the server.
If you need the server to know when focus starts/ends, you must call a **Multicast** or **Server RPC** yourself.

The **Interact Event**, however, **is triggered on the server**.

Now you can drag your actor into the level and start testing it.

<img width="600" height="406" alt="image" src="https://github.com/user-attachments/assets/e5a09ba4-8169-4947-8dca-302d709c1c4c" />


### **Tag-Based Interaction System**

The tag-based interaction system allows you to define separate interactions for each Component (e.g. Mesh, Button, Panel) within a single Actor.

When this system is enabled (**CanUseTag = true**):

* Interaction does not work at the Actor level, but is driven by the Tag on the hit Component.
* Only Component Tags that start with the defined **TagPrefix** (e.g. `btn_`) are considered.

If no valid Tag is found:

* Focus is not started
* Focus end is not triggered
* Interact is not executed
* The old (Actor-based) interaction system does **not** act as a fallback

This allows:

* Elevator buttons
* Vehicle doors
* Control panels
* Multi-part interactive objects

to exist as a single Actor while each part produces different behaviors.

**Summary:**
When **CanUseTag** is enabled, interaction is strictly tag-driven.
If no Tag is present, the system intentionally produces no interaction.

***


> [!NOTE]  
> **The plugin includes **example actors** for all these systems, so you can easily review, test, and adapt them for your own project.**

<img width="600" height="301" alt="image" src="https://github.com/user-attachments/assets/e6c3c436-c3ce-4eb8-8c59-0e0453e9f51c" />


