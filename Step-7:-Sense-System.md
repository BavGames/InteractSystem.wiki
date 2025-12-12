**Sense System**

***

To set up the Sense System, start by selecting the **Interact Component** that we previously added to your Character blueprint class.

<img width="600" height="440" alt="image" src="https://github.com/user-attachments/assets/a9da96ef-d379-4022-8b89-28a87b4c7cd8" />

In the Details panel, enable the **Use Sense** option.

<img width="650" height="288" alt="image" src="https://github.com/user-attachments/assets/18ea3096-f98a-4ac3-8abc-40030681c188" />

In the **Sense Decal Material** section, click the picker and type **M_SenseDecal** into the search box, then select the material that appears.

<img width="650" height="413" alt="image" src="https://github.com/user-attachments/assets/4214f421-a992-4a38-aa69-bc9f965778ce" />

If you want to add a sound effect, you can select one in the **Start Sense Audio** section.

**Sense Life Span** determines the size of the scanning area.
If you want the scan to cover a larger region, you can increase this value.

Next, click the **+** button in the **Sense Object Types** section and select which actor types the system should be able to detect.

<img width="650" height="366" alt="image" src="https://github.com/user-attachments/assets/cd25ee47-a694-4cfa-bd51-8319b2d450bb" />

Now, access your Interact Component in the Blueprint and search for the **Use Sense** function, then bind it to an input key.

<img width="650" height="411" alt="image" src="https://github.com/user-attachments/assets/169725fd-31d7-4821-b6df-466aa3646981" />

The Sense System is now ready.

<img width="650" height="269" alt="image" src="https://github.com/user-attachments/assets/6a26a9d3-1bcf-45bd-b9ec-3f48ae001300" />

If you want, you can also bind the **Use Sense Cooldown** function.
This prevents players from using the system repeatedly without delay.

<img width="650" height="414" alt="image" src="https://github.com/user-attachments/assets/87862e0e-1830-444f-9e79-f38505d7268e" />


***

Now let’s configure the detection settings for the actors.

Open the **InteractActor** Blueprint class we created earlier, and in the **Interfaces** section, double-click the **Use Sense** event.

<img width="650" height="334" alt="image" src="https://github.com/user-attachments/assets/65058d65-8f73-444e-92a6-61e1b0594d35" />

Here, we’ve connected a simple post-process material, but you can use a marker animation or any other custom visual design you prefer.

<img width="900" height="416" alt="image" src="https://github.com/user-attachments/assets/c2bc74ee-933b-4d15-bebb-9adc9847d268" />

To apply the **Post Process** material, you can add a **PostProcessVolume** to your level.

<img width="700" height="535" alt="image" src="https://github.com/user-attachments/assets/5d99a69a-0963-4261-a434-e0bb4baed44d" />

Alternatively, you can add a Post Process component directly to your actor’s Blueprint class.

<img width="700" height="233" alt="image" src="https://github.com/user-attachments/assets/8ab4467d-366c-4c13-9911-7296b568d2be" />

Now select the **PostProcessVolume** you added and assign the material in the Details panel.
We used a simple material named **M_Outline**, but you can customize or improve it as needed for your project.

<img width="700" height="511" alt="image" src="https://github.com/user-attachments/assets/dc0cf028-2025-483c-af8f-211928f01f98" />

That’s all for setting up the Sense System.
You can now drag the actor into the scene and test it.


