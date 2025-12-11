**Zone Interact System**


***

Zone Interact Sistemi bu projeye **ARC Rider** ve **7 Days to Die** oyunlarından ilham alınarak yapılmıştır

7 Days to Die oyununda bazı özel evlere yaklaştığınızda evin zorluk seviyesi ve kime ait olduğunu gösteren bilgiler verir benzer bir durum ARC Rider oyunundada var bir bölgeye girdiğinizde sol taraftan bir bildirim gözükür ve a bölgesine giriş yaptınız gibi bir uyarı verir

Kendi fikirlerimide ekleyerek her oyun projesine uygun hale getirdim

Bu zone interact bir bölgenin keşfedildiğini kullanıcıya bildirebilir
Oyunu kaydetirebilir
Bölgeye giren oyuncuya tek seferlik xp verebilir
Geri sayımlı teleport kapı açma belirli bir süre içinde bölgeyi savunma gibi farklı faklı fikirlerle geliştirebilirsiniz Bölgeyi sadece sunucumu tetikleyebilir yoksa herhangi bir kullanıcımı tetikleyebilir gibi özelliklerle donattık

Gelin ilk başta kurulumuna bakalım

Biz zaten sizin için örnek bir tane actör ekledik

<img width="650" height="291" alt="image" src="https://github.com/user-attachments/assets/6f3bfc37-34fb-4b9c-a7da-a71cef738abd" />

Ama kendi özel actörünüzü oluşturmak isterseniz eğer Content bölümüne farenin sağ tuşuna basarak Blueprint Classı seçin

<img width="650" height="382" alt="image" src="https://github.com/user-attachments/assets/a804854d-2597-49e9-bf28-6b58341d54b4" />

All class arama bölümüne **ZoneInteract** Yazıp çıkan ZoneInteract classını seçin

<img width="650" height="356" alt="image" src="https://github.com/user-attachments/assets/28e8b951-ab02-46b8-8e62-9546984fb0bb" />

Oluşturduğunuz zone interact actörünüzü açıp class setings paneline gidin
Burda 
Collision Component Class: Bu bölgenin Collision yapısnının ne olacağını belirler bu bölge bir box Collisionmü olacak yoksa Sphere Collisionmü olacak onu seçin
Size bölümünden: Bölgenin büyüklüğünü ayarlayabilirsiniz
Zone Row Handle: Bölümünden bu bölgenin ayarlarını yapabilirsiniz

<img width="650" height="327" alt="image" src="https://github.com/user-attachments/assets/713b2213-6193-46df-b715-72901f3ed75d" />

Bölge ayarları için örnek olarak hazırladığımız data table yapımız mevcut siz karmaşık olmasın diye her harita için farklı bir data table kurabilirsiniz ama bu data tableler sadece "ZoneData" clasından yaratılmalıdır

<img width="650" height="407" alt="image" src="https://github.com/user-attachments/assets/7c4ff163-cc06-4c85-9413-0b66edd7f693" />

Zone Interact Kurulumu bitti şimdi "DT_ZonesData" ayarlarından bahsedelim

Zone Name: Bölge adını verebilirsiniz örnek: Bataklık bölgesi
Behaviour: Bu bölgenin türünü belirleyebilirsiniz 3 ana tür var
Start Authority: Multiplayer için geçerli bir seçenektir bu bölge sadece sunucu olan kullanıcı ilemi tetiklebilir yada herkes tetikleyebilir

Zone Audio: Bölgeye girince ses çaldırabilirsiniz
Zone Icon: Bölheye ait bir icon ekleyebilirsiniz
XPPoint: Bölgeye giren oyuncuya oyun boyunca sadece tek seferlik Puan verebilirsiniz sizin oyun projenizde varsa tabi
Zone Difficulty Level: bölgenin zorluk seviyesini ayarlayabilirsiniz

Discovery Message: Bölgeye giren oyuncuya gösterilecek mesaj örnek: Bataklık bölgesine girdiniz...
Remove Mode: Bölge tetiklendikten sonra silinebilirmi silinemezmi silinecekse kimlerden silinecek herkestenmi sadece bölgeye giren oyuncudanmı silinecek eğer sadece giren bölgeye giren oyuncudan silinecekse bu bölgenin replicated seçeneği kapalı olmalıdır
Zone Reset Delay: Bölgeye silinmeyecekse ne zaman tekrar tetiklenebilir 0.0 seçerseniz üst üste tetiklenebilir 10 saniye seçerseniz 10 saniye boyunca bu bölge bir daha giren oyuncu tarafından tetiklenemez

Cooldown Duration: bu bölge bir geri sayım ile tetiklenecekse kaç saniye sonra tetikleneceğini belirler
Active UI: bu bölgenin aşağıdaki bütün mesajları arayüze gönderilecekmi yoksa bu bölge bir arayüz mesajı içermiyormu onu belirler
Cooldown Start Message: bölgeye giren oyuncuya gösterilecek mesaj örnek: Bataklık bölgesini savun
Cooldown End Message: belirtilen süre bitince gösterilecek mesaj örnek: Bataklık bölgesini başarıyla savundunuz

Leave Reset Delay: bölgeden çıktığınızda bölgenin sıfırlanmasına süre verebilirsiniz örnek 10 saniye içinde bölgeye girmezseniz bu bölge sıfırlanacaktır
Leave Warning Start Message: örnek 10 saniye içinde bölgeye girmezseniz bu bölge sıfırlanacaktır
Leave Warning Timeout Message: Bölge sıfırlandığında gösterilecek mesaj örnek: Başarısız oldunuz bölgeyi savunamadınız

<img width="650" height="685" alt="image" src="https://github.com/user-attachments/assets/20d1f0f9-2129-4737-8973-215c97d3d30d" />

Zone Interact Sisteminin kurulumu basit aklınıza takılan bir soru varsa bize danışabilirsiniz
