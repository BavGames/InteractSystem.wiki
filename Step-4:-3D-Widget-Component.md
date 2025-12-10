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

### Unreal Engine’in Widget Component’i Gereksiz Draw Call Üretiyor

Standart UWidgetComponent, sahnede sürekli çizilen bir 3D UI elemanıdır.
**Bu şu maliyetleri taşır:**

* Sürekli render edilmesi gereken bir quad/mesh,
* Slate/UMG güncellemeleri,
* World space widget’larında ek draw-call artışı.

Haritada 10–20 Zone bile olsa bu maliyet artmaya başlar.

### Bizim özel çözümümüzde:

Hiçbir widget sahnede çizilmez,

Tüm UI güncellemeleri tek bir widget üzerinden yapılır,

Böylece draw call, overdraw ve render cost tamamen ortadan kalkar.

Bu, özellikle büyük haritalarda ve multiplayer projelerde çok büyük performans avantajı sağlar.

### Unreal’ın Widget Component’i Tick’e Bağımlı

UWidgetComponent screen-space modunda kullanıldığında:

* Tick kapatılamaz, kapatırsan widget görünmez.
* Her widget kendi Tick’ini çalıştırır.
* Çok sayıda widget olduğunda gereksiz CPU yükü oluşur.

Bizim özel widget sistemimizde:

* Tick zorunlu değildir,
* Tüm UI güncellemeleri Subsystem üzerindeki tek bir event/timer ile yapılır,
* Böylece yüzlerce zone bile olsa tek noktadan yönetilir.

Yani çok daha ölçeklenebilir bir yapı elde edilir.

### Sonuç

Özel Widget Component sistemini tercih etmemizin sebebi:

* Tek bir komponent ile hem UI hem etkileşim çözümü
* Draw call ve render maliyetlerini tamamen ortadan kaldırması
* Tick kullanımını tek noktaya indirerek yüksek performans sağlaması
* Multiplayer UI davranışlarının otomatik ve temiz yönetilmesi

Sonuç olarak, Unreal Engine’in standart widget sistemi yerine
daha hafif, daha hızlı, daha temiz ve multiplayer uyumlu bir çözüm geliştirilmiş oldu.


***
<div align="center">

### **$\textcolor{yellow}{💡NASIL\ KULLANILIR💡}$**

</div>
