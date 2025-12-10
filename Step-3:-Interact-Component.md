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

Bir actörü etkileşimli yapmak için actörünüzün blueprint sınıfını açın ve class settings butonuna basın

<img width="600" height="486" alt="image" src="https://github.com/user-attachments/assets/f8f896a1-81d6-4897-b959-6ac236d6ce9b" />

Açılan details panelinden ınterfaces bölümünü bulup Implemented Interfaces kategorisindeki add butonuna basın çıkan arama kutusuna InteractInterface yazın burda çıkan InteractInterface sınıfını seçin

<img width="600" height="294" alt="image" src="https://github.com/user-attachments/assets/3350b4c2-0c75-4ae8-8702-65310d3cc5a5" />

Actörünüzün sol tarafında fonksiyonlar bölümünün altında Interfaces bölümüne interact sistemine ait fonksiyonlar eklenecektir

Sarı fonksiyonlar tetiklenebilir eventler
Gri olanlar çağrılabilir bilgi tutan fonksiyonlar

<img width="600" height="452" alt="image" src="https://github.com/user-attachments/assets/15c42314-1fb7-44de-99a1-c1d321181d1e" />

İlk yapmamız gereken "Can Interact" fonksiyonuna çift tıklayıp etkileşim durumunu açmak

<img width="600" height="448" alt="image" src="https://github.com/user-attachments/assets/2aed1865-0f1e-4c85-9620-5198aa9f5203" />

Şimdi "Get Interact Display Info" fonksiyonuna çift tıklayıp Actörün bilgilerini doldurabiliriz 

Önce return valueden Make Interact Display Info çekelim buraya sağ tıklayıp değişkende oluşturabilirsiniz

<img width="600" height="479" alt="image" src="https://github.com/user-attachments/assets/e0979925-51ba-498c-b36f-2117cc38fd52" />

Burda actörünüz bir envanter itemi ise envanter datasını çekip bağlayabilirsiniz

Bir item iconu ekleyebilirsiniz item iconu yoksa tuş iconuda ekleyebilirsiniz tasarım tamamen size ait 
İtem ismi ve item hakkında bilgi ekleyebilirsiniz
İnteract Tipi "Press" yaparsanız hızlı etkileşimli bir actörünüz olur İnteract Tipini "hold" yaparsanız WBP_HUD_Interact bunu algılayıp etkileşim sistemi için progress barı aktifleşitrecektir

<img width="591" height="532" alt="image" src="https://github.com/user-attachments/assets/a07bcbc9-0850-4d75-9b23-fa0fea504046" />

Şimdi Eventlere geçelim Sarı renkli eventlere çift tıklarsanız eventler otomatik event grapınıza eklenir

Burda ınteract Eventi karakterimizde bağladığımız "Interact Action" fonksiyonunun karşılığıdır
On Focus Start Actöre baktığınızda tetiklenir
On Focus End Actöre bakmayı bıraktığınızda tetiklenir

Bunları kendi proje fikrinize göre kullanabilirsiniz

On Focus Start ve On Focus End multiplayerda sadece oyuncunun kendisinde tetiklenir suncuya bilgi iletmez eğer iletmesini istiyorsanız bir multicast eventi bağlamanız gerekiyor

Interact Eventi ise sunucu tarafından tetikleniyor

<img width="630" height="403" alt="image" src="https://github.com/user-attachments/assets/09a189e5-1a4c-4694-9131-c987c1c3e968" />


***


> [!TIP]  
> **Pluginde tüm bu sistemler için örnek actörler mevcut**

<img width="595" height="301" alt="image" src="https://github.com/user-attachments/assets/e6c3c436-c3ce-4eb8-8c59-0e0453e9f51c" />


