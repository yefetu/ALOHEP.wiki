# Welcome to the ALOHEP wiki!
## Alohep Kullanımı (Türkçe)
Java yazılım dili kullanılarak geliştirilen AloHEP yazılımı hızlandırıcılara ait kayıt dosyalarının saklandığı “save” klasörü ile yazılım kodlarını içerisinde barındıran çalıştırılabilir “AloHEP.jar” dosyasından oluşmaktadır. Kayıt dosyası içerisindeki hızlandırıcılar kullanılan parçacık türüne göre tekrardan sınıflandırılarak alt klasörlere dağıtılmış şekilde bulunurlar. Burada aynı parçacığı içeren hızlandırıcılara ait alt klasör oluşturulmak isteniyorsa parçacık isminin ardına “-” işareti konulup istenilen isimlendirme yapılabilir. Parçacık alt klasörlerinin içerisinde her bir hızlandırıcıya ait JSON dosyaları [1] bulunmaktadır. Bu JSON dosyaları hızlandırıcıya ait parametreleri içermekte olup metin editörleri kullanılarak düzenlenebilir. Kayıt dosyası ayrıca simülasyon parametrelerini içeren “settings.JSON” dosyasını içerir. Bu simülasyon parametreleri hem bu dosya içerisinden hem de AloHEP arayüzü üzerinden düzenlenebilir. AloHEP.jar dosyasının çalıştırılabilmesi için kayıt dosyası ile aynı klasör içerisinde bulunması gereklidir. “AloHEP.jar” çalıştırıldığında AloHEP yazılımının ana paneli açılır (Şekil 1). 
![image](https://user-images.githubusercontent.com/102833131/213976629-263601d2-bc9a-4769-82d0-8a9d1f54d062.png)

Şekil 1: AloHEP yazılımı arayüzünün ana paneli

Ana panel üç alt panelden oluşmaktadır. Üsteki iki panel simülasyonda parçacık çarpışmalarının gerçekleştirilmek istendiği hızlandırıcılara ait bilgilerin girildiği hızlandırıcı panelleri, altta bulunan panel ise simülasyona ait parametrelerinin girildiği ayarlar panelidir. Çarpışma simülasyonunda kullanılmak istenen hızlandırıcı seçilirken öncelikle kullanılan parçacık türü seçilir. Parçacık türünün seçilmesinin ardından bu panelin alt kısmında bulunan hızlandırıcılar parçacığa uygun şekilde otomatik olarak güncellenir, böylelikle panelin alt kısmında sıralanan hızlandırıcılardan kullanılması istenilen seçilebilir. AloHEP yazılımının kayıt dosyasında bulunmayan hızlandırıcı parametreleri kullanılmak istenildiğinde hızlandırıcı türü olarak “Custom” seçilir. Bu seçimin ardından son seçilmiş olan hızlandırıcı parametreleri üzerinden düzenlemeler yapılabilir, düzenlenen parametreler panelin üst kısmında bulunan “save” butonu ile AloHEP yazılımının kayıt dosyasına istenilen isim ile eklenebilir.
AloHEP yazılımında hızlandırıcılar seçildikten sonra arayüzün alt tarafında bulunan ayarlar panelinden simülasyondaki makro parçacık sayısı, simülasyon çözünürlüğü gibi simülasyona ait parametreler düzenlenebilir ve simülasyonda istenilen etkiler seçildikten sonra “calculate” butonuna basarak simülasyon başlatılabilir. AloHEP yazılımı makro parçacıkların ilerleyişini adım adım gösteren ve simülasyonun başlaması ile ortaya çıkan bir grafik paneline sahiptir. Paketçiklerin şeklindeki değişimler bu arayüz üzerinden takip edilebilir. 

![image](https://user-images.githubusercontent.com/102833131/213976931-45563e7a-c544-453c-aed1-23834afa789a.png)

Şekil 2: AloHEP yazılımının grafik arayüzü

Grafik paneli çalışır durumdayken klavyedeki x, y ve z tuşlarına basılarak çarpışmanın izlendiği eksen değiştirilebilir. Farenin tekerleği ile seçilen eksen üzerinde yakınlaştırma yapılabilir. Böylece simülasyon süresince paketçiklerin şekil değişimi rahatlıkla takip edilebilir. Ayrıca klavyede r tuşuna basılarak çarpışma bölgesinin, dilimlerin ve hücrelerin sınırları grafik paneli üzerinde simülasyon süresince görülebilir.
Simülasyon işleminin bitiminde grafik paneli kapanarak sonuç paneli açılır. Burada çarpışmanın kütle merkezi enerjisi ve ışınlık değeri; demetlerin enine kesitleri, demet-demet ayar kaymaları ve bozulma parametreleri ile ilgili elde edilen sonuçlar gösterilir. 

![image](https://user-images.githubusercontent.com/102833131/213977093-50d51de1-1d93-41d4-bcfe-2950ee42f69c.png)

Şekil 3: AloHEP yazılımının sonuç paneli

Işınlık değeri nominal ve efektif olmak üzere iki farklı şekilde hesaplanır. Nominal ışınlık değeri Denklem 1 kullanılarak analitik olarak elde edilirken efektif ışınlık değeri gerçekleştirilen simülasyon sonucunda elde edilir. Ayrıca, iki ışınlık değeri oranlanarak simülasyona eklenen etkilerin ışınlığı arttırma/azaltma faktörleri elde edilir.
![image](https://user-images.githubusercontent.com/102833131/213977517-c75a03a4-9241-45ef-aecf-7b7e2c56745a.png)                         (Denklem 1)