**Sense System**

***
Sense Systemi kurmak için daha önce Karakter blueprint klasımıza eklediğimiz "Interact Komponenti" seçiyoruz

<img width="600" height="440" alt="image" src="https://github.com/user-attachments/assets/a9da96ef-d379-4022-8b89-28a87b4c7cd8" />

Detaylar panelinden **Use Sense** seçeneğini işaretleyin

<img width="650" height="288" alt="image" src="https://github.com/user-attachments/assets/18ea3096-f98a-4ac3-8abc-40030681c188" />

**Sense Decal Material** bölümüne basıp aramaya **M_SenseDecal** yazın ve çıkan materyali seçin

<img width="650" height="413" alt="image" src="https://github.com/user-attachments/assets/4214f421-a992-4a38-aa69-bc9f965778ce" />

Eğer ses efekti eklemek isterseniz **Start Sense Audio** bölümüne ses efekti seçebilirsiniz

**Sense Life Span** Tarama alanının büyüklüğünü hesaplar daha fazla alanı taramasını istiyorsanız burdaki değeri artırabilirsiniz

Daha sonra **Sense Object Types** alanındaki + butonuna basip hangi aktör türlerini tarayabileceğini seçin 

<img width="650" height="366" alt="image" src="https://github.com/user-attachments/assets/cd25ee47-a694-4cfa-bd51-8319b2d450bb" />

Şimdi interact componenti ekrana çağırıp **use sense** fonksiyonunu aratıp tuşa bağlayın

<img width="650" height="411" alt="image" src="https://github.com/user-attachments/assets/169725fd-31d7-4821-b6df-466aa3646981" />

Artık sense sistemi hazır

<img width="650" height="269" alt="image" src="https://github.com/user-attachments/assets/6a26a9d3-1bcf-45bd-b9ec-3f48ae001300" />

Eğer isterseniz **Use Sense Cooldown** fonksiyonunuda bağlayabilirsiniz böylece oyuncularınız üst üste bu sistemi kullanamazlar

<img width="650" height="414" alt="image" src="https://github.com/user-attachments/assets/87862e0e-1830-444f-9e79-f38505d7268e" />


***

Şimdi actörlerin algılama ayarlarını yapalım

Daha önce oluşturduğumuz InteractActör blueprint klasınımızı açalım ve ınterfaces bölümünden **Use Sense** eventine çift tıklayalım

<img width="650" height="334" alt="image" src="https://github.com/user-attachments/assets/65058d65-8f73-444e-92a6-61e1b0594d35" />

Burda biz basit post proccess materyali bağladık siz marker animasyon veya değişik bir tasarım uygulayabilirsiniz

<img width="900" height="416" alt="image" src="https://github.com/user-attachments/assets/c2bc74ee-933b-4d15-bebb-9adc9847d268" />

**Post Proccess** materyalini bağlamak için haritaya bir **PostProcessVolume** ekleyebilirsiniz

<img width="700" height="535" alt="image" src="https://github.com/user-attachments/assets/5d99a69a-0963-4261-a434-e0bb4baed44d" />

Yada actörünüzün blueprint klasına post process ekleyebilirsiniz

<img width="700" height="233" alt="image" src="https://github.com/user-attachments/assets/8ab4467d-366c-4c13-9911-7296b568d2be" />

Şimdi eklediğiniz PostProcessVolümeyi seçip detaylar paneline materyal ekleyin biz basit **M_Outline** adında bir materyal ekledik siz bunu kendinize göre geliştirebilirsiniz

<img width="700" height="511" alt="image" src="https://github.com/user-attachments/assets/dc0cf028-2025-483c-af8f-211928f01f98" />

Sense sisteminin kurulumu bu kadar artık actörü sahneye sürükleyip test edebilirsiniz

