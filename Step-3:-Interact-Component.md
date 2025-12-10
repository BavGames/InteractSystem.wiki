**Interact Component**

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

Component Settings
