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

In the future, I may add options such as choosing whether this widget component represents an **interaction widget**, or if it should function only as an **info/marker widget**.
These options will depend on customer requirements.


**Visibility Mode** -> **Show on overlap** seçerseniz eğer çalışması için ufak bir iki ayar yapmamız gerekiyor.

Öncelikle proje ayarlarına gidiyoruz 

<img width="700" height="388" alt="image" src="https://github.com/user-attachments/assets/2fd678f8-cabc-4e6e-92dd-087a6eacb6cb" />

Proje ayarlarında Engine kategorisinin altında collision panelini açıyoruz

<img width="700" height="350" alt="image" src="https://github.com/user-attachments/assets/67a123d8-28b6-46f8-b73d-738d544ff276" />

Burda Trace Chanel bölümüne New Trace Channel butonuna basıp yeni kanal ekliyoruz

Kanal adı: WidgetTrace
Default Response: Ignore
Daha sonra **Accept **butonuna basıp kaydediyoruz

<img width="700" height="268" alt="image" src="https://github.com/user-attachments/assets/f170b969-7327-485f-9c1c-5037a7829fe5" />

Şimdi plugins bölümünden Insteract System panelini açıyoruz

<img width="700" height="396" alt="image" src="https://github.com/user-attachments/assets/9374e829-4d96-4887-bcc3-12d54b624054" />

Widget Interaction Channel bölümünden oluşturduğumuz trace kanalını seçiyoruz

<img width="700" height="425" alt="image" src="https://github.com/user-attachments/assets/cd597a95-458c-434e-a85a-bf8360a7f9fc" />

Etkileşim sistemi için son olarak karakterimize eklediğimiz "Interact Componentini" seçip "Enable Overlap Widget System" seçeneğini işaretliyoruz
Artık WidgetSphere componentlerimiz etkileşim sistemine dahil edildilmiş olacaktır

<img width="700" height="470" alt="image" src="https://github.com/user-attachments/assets/64a58ea7-d1f7-4e44-9923-a2ef34f37859" />

Widget Componente ait fonksiyonların tanımı

* On Focus Start
> On Focus Start fonksiyonu Interact sistemi için geliştirildi ve Widget Componente eklenen UMarkerWidget içindeki On Focus Start fonksiyonunu çağırır

* On Focus End
> On Focus End fonksiyonu Interact sistemi için geliştirildi ve Widget Componente eklenen UMarkerWidget içindeki On Focus End fonksiyonunu çağırır

* Set Visiblity Widget
> Set Visiblity Widget fonksiyonu Widget Componente eklenen widgetin görünürlüğünü açıp kapatmaya yarar

* Get Widget
> Get Widget fonksiyonu Widget Componente eklenen widgeti çağırır

* Set Widget Data
> Set Widget Data fonksiyonu UMarkerWidget içindeki **DisplayText** **IndicatorBody ** ve **IndicatorArrow** verileri güncellemek için ekledi tamamen multiplayer desteklidir

* Handle Possess for Local Player
> Handle Possess for Local Player fonksiyonu eğer bu componentin sahibi bir karakter ise componente karakteri set etmek için kullanılır ve karakterin içindeki Event Possessed fonksiyonuna bağlanır

* String to Color
> String to Color bir yazının renk karşılığını verir örnek BavGames yazısının karşılığı Kırmızı ise sürekli size kırmızı rengi döndürecektir bunu eklememizin nedeni karakterin içine eklenen widget komponentin örnek vermek gerekirsek **IndicatorBody ** ve **IndicatorArrow** renglerini kullanıcının ismine göre özel olarak belirlemektir

<img width="600" height="607" alt="image" src="https://github.com/user-attachments/assets/0ada0f70-85ec-4fad-b6d0-b3f4750e5dba" />

Aşağıdaki resimde Set Widget Data fonksiyonunun nasıl kullandığını göstermekteyiz 
Marker Widget sınıfından oluşturduğumuz widget blueprint içine **DisplayText** **IndicatorBody ** ve **IndicatorArrow** isminde text ve resim eklediğimizde widget componentiniz bunları otomatik algılayacaktır eklemezseniz algılamaz ama eklemek zorunda değilsiniz oyun projenize bağlı tamamen nasıl kurmak isterseniz öyle kurabilirsiniz

<img width="600" height="303" alt="image" src="https://github.com/user-attachments/assets/e1a8707d-d1c9-4828-adb9-569d707e03bc" />

Aşağıdaki resimde Set Widget Data fonksiyonundan gelen new color nelere işleneceğini seçmeniz için ek bir özelik ekledik

<img width="600" height="345" alt="image" src="https://github.com/user-attachments/assets/a28c17fe-936d-4042-a3cb-47658f0325ba" />

Ayrıca Widget Marker blueprintinden çağırabileceğiniz fonksiyonlar aşağıdadır

<img width="600" height="363" alt="image" src="https://github.com/user-attachments/assets/5ea4693f-0d31-4641-8244-696e354705bc" />



> [!NOTE]  
> **Unutmamanız gereken birşey Yukarda anlatılanlar sadece sistemin kurulumu içindi bütün özelikleri kapsamaz. sistemin bütün özelikleri _Plugins/InteractSystem/Content/ExampleInteractActors/WorldInteract/_ klasöründe hazırladığımız örnek actörlerde bulunmaktadır**

<img width="600" height="249" alt="image" src="https://github.com/user-attachments/assets/a25f97ad-491f-4eb8-bab4-a3943adde33d" />

