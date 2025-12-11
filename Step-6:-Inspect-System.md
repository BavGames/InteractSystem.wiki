**Inspect System**

***

Inspect Systemi kurmak için daha önce Karakter blueprint klasımıza eklediğimiz "Interact Komponenti" seçiyoruz

<img width="600" height="440" alt="image" src="https://github.com/user-attachments/assets/a9da96ef-d379-4022-8b89-28a87b4c7cd8" />

Detaylar panelinden

**Use Inspector System** seçeneğini işaretleyip **Inspect Actor Class** bölümünden **BP_InspectActorü** seçiyoruz

<img width="600" height="266" alt="image" src="https://github.com/user-attachments/assets/c0917e3b-b37d-44f6-9e3f-8531bbe58fc4" />

Bundan sonrası karakter blueprint klasımızın Event Graph panelinde aşağıdaki görsellerdeki kodları uygulamak kalıyor
Inspect Systemin kurulumu burda bitiyor

<img width="1154" height="290" alt="image" src="https://github.com/user-attachments/assets/34c58c91-bc04-4bc7-9395-5b91c824edb6" />

Şimdi bir actörü incelenebilir yapalım Daha önce bir actörümüze InteractInterfaces eklemiştik actörümüzü açıp **Get Interact Display Info** fonksiyonuna çift tıklayalım

<img width="600" height="244" alt="image" src="https://github.com/user-attachments/assets/e0b548ea-4775-415a-a2cb-eee85565118c" />

Burda Inspect State değerini Enabled yapalım

<img width="600" height="493" alt="image" src="https://github.com/user-attachments/assets/1c494597-bfdd-4a96-a579-b4c1c48c6c87" />

Gösterilecek statik mesh seçebilir yada aktörünüzde varsa actörünüze ait statich meshi set edebilirsiniz

<img width="600" height="495" alt="image" src="https://github.com/user-attachments/assets/0f7c9322-9740-4ffe-8db0-735832e2e258" />

Varsa Actör hakkında açıklama ekleyebilirsiniz (Arayüzde kullanıcıya gözükecektir)
Artık bu actör incelenebilir olarak ayarlanmıştır

<img width="600" height="457" alt="image" src="https://github.com/user-attachments/assets/0e952327-0598-4188-b815-11880b76a247" />

Eğer iserseniz inceleme panelinin tuşlarını kendinize göre değiştirebilisiniz
/Plugins/InteractSystem/Blueprints/Actors/ Klasöründen BP_InspectActor Klasını açın

<img width="600" height="238" alt="image" src="https://github.com/user-attachments/assets/ea69cf6e-89ac-4fe7-a7c9-a08c787b9d14" />

Tuş ve etkileşim ayarları Grapt Panelinde blueprint ile yazılmıştır

<img width="600" height="463" alt="image" src="https://github.com/user-attachments/assets/413b79bb-3514-4208-a743-730139d6b9cb" />

Rotasyon Hareket Yaklaştırma ve diğer ayarlar Details panelinde mevcut projenize uygun bir şekilde istediğiniz gibi değiştirebilirsiniz

<img width="600" height="477" alt="image" src="https://github.com/user-attachments/assets/250e11cd-c124-4355-8664-a7edbde8812c" />

Örnek **Inspect Actorler** Aşağıdaki klasörlerde mevcut

<img width="565" height="292" alt="image" src="https://github.com/user-attachments/assets/ee613e02-a519-4691-ab49-a9532f1eedb1" />

