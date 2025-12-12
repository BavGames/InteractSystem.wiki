**Inspect System**

***

To set up the Inspect System, start by selecting the **Interact Component** that we previously added to your Character blueprint class.

<img width="600" height="440" alt="image" src="https://github.com/user-attachments/assets/a9da96ef-d379-4022-8b89-28a87b4c7cd8" />

In the Details panel:

* Enable the **Use Inspector System** option,
* Then, under **Inspect Actor Class**, select **BP_InspectActor**.

<img width="600" height="266" alt="image" src="https://github.com/user-attachments/assets/c0917e3b-b37d-44f6-9e3f-8531bbe58fc4" />

From this point on, all that remains is to implement the nodes shown in the images inside the **Event Graph** of your Character blueprint class.
This completes the setup of the Inspect System.

<img width="1154" height="290" alt="image" src="https://github.com/user-attachments/assets/34c58c91-bc04-4bc7-9395-5b91c824edb6" />

Now let’s make an actor inspectable.
Earlier, we added **InteractInterfaces** to one of our actors.
Open that actor and double-click the **Get Interact Display Info** function.

<img width="600" height="244" alt="image" src="https://github.com/user-attachments/assets/e0b548ea-4775-415a-a2cb-eee85565118c" />

Set the **Inspect State** value to **Enabled** here.

<img width="600" height="493" alt="image" src="https://github.com/user-attachments/assets/1c494597-bfdd-4a96-a579-b4c1c48c6c87" />

You can select a static mesh to display, or if your actor already contains a static mesh, you can assign that mesh directly to the inspect system.

<img width="600" height="495" alt="image" src="https://github.com/user-attachments/assets/0f7c9322-9740-4ffe-8db0-735832e2e258" />

If desired, you can add a description about the actor (this will be displayed to the player in the UI).
Your actor is now fully configured to be inspectable.

<img width="600" height="457" alt="image" src="https://github.com/user-attachments/assets/0e952327-0598-4188-b815-11880b76a247" />

If you want, you can customize the controls for the inspection panel.

Open the **BP_InspectActor** class located in:
`/Plugins/InteractSystem/Blueprints/Actors/`

<img width="600" height="238" alt="image" src="https://github.com/user-attachments/assets/ea69cf6e-89ac-4fe7-a7c9-a08c787b9d14" />

The input and interaction settings are implemented in the **Graph Panel** using Blueprint logic.

<img width="600" height="463" alt="image" src="https://github.com/user-attachments/assets/413b79bb-3514-4208-a743-730139d6b9cb" />

Rotation, movement, zooming, and other settings are available in the **Details** panel, where you can adjust them freely to fit the needs of your project.

<img width="600" height="477" alt="image" src="https://github.com/user-attachments/assets/250e11cd-c124-4355-8664-a7edbde8812c" />

Example **Inspect Actors** can be found in the folders below.

<img width="565" height="292" alt="image" src="https://github.com/user-attachments/assets/ee613e02-a519-4691-ab49-a9532f1eedb1" />

