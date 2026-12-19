====================================
Python Programlama Dili Kurs Notları
====================================

Genel Tanıtım
=============

Genel tanıtım yapıldı ve katılımcılarla tanışıldı.

Python Programlama Diline Giriş
===============================

Python (*pay(th)ın*, *pay(th)an*, *pay(th)on* biçiminde okunuyor) yüksek seviyeli, genel amaçlı, prosedürel, fonksiyonel
ve nesne yönelimli programlama modellerini destekleyen çok modelli (multiparadigm) bir programlama dilidir. Dil Guido
van Rossum (*guido ven rasım* biçiminde okunuyor) isimli Hollandalı programcı tarafından 1991 yılında tasarlanmıştır.
(HTTP protokolünün yani WWW'nin de aynı yıl tasarlandığını, C ve Sistem Programcıları Derneği'nin de 1993'te kurulduğunu
anımsayınız.)

Python genel olarak yorumlayıcı tabanlı (interpretive) bir dildir. Çeşitli kurumlar tarafından yazılmış olan Python
yorumlayıcıları Windows, macOS ve Linux gibi yaygın kullanılan işletim sistemlerine port edilmiş durumdadır. Dolayısıyla
biz Windows, macOS ve Linux sistemlerinde Python Programlama Dilinde uygulamalar geliştirebiliriz.

Python dinamik tür sistemine (dynamic type system) sahip bir programlama dilidir. Dinamik tür sistemine sahip
programlama dillerinde *bildirim (declaration)* biçiminde bir kavram yoktur. Bu tür dillerde değişkenlere istediğimiz
türden değerler atayabiliriz. Bir değişkene en son hangi türden değer atadıysak değişken o atamadan sonra o türden
olmaktadır.

Python geniş bir standart kütüphaneye sahip bir programlama dilidir. Standart kütüphanesi içerisinde pek çok konuya
ilişkin hazır birtakım fonksiyonlar ve sınıflar bulunmaktadır. Bu durum Python dünyasında *bataryası içerisinde
(batteries included)* biçiminde esprili bir deyişle ifade edilmektedir.

Python öğrenilmesi nispeten kolay bir programlama dilidir. Bu nedenle asıl alanı programlama olmayan, başka
disiplinlerden gelen kişilerin tercih ettiği dillerdendir. Python son yıllarda büyük bir sıçrama yapmış ve dünyanın
neredeyse en popüler programlama dili haline gelmiştir. Kursun yapıldığı tarihlerde Python *Tiobe Index'te* birinci
sıradadır.

Python diğer derleme dillerine (compiled languages) göre nispeten yavaş bir dildir. Bu yavaşlık pek çok uygulama
alanında önemli bir dezavantaj oluşturmamaktadır. Ancak alçak seviyeli ve etkin kodlamanın gerektiği alanlarda Python
uygun bir seçenek değildir.

Python genel amaçlı (general purpose) bir programlama dilidir. Yani Python pek çok uygulama alanında
kullanılabilmektedir. Her ne kadar Python bazı uygulamalar için yavaş bir dil durumundaysa da bu tür uygulamalarda
basitliğinden dolayı bir prototip dil olarak da kullanılabilmektedir. (Yani bazı programların denemeleri Python'da
yapılıp nihai ürün kodlamaları C/C++, Java, C# gibi dillerde de yapılabilmektedir.)

Python Versiyonları
-------------------

Guido van Rossum Python'un tasarımına ve gerçekleştirimine 1989 yılının sonlarında başlamıştır. Bu tarihten itibaren
dilin pek çok versiyonu oluşturulmuştur. Aşağıda Python versiyonlarının çıkış tarihlerini veriyoruz:

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Tarih
     - Versiyon / Açıklama
   * - Aralık 1989
     - Tasarım ve gerçekleştirime başlandı
   * - 1990
     - İlk versiyonlara içsel numaralar verilmiştir
   * - Şubat 1991
     - 0.9
   * - Ocak 1994
     - 1.0
   * - Ekim 1994
     - 1.1
   * - Ekim 1995
     - 1.3
   * - Ekim 1996
     - 1.4
   * - Ocak 1998
     - 1.5
   * - Eylül 2000
     - 1.6
   * - Ekim 2000
     - 2.0
   * - Nisan 2001
     - 2.1
   * - Aralık 2001
     - 2.2
   * - Temmuz 2003
     - 2.3
   * - Kasım 2004
     - 2.4
   * - Eylül 2006
     - 2.5
   * - Ekim 2008
     - 2.6
   * - Temmuz 2008
     - 2.7
   * - Aralık 2008
     - 3.0
   * - Haziran 2009
     - 3.1
   * - Şubat 2011
     - 3.2
   * - Eylül 2012
     - 3.3
   * - Mart 2014
     - 3.4
   * - Eylül 2015
     - 3.5
   * - Aralık 2016
     - 3.6
   * - Haziran 2018
     - 3.7
   * - Mart 2019
     - 3.7.3
   * - Ekim 2019
     - 3.8.3
   * - Ekim 2020
     - 3.9
   * - Kasım-2022
     - 3.10
   * - Mart-2022
     - 3.10.4
   * - Ekim 2022
     - 3.11.9
   * - Ekim 2023
     - 3.12.4
   * - Ekim 2024
     - 3.13 (prerelease)

Kursun yapıldığı tarihteki Python'un en son sürümü 3.12.4'tür. Bu sürüm Aralık 2023'te piyasaya sürülmüştür. Python
Programlama Dilinin geliştirilmesi 2001'den bu yana *Python Software Foundation* isimli kurum tarafından yapılmaktadır
(www.python.org).

Python Dokümanları
------------------

Python Programlama Dili ile ilgili iki önemli resmi doküman vardır:

1) Python Language Reference
2) Python Standard Library Reference

Python Language Reference isimli doküman dilin resmi (formal) tanımlamasını içermektedir. Yani bu doküman dili
anlatmaktadır. Tabii bu dokümanın amacı bilmeyenlere Python'u öğretmek değildir. Dilin özelliklerini eksiksiz bir
biçimde açıklamaktır. Dokümana şu bağlantıdan ulaşabilirsiniz:

https://docs.python.org/3/reference/index.html

Python Standard Library dokümanı ise ismi üzerinde Python'un standart kütüphanesinin resmi dokümanıdır. Bu dokümanın
amacı standart kütüphanenin öğelerini eksiksiz bir biçimde açıklamaktır. Bu dokümana da aşağıdaki bağlantıdan
ulaşabilirsiniz:

https://docs.python.org/3/library/index.html

Python Dilinin sürdürülmesi Python Software Foundation (python.org) tarafından yapılmaktadır. Sürdürüm sürecinde
öneriler ve yeni özellikler *PEP (Python Enhancement Proposals)* isimli dokümanlar biçiminde arşivlenmektedir. PEP
dokümanlarına aşağıdaki bağlantıdan erişebilirsiniz:

https://peps.python.org/

Python Gerçekleştirimleri
-------------------------

Python standardizasyon komiteleri tarafından resmi olarak standardize edilmiş bir dil değildir. Dilin sentaks ve
semantik özellikleri *Python Language Reference* isimli dokümanlarda tanımlanmıştır. Python dünyasında *gerçekleştirim
(implementation)* denildiğinde Python yorumlayıcıları ve kütüphaneleri anlaşılmaktadır.

Python dilinin pek çok gerçekleştirimi (implementation) vardır. Yukarıda da belirttiğimiz gibi Python temelde
yorumlayıcı ile çalışılan (interpretive) bir dildir. Biz kodumuzu derleyiciye sokarak değil yorumlayıcıya sokarak
çalıştırırız. Her ne kadar Python temelde yorumlayıcı tabanlı bir dil olsa da Python için derleyicilere benzer biçimde
çalışan gerçekleştirimler de bulunmaktadır. Bazı Python gerçekleştirimleri sıfırdan yazılmışken bazıları ise bazı diğer
gerçekleştirimler temel alınıp onlardan klonlanarak yazılmış durumdadır.

Python'un en önemli ve en çok kullanılan gerçekleştirimi *Python Software Foundation* tarafından sürdürülen (ilk
versiyonları Guido van Rossum tarafından yazılmıştır) olan CPython isimli gerçekleştirimdir. Bu gerçekleştirim doğrudan
*python.org* sitesinden indirilebilir. Biz de kursumuzda CPython yorumlayıcısını kullanacağız. CPython C Programlama
Dili kullanılarak gerçekleştirilmiştir. CPython arakod tabanlı bir çalışma sistemine sahiptir. İleride ele alınacağı
gibi CPython'da import edilen modüller önce yorumlayıcı tarafından *Python bytecode* denilen bir ara koda
dönüştürülmekte, daha sonra da bu arakod yorumlanarak çalıştırılmaktadır. CPython *cross platform* bir yorumlayıcı
sistemidir. Windows, macOS ve Linux sistemlerinde kullanılan sürümleri vardır.

Jython (*cay(th)ın*, *cay(th)an*, *jay(th)on* biçiminde okunuyor) isimli yorumlayıcı sistem Java'da yazılmıştır.
Jython'da yazılmış olan programlar Java sınıflarını doğrudan kullanabilirler. Örneğin Jython'da GUI uygulamaları
Java'nın AWT, Swing ya da SWT kütüphaneleri kullanılarak gerçekleştirilebilmektedir. Jython yorumlayıcısı çıktı olarak
*Java Bytecode* üretmektedir. Üretilen bu çıktı Java çalıştırma ortamı olan JVM (Java Virtual Machine) tarafından
çalıştırılabilmektedir. Jython ve CPython gerçekleştirimleri arasında dil bakımından küçük farklılıklar vardır.

IronPython gerçekleştirimi Jython gerçekleştiriminin .NET (genel ismiyle CLI) versiyonu gibidir. IronPython C#
Programlama Dili kullanılarak yazılmıştır. Visual Studio IDE'si için de *Python Tools for Visual Studio* isminde bir
eklentisi de vardır. IronPython CLI (Common Language Infrastructure) arakodu üretmektedir. Üretilen bu arakod .NET'in
(ya da Mono projesinin) CLR ortamı tarafından çalıştırılmaktadır.

PyPy önemli Python gerçekleştirimlerinden biridir. PyPy üretilen ara kodu yorumlayıcı olarak değil JIT Derlemesi (Just
in Time Compilation) yaparak çalıştırır.

Kursumuzda Python yorumlayıcısı olarak klasik CPython kullanılacaktır. Ayrıca yukarıdakiler dışında Python'un daha pek
çok gerçekleştirimi de vardır. Bu gerçekleştirimlerin listesini https://wiki.python.org/moin/PythonImplementations
sitesinden görebilirsiniz. Bu yüzden PyPy standart Python gerçekleştirimi olan CPython'dan daha yüksek bir çalışma
zamanı performansına sahiptir.

Python Dağıtımları
------------------

Python dağıtımları belli bir Python gerçekleştirimi temel alınıp onlara çeşitli araçlar eklenerek oluşturulmuş
paketlerdir. Yani Python dağıtımları hem Python yorumlayıcılarını hem de uygulama geliştirmeye yardımcı olabilecek
birtakım araçları barındırmaktadır. Burada en çok kullanılan bazı Python dağıtımları üzerinde duracağız.

CPython dağıtımı kendi içerisinde CPython gerçekleştirimini, çeşitli kütüphaneleri ve IDLE (Integrated Development and
Learning Environment) isimli basit bir IDE'yi barındırmaktadır. Biz kursumuzun başlangıç bölümlerinde CPython dağıtımını
da kullanacağız.

Continuum Analytics isimli firma tarafından (bu firmanın ismi 2017'de Anaconda olarak değiştirilmiştir) açık kaynak
kodlu (dolayısıyla da ücretsiz) olarak dağıtılan Anaconda CPython'dan sonra en çok kullanılan dağıtımlardan biridir.
Anaconda yorumlayıcı sistem olarak CPython kullanmaktadır.

ActiveState firması (bu firma aynı zamanda Komodo IDE'sinin üreticisidir) tarafından geliştirilmiş ActivePython dağıtımı
en yaygın kullanılan dağıtımlardan biridir. ActivePython dağıtımının ücretli ve *Community Edition* ismiyle ücretsiz
sürümleri de vardır. ActivePython yorumlayıcı sistem olarak CPython gerçekleştirimini kullanmaktadır.

Diğer Python dağıtımlarına https://wiki.python.org/moin/PythonDistributions sitesinden göz gezdirebilirsiniz. Kursumuzda
Python dağıtımı olarak CPython ve Anaconda kullanılacaktır.

Bir gerçekleştirim ya da bir dağıtım olmayan Python IDE'leri de vardır. Örneğin Jet Brains firmasının PyCharm isimli
IDE'si sıkça kullanılmaktadır. Biz de kursumuzda bazen bu IDE'yi kullanacağız.

O halde bu kurs için şu yazılımların indirilerek kurulması gerekmektedir:

1) CPython dağıtımı
2) Anaconda Dağıtımı
3) PyCharm IDE'si

Bilgisayar Mimarisi ve İşletim Sistemleri
=========================================

Bilgisayar Mimarisinin Temel Bileşenleri
----------------------------------------

Bir bilgisayar mimarisi çok kabaca üç bileşenden oluşur: CPU, RAM ve Disk. Bilgisayarda tüm işlemlerin yapıldığı entegre
devre biçiminde üretilmiş çiplere *mikroişlemci* ya da kavramsal olarak *CPU (Central Processing Unit)* denilmektedir.
CPU elektriksel olarak RAM denilen bellek ile bağlantı halindedir. Böyle CPU’nun doğrudan elektriksel olarak bağlantı
halinde olduğu belleklere kavramsal olarak *birincil bellek (primary memory)* ya da *ana bellek (main memory)* de
denilmektedir. Ana bellekler entegre devre modülleri biçiminde üretilmektedir. Bu fiziksel modüller RAM biçiminde
isimlendirilmektedir. CPU çalışırken sürekli RAM ile iletişim halindedir. Oradan bilgileri çeker, işler ve oraya geri
yazar. Programlama dillerindeki değişkenler RAM’de yaratılmaktadır. Bilgisayarın elektriğini kestiğimizde CPU durur.
RAM’in içerisindeki bilgiler de kaybolur. Bilginin kalıcılığını sağlamak için diskler kullanılmaktadır. Diskler manyetik
temelli elektromekanik biçimde olabileceği gibi tamamen yarı iletkenlerle (flash EPROM, SSD de denilmektedir) de
gerçekleştirilebilmektedir. Elektromekanik olarak üretilmiş disklere kişisel bilgisayarlarda *hard disk* de
denilmektedir. Bugün artık *flash EPROM* biçiminde üretilen SSD’ler hard disklerin yerini almaya başlamıştır. Ancak
kavramsal olarak hard diskler, SSD’ler, CD ve DVD ROM’lar, memory sticklere *ikincil bellek (secondary memory)*
denilmektedir. Disk kavramı da çoğu kez bunların hepsini içerecek biçimde kullanılmaktadır.

Yukarıda da belirttiğimiz gibi diskler bilgisayar kapatıldığında bilgilerin *dosya* kavramı biçiminde kalıcı olarak
saklanması amacıyla kullanılmaktadır. Programlar diskte değil ana bellekte (RAM'de) çalıştırılmaktadır. Biz bir programı
çalıştırmak istediğimizde işletim sistemi programı diskten ana belleğe (RAM'e) yükler ve ana bellekte çalıştırır.

Programlama dillerindeki tüm değişkenler (nesneler) RAM'de tutulmaktadır. Örneğin aşağıdaki gibi bir kod çalışacak
olsun:

.. code-block:: c

   a = b + c;

Burada ``a``, ``b`` ve ``c`` RAM'dedir. Bu işlemin yapılabilmesi için önce ``b`` ve ``c`` değişkenlerinin içerisindeki
değerlerin CPU'ya çekilmesi gerekir. CPU'ya çekilen bu değerler CPU'daki mantık devreleri tarafından toplama işlemine
sokulmaktadır. Sonuç yine CPU tarafından ``a``'ya atanacaktır. Tabii aslında bu işlemlerin bu biçimde yapılacağı da
*makine komutları (machine instruction)* oluşturulmaktadır. Hem değişkenler hem de programın çalışan kodu RAM'de
bulunmaktadır. CPU önce RAM'den komutu okumakta (fetch işlemi) sonra komutu anlamlandırmakta sonra da gerekli işlemleri
yapmaktadır.

İşletim Sistemleri
------------------

İşletim sistemi makinenin donanımını yöneten, makine ile kullanıcı arasında arayüz oluşturan temel bir sistem
programıdır. İşletim sistemi olmasa daha biz bilgisayarı açtığımızda bile bir şeyler göremeyiz. İşletim sistemleri iki
katmandan oluşmaktadır. Çekirdek (kernel), makinenin donanımını yöneten kontrol kısmıdır. Kabuk (shell) ise kullanıcıyla
arayüz oluşturan kısımdır. (Örneğin Windows'ta masaüstü kabuk görevindedir. Biz çekirdeğe bakarak göremeyiz.) Tabii
işletim sistemi yazmanın asıl önemli kısmı çekirdeğin yazımıdır. Çekirdek işletim sistemlerinin motor kısmıdır.

Masaüstü (desktop) bilgisayar denildiğinde *kasası olan klasik PC tarzı bilgisayarlar*, *notebook'lar*, *küçük gövdeli*
bilgisayarlar kastedilmektedir. Masaüstü bilgisayarlarında kullanılan üç önemli işletim sistemi şunlardır:

1) Windows (Microsoft)
2) macOS (Apple)
3) Linux (Open Source)

Masaüstü bilgisayarların %99'una bu işletim sistemleri yüklüdür. Windows kursun yapıldığı zamanlarda %75 civarında,
macOS %15 civarında ve Linux %3 diğerleri de %5 civarında bir kullanıma sahiptir. Pek çok masaüstü işletim sistemi
(desktop operating systems) artık neredeyse ortadan kalkmış gibi görünmektedir.

Günümüzde mobil aygıtlar çok yoğun kullanılmaktadır. Örneğin Internet'e bağlı aygıtların büyük kısmı mobil aygıtlardan
oluşmaktadır. Günümüzde iki önemli mobil işletim sistemi yaygın kullanılmaktadır:

1) Android (Open Source)
2) IOS (Apple)

Android işletim sistemi Linux çekirdeğinin kaynak kodları kullanılarak kendine özgü bir biçimde Google sponsorluğunda
tasarlanmıştır ve açık kaynak kodludur. Bu nedenle pek çok akıllı telefon üreticisi olan firma Android işletim sistemini
kullanmaktadır. IOS (IPhone Operating System) Apple firmasının macOS işletim sistemlerini temel alarak geliştirdiği
mobil işletim sistemidir. Eskiden Apple firmasının mobil aygıtlarının hepsi için aynı işletim sistemi kullanılıyordu.
Ancak zamanla Apple bunların arasında bazı farklar koyarak her donanım için işletim sisteminin ismini de değiştirdi.
Örneğin IPad aygıtlarında kullanılan işletim sistemine Apple bir süredir *IPad-OS* demektedir. Bugün Android sistemleri
%70 civarında IOS sistemleri %30 civarında bir pazar payına sahiptir.

Bazen mikrodenetleyicilerin kullanıldığı uygulamalarda programcılar hiçbir işletim sistemi olmadan çalışabilecek biçimde
programlar yazabilmektedir. Bunlara *bare metal* programlar da denilmektedir.

Python Programlama Dili temel olarak işletim sistemlerinin yüklü olduğu aygıtlarda kullanılabilecek bir dildir. Bare
metal programlarda Python kullanımı çok sınırlıdır. Bu tür ortamlar için *micro python* gerçekleştiriminden
faydalanılmaktadır.

İşletim sistemlerinin bir kısmı açık kaynak kodlu bir kısmı da mülkiyete bağlıdır. Örneğin Linux, BSD açık kaynak kodlu
olduğu halde Windows mülkiyete sahip bir işletim sistemidir. macOS sistemlerinin çekirdeği açıktır (buna Darwin deniyor)
ancak geri kalan kısmı kapalıdır.

Gömülü Sistemler
----------------

Asıl amacı bilgisayar olmayan fakat bilgisayar devresi içeren sistemlere genel olarak gömülü sistemler denilmektedir.
Örneğin elektronik tartılar, biyomedikal aygıtlar, GPS cihazları, turnike geçiş sistemleri, müzik kutuları vs. birer
gömülü sistemdir. Gömülü sistemlerde en çok kullanılan programlama dili C'dir. Ancak son yıllarda Raspberry Pi gibi,
BeagleBoard gibi, Banana Pi gibi, Orange Pi gibi güçlü ARM işlemcilerine sahip kartlar çok ucuzlamıştır ve artık gömülü
sistemlerde de doğrudan kullanılır hale gelmiştir. Bu kartlar tamamen bir bilgisayarın işlevselliğine sahiptir. Bunlara
genellikle Linux işletim sistemi ya da Android işletim sistemi yüklenir. Böylece gömülü yazılımların güçlü donanımlarda
ve bir işletim sistemi altında çalışması sağlanabilmektedir. Örneğin Raspberry Pi’a biz Mono’yu yükleyerek C#’ta program
yazıp onu çalıştırabiliriz.

Çevirici Programlar, Derleyiciler ve Yorumlayıcılar
===================================================

Çevirici Programlar ve Derleyiciler
-----------------------------------

Bir programlama dilinde yazılmış olan programı eşdeğer olarak başka bir dile dönüştüren programlara çevirici programlar
(translators) denilmektedir. Çevirici programlarda dönüştürülmek istenen programın diline kaynak dil (source language),
dönüşüm sonucunda elde edilen programın diline de hedef dil (target/destination language) denir. Örneğin:

.. image:: _static/cevirici-program.png
   :alt: C# kaynak dilinden Çevirici Program aracılığıyla VB hedef diline dönüşüm
   :align: center

Burada kaynak dil C#, hedef dil VB'dir.

Eğer bir çevirici programda hedef dil aşağı seviyeli bir dil ise (saf makine dili, arakod ve sembolik makine dilleri
alçak seviyeli dillerdir) böyle çevirici programlara derleyici (compiler) denilmektedir. Her derleyici bir çevirici
programdır fakat her çevirici program bir derleyici değildir. Bir çevirici programa derleyici diyebilmek için hedef dile
bakmak gerekir. Örneğin sembolik makine dilini saf makine diline dönüştüren program da bir derleyicidir.

Yorumlayıcılar
--------------

Bazı programlar kaynak programı alarak hedef kod üretmeden onu o anda çalıştırırlar. Bunlara yorumlayıcı (interpreter)
denilmektedir. Yorumlayıcılar birer çevirici program değildir. Yorumlayıcı yazmak derleyici yazmaktan daha kolaydır.
Fakat programın çalışması genel olarak daha yavaş olur. Yorumlayıcılarda kaynak kodun çalıştırılması için onun başka
kişilere verilmesi gerekir. Bu da kaynak kod güvenliğini bozar.

Bazı diller yalnızca derleyicilere sahiptir (C, C++, C#, Java gibi). Bazıları yalnızca yorumlayıcılara sahiptir (PHP,
Perl gibi). Bazılarının hem derleyicileri hem de yorumlayıcıları vardır (Basic, Swift, Python gibi). Genel olarak belli
bir alana yönelik (domain specific) dillerde çalışma yorumlayıcılar yoluyla yapılmaktadır. Genel amaçlı diller daha çok
derleyiciler ile derlenerek çalıştırılırlar.

Derleyiciler aşağı seviyeli kod ürettiğinden dolayı derleyiciler tarafından üretilen kodlar hızlı bir biçimde doğrudan
çalıştırılmaktadır. Ancak yorumlayıcılar her defasında kaynak kodu yeniden okuyup onu anlamlandırırlar. Yorumlayıcılarla
bir program aslında dolaylı bir biçimde çalıştırılmaktadır. Dolayısıyla yorumlayıcılarla çalışmak genel olarak
derleyicilerle çalışmaktan daha yavaş olma eğilimindedir. Yorumlayıcıların nasıl çalıştığı kişiler tarafından zor
anlaşılabilmektedir. Aşağıdaki gibi bir Python programı olsun:

.. code-block:: python

   x = 10
   print(x)

Yorumlayıcı aslında C gibi bir dilde yazılmış doğal kodlu bir programdır. Bu program yukarıdaki Python kodunu satır
satır okuyabilir. Orada programcı ne yapmak istiyorsa onun yapılmasını sağlayabilir. Örneğin birinci satırda ``x = 10``
işleminde C'de yazılmış program kendi içerisinde ``x`` için bir alan tahsis edip oraya 10 yerleştirebilir. İkinci
satırda ise bu alan yerleştirilmiş olan değeri ekrana yazdırabilir. Görüldüğü gibi bu örnekte aslında işlemci tarafından
C programı çalıştırılmaktadır. Bu C programı Python dosyasını okuyarak onu adım adım çalıştırmaktadır. O halde burada
kod aslında doğrudan değil dolaylı bir biçimde çalıştırılmaktadır. Bu da çalışmanın yavaş olmasına yol açmaktadır. Tabii
günümüzde yorumlayıcılar bu kadar basit bir biçimde yazılmamaktadır. Kodun hızlı bir biçimde çalıştırılması için pek çok
tekniği kullanmaktadır.

Yorumlayıcı dillerinde yazılan programlar *cross platform* çalışma eğilimindedir. Örneğin bir Python kodu *eğer ilgili
platform için bir Python yorumlayıcısı yazılmışsa* o platformda da çalıştırılabilir. Oysa derleme dillerinde eğer
üretilen kod o işlemciye ve işletim sistemine özgüyse o kodun başka bir platforma götürülerek çalıştırılması mümkün
olmaz.

Decompiler Programlar
---------------------

Alçak seviyeli dillerden yüksek seviyeli dillere dönüştürme yapan (yani derleyicilerin yaptığının tam tersini yapan)
yazılımlara *decompiler* denilmektedir. Örneğin C#’ta yazılıp derlenmiş olan .exe dosyadan yeniden C# programı oluşturan
bir yazılım *decompiler*\ dır. Saf makine dilini decompile etmek neredeyse mümkün değildir. Ancak .NET’in arakodu olan
*CIL (Common Intermediate Language)* ve Java’nın ara kodu olan *Java Byte Code* kolay bir biçimde decompile
edilebilmektedir. C#’ta derlenmiş bir .exe dosyayı yeniden C#’a dönüştüren pek çok decompiler vardır (örneğin
Salamander, Dis#, Reflector, ILSpy gibi). İşte bu tür durumlar için C# ve Java programcıları kendileri bazı önlemler
almak zorundadırlar. Ancak C, C++ gibi doğal kod üreten derleyicilerin ürettiği kodlar geri dönüştürülememektedir.

Yazılım Geliştirme Ortamları (IDE'ler)
======================================

Derleyiciler ve yorumlayıcılar komut satırından çalıştırılan programlardır. Bir programlama faaliyetinde program editör
denilen bir program kullanılarak yazılır. Diske save edilir. Sonra komut satırından derleme ya da yorumlama yapılır.
Ancak bu yorucu bir faaliyettir. İşte yazılım geliştirmeyi kolaylaştıran çeşitli araçları içerisinde barındıran
(integrated) özel yazılımlara IDE (İngilizce *ay di i* biçiminde okunuyor) denilmektedir. IDE'lerin editörleri vardır,
menüleri vardır ve çeşitli araçları vardır. IDE'lerde derleme ya da yorumlama yapılırken derlemeyi ya da yorumlamayı IDE
yapmaz. IDE kendi içerisinde dış dünyada bulunan derleyiciyi ya da yorumlayıcıyı çalıştırır. IDE yardımcı bir araçtır,
mutlak gerekli bir araç değildir.

Microsoft'un ünlü IDE'sinin ismi *Visual Studio*\ dur. Apple'ın *X-Code* isimli bir IDE'si vardır. Bunların dışında
başka şirketlerin malı olan ya da *open source* olan pek çok IDE mevcuttur. Örneğin *Eclipse* ve *Netbeans* yaygın
kullanılan cross-platform *open source* IDE'lerdir. Linux altında Mono'da *Mono Develop* isimli bir IDE tercih
edilmektedir. Bu IDE’nin Windows versiyonu da vardır.

Microsoft'un ünlü IDE'sinin ismi *Visual Studio*\ dur. Apple'ın *X-Code* isimli bir IDE'si vardır. Bunların dışında
başka şirketlerin malı olan ya da *open source* olan pek çok IDE mevcuttur. Örneğin *Eclipse* yaygın kullanılan
cross-platform *open source* bir IDE'dir. Visual Studio'nun *Express Edition* ya da *Community Edition* isimli bedava
bir sürümü de vardır. Bu bedava sürüm bu kurstaki gereksinimleri tamamen karşılayabilir. Visual Studio'nun bugün için
son versiyonu *Visual Studio 2022*\ dir.

Python IDE'leri
---------------

Python dünyasında da çeşitli IDE'lerden faydalanılmaktadır. Bazı Python IDE'leri zaten bazı dağıtımların içerisinde
onların bir parçası biçiminde bulunurlar. Bazıları ise dağıtımdan bağımsız bir biçimde yüklenerek kullanılabilmektedir.

*IDLE (Integrated Development and Learning Environment)* isimli minik IDE CPython dağıtımının IDE'sidir. Ancak IDLE diğer
gelişmiş IDE'lere göre oldukça yetersiz kalmaktadır.

Spyder isimli IDE Anaconda dağıtımında default olarak gelen bir Python IDE'sidir. Dolayısıyla Spyder da yaygın biçimde
kullanılmaktadır. Tabii Spyder Anaconda olmadan bağımsız olarak da kurulabilmektedir. Biz de kursumuzda ağırlıklı olarak
bu Spyder IDE'sini kullanacağız.

PyCharm isimli IDE JetBrains (ünlü IntelliJ IDEA isimli Java IDE'sinin üreticisi olan firma) firması tarafından
geliştirilmiştir. Herhangi bir dağıtıma bağlı değildir. Ancak Anaconda dağıtımının kütüphanelerini içermektedir ve
Anaconda dağıtımıyla belli bir uyumu vardır.

Eclipse'in PyDev isimli plugin'i Eclipse IDE'sinin Python uygulamaları geliştirme amacıyla kullanımına olanak
sağlamaktadır.

Son yıllarda Microsoft'un *Visual Studio Code* denilen küçük çaplı bir IDE'si de yaygın bir biçimde kullanılır hale
gelmiştir. Microsoft bu IDE'yi cross platform uygulama geliştirenler için hazırlamıştı. Dolayısıyla bu IDE hem Windows
sistemlerinde hem macOS sistemlerinde hem de Linux sistemlerinde aynı biçimde kullanılabilmektedir. Visual Studio Code
aslında bir editörle IDE arasında bir araçtır. Bu araç bir plugin mimarisine sahiptir. Çeşitli plugin'ler (buna
Microsoft *extension* demektedir) çeşitli konularda kolaylıklar sağlamaktadır.

Burada ele alınanlar dışında daha pek çok irili ufaklı Python IDE'leri vardır. Kursumuzda Spyder ve PyCharm IDE'leri
kullanılacaktır.

Özgür Yazılım ve Açık Kaynak Kod
================================

Yazılımların çoğu bir firma tarafından ticari amaçla yazılmaktadır. Bunlara mülkiyete bağlı yazılım (proprietary
software) denilmektedir. 1980'li yılların ortalarında Richard Stallman tarafından *Özgür Yazılım (Free Software)*
hareketi başlatılmıştır. Bunu daha sonra *Açık Kaynak (Open Source)* ve türevi akımlar izlemiştir. Bunların çoğu
birbirine benzer lisanslara sahiptir. Özgür yazılımın ve açık kaynak kodlu yazılımın temel prensipleri şöyledir:

- Program yazıldığında yalnızca çalıştırılabilen (executable) dosyalar değil, kaynak kodlar da verilir.
- Kaynak kodlar sahiplenilemez.
- Bir kişi bir kaynak kodu değiştirmiş ya da onu geliştirmiş ise o da bunun kaynak kodlarını açmak zorundadır.
- Program istenildiği gibi dağıtılıp kullanılabilir.

Linux dünyasındaki ürünlerin çoğu bu kapsamdadır. Biz bir yazılımı ya da bileşeni kullanırken onun lisansına dikkat
etmeliyiz. Bugün özgür yazılım ve açık kaynak kod hareketi çok ilerlemiştir. Neredeyse popüler pek çok ürünün açık
kaynak kodlu bir versiyonu vardır.

İkilik Sistem ve Bellek Birimleri
=================================

Bilgisayarlar ikilik sistemi kullanmaktadır. Bu nedenle bilgisayarların belleğinde, diskinde vs. her şey ikilik sistemde
sayılar biçiminde bulunur. CPU'lar da ikilik sistemdeki sayılar üzerinde işlemler yapmaktadır. İkilik sistemde sayıları
yazarken yalnızca 1'ler ve 0'lar kullanılır. Böylece bilgisayarın içerisinde yalnızca 1'ler ve 0'lar vardır. Her şey
1'lerden ve 0'lardan oluşmaktadır. İkilik sistemdeki her bir basamağa *bit (binary digit'ten kısaltma)* denilmektedir.
Bu durumda en küçük bellek birimi bit'tir. Bit çok küçük olduğu için 8 bit'e 1 byte denilmiştir. Bellek birimi olarak
byte kullanılır. Bilgisayar bilimlerinde Kilo genellikle *1024 katı* anlamına gelmektedir. Yani 1KB = 1024 byte’tır.
Mega da kilonun 1024 katıdır. Yani 1MB=1024KB'tır. Giga Mega’nın Tera da Giga’nın 1024 katıdır.

Doğal Kodlu ve Arakodlu Çalışma
===============================

Kullandığımız CPU'lar ikilik sistemdeki makine komutlarını çalıştırmaktadır. Bir kodun CPU tarafından çalıştırılabilmesi
için o kodun o CPU'nun makine diline dönüştürülmüş olması gerekir. Zaten derleyiciler de bunu yapmaktadır. Eğer bir
çevirici program (yani derleyici) o anda çalışılmakta olan makinenin CPU'sunun işletebileceği makine kodlarını üretiyor
CPU da bunları çalıştırıyorsa buna doğal kodlu (native code) çalışma denilmektedir. Örneğin C ve C++ programlama
dillerinde doğal kodlu çalışma uygulanmaktadır. Biz bu dillerde bir programı yazıp derlediğimizde artık o derlenmiş
program ilgili CPU tarafından çalıştırılabilecek doğal kodları içermektedir.

Bazı sistemlerde derleyiciler doğrudan doğal kod üretmek yerine hiçbir CPU'nun makine dili olmayan (dolayısıyla hiçbir
CPU tarafından işletilemeyen) yapay bir kod üretmektedir. Bu yapay kodlara genel olarak *ara kodlar (intermediate
codes)* denilmektedir. Bu arakodlar doğrudan CPU'lar tarafından çalıştırılamazlar. Arakodlu çalışma Java ve .NET
dünyasında ve daha başka ortamlarda kullanılmaktadır. Java dünyasında Java derleyicilerinin ürettikleri ara koda *Java
Bytecode*, .NET (CLI bunun genel ismidir) dünyasında ise *CIL (Common Intermediate Language)* denilmektedir. Peki bu
arakodlar ne işe yaramaktadır? İşte bu arakodlar çalıştırılmak istendiğinde ilgili ortamın alt sistemleri devreye
girerek önce bu arakodları o anda çalışılan CPU'nun doğal makine diline dönüştürüp sonra çalıştırmaktadır. Bu sürece
(yani arakodun doğal makine koduna dönüştürülmesi sürecine) *tam zamanında derleme (just in time compilation)* ya da
kısaca *JIT derlemesi* denilmektedir. Java ortamında bu JIT derlemesi yapıp programı çalıştıran alt sistem *Java Sanal
Makinesi (Java Virtual Machine)*, .NET ortamında ise *CLR (Common Language Runtime)* biçiminde isimlendirilmiştir.

Şüphesiz doğal kodlu çalışma arakodla çalışmadan daha hızlıdır. Pek çok benchmark testleri aradaki hız farkının %20
civarında olduğunu göstermektedir. Peki arakodlu çalışmanın avantajları nelerdir? İşte bu çalışma biçimi derlenmiş kodun
platform bağımsız olmasını sağlamaktadır. Buna *binary portability* de denilmektedir. Böylece arakodlar başka bir
CPU'nun ya da işletim sisteminin bulunduğu bir bilgisayara götürüldüğünde eğer orada ilgili ortam (framework) kuruluysa
doğrudan çalıştırılabilmektedir.

Python dünyasında da bazı Python gerçekleştirimlerinde gizli bir arakodlu çalışma vardır. Bu nedenle Python dil
işlemcisinin bir derleyici mi yoksa yorumlayıcı mı olduğu tartışılabilir. Örneğin CPython gerçekleştiriminde yorumlayıcı
Python kodunu okuyup onu o anda çalıştırmak yerine önce bir arakod üretip o arakodu çalıştırmaktadır.

Ancak CPython bir JIT derlemesi yapmamaktadır. Çünkü CPython dönüştürdüğü arakodu tane tane alarak o anda yorumlama
sistemiyle çalıştırmaktadır. Oysa Python'un PyPy gerçekleştirimi tıpkı Java ve .NET dünyasına benzer biçimde bir JIT
derlemesi işlemiyle kodu çalıştırır. Dolayısıyla PyPy gerçekleştirimi çalışma zamanı (run time) bakımından CPython
gerçekleştirimine göre daha iyidir. Aslında CPython tüm Python kodunu değil Python modüllerini arakodlara
dönüştürmektedir. Ana script kodlarını arakodlara dönüştürmemektedir. CPython gerçekleştiriminin arakodlu bir çalışma
sağlamasının temel nedeni aynı programın ikinci kez çalıştırılması sırasında daha hızlı çalıştırılmasını sağlamaktır.
Daha önceden de belirttiğimiz gibi Jython ve IronPython gerçekleştirimleri adeta derleyici çalışmaktadır. Bunların
derleyicileri Java dünyasında kullanılan ve .NET dünyasında kullanılan arakodları üretmektedir.

Burada önemli bir nokta şudur: Python genelinde bir arakod standardı yoktur. Halbuki Java ve .NET (CLI) dünyalarında
onların arakodları oldukça sağlam biçimde standardize edilmiştir. Fakat belli bir gerçekleştirim (örneğin CPython) ele
alındığında onun farklı platformlardaki arakodlarının aynı olduğunu söyleyebiliriz.

Dil Kavramı: Sentaks ve Semantik
================================

Dil karmaşık bir olgudur. Tek bir cümleyle tanımını yapmak pek mümkün değildir. Fakat kısaca *iletişim için kullanılan
semboller kümesidir* denebilir. Bir dilin tüm kurallarına gramer denir. Gramerin en önemli iki alt alanı sentaks
(syntax) ve semantik (semantic)'tir. Bir dili oluşturan en yalın öğelere atom ya da sembol (token) denilmektedir.
Örneğin doğal dillerdeki atomlar sözcüklerdir.

Bir olgunun dil olabilmesi için en azından sentaks ve semantik kurallara sahip olması gerekir. Sentaks doğru yazıma ve
dizilime ilişkin kurallardır. Örneğin:

*I school to am going*

Burada İngilizce için bir sentaks hatası söz konusudur. Sözcükler doğrudur fakat dizilimleri yanlıştır. Örneğin:

*Herkez çok mutluydu*

burada da bir sentaks hatası vardır. Türkçede *herkez* biçiminde bir sözcük (yani sembol) yoktur. Örneğin:

.. code-block:: text

   if a > 10)

Burada da C#'ta bir sentaks hatası yapılmıştır.

Semantik ise doğru yazılmış ve dizilmiş olan öğelerin ne anlam ifade ettiğine ilişkin kurallardır. Yani bir şey doğru
yazılmıştır fakat ne anlama gelmektedir? Örneğin:

*I am going to school*

sentaks bakımından geçerlidir. Fakat burada ne denmek istenmiştir? Bu kurallara semantik denilmektedir.

Bir olguya dil diyebilmek için o olguda *sentaks* ve *semantik* kuralların bulunuyor olması gerekir.

Diller doğal (native) ve kurgusal (constructive) ya da biçimsel (formal) olmak üzere ikiye ayrılabilir. Doğal diller
yaşantı sonucunda doğal biçimde oluşmuştur. Doğal dillerde tam bir formülasyon yoktur. Kurgusal diller insanlar
tarafından formüle edilebilecek biçimde tasarlanmış dillerdir. Bilgisayar dilleri kurgusal dillerdendir. Kurgusal
dillerde istisnalar ya yoktur ya da çok azdır. Sentaks ve semantik tutarlıdır. Doğal dillerde pek çok istisna vardır.
Doğal dillerin zor öğrenilmesinin en önemli nedenlerinden birisi de istisnalardır.

Bilgisayar bilimlerinde kullanılan dillere *bilgisayar dilleri (computer languages)* denilmektedir. Bir bilgisayar
dilinde akış varsa ona aynı zamanda *programlama dili de (programming language)* denilmektedir. Örneğin HTML bir
bilgisayar dilidir. Fakat HTML'de bir akış yoktur. Bu nedenle HTML bir programlama dili değildir. HTML'de de sentaks ve
semantik kurallar vardır. Oysa örneğin Python'da bir akış da vardır. O halde Python bir programlama dilidir.

Programlama Dillerinin Sınıflandırılması
========================================

Programlama dilleri üç biçimde sınıflandırılabilir:

1) Seviyelerine Göre Sınıflandırma
2) Kullanım Alanlarına Göre Sınıflandırma
3) Programlama Modeline Göre Sınıflandırma

**Seviyelerine Göre Sınıflandırma:** Seviye (level) bir programlama dilinin insan algısına yakınlığının bir ölçüsüdür.
Yüksek seviyeli diller kolay öğrenilebilen insana yakın dillerdir. Alçak seviyeli diller bilgisayara yakın dillerdir.
Olabilecek en alçak seviyeli diller 1'lerden 0'lardan oluşan saf makine dilleridir. Bunun biraz yukarısında sembolik
makine dilleri (assembly languages) bulunur. Biraz daha yukarıda orta seviyeli diller bulunmaktadır. Daha yukarıda ise
yüksek seviyeli, en yukarıda da *çok yüksek seviyeli diller* vardır. Aslında aynı kategorideki diller arasında da bir
seviye farkı söz konusudur. Yani örneğin iki yüksek seviyeli programlama dili aslında aynı seviyede olmayabilir.

**Kullanım Alanlarına Göre Sınıflandırma:** Bu sınıflandırma biçimi dillerin hangi amaçla daha çok kullanıldığına
yöneliktir. Tipik sınıflandırma şöyle yapılabilir:

- Bilimsel ve Mühendislik Diller: C, C++, Java, C#, Fortran, Python, Pascal, Matlab gibi...
- Veritabanı Yoğun İşlemlerde Kullanılan Diller: SQL, Foxpro, Clipper, gibi...
- Dinamik Web Sayfalarının Oluşturulmasında Kullanılan Diller: PHP, C#, Java, Python, Perl gibi...
- Animasyon Dilleri: Action Script gibi...
- Yapay Zeka, Makine Öğrenmesi ve Veri Bilimi Uygulamalarında Kullanılan Diller: Lisp, Prolog, Python, C, C++, C#, Java
  gibi...
- Sistem Programlama Dilleri: C, C++, Rust, Sembolik Makine Dilleri
- Genel Amaçlı Diller: C, C++, Pascal, C#, Java, Python, Basic gibi...

**Programlama Modeline Göre Sınıflandırma:** Program yazarken hangi modeli (paradigm) kullandığımıza yönelik
sınıflandırmadır. Altprogramların birbirlerini çağırmasıyla program yazma modeline *prosedürel programlama modeli
(procedural programming paradigm)* denilmektedir. Bir dilde yalnızca alt programlar oluşturabiliyorsak, sınıflar
oluşturamıyorsak bu dil için *prosedürel programlama modeline uygun olarak tasarlanmış* bir dil diyebiliriz. Örneğin
klasik Basic, Fortran, C, Pascal prosedürel dillerdir. Bir dilde sınıflar varsa ve program sınıflar kullanılarak
yazılıyorsa böyle dillere *nesne yönelimli diller (object oriented languages)* denilmektedir. Eğer program formül yazar
gibi yazılıyorsa bu modele de fonksiyonel model (functional paradigm), bu modeli destekleyen dillere de fonksiyonel
diller denilmektedir. Bazı dillerde program görsel olarak fare hareketleriyle oluşturulabilmektedir. Bunlara görsel
diller denir. Bazı diller birden fazla programlama modelinin kullanılmasına olanak sağlayacak biçimde tasarlanmıştır.
Bunlara da çok modelli diller (multiparadigm languages) denilmektedir. Örneğin C++ gibi, Python gibi diller çok modelli
dillerdir.

Python Dilinin Sınıflandırılması
--------------------------------

O halde Python için şunları söyleyebiliriz: Python yüksek seviyeli, bilimsel ve mühendislik uygulamalarda, yapay zeka,
makine öğrenmesi ve veri bilimi uygulamalarında, Web programlamada kullanılabilen genel amaçlı, prosedürel ve nesne
yönelimli, fonksiyonel özellikleri olan çok modelli bir programlama dilidir.

Python dilinin en önemli özelliği kolay olması, hızlı kod yazılabilmesi ve birtakım işlemlerin az tuşa basılarak (diğer
programlama dilleriyle kıyaslandığında) gerçekleştirilmesidir. Python matematiksel alana yakın bir programlama dilidir.
Bu nedenle makine öğrenmesi ve veri bilimi alanlarında en çok tercih edilen dil olmuştur. Ancak Python yorumlayıcı
temelli çalıştığı için nispeten yavaş bir dildir.

Sentaks Betimleme Yöntemleri
============================

Programlama dillerinin sentakslarını betimlemek için pek çok meta dil oluşturulmuştur. Bunlardan en bilineni ve en çok
kullanılanı BNF (Backus-Naur Form) denilen dildir. Gerçekten de bugün programlama dillerinin resmi standartlarında ya da
referanslarında hep BNF notasyonu ya da bunun türevleri kullanılmaktadır. Python'un orijinal referans kitabında da bu
notasyon tercih edilmiştir. BNF notasyonu ISO tarafından da standardize edilmiştir. Bunun ismine EBNF denilmektedir.
Ancak BNF notasyonunun anlaşılması biraz zordur ve ek çalışma gerektirmektedir. BNF ve EBNF notasyonları Derneğimizde
*Sistem Programlama ve İleri C Uygulamaları - II* kursunda ele alınmaktadır.

Kursumuzda sentaks açıklamak için BNF ya da EBNF yerine *açısal parantez köşeli parantez tekniği* kullanılacaktır. Bu
teknikte köşeli parantez içerisindekiler isteğe bağlı (optional) öğeleri açısal parantez içerisindekiler zorunlu öğeleri
belirtmektedir. Diğer tüm atomlar aynı pozisyonda bulunmak zorundadır. Örneğin C dilindeki ``if`` deyimi bu notasyonla
şöyle belirtilir:

.. code-block:: text

   if (<ifade>)
       <deyim>
   [
   else
       <deyim>
   ]

Python Komut Satırı (REPL) Ortamı
=================================

Python bir programlama dili olmasına karşın pek çok gerçekleştirim ve dağıtım bize Python ifadelerini bir komut
satırında yazma olanağı da vermektedir. Python tarafından sunulan bu komut yorumlayıcı ortam birtakım kod parçalarının
test edilmesinde sıklıkla kullanılmaktadır. Biz de kursumuzda sık sık bu komut yorumlayıcı ortamı kullanacağız. Bu tür
komut yorumlayıcı ortamlara bir süredir *REPL (Read and Evaluate and Print Loop)* da denilmektedir. Komut yorumlayıcı
ortamlarda bir imleç eşliğinde kullanıcıdan bir komut beklenir. Komut yorumlayıcı bu komutu çalıştırır ve yeniden imleç
eşliğinde komut bekler. İşte Python'daki komut satırı ortamları da bu biçimde Python deyimlerini tek tek işletmek
amacıyla kullanılmaktadır. Bu tür ortamlar yalnızca Python'da değil Ruby, R, Swift gibi pek çok programlama dilinde de
yardımcı bir öğe olarak bulunmaktadır.

Aslında Python programları bu komut yorumlayıcı ortamda yazılan deyimlerin peşi sıra hızlı bir biçimde çalıştırılması
ile çalıştırılmaktadır. CPython yorumlayıcısının komut satırındaki ismi *python* ya da *python3* biçimindedir. Bir
programı çalıştırmak için komut satırında Python yorumlayıcısının ismi ve onun yanına çalıştırılacak program ismi
yazılır. Örneğin:

.. code-block:: text

   F:\Dropbox\Kurslar\Python\Src>python sample.py
   0
   1
   2
   3
   4
   5
   6
   7
   8
   9

Burada ``sample.py`` çalıştırılmak istenen Python programının ismini belirtmektedir. İşte python yorumlayıcısının
isminden sonra çalıştırılacak programın ismi yazılmadan ENTER tuşuna basılırsa CPython yorumlayıcısının komut satırı
ortamına geçilir. Aynı komut satırı CPython dağıtımının IDLE IDE'sinde de bulunmaktadır. Spyder IDE'sinde editörün
sağında da benzer bir komut satırı bulunmaktadır. Bu komut satırına IPython denilmektedir.

Aslında IPython Spyder olmadan bağımsız olarak da install edilebilmektedir. IPython komut satırı programını aşağıdaki
gibi install edebilirsiniz:

.. code-block:: text

   F:\> pip install ipython

Python dünyasında yaygın olarak kullanılan diğer bir araç da *Jupyter Notebook* denilen araçtır. Jupyter Notebook
programı tarayıcı tabanlı çalışmaktadır. Anaconda Navigator içerisinden çalıştırılabilir.

Python komut satırı uygulamalarında programcı bir Python deyimi girer, komut satırı uygulaması bunu çalıştırır. Sonucu
ekrana yazar ve yeniden imlece düşer. Biz kursumuzun başında bu ortamı yoğun olarak kullanacağız. Bu ortamda bir
değişkenin ismi yazılıp ENTER tuşuna basılırsa o değişkenin içerisindeki değer doğrudan ekrana basılmaktadır. Örneğin:

.. code-block:: pycon

   >>> a = 10
   >>> b = a * 2
   >>> a
   10
   >>> b
   20

Dinamik Tür Sistemi
-------------------

Python dinamik tür sistemine (dynamic type system) sahip bir dildir. Dinamik tür sistemine sahip dillerde değişkenlerin
türleri akışın hangi noktada olduğuna bağlı olarak değişebilir. Başka bir deyişle bu tür dillerde biz aynı değişkene
istediğimiz türden bilgileri atayabiliriz. O anda değişkene hangi türden bir bilgi atamışsak onun türü o anda atadığımız
değerin türünden olur. Yine başka bir deyişle bu tür dillerde aslında değişkenlerin değil o değişkenlerin tuttuğu ya da
referans ettiği nesnelerin türleri vardır. Bunun tersine *statik tür sistemi (static type system)* denilmektedir. Yaygın
pek çok programlama dili statik tür sistemine sahiptir. Örneğin C, C++, Java, C#, Pascal gibi. Bu dillerde bir değişken
önce bildirilir. Bildirim sırasında onun türü de belirtilir. Sonra o değişken faaliyet alanı boyunca hep o türden olur.
Türü bir daha değiştirilemez.

Python'da Atomlar ve Boşluk Karakterleri
========================================

Atomlar
-------

Atomlar Python'da beş gruba ayrılmaktadır:

**1) Anahtar Sözcükler (Keywords):** Dil için özel anlamı olan değişken ismi olarak kullanılması yasaklanmış atomlardır.
Örneğin programlama dillerinde sıkça gördüğümüz ``if``, ``while``, ``for`` gibi atomlar birer anahtar sözcüktür. Anahtar
sözcük olan atomların listesi her programlama dilinde diğerlerinden farklı olabilir. Örneğin:

.. code-block:: python

   a = 10

Burada ``a`` bir değişkendir. Ancak örneğin:

.. code-block:: text

   if = 10

``if`` ismini bir değişken ismi olarak kullanamayız. Çünkü ``if`` Python'da bir anahtar sözcüktür.

**2) Değişkenler (Identifiers):** İsmini bizim ya da başkalarının istediği gibi verebildiği atomlara değişken
denilmektedir. Örneğin:

.. code-block:: python

   a = 10

Burada ``a`` bir değişken atomdur. Örneğin:

.. code-block:: python

   print(a)

Burada ``print`` de ``a`` da birer değişken atomdur. Burada ``print`` Python'un standart kütüphanesindeki bir fonksiyon
ismidir. Ancak yorumlayıcı için bu ismin özel bir anlamı yoktur. Bu isim değişken ismi olarak da kullanılabilir.
Örneğin:

.. code-block:: python

   print = 20

Dolayısıyla ``print`` bir anahtar sözcük değildir, değişken atomdur.

**3) Sabitler (Literals):** Programlama dillerinde doğrudan yazılmış olan sayılara sabit (literal) denilmektedir.
Örneğin:

.. code-block:: python

   a = b + 10

Burada ``a`` ve ``b`` birer değişken atomdur ancak ``10`` bir sabit atomdur. Bir değer ya bir değişken içindedir ya da
doğrudan kullanılmıştır. ``b + 10`` işleminde ``b``'nin içerisindeki değer ile doğrudan yazılmış ``10`` toplanmaktadır.

**4) Operatörler (Operators):** Bir işleme yol açan işlem sonucunda bir değer üretilmesini sağlayan atomlara operatör
denilmektedir. Örneğin ``+``, ``-``, ``*`` gibi semboller birer operatördür. Örneğin:

.. code-block:: python

   a = b + 10

Burada ``a`` ve ``b`` birer değişken atomdur. ``=`` ve ``+`` operatör atomlardır. ``10`` ise bir sabit atomdur.

**5) Ayıraçlar (Delimiters / Punctuators):** Bunlar ifadeleri birbirinden ayırmak için kullanılan atomlardır. Örneğin
``';'``, ``':'`` gibi atomlar birer ayıraç atomdur. Örneğin:

.. code-block:: python

   if a == 10:
       print('Ok')

Bu program parçasında ``if`` satırının sonundaki ``':'`` karakteri bir ayıraç atomdur.

Boşluk Karakterleri
-------------------

Programlama dillerinde boşluk duygusu oluşturmak için kullanılan karakterlere boşluk karakterleri (white space)
denilmektedir. İngilizce SPACE karakteri denildiğinde ASCII ve UNICODE 32 numaralı karakter anlaşılır. Bu karakter
klavyelerimizde uzun çubuklu tuşa basınca çıkartılmaktadır. Ancak İngilizce *white space* denildiğinde tüm boşluk
karakterleri anlaşılmaktadır. Tipik boşluk karakterleri şunlardır:

- SPACE
- TAB
- VTAB
- LF (ya da CR/LF)

Windows'ta ENTER tuşuna bastığımızda aslında iki karakter kodu dosyaya dahil edilmektedir: CR (Carriage Return) ve LF
(Line Feed). Ancak UNIX/Linux ve macOS sistemlerinde yalnızca LF karakteri dosyaya dahil edilmektedir. Windows'ta
yalnızca CR karakteri *bulunulan satırın başına geçmek için*, yalnızca LF karakteri *aşağı satırın bulunulan sütuna
geçmek için* kullanılmaktadır. Dolayısıyla Windows'ta *aşağı satırın başına geçmek için* yalnızca CR ya da yalnızca LF
karakterleri yeterli değildir. Bunların CR/LF biçiminde bir arada bulunması gerekir. Halbuki UNIX/Linux ve macOS
sistemlerinde tek başına LF karakteri bu işi yapmaktadır.

TAB Karakteri
-------------

Klavyeden TAB tuşuna basıldığında elde edilen karaktere TAB karakter denilmektedir. TAB karakter ASCII ve UNICODE
karakter tablosunda 9 numaralı karakterdir. TAB karakter aslında yatay biçimde belirli bir miktar zıplamak için
kullanılır. Ancak TAB karakterin ne kadar zıplamaya yol açacağı konusunda bir belirleme yapılmamıştır. Bu tamamen TAB
karakteri ele alan ortamın (tipik olarak editörün) tercihine bağlıdır. Biz TAB karakter görüldüğünde ne kadar
zıplanacağını editörün ayarlarından değiştirebiliriz. Programcıların en çok kullandığı TAB aralığı 4'tür. Ancak bazı
ortamlar ve editörler TAB karakteri gördüğünde bulunulan yerden itibaren n karakter kadar zıplamak yerine ilk *tab
durağına (tab stop)* gidebilmektedir. Aslında bilgisayar klavyesi daktilo temel alınarak geliştirilmiştir. Tab durakları
daktilolarda mekanik bir biçimde oluşturulmaktadır.

Programlama editörlerinde genellikle isteğe bağlı biçimde TAB karakter yerine n tane SPACE karakterinin basılması
sağlanabilmektedir. Yani programcı isterse editör seçeneklerinden TAB tuşuna basıldığında dosyaya TAB karakter yerine
örneğin 4 tane SPACE karakterinin basılmasını sağlayabilmektedir. Bunun bir avantajı farklı editörlerde aynı görüntünün
elde edilmesidir. Dezavantajı ise kaynak programın dosyada daha fazla yer kaplamasıdır. Örneğin IDLE IDE'sinde, Spyder
IDE'sinde ve PyCharm IDE'sinde TAB yerine her zaman programcı tarafından ayarlanan bir miktarda (default'u 4) SPACE
karakteri basılmaktadır. Python programlamasında TAB tuşuna basıldığında dosyaya TAB karakter yerine belli miktar SPACE
karakterinin basılması tercih edilen bir durumdur.

İlk Python Programları ve Temel Kavramlar
=========================================

İlk Python Programı
-------------------

Python'da *Merhaba Dünya* yazısını ekrana basan program aşağıdaki gibi yazılabilir:

.. code-block:: python

   print('Merhaba Dünya')

Bir Python programını komut satırından şöyle çalıştırabiliriz:

.. code-block:: text

   python <dosya ismi>

Örneğin:

.. code-block:: text

   python sample.py

Eğer python program isminden sonra çalıştırılacak dosyanın ismi belirtilmezse Python yorumlayıcısı REPL (komut satırı)
ortamına girer. Bu ortamdan ``quit()`` yazarak çıkabilirsiniz.

macOS ve Linux sistemlerinde Python yorumlayıcısının iki versiyonu eşzamanlı biçimde bulundurulabilmektedir. Bu duruma
dikkat ediniz. Genellikle *python* ismi Python'un 2.7'li sürümlerini çalıştırmak için ``python3`` ismi ise 3'lü
sürümlerini çalıştırmak için kullanılmaktadır.

.. code-block:: python

   print('Merhaba Dünya')

Basit Deyimler
--------------

Python'da ifadelerden oluşan basit deyimler tek bir satırda yazılmak zorundadır. Eğer bir satıra birden fazla basit
deyim yerleştirilecekse bunların arasına ``';'`` atomu getirilmelidir. Örneğin:

.. code-block:: python

   a = 10; b = 20

Burada satırın sonundaki basit deyimin sonuna da ``';'`` getirilebilirdi. Ancak bu durum gereksizdir. Zaten Python'da
Enter karakteri (LF ya da CR/LF karakterleri) bir basit deyimin bitmiş olduğunu belirtir. Yani yukarıdaki kod parçası
aşağıdaki gibi yazılmış olsaydı da bir sorun oluşturmayacaktı:

.. code-block:: python

   a = 10; b = 20;

Tek Tırnak ve Çift Tırnak
-------------------------

Python'da bir yazının tek tırnak içerisine alınmasıyla çift tırnak içerisine alınması arasında bir farklılık yoktur.
Fakat C, C++, Java, C# gibi dillerde tek tırnak ile çift tırnak kullanımı farklı anlamlara gelmektedir. Bu durumda
*Merhaba Dünya* programını şöyle de yazabilirdik:

.. code-block:: python

   print("Merhaba Dünya")

Python programcılarının bir bölümü yazılar için tek tırnak kullanırken bir bölümü çift tırnak kullanmaktadır. Ancak tek
tırnak Python'da daha yaygın bir kullanıma sahiptir. Biz de kursumuzda zorunluluk olmadıkça (bazı durumlarda zorunluluk
oluşabilmektedir) çift tırnak yerine tek tırnak kullanacağız.

İfadeler
--------

Programlama dillerinde değişkenlerin, operatörlerin ve sabitlerin her bir kombinasyonuna (birleşimine) *ifade
(expression)* denilmektedir. Örneğin:

.. code-block:: python

   a
   a + 2
   a + 2 - b * c
   10

birer ifadedir.

Tek başına bir değişken ve sabit ifade belirtmektedir. Ancak tek başına bir operatör ifade belirtmez.

Python'da Temel Türler
======================

Bir programlama dilini öğrenirken ilk öğrenilmesi gereken şey o programlama dilindeki türlerin neler olduğudur. Tür
(type) bir nesnenin bellekte ne kadar yer kapladığını, onun içerisindeki bilginin formatını, onun hangi operatörlerle
işleme sokulabileceğini belirten temel bir özelliktir. Python tür bakımından minimalist biçimde tasarlanmıştır.
Python'da 6 tane temel tür vardır:

- ``int``
- ``float``
- ``str``
- ``bool``
- ``complex``
- ``NoneType`` (``None``)

Python'un tür bakımından minimalist tasarımı programlamayı oldukça kolaylaştırmaktadır. C, C++, Java ve C# gibi
dillerdeki temel türlerin sayısı Python'dakinin iki, üç katı kadardır.

Giriş derslerinde Python'un dinamik tür sistemine sahip bir programlama dili olduğunu belirtmiştik. Bu dillerde
*bildirim (declaration)* biçiminde bir kavram yoktur. Bir değişkene en son hangi türden bir değer atanmışsa değişken o
türden olur. Halbuki statik tür sistemine sahip C, C++, Java ve C# gibi dillerde değişkenin türü *bildirim
(declaration)* bir işlemle programcı tarafından belirlenir. Değişken yaşamı boyunca hep o türden kalır.

type Fonksiyonu
---------------

Bir değişkenin türünü anlamak için ``type`` fonksiyonu kullanılmaktadır. ``type`` tıpkı ``print`` fonksiyonu gibi Python
Standart Kütüphanesindeki built-in bir fonksiyondur. Biz bir değişkeni ``type`` fonksiyonuna sokarsak onun türünün ne
olduğunu anlayabiliriz. Örneğin:

.. code-block:: pycon

   >>> a = 10
   >>> type(a)
   <class 'int'>
   >>> a = 1.23
   >>> type(a)
   <class 'float'>
   >>> a = 'ankara'
   >>> type(a)
   <class 'str'>
   >>> a = False
   >>> type(a)
   <class 'bool'>
   >>> a = 3j+2
   >>> type(a)
   <class 'complex'>
   >>> a = None
   >>> type(a)
   <class 'NoneType'>

Tabii bir program içerisinde bir değişkenin türünü yazdıracaksak bu durumda ``print`` fonksiyonunu da kullanmalıyız.
Örneğin:

.. code-block:: python

   x = 10
   print(type(x))

   x = 'ali'
   print(type(x))

int Türü
--------

Yukarıda da belirttiğimiz gibi Python'da bir değişkene hangi türden değer atanmışsa değişken o türden olur. Python'da
bir değişkene nokta içermeyen bir sayı atandığında o değişken artık ``int`` türünden olur. Python'da ``int`` türünün bir
sınırı yoktur. Yani sınırsız bir biçimde basamak içerebilir. Halbuki C, C++, Java ve C# gibi dillerde ``int`` türünün
belli bir byte uzunluğu vardır. Dolayısıyla bu dillerde biz ancak belli aralıktaki sayıları ``int`` türden bir nesnenin
içerisine yerleştirebiliriz. Tabii Python'da her ne kadar ``int`` türünün bir sınırı yoksa da Python yorumlayıcıları
içsel limitlerinden dolayı buna bir sınır getirebilmektedir.

.. code-block:: pycon

   >>> a = 3928239847982347923749823749827349872398472983749823748982934234
   >>> type(a)
   <class 'int'>

Aşağıdaki kodu bir program olarak çalıştırınız.

.. code-block:: python

   a = 10287364872364872348762348762

   print(type(a))      # <class 'int'>

float Türü
----------

Python'da noktalı sayılar ``float`` isimli türle temsil edilmiştir. ``float`` türü 8 byte uzunlukta kayan noktalı (IEEE
754 long real format) bir formata sahiptir. Python'daki ``float`` türü C, C++, Java ve C# dillerindeki ``double`` türü
ile aynıdır. (O dillerde ayrıca 4 byte uzunluğunda ``float`` isimli başka bir tür de vardır.) Örneğin:

.. code-block:: pycon

   >>> f = 3.14
   >>> type(f)
   <class 'float'>
   >>> f = 3.0
   >>> type(f)
   <class 'float'>
   >>> f = 3
   >>> type(f)
   <class 'int'>

Yuvarlama Hataları
------------------

Noktalı sayıların tutuluş formatından kaynaklanan ve ismine *yuvarlama hatası (rounding error)* denilen bir olgu vardır.
Yuvarlama hatası *bir noktalı sayının tam olarak ifade edilemeyip ona yakın bir sayının ifade edilmesiyle oluşan* bir
hatadır. Yuvarlama hataları sayıyı ilk kez depolarken de oluşabilir, aritmetik işlemler sonucunda da oluşabilir. Ancak
programcının bu yuvarlama hataları konusunda bilinçli olması gerekir.

Yuvarlama hataları her noktalı sayıda ortaya çıkmaz bazı noktalı sayılarda ortaya çıkar. Yuvarlama hataları sayı ilk kez
depolanırken ortaya çıkabildiği gibi, bir işlem sonucunda da ortaya çıkabilmektedir. Bugün işlemcilerin kullandığı IEEE
754 numaralı formatta yuvarlama hatalarını ortadan kaldırmanın bir yolu yoktur. Eğer yuvarlama hataları istenmiyorsa bu
durumda özel başka türler tercih edilebilir. Örneğin Python Standart Kütüphanesindeki ``decimal`` türü yapay bir tür
olsa da yuvarlama hatalarına olanak vermemektedir. Programlama dillerinde yuvarlama hataları yüzünden iki noktalı
sayının tam eşitliğinin karşılaştırılması uygun kabul edilmemektedir. Çünkü iki noktalı sayı yuvarlama hatalarından
dolayı birbirine eşit olacakken olmayabilir.

Aşağıda yuvarlama hatasına bir örnek verilmiştir. Burada 0.3'ten 0.1 çıkartıldığında 0.2 elde edilememiştir. 0.2'ye çok
yakın olan başka bir değer elde edilmiştir:

.. code-block:: pycon

   >>> a = 0.3
   >>> b = 0.1
   >>> c = a - b
   >>> c
   0.19999999999999998

Yuvarlama hatalarından dolayı *kayan noktalı formatları (floating points)* kullanan programlama dillerinde noktalı
sayılar üzerinde eşitlik karşılaştırması hatalı sonuçların elde edilmesine yol açabilmektedir. Bu nedenle bu dillerde
noktalı sayılarda eşitlik karşılaştırması yapılmamalıdır. Örneğin:

.. code-block:: pycon

   >>> 0.3 - 0.1 == 0.2
   False

bool Türü
---------

Bir değişkene ``True`` ya da ``False`` anahtar sözcükleri atanırsa o değişken ``bool`` türünden olur. ``bool`` türü
``True`` ve ``False`` biçiminde yalnızca iki değere sahiptir. Programcılar *doğru-yanlış*, *olumlu-olumsuz*,
*evet-hayır* gibi iki değer içeren olguları genellikle ``bool`` türü ile temsil ederler. Tabii yalnızca Python'da değil
diğer programlama dillerinin çoğunda aslında ``bool`` türden bir değişken 0 ya da 1 gibi bir sayı tutmaktadır. Yani biz
bir değişkene ``True`` değerini atasak bile aslında bu değişken içsel olarak muhtemelen bu değeri 1 sayısı biçiminde
tutacaktır. Diğer programlama dillerinden geçenlerin dikkat etmesi gereken bir nokta Python'daki ``True`` ve ``False``
anahtar sözcüklerinin ilk harflerinin büyük harf olmasıdır. Halbuki pek çok dilde bu anahtar sözcükler küçük harflerle
isimlendirilmiştir. Örneğin:

.. code-block:: pycon

   >>> b = True
   >>> b
   True
   >>> type(b)
   <class 'bool'>
   >>> b = False
   >>> b
   False
   >>> type(b)
   <class 'bool'>
   >>> b = 'True'
   >>> b
   'True'
   >>> type(b)
   <class 'str'>

str Türü
--------

Python'da yazıları tutan türe ``str`` denilmektedir. Bu türün ismi ``str`` olsa da biz bu türe *string* de diyeceğiz.
String oluşturmak için tek tırnak ya da çift tırnak kullanılır. Daha önceden de belirttiğimiz gibi tek tırnakla çift
tırnak arasında Python'da hiçbir farklılık yoktur. Bazı programlama dillerinde tek tırnak ile çift tırnak tamamen farklı
anlamlara gelmektedir. Bu dillerden geçen kişiler Python'da tek tırnak ile çift tırnak arasında bir fark olmadığına
dikkat etmelidir. Biz kursumuzda ağırlıklı olarak tek tırnak kullanımını tercih edeceğiz.

Pek çok programlama dilinde tek bir karakteri tutmakta kullanılan ``char`` isimli bir tür de bulunmaktadır. Ancak
Python'da böyle bir tür yoktur. Tek karakterli string'ler bu gereksinimi karşılamaktadır. Örneğin C, C++, Java ve C#
dillerinde tek bir karakter tek tırnakla birden fazla karakterden oluşan yazılar da çift tırnakla ifade edilmektedir.
Oysa Python'da karakter ve string biçiminde iki ayrı tür yoktur. Karakterler tek karakterden oluşan string'lerle ifade
edilmektedir. Dolayısıyla Python'da tek tırnakla çift tırnak arasında da bir farklılık kalmamaktadır.

.. code-block:: pycon

   >>> s = 'Ankara'
   >>> s
   'Ankara'
   >>> type(s)
   <class 'str'>
   >>> k = "Ankara"
   >>> k
   'Ankara'
   >>> type(k)
   <class 'str'>

Karmaşık Sayılar (complex Türü)
===============================

Python'da karmaşık sayılar için ``complex`` isimli bir tür de bulundurulmuştur. Bir ``complex`` nesnesi oluşturmak için
``'j'`` harfi kullanılır. Ancak ``j`` harfinden önce ona bitişik olan bir sayı getirilmesi zorunludur. Bu sayı genel
olarak ``int`` ya da ``float`` olabilir. Complex sayılara ``'+'`` ya da ``'-'`` operatörü ile bir gerçek kısım da
ekleyebiliriz. Örneğin:

.. code-block:: pycon

   >>> z = 3j+2
   >>> z
   (2+3j)
   >>> type(z)
   <class 'complex'>

Karmaşık sayının ``j`` kısmı 1 ise biz bunu ``j`` biçiminde belirtemeyiz. Çünkü bu durumda ``j`` bir değişken gibi ele
alınır. O halde bizim ``j`` yerine ``1j`` biçiminde ``j`` kısmını belirtmemiz gerekir. Örneğin:

.. code-block:: pycon

   >>> z = 1j+2
   >>> type(z)
   <class 'complex'>
   >>> z
   (2+1j)

Tabii karmaşık sayıları belirtirken önce sanal kısmın belirtilmesi zorunlu değildir. Örneğin:

.. code-block:: pycon

   >>> z = 3+4j
   >>> z
   (3+4j)
   >>> type(z)
   <class 'complex'>

Biz kursumuzda iki operand'lı operatörlerin iki tarafına bir SPACE boşluk bırakacağız. Ancak karmaşık sayıları
belirtirken Python programcıları genellikle ``'+'`` operatörünün iki yanına boşluk yerleştirmemektedir.

Karmaşık sayılar üzerinde ``+``, ``-``, ``*``, ``/`` gibi işlemler yapılabilmektedir. Örneğin:

.. code-block:: pycon

   >>> x = 3j+2
   >>> y = 7j-3
   >>> z = x * y
   >>> z
   (-27+5j)

.. code-block:: pycon

   >>> a = 1 + 2j
   >>> b = 3j
   >>> c = a + b
   >>> a
   (1+2j)
   >>> b
   3j
   >>> c
   (1+5j)
   >>> type(a)
   <class 'complex'>
   >>> type(b)
   <class 'complex'>
   >>> type(c)
   <class 'complex'>

None Değeri (NoneType Türü)
===========================

Python'da ``None`` anahtar sözcüğü ile temsil edilen özel bir değer vardır. Bu ``None`` değeri ``NoneType`` isimli bir
türdendir. ``None`` değeri *yokluk*, *boşluk*, *hiçlik*, *öylesinelik* ve *başarısızlık* gibi durumları ifade etmek için
kullanılmaktadır. Biz bir değişkenin içerisine ``None`` değerini atadığımızda artık o değişken ``NoneType`` türünden
olur. (``None`` sözcüğündeki ilk harf olan ``'N'``\ nin büyük yazıldığına dikkat ediniz.) Komut satırında içerisinde
``None`` bulunan bir değişkenin ismini yazdığımızda ekrana bir şey basılmaz. Ancak ``print`` fonksiyonuyla bu değişken
yazdırılmak istendiğinde ``None`` yazısı görüntülenmektedir.

.. code-block:: pycon

   >>> a = None
   >>> a
   >>> print(a)
   None
   >>> type(a)
   <class 'NoneType'>

Değişkenlerin Yaratılması
=========================

Statik tür sistemine sahip programlama dillerinde bir değişken kullanılmadan önce derleyiciye tanıtılmak zorundadır. Bu
tanıtma eylemine *bildirim (declaration)* denilmektedir. Fakat Python gibi dinamik tür sistemine sahip programlama
dillerinde bildirim diye bir kavram yoktur. Zaten bu tür dillerde bildirim işleminin bir anlamı da olamaz. Python'da bir
değişken ona ilk kez değer atandığında yaratılmaktadır. (Halbuki statik tür sistemine sahip programlama dillerinde
değişkenler bildirim sırasında yaratılırlar.)

Biz Python'da henüz yaratılmamış olan bir değişkeni ifadelerde kullanamayız. Tabii onu yaratma amacıyla atama
operatörünün solunda kullanabiliriz. Bir değişkenin yaratımı ona bir ifadenin atanmasıyla yapılmaktadır. Örneğin:

.. code-block:: python

   a = 10          # a değişkeni yaratılıyor
   b = a * 2       # b değişkeni yaratılıyor
   c = b           # c değişkeni yaratılıyor

.. code-block:: python

   a = 12.3
   b = a + 1       # geçerli a yaratılmış, b de yaratılıyor
   c = x + 2       # x yaratılmamış error oluşur

Yukarıda da ifade ettiğimiz gibi Python'da bir değişken ona ilk kez değer atandığında yaratılır ve değişkenin türü de
ona atanan değerin türünden olur. Eninde sonunda değişkenlere bir biçimde sabitlerin atanması gerekmektedir.
Programlamaya başlayan kişiler yalnızca değişkenlerin türleri olduğunu sanabilmektedir. Halbuki sabitlerin de türleri
vardır. Şimdi sabit türleri üzerinde duracağız.

Sabitler
========

Programlarda doğrudan yazdığımız sayılara ya da yazılara *sabit (literals)* denilmektedir. Sabitler işin başında
değişkenleri yaratmak için kullanılırlar. Sabitler bir değişkene atandığında değişken de o sabitin türünden olur.

int Türden Sabitler
-------------------

**1)** Sayı nokta içermiyorsa böyle sayılar ``int`` türden sabit belirtir. Örneğin:

.. code-block:: text

   0
   123
   1234567
   18

birer ``int`` türden sabit belirtmektedir.

``int`` türden sabitler ``0x`` ya da ``0X`` ile başlatılarak 16'lık sistemde de yazılabilirler. Örneğin:

.. code-block:: python

   a = 0x10

Burada ``0x10`` ``int`` türden sabittir. Ancak 16'lık sistemde belirtilmiştir. Dolayısıyla aslında ``a``'nın içerisinde
10'luk sistemde 16 değeri bulunacaktır. Örneğin:

.. code-block:: pycon

   >>> a = 0x10
   >>> a
   16
   >>> type(a)
   <class 'int'>

16'lık sisteme İngilizce *hex system* ya da *hexadecimal system* denilmektedir.

``int`` bir sabit ``0o`` ya da ``0O`` öneki ile 8'lik sistemde de belirtilebilmektedir. Örneğin:

.. code-block:: pycon

   >>> a = 0o10
   >>> a
   8
   >>> type(a)
   <class 'int'>

8'lik sisteme İngilizce *octal system* denilmektedir.

Nihayet ``int`` sabitler ``0b`` ya da ``0B`` önek ile başlatılarak 2'lik sistemde de belirtilebilmektedir. Örneğin:

.. code-block:: pycon

   >>> a = 0b1010
   >>> a
   10
   >>> type(a)
   <class 'int'>

2'lik sisteme İngilizce *binary system* denilmektedir.

Her ne kadar Python'da ``int`` türden sabitler 10'luk sistemin yanı sıra 16'lık, 8'lik ve 2'lik sistemde belirtiliyor
olsa da Python yüksek seviyeli bir dil olduğu için Python programcıları bu sayı sistemleriyle ilgili işlemleri oldukça
seyrek yapmaktadır.

.. code-block:: pycon

   >>> a = 123
   >>> a
   123
   >>> type(a)
   <class 'int'>
   >>> a = 0o123
   >>> a
   83
   >>> type(a)
   <class 'int'>
   >>> a = 0x123
   >>> a
   291
   >>> type(a)
   <class 'int'>
   >>> a = 0b101010
   >>> a
   42
   >>> type(a)
   <class 'int'>

Alt Tire ile Basamaklara Ayırma
-------------------------------

Python'da ``int`` türden sabitler yazılırken sayıların aralarına alt tire karakteri konulabilir. Bu kural uzun
tamsayılarda okunabilirliği artırmak amacıyla dile sokulmuştur. Ancak iki tane alt tire yan yana bulundurulamaz, sayının
başında ve sonunda da alt tire bulundurulamaz. Alt tire 10'luk, 16'lık, 8'lik ve 2'lik sistemlerdeki yazımlarda da
kullanılabilmektedir. Örneğin:

.. code-block:: python

   a = 1_000_000_000

Burada programcı bir milyar sayısı kolay algılanabilsin diye onu alt tire karakterleriyle basamaklarına ayrıştırmıştır.
Tabii alt tire ile binler basamağından ayrıştırma zorunlu değildir. Örneğin aşağıdaki sabit de geçerlidir:

.. code-block:: python

   a = 1_0_0_0_0_00_00_0

Tabii bu biçimde basamaklara ayrıştırmanın bir faydası olmadığı gibi okunabilirliği bozucu etkisi vardır. Diğer
sistemlerdeki sayılar da alt tire ile benzer biçimde basamaklara ayrıştırılabilmektedir. Örneğin:

.. code-block:: python

   x = 0x1234_5678
   y = 0o123_456
   z = 0b1010_0001

.. code-block:: pycon

   >>> a = 1_000_000_000
   >>> a
   1000000000
   >>> a = 0x1234_5678
   >>> a
   305419896
   >>> a = 0B1010_0101
   >>> a
   165
   >>> a = 1_0_0_0
   >>> a
   1000

float Türden Sabitler
---------------------

**2)** Bir sayı nokta içeriyorsa sabit ``float`` türdendir. Noktanın soluna ya da sağına bir şey yazılmamışsa 0 yazılmış
olduğu varsayılır. Örneğin:

.. code-block:: python

   a = 3.14

Burada ``3.14`` sabiti ``float`` türdendir. Dolayısıyla ``a``'nın türü de ``float`` olacaktır. Örneğin:

.. code-block:: python

   b = 10

Burada ``10`` ``int`` türden sabittir. Dolayısıyla ``b`` de ``int`` türden olacaktır. Örneğin:

.. code-block:: python

   c = 10.

Noktanın soluna ya da sağına bir şey yazılmazsa 0 yazılmış olduğu kabul edilmektedir. Bu Fortran'dan beri gelen bir
gelenektir. Burada ``10.`` sayısı ``10.0`` ile aynı anlama gelir. Dolayısıyla ``float`` türden bir sabit belirtir.
Örneğin:

.. code-block:: python

   d = .1

Burada ``.1`` sayısı ``0.1`` ile aynı anlamdadır. Dolayısıyla ``float`` türdendir.

``float`` sabitlerde de alt tire benzer amaçla kullanılabilmektedir. ``float`` sabitler tıpkı diğer programlama
dillerinde olduğu gibi üstel biçimde de belirtilebilmektedir. Bunun için önce nokta içeren ya da içermeyen bir sayısal
kısım sonra ``'e'`` ya da ``'E'`` harfi sonra da on üzeri anlamına gelen kuvvet değeri bulundurulur. Örneğin ``1.2e-3``
değeri 1.2 x 10^-3 anlamına gelmektedir. Tabii üstel biçimdeki sayıda hiç nokta olmasa bile (``1e3`` örneğindeki gibi)
sabit ``float`` kabul edilir. ``float`` sabitlerde de basamaklamak için alt tire kullanılabilmektedir.

.. code-block:: pycon

   >>> a = 2.3
   >>> type(a)
   <class 'float'>
   >>> b = .28
   >>> type(b)
   <class 'float'>
   >>> c = 12.
   >>> type(c)
   <class 'float'>
   >>> d = 10_3.23_45_57
   >>> type(d)
   <class 'float'>
   >>> e = 1e40
   >>> type(e)
   <class 'float'>
   >>> f = -1.2e-2
   >>> type(f)
   <class 'float'>
   >>> g = 1.23_45e2_3
   >>> type(g)
   <class 'float'>

Bir ``int`` sabiti pratik bir biçimde ``float`` sabit yapmak için sayının sonuna nokta konulması yeterlidir. Örneğin:

.. code-block:: pycon

   >>> a = 123
   >>> type(a)
   <class 'int'>
   >>> a = 123.
   >>> type(a)
   <class 'float'>

C, C++, Java ve C# gibi dillerde sabitlerin sonlarına bazı sonekler getirilebilmektedir. Python'da böyle bir sonek
getirme durumu yoktur.

bool Türden Sabitler
--------------------

**3)** ``bool`` türden iki sabit vardır: ``True`` ve ``False``. Python'da ``bool`` türü aritmetik işlemlere
sokulabilmektedir. Bu durumda ``True`` 1 olarak ``False`` 0 olarak işleme girmektedir. Örneğin:

.. code-block:: pycon

   >>> b = True
   >>> x = b + 10
   >>> x
   11
   >>> type(x)
   <class 'int'>

``bool`` türü aritmetik işlemlere sokulduğunda diğer operand ``int`` ise sonuç ``int`` türden ``float`` ise sonuç
``float`` türden elde edilir. Örneğin:

.. code-block:: pycon

   >>> b = True
   >>> x = True + 1.2
   >>> x
   2.2
   >>> type(x)
   <class 'float'>

İki ``bool`` değeri kendi aralarında işleme sokarsak sonuç ``int`` türden elde edilmektedir. Örneğin:

.. code-block:: pycon

   >>> x = True + True
   >>> x
   2
   >>> type(x)
   <class 'int'>

Python'daki ``bool`` sabitlerin ilk harflerinin büyük harf olduğuna dikkat ediniz.

.. code-block:: pycon

   >>> a = True
   >>> type(a)
   <class 'bool'>
   >>> b = False
   >>> type(b)
   <class 'bool'>
   >>> c = a * 3
   >>> c
   3
   >>> type(c)
   <class 'int'>
   >>> d = True + True
   >>> d
   2
   >>> type(d)
   <class 'int'>

str Türden Sabitler
-------------------

**4)** Python'da bir yazı tek tırnak ya da çift tırnak arasına alınırsa bu ifade ``str`` türünden sabit belirtir. Bu
bağlamda tek tırnakla çift tırnak arasında hiçbir farklılık yoktur. Python'un 2'li versiyonları stringleri ASCII
karakterleri biçiminde saklıyordu. Ancak 3'lü versiyonlarla birlikte Python'da tüm string'ler UNICODE tablo esas
alınarak tutulmaya başlandı. UNICODE tabloda her karakter 2 byte ile temsil edilmektedir. Böylece Python stringlerinin
içerisinde biz dünyanın bütün karakterlerini yerleştirebiliriz. Boş bir string oluşturmak da geçerlidir. Örneğin:

.. code-block:: pycon

   >>> s = 'ağrı dağı'
   >>> s
   'ağrı dağı'
   >>> type(s)
   <class 'str'>
   >>> s = ''
   >>> s
   ''
   >>> type(s)
   <class 'str'>

.. code-block:: pycon

   >>> a = 'ankara'
   >>> a
   'ankara'
   >>> type(a)
   <class 'str'>
   >>> b = 'ağrı dağı'
   >>> b
   'ağrı dağı'
   >>> type(b)
   <class 'str'>
   >>> c = "burdur"
   >>> c
   'burdur'
   >>> type(c)
   <class 'str'>
   >>> d = ''
   >>> d
   ''
   >>> type(d)
   <class 'str'>

UNICODE Tablo ve Ters Bölü Karakterleri
---------------------------------------

UNICODE tablonun ilk 128 karakteri standart ASCII tablosu ile aynıdır. İkinci 128'lik karakteri ASCII Latin-1 (ISO
8859-1) code page'i ile aynıdır. ASCII ve UNICODE tablonun ilk 32 karakteri görüntülenemeyen (nonprintable) kontrol
karakterlerinden oluşmaktadır. Bu karakterleri yazdırmaya çalıştığımızda ekranda bir şey görmeyiz. Ancak bir eylem
oluşur. Bu özel karakterlerin bazıları ters bölü tekniği ile kullanıma sunulmuştur. Bir yazı içerisinde önce bir ters
bölü sonra da onun yanına onunla bitişik özel bazı karakterler getirilirse bu iki karakter aslında görünmeyen özel bazı
karakterleri temsil eder. Bunlara *ters bölü karakterleri* ya da İngilizce olarak *escape sequence* denilmektedir. Ters
bölü karakterlerinin listesi şöyledir:

.. list-table::
   :header-rows: 1
   :widths: 15 25 60

   * - Karakter
     - İsim
     - Açıklama
   * - ``\a``
     - Alert
     - (ekrana yazdırılırsa beep sesi çıkar)
   * - ``\b``
     - Backspace
     - (imleç backspace tuşuna basılmış gibi bir geri gider)
   * - ``\f``
     - Form feed
     - (bu karakter yazıcıya gönderilirse yazıcı bir sayfa atar)
   * - ``\n``
     - New Line
     - (imleç aşağı satırın başına geçirilir)
   * - ``\r``
     - Carriage Return
     - (imleç bulunulan satırın başına geçirilir)
   * - ``\t``
     - (Horizontal) Tab
     - (imleç yatay olarak ilk tab stop'a atlar)
   * - ``\v``
     - Vertical Tab
     - (İmleç düşey olarak bir tab atlar)

Bu ters bölü karakterleri string'lerin içerisinde tek bir karakter olarak değerlendirilmektedir. Örneğin:

.. code-block:: python

   s = 'ali\nveli'
   print(s)

Burada şöyle bir görüntü oluşacaktır:

.. code-block:: text

   ali
   veli

Buradaki ``\n`` karakteri tek bir karakter olarak ele alınmaktadır. Örneğin:

.. code-block:: python

   s = 'ali\rveli'
   print(s)

Burada önce ali yazısı ekrana yazılacak sonra ``\r`` karakteri yazdırılmak istendiğinde imleç bulunulan satırın başına
geçecek ve sonra veli yazısı ali yazısını ezerek oraya yazılacaktır.

Python'da tek tırnak içerisindeki tek tırnak, çift tırnak içerisindeki çift tırnak soruna yol açmaktadır. Örneğin:

.. code-block:: python

   s = 'Türkiye'nin başkenti Ankara'dır'      # sentaks hatası!

Burada Python yorumlayıcısı yazının içindeki tek tırnağı string oluşturmakta kullanılan tek tırnak olarak ele alır ve
ifade bir sentaks hatası oluşturur. İşte tek tırnak karakterini tek tırnak içerisinde sorunsuz bir biçimde yazabilmek
için ``\'`` kullanılmaktadır. ``\'`` yazı içerisinde gerçek tek tırnak anlamına gelmektedir. Örneğin:

.. code-block:: python

   s = 'Türkiye\'nin başkenti Ankara\'dır'      # geçerli

Tabii çift tırnak içerisinde tek tırnak kullanmak bu biçimde bir sorun oluşturmaz. Örneğin:

.. code-block:: python

   s = "Türkiye'nin başkenti Ankara'dır"      # geçerli

Tabii biz yine istersek tek tırnak karakterini çift tırnak içerisinde de ``\'`` biçiminde belirtebiliriz. Aynı problem
çift tırnak içerisinde çift tırnak için de oluşmaktadır. Örneğin:

.. code-block:: text

   s = "Bu "altın" değerinde bir kuraldır"     # sentaks hatası

Çift tırnak içerisinde çift tırnak karakterini ``\"`` biçiminde kullanabiliriz. Örneğin:

.. code-block:: python

   s = "Bu \"altın\" değerinde bir kuraldır"   # geçerli

Tabii tek tırnak içerisinde çift tırnak kullanmak bir soruna yol açmaz. Örneğin:

.. code-block:: python

   s = 'Bu "altın" değerinde bir kuraldır'     # geçerli

Tabii biz yine tek tırnak içerisinde çift tırnak karakterini ``\"`` biçiminde yazabiliriz.

.. code-block:: pycon

   >>> a = 'ankara'
   >>> a
   'ankara'
   >>> type(a)
   <class 'str'>
   >>> b = 'ağrı dağı'
   >>> b
   'ağrı dağı'
   >>> type(b)
   <class 'str'>
   >>> c = "burdur"
   >>> c
   'burdur'
   >>> type(c)
   <class 'str'>
   >>> d = ''
   >>> d
   ''
   >>> type(d)
   <class 'str'>
   >>> e = 'Türkiye\'nin başkenti Ankara\'dır'
   >>> print(e)
   Türkiye'nin başkenti Ankara'dır
   >>> f = "Türkiye'nin başkenti Ankara'dır"
   >>> print(f)
   Türkiye'nin başkenti Ankara'dır
   >>> g = "Bu konuyu \"vurgulamak\" istiyorum"
   >>> print(g)
   Bu konuyu "vurgulamak" istiyorum
   >>> h = 'Bu konuyu "vurgulamak" istiyorum'
   >>> print(h)
   Bu konuyu "vurgulamak" istiyorum

String içerisindeki ters bölü karakterinin kendisini ters bölü biçiminde yazarsak o karakter eğer yanındaki karakter
yukarıda listelediğimiz özel karakterlerinden biri ise tek karakter olarak değil yanındaki karakterle birlikte özel
anlamı olan başka bir karakter olarak ele alınır. Örneğin:

.. code-block:: python

   path = 'C:\temp\a.dat'

Burada ``\t`` karakteri *tab karakter* olarak, ``\a`` karakteri de *alert karakteri* olarak ele alınacak ve yol ifadesi
yanlış biçimde oluşturulacaktır. İşte bu tür durumlarda yazı içerisinde ters bölü karakterinin kendisinin yazılması
isteniyorsa bu karakter ``\\`` biçiminde yazılmalıdır. Örneğin:

.. code-block:: pycon

   >>> path = 'C:\temp\a.dat'
   >>> print(path)
   C:      emp.dat
   >>> path = 'C:\\temp\\a.dat'
   >>> print(path)
   C:\temp\a.dat

C, C++, Java ve C# gibi dillerde ters bölü karakterinin yanındaki karakter yukarıda listelediğimiz özel karakterlerden
biri değilse ters bölü karakterlerinden biri değilse bu durum sentaks bakımından geçerli kabul edilmemektedir. Halbuki
Python'da ters bölü karakterinin yanındaki karakter yukarıda listesini verdiğimiz özel karakterlerinden biri değilse
artık orada ters bölü karakteri gerçekten ters bölü karakteri olarak ele alınmaktadır. Örneğin:

.. code-block:: python

   path = "C:\day\month"

Bu string C'de geçersizdir. Ancak Python'da geçerlidir. Çünkü ``\d`` ve ``\m`` biçiminde bir özel karakter yoktur.
Dolayısıyla ``\d`` karakterleri gerçekten ters bölü karakteri ve ``d`` karakteri olarak ele alınmaktadır. Fakat
programcının yine de ters bölü karakterinin kendisini iki ters bölü karakteri ile yazması tavsiye edilmektedir. Örneğin:

.. code-block:: python

   path = "C:\\day\\month"

Örneğin:

.. code-block:: pycon

   >>> path = "C:\day\month"
   <stdin>:1: SyntaxWarning: invalid escape sequence '\d'
   >>> print(path)
   C:\day\month
   >>> path = "C:\\day\\month"
   >>> print(path)
   C:\day\month

Yeni Python yorumlayıcıları bu tür durumlarda uyarı mesajı da verebilmektedir.

Komut satırında ``str`` türünden bir değişkeni ``print`` fonksiyonu ile yazdırdığımızda gerçekten ters bölü karakterleri
kendi işlevleri ile işlem görmektedir. Ancak ``str`` türünden değişkenin ismini yazıp ENTER tuşuna bastığımızda bu
durumda ilgili yazı programcıların kolay anlaması için ters bölülü biçimde görüntülenmektedir. Örneğin:

.. code-block:: pycon

   >>> s = 'ali\nveli'
   >>> print(s)
   ali
   veli
   >>> s
   'ali\nveli'

Ham String'ler (r Öneki)
------------------------

Bir string'in önüne (yani soluna) onunla yapışık ``'r'`` ya da ``'R'`` karakteri getirilirse (Buradaki ``r`` *regular*
sözcüğünden geliyor) bu string'ler içerisindeki ters bölü karakterleri gerçekten ters bölü karakterleri anlamına gelir.
Tabii içinde hiç ters bölü karakteri olmayan string'lerin başına ``'r'`` ya da ``'R'`` getirmenin bir anlamı yoktur.
Ancak yasak da değildir.

.. code-block:: pycon

   >>> path = 'C:\temp\a.dat'
   >>> print(path)
   C:      emp.dat
   >>> path = 'C:\\temp\\a.dat'
   >>> print(path)
   C:\temp\a.dat
   >>> path = r'C:\temp\a.dat'
   >>> print(path)
   C:\temp\a.dat
   >>> path = R'C:\temp\a.dat'
   >>> print(path)
   C:\temp\a.dat
   >>> s = r'ali, veli, selami'  # başına r getirmenin bir anlamı yok
   >>> print(s)
   ali, veli, selami

Tek Satır Kuralı ve Bitişik String'ler
--------------------------------------

Python'da tek tırnak ve çift tırnak içerisindeki yazılar tek satıra (aynı satıra) yazılmak zorundadır. Örneğin:

.. code-block:: text

   s = 'ali veli
   selami'

Bu yazım geçersizdir. Ancak aralarında hiçbir operatör olmayan *aynı satıra yazılmış olan* iki string sanki string'miş
gibi yorumlayıcı tarafından birleştirilmektedir. Örneğin:

.. code-block:: pycon

   >>> s = 'bugün hava' ' çok güzel'
   >>> print(s)
   bugün hava çok güzel

Üç Tırnaklı String'ler
----------------------

Python'da string'ler tek tırnağın ve çift tırnağın yanı sıra üç tek tırnak ve üç çift tırnakla da belirtilebilirler.
(İki tek tırnak ya da iki çift tırnak biçiminde bir sentaks yoktur.) Örneğin:

.. code-block:: pycon

   >>> s = """ankara"""
   >>> print(s)
   ankara
   >>> s = '''izmir'''
   >>> print(s)
   izmir

Üç tek tırnak ile üç çift tırnak arasında bir farklılık yoktur. Üçlü tırnakların tekli tırnaklardan iki farklılığı
vardır:

**1)** Normalde tek tırnak içerisindeki yazılar tek bir satırda yazılmak zorundadır. Ancak üç tırnaklı yazılar farklı
satırlara bölünerek yazılabilir.

**2)** Üç tek tırnak içerisinde tek tırnak, üç çift tırnak içerisinde çift tırnak bir soruna yol açmaz.

String'in tek tırnak ya da üç tırnak ile ifade edilmesi arasında ters bölü karakter sabitleri bakımından bir farklılık
yoktur. Yine üç tırnaklı string'lerin başına ``'r'`` ya da ``'R'`` öneki getirilebilir. Bu durumda yine buradaki ters
bölü karakterleri gerçekten ters bölü karakteri olarak değerlendirilir.

.. code-block:: python

   s = '''Bugün hava
   çok güzel'''
   print(s)

   s = '''Türkiye'nin başkenti Ankara'dır'''
   print(s)

   s = '''c:\temp\a.dat'''
   print(s)

   s = r'''c:\temp\a.dat'''
   print(s)

   s = """"Türkiye'nin başkenti Ankara'dır. "Ankara" büyük bir şehirdir"""
   print(s)

   s = '''Türkiye'nin başkenti Ankara'dır. "Ankara" büyük bir şehirdir'''
   print(s)

Üç Tırnaklı String'lerde Tırnak Kullanımı
=========================================

Üç tek tırnağın ya da üç çift tırnağın içerisindeki tek tırnak ya da çift tırnak yazının başında olabilir. Ancak istisna
olarak yazının sonunda olamaz. Çünkü Python'da ardışıl en uzun karakterlerden atom yapılmaktadır. Örneğin:

.. code-block:: python

   s = """"Bugün" hava çok sıcak"""        # geçerli, çift tırnak üç çift tırnağın başında olabilir

Ancak örneğin:

.. code-block:: text

   s = """Bugün hava çok "sıcak""""        # geçersiz! çift tırnak üç çift tırnağın sonunda olamaz.

Python yorumlayıcısı yukarıdaki ifadeyi şöyle atomlarına ayrıştıracaktır:

.. code-block:: text

   s
   =
   """Bugün hava "sıcak"""
   "

Burada yazının sonundaki ``"`` soruna yol açacaktır. Tabii biz yine ters bölü karakter sabitlerini üç tırnakların
içerisinde kullanabiliriz:

.. code-block:: python

   s = """Bugün hava çok "sıcak\""""       # geçerli artık \" yazının bir parçası durumunda

Burada söylenilenlerin hepsi üç tırnak için de benzer biçimde geçerlidir.

UNICODE String'ler ve u Öneki
=============================

Python'un 2'li versiyonlarında bir byte'lık ASCII tablosu kullanılıyordu. (ASCII tablosu aslında 7 bitlik bir tablodur.
Ancak tablonun ikinci 128'lik kısmı çeşitli ülkelere göre düzenlenmiştir.) Bu versiyonlarda UNICODE string'ler için
string'lere yapışık ``'u'`` ya da ``'U'`` önekleri kullanılıyordu. Ancak Python'un stringleri zaten 3'lü versiyonlarla
birlikte default UNICODE haline getirilmiştir. Bugün hala bu ``'u'`` ya da ``'U'`` öneki geçerli olsa da artık bunun bir
işlevi kalmamıştır. Dolayısıyla biz artık uzunca bir süredir Python'da string'leri UNICODE karakterlerle
oluşturabiliriz. Örneğin:

.. code-block:: python

   s = "Ağrı dağı çok yüksek"

Bu yazıdaki özel karakterler dünyanın her yerinde Türkçe'deki özel karakterler olarak ele alınmaktadır. Karakter
kodlaması (character encoding) önemli ve biraz ayrıntıları olan bir konudur. Bu konu ayrıntılı biçimde ileride ayrı bir
başlık halinde ele alınacaktır.

.. code-block:: python

   s = u'Ağrı Dağı çok yüksek'             # artık u önekine hiç gerek yok
   print(s)

   s = 'Ağrı Dağı çok yüksek'
   print(s)

bytes Türü ve b Öneki
=====================

Tek tırnakların ya da üç tırnakların önüne onlarla yapışık ``'b'`` ya da ``'B'`` öneki getirilirse elde edilen nesne
``bytes`` denilen bir türden olur. Yani artık bu nesne ``str`` türünden değildir. ``bytes`` türü ileride ayrı bir başlık
altında ele alınacaktır.

.. code-block:: python

   s = b'Bu bir denemedir'
   print(s)            # b'Bu bir denemedir'
   print(type(s))      # <class 'bytes'>

Bitişik String'lerin Birleştirilmesi
====================================

Python'da (tıpkı C Programlama Dilinde olduğu gibi) aralarında hiçbir atom olmayan yan yana iki string otomatik olarak
birleştirilmektedir. Tabii bu iki string'in aynı satır üzerinde olması gerekir. Örneğin:

.. code-block:: python

   s = 'ali'    'veli'

ile,

.. code-block:: python

   s = 'aliveli'

aynı anlamdadır. Ancak string'lerden en az biri üç tırnaklı ise bunlar farklı satırlarda bulunabilir. Önemli olan
birinci string'in bittiği satırda ikinci string'in başlamış olmasıdır. Örneğin:

.. code-block:: python

   s = 'ali' """veli
   selami"""

ifadesi geçerlidir.

complex Türden Sabitler
=======================

**5)** Python'da ``'j'`` harfi önünde yapışık bir ``float`` ya da ``int`` sabitle kullanıldığında ``complex`` türden bir
sabit belirtir. ``complex`` sabitler ``'j'`` nin yanı sıra ``+`` ya da ``-`` operatörü ile bir gerçek kısma da sahip
olabilirler. Yalnızca ``j`` değerine sahip karmaşık sayı oluşturmak için ``1j`` ifadesini kullanmak gerekir. Çünkü tek
başına ``j`` bir değişken ismi olarak ele alınmaktadır. Aslında ``3j+2`` gibi bir ifadede ``3j`` ``complex`` sabit
belirtmektedir. Bir ``complex`` sayı ``int`` ya da ``float`` ile toplanır ya da çıkartılırsa sonuç ``complex`` türünden
olmaktadır.

``complex`` türünden sabitlerde bir noktaya dikkat ediniz. ``j`` harfi önüne bir sayı getirilmemişse bir değişken atom
olarak ele alınmaktadır. Eğer ``j`` harfinin önüne bir sayı getirilirse bu durumda ``j`` artık bir değişken olarak değil
karmaşık sayının i'li kısmını belirtir hale gelmektedir. Örneğin:

.. code-block:: python

   j = 5
   z = 3j + j
   print(z)            # (5+3j)

.. code-block:: python

   z = 1j
   print(z)

   z = -2j + 5
   print(z)

   z = 0j + 2
   print(z)

None Sabiti
===========

**6)** ``None`` anahtar sözcüğü ``NoneType`` türünden sabit belirtmektedir. Zaten bu türden tek sabit ``None`` anahtar
sözcüğüdür. ``None`` değeri REPL ortamında yazılıp ENTER tuşuna basılırsa ekranda bir şey görülmez. Ancak ``None``
değeri ``print`` fonksiyonu ile yazdırılırsa ekranda ``None`` yazısı görülür.

.. code-block:: pycon

   >>> a = None
   >>> a
   >>> print(a)
   None
   >>> type(a)
   <class 'NoneType'>

Açıklama Satırları
==================

Python'da açıklama yazıları oluşturmak için (comment/remark) ``#`` kullanılmaktadır. ``#`` karakterinden satır sonuna
kadarki karakterler yorumlayıcı tarafından dikkate alınmamaktadır.

.. code-block:: python

   pi = 3.14159
   radius = 2

   area = pi * radius * radius        # dairenin alanı

Python'da etkisiz kod oluşturmak geçersiz değildir. Örneğin:

.. code-block:: python

   10 + 20

Böyle bir kodun bir anlamı yoktur. Çünkü bu kod program içerisinde bir durum değişikliği (side effect) oluşturmaz. Bu
bağlamda bir değişkene atanmamış string'ler de etkisiz koddur ve geçerlidir. O halde Python'da birden fazla satır
üzerinde yorumlama yapabilmek için üç tırnaklı string'ler kullanılabilir. Gerçekten de Python programcıları birden fazla
satıra yayılmış yorumlamaları üç tırnaklı string'lerle yaparlar.

.. code-block:: python

   """
   Merhaba Dünya
   Programı
   """

   print('Hello World')

Değişken İsimlendirme Kuralları
===============================

Python'da bir değişken ona ilk kez değer atandığında yaratılmaktadır. Değişken isimlendirmesinde diğer programlama
dillerinin çoğunda söz konusu olan kurallar geçerlidir. Bu kuralları şöyle özetleyebiliriz:

- Değişken ismi sayısal karakterlerle başlatılamaz, ancak alfabetik karakterlerle başlatılıp sayısal karakterlerle devam
  ettirilebilir. Alt tire karakteri alfabetik karakter kabul edilmektedir.

- Değişken isimleri anahtar sözcüklerden oluşturulamaz.

- Değişken isimleri boşluk karakterlerini içeremez.

- Değişken isimleri operatör karakterlerini içermez.

- Python *büyük harf-küçük harf duyarlılığı olan (case sensitive)* bir programlama dilidir. Yani değişken isimlerindeki
  büyük harflerle küçük harfler birbirinden farklıdır. C, C++, Java ve C# dilleri de böyledir. Ancak Pascal, Basic,
  Fortran gibi dillerde büyük harf küçük harf duyarlılığı yoktur (case insensitive). Yani o dillerde küçük harf
  karakterlerle onların büyük harf karşılıkları aynı karakterlermiş gibi ele alınmaktadır.

- Python 3'lü versiyonlarla birlikte UNICODE karakter tablosunu kullanmaya başlamıştır. Dolayısıyla değişken
  isimlendirmede UNICODE tablodaki bütün dillerin alfabetik karakterleri kullanılabilmektedir. Örneğin aşağıdaki gibi
  bir değişken ismi geçerlidir:

  .. code-block:: python

     ağrı_dağının_yüksekliği = 5137

- Python Language Reference içerisinde değişkenlerin maksimum uzunluğu konusunda bir şey söylenmemiştir. Bu durum
  değişkenlerin yeterince uzun olabileceği ancak bu limitin yorumlayıcıyı yazanların isteğine bırakılmış olduğu anlamına
  gelir.

Birden Fazla Sözcükten Oluşan İsimler
-------------------------------------

Çok eskiden programcılar değişken isimlerini kısa tutuyordu. Çünkü pek çok dilde değişkenlerin maksimum uzunlukları
konusunda yüksek olmayan limitler vardı. Sonraları bilgisayar sistemlerinin gelişmesiyle programların satır sayıları
artmaya başladı. Programcılar programları içerisinde çok fazla değişken kullanmaya başladılar. Böylece değişken isimleri
de uzamaya başladı. Birden fazla sözcük içeren değişkenlerde sözcükler arasında boşluk bırakılamadığı için
okunabilirliği sağlamak için bazı yazım biçimleri oluşturuldu. Bunlara değişken harflendirmesi biçimi (casting style) de
denilmektedir. Günümüzde birden fazla sözcük içeren değişkenler için üç yazım biçimi (ya da notasyon) kullanılmaktadır:

**1)** Klasik C tarzı harflendirme (yılan (snake) notasyonu da denilmektedir): Burada sözcüklerin arasına alt tire
getirilir. Örneğin:

.. code-block:: text

   number_of_students
   loop_count
   student_number

**2)** Deve Notasyonu (Camel Casting): Bu notasyonda ilk sözcüğün tamamı küçük harflerle yazılır. Sonraki her sözcüğün
yalnızca ilk harfleri büyük harflerle yazılır. Örneğin:

.. code-block:: text

   numberOfStudents
   loopCount
   studentNumber

**3)** Pascal Notasyonu (Pascal Casting): Pascal dilinde tercih edilen notasyon olduğu için bu isim verilmiştir. Bu
notasyonda her sözcüğün ilk harfi büyük yazılır. Örneğin:

.. code-block:: text

   NumberOfStudents
   LoopCount
   StudentNumber

C programlama dilinde C tarzı harflendirme tercih edilmektedir. Java'da ağırlıklı olarak deve notasyonu
kullanılmaktadır. Python'da programcıların büyük bölümü C tarzı harflendirmeyi tercih etmektedir. Biz de kursumuzda
birden fazla sözcükten oluşan değişken isimlerinde sözcüklerin arasına alt tire getireceğiz.

Her ne kadar Python büyük harf-küçük harf duyarlılığı olan bir dil ise de Python'da küçük harf yoğun bir harflendirme
tercih edilmektedir. Ancak sembolik sabit görevindeki değişkenler geleneksel olarak büyük harflerle isimlendirilir.
Sınıf isimlerini ise programcıların bir bölümü Pascal tarzı harflendirmektedir.

Bellek, Adres ve Gösterici Kavramı
==================================

CPU'ya elektriksel olarak doğrudan bağlı belleklere *ana bellek (main memory)* ya da *birincil bellek (primary memory)*
ya da halk arasında *RAM* denilmektedir. RAM'deki her byte'a ilk byte 0 olmak üzere artan sırada bir sayı karşılık
düşürülmüştür. Bu sayıya *ilgili byte'ın adresi* denilmektedir.

Programlama dillerinde bellekte erişilebilen bölgelere *nesne (object)* denir. Nesneler ana bellekte bir byte ya da daha
uzun byte yer kaplayabilirler. Her nesne bellekte bir yerdedir ve dolayısıyla her nesnenin bir adresi vardır. 1 byte'tan
uzun nesnelerin adresleri onların en küçük adresiyle ifade edilir. Örneğin bir nesne bellekte 4 byte yer kaplıyor olsun.
Bu byte'ların adresleri de 100102, 100103, 100104, 100105 olsun. Bu nesnenin adresi belirtilirken onun tüm byte'larının
adresleri ayrı ayrı belirtilmez. Yalnızca en küçük adres olan adres (örneğimizde 100102 adresi) belirtilir. Çünkü
işlemciler başlangıç adresi bilinen nesnelere çok hızlı bir biçimde (bunun için İngilizce *random access* terimi
kullanılmaktadır) erişebilmektedir.

Bir değişken başka bir nesnenin adresini tutuyorsa bu tür değişkenlere bazı dillerde *gösterici (pointer)* ya da
*referans (reference)* denilmektedir. Örneğin ``a`` nesnesi bellekte 200104 adresinde bulunuyor olsun eğer ``b`` nesnesi
``a``'nın adresi olan 200104 değerini tutuyorsa burada ``b`` değişkeni bir gösterici ya da referans durumundadır.

Python'da Değişkenler ve Adresler
=================================

Python'da değişkenler her zaman adres tutarlar. Bir değişkene bir değer atandığında aslında yorumlayıcı değişkene o
değerin bulunduğu yerin adresini atamaktadır. Örneğin:

.. code-block:: python

   a = 123

Burada yorumlayıcı RAM'de bir ``int`` nesne yaratır. Onun içerisine 123 değerini yerleştirir. Onun adresini ``a``'ya
atar. Birazdan biz şöyle yapmış olalım:

.. code-block:: python

   a = 3.14

Bu durumda yorumlayıcı RAM'de bir ``float`` nesne oluşturur. Onun içerisine 3.14 değerini yerleştirir. Bu kez onun
adresini ``a``'ya atar. Görüldüğü gibi Python'da değişkenler adres tutmaktadır. Asıl bilgiler (yani değerler) o adreste
bulunmaktadır. Biz Python'da adres tutan varlıklara değişken, değişkenin gösterdiği yere ise nesne denilmektedir.
Örneğin:

.. code-block:: python

   a = 'ankara'

Burada yorumlayıcı ``str`` türünden bir nesne oluşturur. Onun içerisine *ankara* yazısını yerleştirir. ``a`` değişkenine
de o nesnenin adresini atar. Burada ``a`` bir değişkendir. Adres tutmaktadır. Ancak ``a``'nın gösterdiği yerde ``str``
türünden bir nesne vardır.

Peki Python'da bir değişkeni ``type`` fonksiyonuna soktuğumuzda değişkenin türünü bu fonksiyon nasıl bilmektedir? İşte
nesnelerin içerisinde aslında yalnızca onların değerleri değil aynı zamanda türleri de tutulmaktadır. Örneğin:

.. code-block:: python

   a = 12.3
   print(type(a))

Burada ``type`` fonksiyonu ``a`` değişkeninin içerisindeki adrese bakar oradan nesnenin ``float`` türden olduğunu anlar.
Bu işlemden sonra şöyle yapmış olalım:

.. code-block:: python

   a = 'izmir'
   print(type(a))

Şimdi artık ``a`` önceki ``float`` nesneyi değil yeni yaratılmış olan ``str`` nesnesini göstermektedir. Yani ``a``
önceden ``float`` nesnesinin adresini tutarken artık ``str`` türünden nesnenin adresini tutmaya başlamıştır. ``type``
fonksiyonu ``a`` adresine eriştiğinde oradaki türün ``str`` olduğunu görmektedir. Tür bilgisinin değişkenin içerisinde
değil nesnenin içerisinde saklandığına dikkat ediniz.

Atamalar
--------

Python'da tüm atamalar adres atamasıdır. Yani bir atama işleminde her zaman atama operatörünün solundaki değişkene bir
adres atanmaktadır. Örneğin:

.. code-block:: python

   a = 10
   b = a

Burada ``a = 10`` ile önce 10 değeri ``int`` bir nesne yaratılarak onun içerisine yerleştirilir. ``a``'ya da bu nesnenin
adresi atanır. Sonra ``b = a`` işleminde ``a``'nın içerisindeki adres ``b``'ye atanmaktadır. Python'da değişkenler her
zaman adres tutarlar ve atamalar da her zaman adresler atanır. Yukarıdaki kod parçasında artık ``a``'nın ve ``b``'nin
içerisinde aynı nesnenin adresi bulunur.

Python'da değişkenlerin adres tutması gibi bir durum resmi dokümanlarda belirtilmemiştir. Değişkenler bir biçimde
nesneleri referans ederler. Aslında bu referans etme işlemi dinamik tür sistemine sahip programlama dillerinde değişik
biçimlerde yapılabilmektedir. Ancak bunu sağlamanın en doğal yolu adres yöntemidir. CPython'da böyle yapmaktadır. Biz
kursumuzda anlatım kolaylığı sağlamak için değişkenlerin adres tuttuğunu kabul edeceğiz.

id Fonksiyonu
-------------

Bir değişkenin içerisindeki adres ``id`` isimli built-in fonksiyonla elde edilebilir. (Aslında Python referans kitabına
göre ``id`` fonksiyonu nesne ile ilgili tek (unique) bir değer vermelidir. Ancak tipik olarak bu değer o nesnenin
adresidir.) Örneğin:

.. code-block:: pycon

   >>> a = 100
   >>> id(a)
   140720174990872
   >>> a = 'ankara'
   >>> id(a)
   2486054903920
   >>> a = 12.3
   >>> id(a)
   2486055027376

Burada ``a`` başlangıçta ``int`` bir nesnenin adresini tutarken daha sonra bir ``str`` nesnesinin ve daha sonra da
``float`` bir nesnenin adresini tutar hale gelmiştir. Örneğin:

.. code-block:: pycon

   >>> x = 123
   >>> y = x
   >>> id(x)
   140720174991608
   >>> id(y)
   140720174991608

Yukarıda da belirttiğimiz gibi Python'da her atama adres ataması anlamına gelir. Burada ``y = x`` işleminde aslında
``x``'in içerisindeki adres ``y``'ye atanmaktadır. Dolayısıyla artık ``x``'in ve ``y``'nin içerisinde aynı adresler
bulunmaktadır. Yani burada ``x`` ve ``y`` aynı ``int`` nesnesi göstermektedir.

Değişkenlerin İfadelerde Kullanılması
-------------------------------------

Python'da atama dışında her zaman biz bir değişkeni kullandığımızda değişkenin içerisindeki adresi değil, o adreste
bulunan nesnenin değerini kullanmış oluruz. Örneğin:

.. code-block:: python

   a = 1
   b = 2
   c = a + b

Burada önce bellekte ``int`` türden bir nesne yaratılacak onun içerisine 1 yerleştirilecek ve onun adresi ``a``'ya
atanacaktır. Sonra bellekte yeni bir ``int`` nesne yaratılacak onun içerisine 2 değeri yerleştirilip o nesnenin adresi
``b``'ye atanacaktır. Şimdi ``a`` ve ``b`` iki farklı ``int`` nesneyi göstermektedir. ``c = a + b`` işleminde ``a``'nın
içerisindeki adres ile ``b``'nin içerisindeki adres toplanmamaktadır. ``a``'nın içerisindeki adreste bulunan değerle
(burada 1) ``b``'nin içerisinde bulunan adresteki değer (burada 2) toplanmaktadır. Yorumlayıcı toplamdan elde edilen bu
3 değerini yeni ``int`` nesne yaratıp onun içerisine yerleştirir ve artık ``c`` içerisinde 3 olan ``int`` nesneyi
gösterir hale gelir. Örneğin:

.. code-block:: pycon

   >>> a = 1
   >>> b = 2
   >>> c = a + b
   >>> id(a)
   140720174987704
   >>> id(b)
   140720174987736
   >>> id(c)
   140720174987768

Değiştirilebilir ve Değiştirilemez Türler
=========================================

Her ne kadar Python'da her atama bir adres ataması anlamına geliyorsa da programcıların bazıları bunun farkında
değildir. Örneğin:

.. code-block:: python

   a = 10

Aslında burada Python'da önce bir ``int`` nesne yaratılıp ``a``'ya o ``int`` nesnenin adresi yerleştirilmektedir. Ancak
bazı kişiler sanki doğrudan 10 değerinin ``a``'ya yerleştirildiğini sanmaktadır. Bu tür bir sanı genellikle soruna yol
açmaz. Ancak bazı konuların anlaşılmasını engellemektedir.

Python'da türler (types), *değiştirilebilir (mutable)* ve *değiştirilemez (immutable)* olmak üzere ikiye ayrılmaktadır.
Değiştirilebilir türler türünden bir nesne yaratıldığında o nesnenin içerisindeki değer herhangi bir zaman
değiştirilebilir. Değiştirilemez türler türünden bir nesne yaratıldığında ise o nesnenin içerisindeki değerler nesne
yaratılırken onun içerisine yerleştirilir, bir daha da değiştirilemez. Python'un 6 temel türü de kategorik olarak
*değiştirilemez (immutable)* türlerdir. Daha açık bir biçimde belirtirsek:

- ``int`` türü değiştirilemez bir türdür
- ``float`` türü değiştirilemez bir türdür
- ``str`` türü değiştirilemez bir türdür
- ``bool`` türü değiştirilemez bir türdür
- ``complex`` değiştirilemez bir türdür
- ``NoneType`` değiştirilemez bir türdür

Python programcının değiştirilemez türden bir nesne yaratılırken onun başlangıçta belli bir değerle yaratıldığını ancak
bir daha da onun değerinin asla değişmeyeceğini biliyor olması gerekir. Bazı süreçleri değerlendirirken her zaman bu
özellik dikkate alınmalıdır.

``int``, ``float``, ``str``, ``bool``, ``complex`` ve ``NoneType`` türlerinin *değiştirilemez* olmasının ilginç bazı
sonuçları söz konusudur. Örneğin:

.. code-block:: pycon

   >>> a = 10
   >>> id(a)
   140711499592776
   >>> a = 20
   >>> id(a)
   140711499593096

Burada ``a`` değişkeni ``int`` türdendir. ``int`` nesne de kategorik olarak *değiştirilemez* bir türdür. O halde
``a``'ya ikinci kez değer atandığı durumda ``a = 20`` işlemi için önceki nesnenin içerisindeki 10
değiştirilemeyeceğinden dolayı içerisinde 20 olan farklı bir ``int`` nesne yaratılacak ve ``a`` artık o ``int`` nesneyi
gösterecektir.

.. code-block:: python

   a = 10
   print(id(a))

   a = 20
   print(id(a))

Bu durumda örneğin iki değişken aynı ``int`` nesneyi gösteriyor durumda olsun. Bunlardan birine atama yapıldığında
diğerinin değeri değişmez. Örneğin:

.. code-block:: python

   a = 10
   b = a

Burada ``a`` ve ``b`` aslında aynı nesneyi göstermektedir. Şimdi şu işlemi yapmış olalım:

.. code-block:: python

   a = 20

Burada ``int`` türü değiştirilemez olduğu için yeni bir ``int`` nesne yaratılacak onun içerisine 20 yerleştirilecek ve
``a`` da artık bu yeni nesneyi gösterecektir. Halbuki ``b`` hala içerisinde 10 olan eski nesneyi göstermektedir. Yani
buradaki semantik C, C++, Java ve C# gibi dillerdekiyle sonuç itibariyle aynı olacaktır.

.. code-block:: python

   a = 10
   b = a
   a = 20

   print(a)            # 20
   print(b)            # 10

Temel türlerin *değiştirilemez (immutable)* olması Python'a geçen pek çok kişi tarafından yadırganmaktadır. Çünkü
böylesi bir tasarım bazı basit işlemlerde bile yavaşlığa yol açabilmektedir. Örneğin bir döngü içerisinde sürekli bir
değişkeni 1 artırdığımızı düşünelim. Döngünün her yinelenmesinde yeni bir nesne yaratılacak belki de eski nesne çöp
toplayıcı tarafından silinecektir. Bunun yavaşlığa yol açacağı muhakkaktır. Her ne kadar döngüleri bilmiyor olsak da
aşağıda böyle bir örnek veriyoruz:

.. code-block:: python

   a = 0

   while a < 10:
       print(a, id(a))
       a = a + 1

Burada ``a`` değişkeninin ``id``'sinin sürekli değiştiğini göreceksiniz:

.. code-block:: text

   0 2172851716304
   1 2172851716336
   2 2172851716368
   3 2172851716400
   4 2172851716432
   5 2172851716464
   6 2172851716496
   7 2172851716528
   8 2172851716560
   9 2172851716592

Modüller ve import İşlemi
=========================

Python'un geniş bir standart kütüphanesinin olduğunu söylemiştik. Bu standart kütüphanede pek çok konuya ilişkin
fonksiyonlar ve sınıflar hazır bir biçimde bulunmaktadır. Standart kütüphanedeki fonksiyonların ve sınıfların önemli bir
bölümü çeşitli modüllerin içerisine yerleştirilmiştir. Bu fonksiyonları ve sınıfları kullanmadan önce o modülün *import
edilmesi* gerekmektedir. Örneğin karekök almakta kullanılan ``sqrt`` fonksiyonu ``math`` isimli bir modülün
içerisindedir. O halde ``sqrt`` fonksiyonunu kullanılmadan önce bu ``math`` isimli modülün aşağıdaki gibi import
edilmesi gerekir:

.. code-block:: python

   import math

Modülün içerisindeki fonksiyonlar ve sınıflar modül ismi ve ``'.'`` operatörüyle niteliklendirilerek kullanılırlar.
Örneğin:

.. code-block:: python

   a = math.sqrt(10)

gibi. Burada biz ``sqrt`` ismini doğrudan değil ``math.sqrt`` biçiminde kullandık. Ancak önce ``math`` modülünü import
ettik. Bir modülün import edilmesinin ne anlama geldiğini ileride ayrı bir başlık altında ele alacağız.

Python'un standart kütüphanesi python.org sitesinde *Python Standard Library* ismiyle dokümante edilmiştir. Bu dokümana
aşağıdaki bağlantıdan erişebilirsiniz:

https://docs.python.org/3/library/index.html

O halde Python için iki önemli doküman vardır:

**1)** Python dilinin resmi anlatımını yapan doküman: *Python Language Reference*

https://docs.python.org/3/reference/index.html

**2)** Python'un standart kütüphanesini açıklayan doküman: *Python Standard Library*

https://docs.python.org/3/library/index.html

Tüm Python dokümanları da aşağıdaki bağlantıda bulunmaktadır:

https://docs.python.org/3/

.. code-block:: python

   import math

   result = math.sqrt(10)
   print(result)

Built-in Fonksiyonlar
=====================

Standart kütüphane içerisindeki bazı fonksiyonları ve sınıfları hiç import işlemi yapmadan doğrudan kullanabilmekteyiz.
İşte bu fonksiyonlara ve sınıflara *built-in* fonksiyonlar ve sınıflar denilmektedir. Örneğin ``print``, ``type`` ve
``id`` fonksiyonları built-in fonksiyonlardır. Built-in fonksiyonların listesine *Python Standard Library* dokümanından
erişebilirsiniz.

input Fonksiyonu
================

Python'da ekrana (yani stdout dosyasına) yazan tek bir ``print`` fonksiyonu vardır. Benzer biçimde klavyeden (yani stdin
dosyasından) okuma yapan tek bir ``input`` isimli fonksiyon bulunmaktadır.

``input`` fonksiyonu argüman olarak bir yazı alır. Önce yazıyı ekrana basar. İmleci yazının sonunda bırakır. Sonra giriş
ister. Kullanıcı bir yazı girerek ENTER tuşuna basar. ``input`` fonksiyonu da girilmiş olan yazıyı bize ``str`` nesnesi
olarak verir. Örneğin:

.. code-block:: python

   s = input('Bir yazı giriniz:')
   print(s)

Burada önce ekrana *Bir yazı giriniz:* yazısı çıkacaktır. Biz bir yazı girip ENTER tuşuna bastığımızda ``input``
fonksiyonu ``str`` türünden bir nesne yaratıp girdiğimiz yazıyı o nesneye yerleştirecek ve o nesnenin adresini bize
verecektir. Örneğimizde bu adres ``s`` değişkenine atanmıştır.

``input`` fonksiyonu çağrılırken parantezlerin içi boş bırakılabilir. Bu durumda ``input`` herhangi bir yazı basmadan
giriş ister. Örneğin:

.. code-block:: python

   s = input()
   print(s)

.. code-block:: python

   s = input('Bir yazı giriniz:')
   print(type(s))
   print(s)

Tabii Python'da her türlü atama *adres ataması* anlamına geldiğine göre aslında biz ``input`` fonksiyonunun geri dönüş
değerini bir değişkene atadığımızda ``str`` nesnesinin adresini o değişkene atamış oluruz. Örneğin:

.. code-block:: python

   s = input('Bir yazı giriniz:')

Burada ``s`` değişkenine ``input`` fonksiyonu tarafından oluşturulmuş olan bir ``str`` nesnesinin adresi atanmaktadır.

Tür Dönüştürmesi
----------------

``input`` fonksiyonu her zaman okunan yazıyı ``str`` nesnesi olarak verir. Eğer biz ``int`` ya da ``float`` ya da diğer
türlerden okuma yapmak istiyorsak bu yazıyı ``int`` türüne, ``float`` türüne ya da diğer türlere dönüştürmeliyiz. Bu
dönüştürme aşağıdaki gibi yapılmaktadır:

.. code-block:: python

   val = T(input('yazı'))

Burada ``T`` elde edilmek istenen türü temsil etmektedir. Örneğin klavyeden ``int`` bir değer şöyle okunabilir:

.. code-block:: python

   val = int(input('Bir sayı giriniz:'))

Burada ``input`` fonksiyonundan alınan yazı ``int`` fonksiyonuna sokulmuştur. Buradaki ``int`` fonksiyonu yazıyı ``int``
türüne dönüştürmektedir. Aslında ``T`` bir tür belirtmek üzere ``T(...)`` ifadesi *T türüne dönüştürme* yapmaktadır.
Dolayısıyla aslında ``int(input('Bir değer giriniz'))`` ifadesinde aslında önce ``input`` fonksiyonu çalıştırılır.
Oradan bir ``str`` nesnesi elde edilir. Bu ``str`` nesnesi ``int`` türüne dönüştürülmektedir.

.. code-block:: python

   a = int(input('Bir değer giriniz:'))

   print(a * a)

   b = float(input('Bir değer giriniz:'))
   print(b * b)

Exception Kavramı
-----------------

Programın çalışma zamanı sırasında ortaya çıkan ciddi hatalara *exception* denilmektedir. Bir exception oluştuğunda
programcı oluşan bu exception'ı yakalayıp programın çalışmasını devam ettirebilir. Ancak programcı exception'ı
yakalamazsa program çöker. Exception işlemleri ileride ayrıntılarıyla ele alınacaktır. Örneğin biz klavyeden ``int`` bir
değer okumak isterken klavyeden girdiğimiz karakterler uygun değilse exception oluşur. Oluşan exception'ların birer türü
vardır. Bu tür genellikle ``XXXError`` biçiminde isimlendirilmiştir. Örneğin ``ValueError``, ``TypeError``,
``IndexError`` gibi.

Aşağıdaki örnekte bir sayı yerine bir isim girerek exception oluşturunuz.

.. code-block:: python

   a = int(input('Bir değer giriniz:'))

   print(a * a)

Fonksiyonlar ve Metotlar
========================

Python'da altprogramlara *fonksiyon (function)* denilmektedir. Küçük olmayan bir programın tek parça halinde yazılması
iyi bir teknik değildir. Programlar prosedürel teknikte mantıksal bakımdan parçalara ayrılır. Parçalar fonksiyonlar
biçiminde yazılır. Sonra da bu fonksiyonlar çağrılarak program çalıştırılır. Bir işin parçalara bölünüp parçalardan
bütünün oluşturulması yalnızca programlamada değil pek çok mühendislik faaliyetinde uygulanan bir tekniktir. Bir işin
parçalara ayrılıp parçaların oluşturulması ve sonra bir araya getirilmesi yazılımda sıkça uygulanan bir yöntemdir.

Bir fonksiyon ya bir sınıfın içerisindedir ya da sınıfın içerisinde değildir. Python dünyasında sınıfın içerisindeki
fonksiyonlara *metot (method)* denilmektedir. Yani Python dünyasında *fonksiyon (function)* sınıfın içerisinde olmayan
yordamlar için *metot (method)* ise sınıfın içerisinde bulunan yordamlar için kullanılmaktadır.

Fonksiyonların Çağrılması
-------------------------

Zaten var olan (yani yazılmış olan) bir fonksiyonun çalıştırılmasına programlamada *fonksiyonun çağrılması (function
call)* denilmektedir. Bir fonksiyon çağrıldığında onun içerisindeki kod çalıştırılır. Fonksiyonun çalışması bitince akış
kalınan yerden devam eder. Fonksiyon çağırma işleminin genel biçimi şöyledir:

.. code-block:: text

   <fonksiyon_ismi>([argüman_listesi])

Görüldüğü gibi fonksiyon isminden sonra ``(...)`` bulunmakta ve onların içlerine de *argümanlar* yazılmaktadır.
Argümanlar herhangi birer ifade olabilir. Eğer argümanlar birden fazla ise ``','`` atomu ile ayrılmaktadır. Örneğin:

.. code-block:: python

   print(a)

Burada ``a`` bir argümandır. Örneğin:

.. code-block:: python

   print(a, b, c)

Burada birden fazla argüman kullanılmıştır. Yukarıda da belirttiğimiz gibi argümanlar herhangi ifadelerden
oluşturulabilir. Örneğin:

.. code-block:: python

   print(a + b, c + d)

Burada iki argüman vardır. Argümanlardan biri ``a + b`` diğeri ise ``c + d`` biçimindedir.

Daha önce gördüğümüz gibi bir fonksiyon bir modülün içerisindeyse o fonksiyonu çağırmak için modülün ismi de
kullanılmaktadır. Örneğin:

.. code-block:: python

   import math

   math.sqrt(10)

gibi.

Bir metodun çağrılması için o metodun içinde bulunduğu sınıf türünden bir değişkenin bulunuyor olması gerekir. Metot
çağırma işleminin genel biçimi de şöyledir:

.. code-block:: text

   <sınıf türünde değişken>.<metodun ismi>([argüman listesi])

Bir modül içerisindeki fonksiyonu çağırma biçimiyle bir metodu çağırma biçimi birbirine benzemektedir.

Son 20 yıldır programlama anlatan dokümanlarda öylesine uydurulmuş fonksiyon isimleri için ``foo``, ``bar``, ``tar``
gibi isimler kullanılmaktadır. Biz de kursumuzda çeşitli örneklerde bu isimleri kullanacağız. Bu isimlerin hiçbir özel
anlamı yoktur. Örneğin:

.. code-block:: python

   foo()
   bar()
   tar()

is ve is not Operatörleri
=========================

Python'da ``is`` operatörü iki değişkenin aynı nesneyi gösterip göstermediğini anlamak için kullanılmaktadır. Bu
operatör ``bool`` bir değer üretmektedir. Eğer bu operatör ``True`` değer üretirse iki değişken aynı nesneyi gösteriyor
durumdadır (yani onların içerisinde aynı adres vardır). ``False`` değer üretirse bu durum iki değişkenin aynı nesneyi
göstermediği anlamına gelir. Bu durumda ``a is b`` ile ``id(a) == id(b)`` aynı anlamdadır.

.. code-block:: python

   a = 10
   b = 20

   result = a is b
   print(result)       # False

   a = 100
   b = a

   result = a is b
   print(result)       # True

``is not`` operatörü de ``is`` operatörünün tersi işlemi yapmaktadır. Yani ``a is not b`` işlemi eğer ``a``'nın
içerisindeki adres ``b``'nin içerisindeki adresten farklıysa ``True`` değerini, aynısıysa ``False`` değerini
üretmektedir.

.. code-block:: python

   a = 10
   b = 20

   result = a is not b
   print(result)       # True

   a = 100
   b = a

   result = a is not b
   print(result)       # False

Python'da ``None`` değerini içeren tek bir nesne vardır. Dolayısıyla biz farklı değişkenlere ``None`` değerini
atadığımızda aslında bu değişkenlere aynı adresi atamış oluruz. Örneğin:

.. code-block:: python

   a = None
   b = None

Burada ``a is b`` her zaman ``True`` değerini verecektir.

Kod Optimizasyonu
-----------------

Derleyiciler ve yorumlayıcılar kodu daha hızlı çalışacak ve/veya daha az yer kaplayacak biçimde yeniden
düzenleyebilmektedir. Buna *kod optimizasyonu* denilmektedir. Optimizasyon kodun anlamı değişmeyecek biçimde özenle
yapılmaktadır. Örneğin Python'da farklı değişkenlere aynı sabitleri atadığımızda temel türler değiştirilebilir
olmadığından aslında yorumlayıcı bu sabitler için tek bir yer ayırıp değişkenlere aynı nesnenin adresini
atayabilmektedir. Örneğin:

.. code-block:: pycon

   >>> a = 10
   >>> b = 10
   >>> c = 8 + 2
   >>> a is b
   True
   >>> a is c
   True
   >>> b is c
   True
   >>> id(a)
   140732013605960
   >>> id(b)
   140732013605960
   >>> id(c)
   140732013605960

Kod optimizasyonları tamamen çalışmakta olduğunuz derleyici ya da yorumlayıcıya hatta bazen onların versiyonlarına bağlı
biçimde yapılmaktadır. Bir optimizasyonu bir Python yorumlayıcısı yaparken diğeri yapmayabilir. Önemli olan böyle bir
kodu yeniden düzenleme hakkının yorumlayıcıya verilmiş olduğunun programcı tarafından bilinmesidir. Aşağıdaki koda
dikkat ediniz:

.. code-block:: python

   a = 5
   b = 10
   c = a + a

Burada yorumlayıcı ``a + a`` değerini 10 olarak hesapladığında yeniden bir ``int`` nesne yaratıp içerisine 10
yerleştirmek yerine zaten içerisinde 10 olan daha önce yarattığı nesnenin adresini ``c``'ye yerleştirebilir. Kodu
deneyerek yorumlayıcınızın bu optimizasyonu yapıp yapamadığına bakınız. Örneğin:

.. code-block:: python

   a = 5
   b = int(input('Bir değer giriniz:'))

Burada klavyeden girilen değer 5 ise yorumlayıcı boşuna yeni nesne yaratmadan daha önce yaratmış olduğu nesnenin
adresini ``b``'ye atayabilir.

.. code-block:: python

   a = 12345
   b = 12345

   result = a is b
   print(result)

   s = 'ali'
   k = 'ali'

   result = s is k
   print(result)

Operatörler
===========

Operatörlerin Sınıflandırılması
-------------------------------

Bir işleme yol açan ve işlem sonucunda bir değerin üretilmesini sağlayan atomlara operatör (operator) denilmektedir.
Örneğin, ``+``, ``*``, ``/``, ``-``, ``>``, ``<`` gibi semboller birer operatördür.

Operatörler genellikle üç biçimde sınıflandırılmaktadır:

1) İşlevlerine Göre
2) Operand Sayılarına Göre
3) Operatörün Konumuna Göre

İşlevlerine göre sınıflandırma operatörün hangi konu ile ilgili işlem yaptığına ilişkindir. İşlevlerine göre
sınıflandırma tipik olarak operatörler şu sınıflara ayrılmaktadır:

- Aritmetik Operatörler (Arithmetic Operators)
- Karşılaştırma Operatörleri ya da İlişkisel Operatörler (Comparison Operators / Relational Operators)
- Mantıksal Operatörler (Logical Operators)
- Bit Operatörleri (Bitwise Operators)
- Özel Amaçlı Operatörler (Special Purpose Operators)

``*``, ``/``, ``+``, ``-`` gibi aritmetik işlemler yapan operatörlere *aritmetik operatörler* denilmektedir. İki değerin
karşılaştırılmasında kullanılan ``>``, ``<``, ``>=``, ``<=`` gibi operatörlere karşılaştırma operatörleri denilmektedir.
İki karşılaştırma işlemi ``and``, ``or`` gibi mantıksal operatörlerle birbirine bağlanabilmektedir. Sayıları bir bütün
olarak değil de onların karşılıklı bitlerini işleme sokan ya da sayıların bitleri üzerinde işlemler yapan operatörlere
*bit operatörleri* denilmektedir. Bazı operatörler özel bazı konulara ilişkin işlemler yapmaktadır. Bu operatörlere
*özel amaçlı operatörler (special purpose operators)* denilmektedir.

Operatörün işleme soktuğu ifadelere *operand* denilmektedir. Operatörler *tek operandlı (unary)*, *iki operandlı
(binary)* ve *üç operandlı (ternary)* olabilirler. Örneğin ``/`` operatörü *iki operandlı (binary)* bir operatördür.
Çünkü ``a / b`` biçiminde iki değeri işleme sokmaktadır. Ancak örneğin ``not`` operatörü tek operandlı (unary) bir
operatördür. ``not a`` biçiminde tek bir değeri işleme sokmaktadır. Programlama dillerinde üç operandlı operatörler
seyrek bir biçimde bulunurlar. Python'da üç operandlı tek bir operatör vardır.

Operatör operandlarının önüne getirilerek kullanılıyorsa bunlara *önek (prefix)*, sonuna getirilerek kullanılıyorsa
bunlara *sonek (postfix)* ve arasına getirilerek kullanılıyorsa bunlara da *araek (infix)* operatörler denilmektedir.
Örneğin ``/`` operatörü araek bir operatördür. Çünkü ``a / b`` gibi bir ifadede ``/`` operatörü ``a`` ve ``b``
operandlarının arasına getirilerek kullanılmaktadır. Ancak örneğin ``not`` operatörü önek bir operatördür. Operand'ın
önüne getirilerek kullanılmaktadır.

Bir operatörü teknik olarak ele alırken bu üç sınıflandırmada da nereye düştüğünün belirtilmesi gerekir. Örneğin */
operatörü iki operand'lı araek (binary infix) bir aritmetik operatördür* gibi. Ya da örneğin *not operatörü tek
operandlı önek (unary prefix) bir mantıksal operatördür* gibi. Bu biçimde operatörü genel olarak tanımladıktan sonra ona
özgü diğer özelliklerin açıklanması gerekir. Biz de kursumuzda böyle yapacağız.

Operatör Önceliği
-----------------

Bir ifadede birden fazla operatör varsa bu operatörler belli bir sırada işleme sokulmaktadır. Buna *operatörler
arasındaki öncelik ilişkisi (operator precedence)* denilmektedir. Örneğin:

.. code-block:: python

   a = b + c * d

Burada üç operatör vardır. İşlemler şu sırada yapılacaktır:

.. code-block:: text

   İ1: c * d
   İ2: b + İ1
   İ3: a = İ2

Çünkü ``*`` operatörü ``+`` operatörüne göre daha önceliklidir. Yani ``b + c * d`` işleminde aslında ``b`` ile ``c *
d``'nin sonucu toplanmaktadır. Öncelik sırasını değiştirmek için parantezlerden faydalanılmaktadır. Örneğin:

.. code-block:: python

   a = (b + c) * d

.. code-block:: text

   İ1: (b + c)
   İ2: İ1 * d
   İ3: a = İ2

Python'da pek çok operatör bulunduğu için programcının hangi operatörün hangi operatörden daha öncelikli olduğunu
bilmesi gerekmektedir. Tabii programcılar bazen karmaşık ifadelerde parantezleri zorunluluktan değil ifadenin daha kolay
algılanabilmesi için de kullanabilmektedir.

Operatörlerin Öncelik Tablosu
-----------------------------

Operatörler arasındaki öncelik ilişkisi *operatörlerin öncelik tablosu* denilen bir tabloyla betimlenmektedir. Bu tablo
satırlardan oluşur. Her satırın yanında *soldan-sağa* ya da *sağdan sola* ibaresi vardır. Tabloda üst satırdaki
operatörler alt satırdaki operatörlerden daha yüksek önceliklidir. Aynı satırda bulunan operatörler *ifade içerisindeki
(tablodaki değil) konumlarına göre soldan sağa ya da sağdan sola öncelikli* olarak işleme sokulurlar. Aşağıda öncelik
tablosunun yalın bir biçimi görünmektedir:

.. list-table::
   :header-rows: 1
   :widths: 30 30

   * - Operatörler
     - Gruplama
   * - ``()``
     - soldan sağa
   * - ``* /``
     - soldan sağa
   * - ``+ -``
     - soldan sağa
   * - ``=``
     - sağdan sola

Bu tablodaki ``()`` operatörü fonksiyon çağırma operatörünü ve öncelik parantezlerini temsil etmektedir. Bu durumda
örneğin:

.. code-block:: python

   a = b - c * d + e

ifadesinde toplam dört operatör vardır. İşlemler şu sırada yapılacaktır:

.. code-block:: text

   İ1: c * d
   İ2: b - İ1
   İ3: İ2 + e
   İ4: a = İ3

Öncelik tablosunda bir satırdaki operatörlerin sırasının hiçbir önemi yoktur. Çünkü *soldan sağa ya da sağdan sola
ibaresi ifadedeki sırayı belirtmektedir, tablodaki sırayı belirtmemektedir.* Yani satırın sonundaki *soldan sağa*
ibaresi o satırdakiler aynı ifadede bulunursa *ifade içerisinde o satırdakilerin hangisi soldaysa o önce yapılır*
anlamına gelmektedir.

Biz bu bölümde Python'daki temel operatörleri ele alıp inceleyeceğiz. Ancak bazı operatörler bazı özel konulara
ilişkindir. Bu nedenle o konuların açıklandığı bölümlerde ele alınacaktır.

Aritmetik Operatörler
=====================

Dört İşlem Operatörleri
-----------------------

``*``, ``/``, ``+`` ve ``-`` operatörleri iki operand'lı araek aritmetik operatörlerdir. Bunlar temel dört işlemi
yaparlar. Öncelik tablosunda ``*`` ve ``/`` operatörleri ``+`` ve ``-`` operatörlerinden daha yüksek önceliklidir.

.. list-table::
   :header-rows: 1
   :widths: 30 30

   * - Operatörler
     - Gruplama
   * - ``()``
     - soldan sağa
   * - ``* /``
     - soldan sağa
   * - ``+ -``
     - soldan sağa
   * - ``=``
     - sağdan sola

Bölme Operatörü
---------------

Python'da ``/`` operatörünün her iki operandı ``int`` olsa bile bu operatör ``float`` bir değer üretmektedir. Bu anlamda
``/`` operatörünün davranışı C, C++, Java ve C# programlama dillerinden farklıdır. Örneğin:

.. code-block:: python

   result = 10 / 4;

Bu işlemde 10 ve 4 ``int`` türdendir. C, C++, Java ve C# gibi dillerde buradan elde edilecek sonuç 2.5 değil 2'dir.
Ancak Python'da buradan elde edilecek sonuç 2.5'tir ve ``float`` türdendir. ``/`` operatörü Python'da operand'lar
``int`` ya da ``float`` türden ise her zaman ``float`` değer üretmektedir.

.. code-block:: python

   result = 10 / 4

   print(result, type(result))     # 2.5, <class 'float'>

Tamsayı Bölme (floordiv) Operatörü
----------------------------------

Python'da noktadan sonraki kısmı atan ``//`` biçiminde ayrı bir operatör de vardır. Bu operatöre *floordiv* operatörü
denilmektedir. Bu operatörde elde edilen sonuç pozitifse sayının noktadan sonraki kısmı atılır. Tam kısmı elde edilir.
Operandların her ikisi de ``int`` türden ise sonuç ``int`` türden olur. Operand'ların en az biri ``float`` türdense
sonuç ``float`` türden elde edilir. Örneğin:

.. code-block:: python

   result = 10 // 4
   print(result, type(result))         # 2 <class 'int'>

   result = 10. // 4
   print(result, type(result))         # 2.0 <class 'float'>

``//`` operatörü sonuç üzerinde *floor* işlemi uygulamaktadır. floor işlemi bir noktalı sayının kendisinden küçük ya da
ona eşit olan en yakın tamsayıya dönüştürülmesine denilmektedir. Bu davranış C, C++, Java ve C#'takinden farklıdır.
Örneğin Python'da ``10 // 4`` bize 2 verir. Çünkü 2.5 değerinin floor işlemine sokulmasından 2 değeri elde edilmektedir.
Ancak ``-10 // 4`` bize -3 verir. Çünkü -2.5 değerinin floor işlemine sokulmasından -3 elde edilmektedir. C, C++, Java
ve C#'taki davranışa *truncation toward zero* denilmektedir.

Ayrıca bu konuyla ilgili olmasa da programlamada *floor* işleminin tersine de *ceil* işlemi denilmektedir. ceil işlemi
bir noktalı sayının kendisinden büyük ilk tamsayıya dönüştürülmesi anlamına gelmektedir. Örneğin 2.5 değeri ceil
işlemine sokulursa 3 değeri, -2.5 değeri ceil işlemine sokulursa -2 değeri elde edilmektedir. Yuvarlama (round) ise
nereye yakınsa oraya dönüştürme anlamına gelmektedir. Örneğin 2.9 değeri 3'e -2.9 değeri de -3'e yuvarlanmaktadır.

.. code-block:: python

   result = -10 // 4
   print(result, type(result))         # -3 <class 'int'>

``//`` operatörü öncelik tablosunda ``*`` ve ``/`` ile soldan sağa öncelikli satırda bulunmaktadır.

.. list-table::
   :header-rows: 1
   :widths: 30 30

   * - Operatörler
     - Gruplama
   * - ``()``
     - soldan sağa
   * - ``*  /  //``
     - soldan sağa
   * - ``+  -``
     - soldan sağa
   * - ``=``
     - sağdan sola

Kalan Operatörü
---------------

``%`` operatörü iki operandlı araek bir aritmetik operatördür. Bu operatör soldaki operand'ın sağdaki operanda
bölümünden elde edilen kalan değerini üretir. ``%`` operatörün her iki operandı da ``int`` türündense sonuç ``int``
türünden elde edilir. Operand'lardan en az biri ``float`` ise sonuç ``float`` türden elde edilmektedir. ``%`` operatörü
de öncelik tablosunda ``*``, ``/`` ve ``//`` operatörü ile aynı öncelik grubunda (yani aynı satırda) bulunmaktadır:

.. list-table::
   :header-rows: 1
   :widths: 30 30

   * - Operatörler
     - Gruplama
   * - ``()``
     - soldan sağa
   * - ``*  /  //  %``
     - soldan sağa
   * - ``+  -``
     - soldan sağa
   * - ``=``
     - sağdan sola

.. code-block:: python

   result = 20 % 3
   print(result, type(result))     # 2 <class 'int'>

   result = 20.5 % 3
   print(result)                   # 2.5 <class 'float'>

``a`` sayısını ``b``'ye böldüğümüzde bölüm ``c`` kalan ``d`` ise aslında ``a = c * b + d`` ilişkisi söz konusudur. Yani
burada kalanı temsil eden ``d`` aslında ``a - b * c``'dir. İşte bu noktada C, C++, Java ve C# gibi dillerle Python
arasında yine bir farklılık oluşmaktadır. Python'da bölümden elde edilen kalan için bölme işlemi ``//`` operatörü ile C,
C++, Java ve C# dillerinde ise ``/`` operatörüyle yapılmaktadır. Bu durumda örneğin C'de ``-10 % 4`` işlemi bize -2
değerini verir. Çünkü ``-10 / 4`` = -2'dir. ``-2 * 4`` ise -8'dir. ``-10 - -8`` ise -2'dir. Halbuki Python'da ``-10 //
4`` = -3'tür. Dolayısıyla ``-3 * 4`` = -12'dir. ``-10 - -12`` ise +2'dir. Python'da ``%`` işleminde bölme işleminin
``//`` operatörü ile diğer bazı dillerde ``/`` operatörüyle yapıldığına bir kez daha dikkat ediniz.

Peki Python'da ``-10 % -4`` işleminin sonucu nedir? Bu ifade yukarıda da belirttiğimiz gibi aslında ``-10 - (-10 // -4)
* -4`` işleminin sonucudur. Bunun sonucu da -2'dir. Şimdi aynı ifadenin sonucunu C, C++, Java ve C# dillerinde elde
edelim. Bu dillerde de bu işlem ``-10 - (-10 / -4) * -4`` ile eşdeğerdir ve yine -2 sonucunu verecektir. Örneğin:

.. code-block:: pycon

   >>> -10 % 4
   2
   >>> -10 % -4

.. code-block:: python

   result = -10 % 4
   print(result, type(result))      # 2 <class 'int'>

   result = 10 % -4
   print(result, type(result))      # -2 <class 'int'>

   result = -10 % -4
   print(result, type(result))      # -2 <class 'int'>

İşaret Operatörleri
-------------------

İşaret ``+`` ve işaret ``-`` operatörleri tek operandlı önek (unary prefix) aritmetik operatörlerdir. İşaret ``-``
operatörü operandının negatif değerini üretir. İşaret ``+`` operatörü operandı ile aynı değeri üretir. Bu iki operatör
de öncelik tablosunda diğer aritmetik operatörlerden yüksek öncelikli biçimde *sağdan sola* grupta bulunmaktadır:

.. list-table::
   :header-rows: 1
   :widths: 30 30

   * - Operatörler
     - Gruplama
   * - ``()``
     - soldan sağa
   * - ``+  -``
     - sağdan sola
   * - ``*  /  //  %``
     - soldan sağa
   * - ``+  -``
     - soldan sağa
   * - ``=``
     - sağdan sola

Örneğin:

.. code-block:: python

   a = ----1

Burada ``-`` operatörlerinin hepsi işaret ``-`` operatörüdür. İşlemler sağdan sola şöyle yapılır:

.. code-block:: text

   İ1: -1      => -1
   İ2: -İ1     => 1
   İ3: -İ2     => -1
   İ4: -İ3     => 1
   İ5: a = İ4  => 1

Örneğin:

.. code-block:: python

   a = 3----1

Bu ifadenin anlamlı olabilmesi için ilk ``-`` operatörünün çıkartma operatörü diğer ``-`` operatörlerinin işaret ``-``
operatörü olması gerekir. İşlemler şöyle yapılacaktır:

.. code-block:: text

   İ1: -1      => -1
   İ2: -İ1     => 1
   İ3: -İ2     => -1
   İ4: 3 - İ3  => 4
   İ5: a = İ4  => 4

.. code-block:: python

   a = 3----1
   print(a)        # 4

Üs Alma Operatörü
-----------------

Python'da üs almak için ``**`` operatörü bulundurulmuştur. ``**`` iki operandlı araek bir operatördür. Bu operatör
soldaki operand'ının sağdaki operand ile belirtilen kuvvetini üretir. (Sayının 0.5'inci kuvvetinin sayının karekök
anlamına geldiğini anımsayınız.) Matematikte sayının negatif kuvvetlerinin de geçerli olduğuna dikkat ediniz. Örneğin:

.. code-block:: pycon

   >>> 2 ** 2
   4
   >>> 2 ** -2
   0.25
   >>> 2.5 ** 1.5
   3.952847075210474
   >>> 4 ** 0.5
   2.0

.. code-block:: python

   result = 3 ** 3
   print(result)       # 27

   result = 3 ** 1.7
   print(result)       # 6.473007839923779

   result = 3 ** 0.5
   print(result)       # 1.7320508075688772

   result = 2 ** -2
   print(result)       # 0.25

``**`` operatörü öncelik tablosunda işaret ``+`` ve işaret ``-`` operatörlerinden daha yüksek öncelikli sağdan sola bir
grupta bulunmaktadır. Bu operatörün öncelik tablosundaki yeri matematiksel alana uygun olsa da programlama dillerine
göre biraz yadırgatıcıdır. ``**`` operatörünün işaret ``+`` ve ``-`` operatörlerinden yüksek önceliğe sahip olması
kanımızca pek uygun değildir.

.. list-table::
   :header-rows: 1
   :widths: 30 30

   * - Operatörler
     - Gruplama
   * - ``()``
     - soldan sağa
   * - ``**``
     - sağdan sola
   * - ``+  -``
     - sağdan sola
   * - ``*  /  //  %``
     - soldan sağa
   * - ``+  -``
     - soldan sağa
   * - ``=``
     - sağdan sola

Bu durumda örneğin ``-3 ** 2`` işleminin sonucu 9 değil -9'dur. Çünkü bu işlem şöyle önceliklendirilmektedir:

.. code-block:: text

   İ1: 3 ** 2 => 9
   İ2: -İ1 => -9

Tabii biz gerçekten bu işlemden +9 elde etmek istiyorsak -3 değerini paranteze almalıyız. Örneğin:

.. code-block:: pycon

   >>> (-3) ** 2
   9

Matematikte ``-3^2`` gibi bir yazım gerçekten Python'daki gibi 3'ün karesinin negatifi anlamına gelmektedir. Python'un
bu tür durumlarda matematiksel alana yakınlaşmak istediğine dikkat ediniz.

.. code-block:: python

   result = -3 ** 2
   print(result)               # -9

   result = (-3) ** 2
   print(result)               # 9

``**`` operatörünün sağdan sola öncelikli grupta olduğuna dikkat ediniz. Yani ifade içerisinde birden fazla ``**``
operatörü varsa önce sağdaki yapılmaktadır. Örneğin:

.. code-block:: pycon

   >>> 2 ** 3 ** 2
   512
   >>> (2 ** 3) ** 2
   64

.. code-block:: python

   result = 2 ** 3 ** 2
   print(result)       # 512

   result = (2 ** 3) ** 2
   print(result)       # 64

Karşılaştırma Operatörleri
==========================

Python'da 6 karşılaştırma operatörü vardır. Karşılaştırma operatörlerinin hepsi iki operand'lı araek (binary infix)
operatörlerdir:

.. code-block:: text

   <  >  <=  >=  ==  !=

*Eşit mi* karşılaştırmasının ``==`` operatörü ile *eşit değil mi* karşılaştırmasının ise ``!=`` operatörü ile
yapıldığına dikkat ediniz.

Bu operatörler ``bool`` türden değer üretirler. Örneğin:

.. code-block:: pycon

   >>> 3 > 2
   True
   >>> 3 != 3
   False
   >>> 3.2 > 1
   True

.. code-block:: python

   result = 3 > 2
   print(result)       # True

bool Değerlerin Karşılaştırılması
---------------------------------

``bool`` türünden değerler karşılaştırma operatörleri de dahil olmak üzere diğer türlerle işleme sokulursa önce ``int``
türüne dönüştürülürler sonra işleme sokulurlar. ``bool`` değerler ``int`` türüne dönüştürülürken ``True`` 1 olarak,
``False`` ise 0 olarak dönüştürülmektedir. Örneğin:

.. code-block:: python

   result = True > 0

Bu işlemde operand'lardan biri ``bool`` diğeri ``int`` türdendir. Bu durumda ``True`` ``int`` türüne 1 olarak
dönüştürülecek ve sonuç ``True`` olarak elde edilecektir. Benzer biçimde iki ``bool`` türü de kendi aralarında
karşılaştırma işlemine sokulursa önce operand'lar ``int`` türüne dönüştürülür, sonra karşılaştırma yapılır. Örneğin:

.. code-block:: python

   result = True > False

Burada aslında ``1 > 0`` gibi bir karşılaştırma yapılmıştır. Dolayısıyla bu işlem ``True`` sonucunu verecektir. Örneğin:

.. code-block:: pycon

   >>> True > False
   True
   >>> True == True
   True
   >>> 0 == False
   True
   >>> 1 >= True
   True

.. code-block:: python

   result = True > 0
   print(result)       # True

   result = True > False
   print(result)       # True

Karşılaştırma, Mantıksal ve Atama Operatörleri
==============================================

Karşılaştırma Operatörlerinin Kombine Edilmesi
----------------------------------------------

Python'da karşılaştırma operatörleri kombine edildiğinde *and* etkisi oluşmaktadır. Örneğin ``a < b < c`` ifadesi
geçerlidir ve bu ifade ``a < b and b < c`` anlamına gelmektedir. Ya da örneğin ``a == b != c`` ifadesi geçerlidir.
Bu ifade ``a == b and b != c`` anlamına gelmektedir. Örneğin:

.. code-block:: python

    a == b == c

işlemi ``a == b and b == c`` anlamına gelmektedir. Yani burada bu üç değerin birbirine eşit olup olmadığı
sorgulanmıştır.

Tabii ikiden fazla karşılaştırma operatörü de bu biçimde kombine edilebilir. Örneğin ``a > b < c > d`` işleminin
eşdeğeri ``a > b and b < c and c > d`` biçimindedir.

.. code-block:: python

    val = int(input('Bir değer giriniz:'))

    result = 10 < val < 20      # eşdeğeri: 10 < val and val < 20
    print(result)

Karşılaştırma Operatörlerinin Önceliği
--------------------------------------

Karşılaştırma operatörleri öncelik tablosunda aritmetik operatörlerden düşük öncelikli gruplardadır.

.. list-table::
   :header-rows: 1
   :widths: 40 30

   * - Operatör
     - Grup
   * - ``()``
     - soldan sağa
   * - ``**``
     - sağdan sola
   * - ``+  -``
     - sağdan sola
   * - ``*  /  //  %``
     - soldan sağa
   * - ``+  -``
     - soldan sağa
   * - ``<  >  <=  >= == !=``
     - soldan sağa
   * - ``=``
     - sağdan sola

Yani örneğin:

.. code-block:: python

    result = a + b > c + d

gibi bir işlemde ``a + b`` ile ``c + d`` karşılaştırılmaktadır.

Mantıksal Operatörler
---------------------

Python'da üç mantıksal operatör vardır: and, or ve not operatörleri. and ve or operatörleri iki operandlı araek
(binary infix), not operatörü ise tek operandlı önek (unary prefix) operatörlerdir.

Python'da mantıksal operatörlerin operand'ları herhangi bir türden olabilir. Halbuki Java ve C# gibi bazı dillerde
mantıksal operatörlerin operand'ları ``bool`` türden olmak zorundadır. Yani örneğin Python'da aşağıdaki gibi bir işlem
geçerlidir:

.. code-block:: python

    result = 3 and -3.5

Python'da mantıksal operatörler karşılaştırma operatörlerinden daha düşük önceliklidir. Ancak mantıksal not operatörü
pek çok programlama dilinde yüksek bir önceliğe sahipken Python'da o dillere göre düşük bir önceliğe sahiptir:

.. list-table::
   :header-rows: 1
   :widths: 40 30

   * - Operatör
     - Grup
   * - ``()``
     - soldan sağa
   * - ``**``
     - sağdan sola
   * - ``+  -``
     - sağdan sola
   * - ``*  /  //  %``
     - soldan sağa
   * - ``+  -``
     - soldan sağa
   * - ``<  >  <=  >= == !=``
     - soldan sağa
   * - ``not``
     - sağdan sola
   * - ``and``
     - soldan sağa
   * - ``or``
     - soldan sağa
   * - ``=``
     - sağdan sola

Genellikle mantıksal operatörler karşılaştırma operatörlerinin çıktıları üzerinde işlem yapmak için kullanılırlar.
Örneğin:

.. code-block:: python

    result = a > b and c > d

Burada ``a > b`` ve ``c > d`` koşulunun aynı anda sağlanıp sağlanmadığına bakılmıştır.

and ve or Operatörlerinin Çalışması ve Kısa Devre Özelliği
----------------------------------------------------------

and ve or operatörleri şöyle çalışmaktadır: Bu operatörlerin diğer programlama dillerinde olduğu gibi
*kısa devre (short circuit)* özellikleri vardır. Bu operatörlerin önce her zaman sol tarafındaki ifade yapılır. Sağ
tarafında ne kadar yüksek öncelikli operatör bulunursa bulunsun önce yalnızca sol tarafları yapılmaktadır. Bu
operatörler operandlarını ``True``/``False`` olarak yorumlarlar. ``int`` ve ``float`` operand'larda sıfır değeri
``False``, sıfır dışı herhangi bir değer ``True`` anlamına gelmektedir. and operatörünün sol tarafındaki ifade
``False`` ise bu operatörün sağ tarafındaki ifade hiç yapılmaz, operatör sol tarafındaki ifadenin değerini üretir.
and operatörünün sol tarafındaki ifade ``True`` ise bu kez sağ tarafındaki ifade yapılır. Operatör sağ tarafındaki
ifadenin değerini üretir. or operatörü de benzerdir. Bu operatörün de önce sol tarafındaki ifade yapılır. Bu ifade
``True`` ise sağ tarafındaki ifade hiç yapılmaz operatör sol tarafındaki ifadenin değeri üretir, eğer bu operatörün
sol tarafındaki ifade ``False`` ise bu kez sağ tarafındaki ifade yapılır, operatör sağ tarafındaki değeri üretir.
and ve or operatörlerinin ``True``-``False`` değil *sol tarafındaki ya da sağ tarafındaki ifadenin değerini
ürettiğine* dikkat ediniz. Örneğin:

.. code-block:: python

    result = -3 and 6.7
    print(result)       # 6.7

Burada ``-3`` ``True`` olarak ele alınır. Bu durumda and operatörünün sağ tarafı yapılır ve operatör sağ taraftaki
ifadenin değerini üretecektir. Bu da ``6.7``'dir.

Örneğin:

.. code-block:: python

    result = 0 and 6.7
    print(result)       # 0

Burada and operatörünün sol tarafındaki ifade ``False`` olarak ele alınır. Bu durumda operatörün sağ tarafı hiç
yapılmaz. Operatör sol taraftaki ifadenin değerini üretir. O da ``0``'dır.

Örneğin:

.. code-block:: python

    result = 3 + 2 or False
    print(result)               # 5

Burada ``3 + 2`` işleminden ``5`` değeri elde edilecektir. Bu değer ``True`` olarak ele alınır ve sağ taraf yapılmaz
doğrudan ``5`` değeri elde edilir. Örneğin:

.. code-block:: python

    result = 3 > 2 and 5 < 0
    print(result)               # False

Burada sol tarafta ``3 > 2`` işleminden ``True`` değeri elde edilir. Bu durumda sağ taraf yapılır. ``5 < 0``
işleminden ``False`` değeri elde edilecektir. Operatör sağ taraftaki ifadenin değeri olan ``False`` değerini
üretecektir. Örneğin:

.. code-block:: python

    result = -1.2 and 0
    print(result)       # 0

Burada ``-1.2`` ``True`` olarak ele alınır. Bu durumda and operatörünün sağ tarafı yapılır ve onun değeri üretilir.
O da ``0``'dır. Örneğin:

.. code-block:: python

    result = 10 and 20
    print(result)       # 20

Burada ``10`` değeri ``True`` olduğu için and operatörünün sağ tarafındaki değer üretilecektir. O da ``20``'dir.

and ve or Operatörlerinin Birlikte Kullanılması
-----------------------------------------------

Teknik olarak and operatörü or operatöründen daha önceliklidir. Ancak kısa devre özelliğinden dolayı ifadelerin
yapılış sırası programcıların kafasını karıştırabilmektedir. Örneğin:

.. code-block:: python

    ifade1 and ifade2 or ifade3

ifadesi aslında aşağıdakiyle eşdeğerdir:

.. code-block:: python

    (ifade1 and ifade2) or ifade3

Örneğin:

.. code-block:: python

    ifade1 or ifade2 and ifade3

ifadesi de aslında aşağıdaki ile eşdeğerdir:

.. code-block:: python

    ifade1 or (ifade2 and ifade3)

Kısa devre özelliği and operatörünün or operatöründen öncelikli biçimde ele alınmasıyla aynı sonucu ancak daha az
işlem yapılarak elde edilmesini sağlamaktadır. Dolayısıyla and ve or operatörleri aynı ifadede kullanıldığında her
zaman sol taraftaki operatörün sol tarafı önce yapılmaktadır. Örneğin:

.. code-block:: python

    ifade1 and ifade2 or ifade3

Bu ifade aslında aşağıdaki ile eşdeğerdir:

.. code-block:: python

    (ifade1 and ifade2) or ifade3

Burada or operatörünün sol tarafı önce yapılacaktır. Ancak or operatörünün solunda da and operatörü vardır. and
operatörünün de sol tarafı önce yapılacağına göre burada önce ``ifade1`` yapılır. Eğer ``ifade1`` ``False`` ise
``ifade2`` yapılmaz ancak ``ifade3`` yapılır. Eğer ``ifade1`` ``True`` ise ``ifade2`` yapılır. ``ifade2`` de ``True``
ise ``ifade3`` yapılmaz. Bu ifadeden yine ``ifade2`` ya da ``ifade3``'ün sonucu elde edilecektir. Örneğin:

.. code-block:: python

    ifade1 or ifade2 and ifade3

Bu ifade aslında aşağıdakiyle eşdeğerdir:

.. code-block:: python

    ifade1 or (ifade2 and ifade3)

O halde burada önce ``ifade1`` yapılır. ``ifade1`` ``True`` ise başka bir şey yapılmaz. Tüm ifadenin sonucu
``ifade1``'in sonucu olarak elde edilir. Eğer ``ifade1`` ``False`` ise bu durumda ``ifade2`` yapılır. ``ifade2`` de
``False`` ise ``ifade3`` yapılmaz. Toplam sonuç ``ifade2``'nin sonucu olur. Eğer ``ifade1`` ``False``, ``ifade2``
``True`` ise ``ifade3`` yapılır. Toplam sonuç ``ifade3``'ün sonucu olur.

Özetle and ve or operatörleri aynı ifadede kullanıldığında her zaman soldaki operatörün sol tarafı önce yapılmaktadır.
Diğer taraflar duruma göre yapılacaktır. Örneğin:

.. code-block:: pycon

    >>> 10 and 2.3 or 7
    2.3
    >>> 10 and 0 or 20
    20
    >>> 10 or 20 and 30
    10
    >>> 0 or 20 and 0
    0

.. code-block:: python

    result = 10 and 0 or 5
    print(result)       # 5

    result = 0 and -5 or 5
    print(result)       # 5

    result = 100 or -5 and 5
    print(result)       # 100

    result = 0 or 0 and 5
    print(result)       # 0

not Operatörü
-------------

not operatörü tek operandlı önek (unary prefix) mantıksal operatördür. Bu operatör ``True`` değerini ``False``,
``False`` değerini ``True`` yapar. Operatörün ürettiği değer her zaman ``bool`` türdendir. Bu operatörün de operandları
``int`` ya da ``float`` türünden olabilir. Sıfır dışı değerler (nonzero değerler) ``True`` olarak sıfır değeri
``False`` olarak ele alınır. Örneğin:

.. code-block:: pycon

    >>> not 10
    False
    >>> not 0.2
    False
    >>> not 0
    True

.. code-block:: python

    result = not 23.4
    print(result)        # False

    result = not False
    print(result)       # True

    result = not 0
    print(result)       # True

not operatörü öncelik tablosunda and ve or operatörlerinden daha yüksek önceliklidir ve kendi içerisinde sağdan sola
grupta bulunmaktadır.

.. list-table::
   :header-rows: 1
   :widths: 40 30

   * - Operatör
     - Grup
   * - ``()``
     - soldan sağa
   * - ``**``
     - sağdan sola
   * - ``+  -``
     - sağdan sola
   * - ``*  /  //  %``
     - soldan sağa
   * - ``+  -``
     - soldan sağa
   * - ``<  >  <=  >= == !=``
     - soldan sağa
   * - ``not``
     - sağdan sola
   * - ``and``
     - soldan sağa
   * - ``or``
     - soldan sağa
   * - ``=``
     - sağdan sola

Örneğin:

.. code-block:: pycon

    >>> not not not not 10
    True
    >>> not not True
    True

.. code-block:: python

    result = not not not not True
    print(result)           # True

not Operatörünün Diğer Dillerle Karşılaştırılması
-------------------------------------------------

Python'da mantıksal not operatörü C, C++, Java ve C# gibi dillerle kıyaslandığında düşük önceliklidir. Özellikle bu
dillerden geçen kişiler Python'da not operatörünün aritmetik ve karşılaştırma operatörlerinden daha düşük öncelikli
olduğuna dikkat etmelidir. Örneğin:

.. code-block:: pycon

    >>> not 1 - 1
    True
    >>> not 3 * 2
    False

Örneğin:

.. code-block:: python

    result = not a + b

işleminde ya da:

.. code-block:: python

    result = not a < b

işleminde Python'da önce toplama ve karşılaştırma operatörleri yapılıp sonra not operatörü yapılmaktadır. Halbuki C,
C++ gibi dillerde önce not işlemi yapılmaktadır. Bu yukarıdaki ifadenin C karşılığı C'de farklı bir biçimde sonuç elde
edilmesine yol açacaktır:

.. code-block:: c

    result = !a < b;

String'lerin ve None Değerinin Mantıksal Olarak Ele Alınması
------------------------------------------------------------

Python'da boş olmayan bir string mantıksal olarak ``True``, boş bir string ``False`` biçiminde ele alınmaktadır. Başka
bir deyişle dolu string'ler ``bool`` türüne ``True`` olarak boş string'ler ``False`` olarak dönüştürülmektedir.
Örneğin:

.. code-block:: pycon

    >>> 'ankara' or 0
    'ankara'
    >>> '' or 100
    100
    >>> '0' or 100
    '0'
    >>> ' ' or 100
    ' '

İçinde SPACE karakteri olan string'lerin de dolu string olarak ele alındığına dikkat ediniz. Boş string'ten
kastettiğimiz uzunluğu 0 olan string'lerdir.

.. code-block:: python

    result = 'ankara' or 12.3
    print(result)           # 'ankara'

    result = 'istanbul' and 'ankara'
    print(result)           # 'ankara'

    result = not ''
    print(result)           # True

    result = not '0'
    print(result)           # False

Python'da ``None`` değeri mantıksal olarak ele alınacağı zaman her zaman ``False`` biçimde ele alınır. Başka bir
deyişle ``None`` değeri ``bool`` türüne her zaman ``False`` olarak dönüştürülür.

.. code-block:: python

    result = not None
    print(result)           # True

    result = None or 'ankara'
    print(result)           # 'ankara'

Ayrıca henüz görmemiş olsak da önemli türler ``bool`` türüne şöyle dönüştürülmektedir:

- Dolu bir liste ``True`` olarak, boş liste ``False`` olarak.
- Dolu bir demet ``True`` olarak, boş bir demet ``False`` olarak.
- Dolu bir sözlük ``True`` olarak, boş bir sözlük ``False`` olarak.
- Dolu bir küme ``True`` olarak, boş bir küme ``False`` olarak.

Atama Operatörü
---------------

Python'da atama işlemi aslında bir operatör değil bir deyim statüsündedir. Ancak biz geleneksel olarak burada atama
işlemi için *operatör* terimini kullanacağız. Bir operatör olarak atama operatörü iki operandlı araek bir
operatördür. Anımsanacağı gibi Python'da tüm atama işlemleri aslında adres ataması anlamına gelmektedir. Örneğin:

.. code-block:: python

    a = b

Burada ``b``'nin içerisindeki değer ``a``'ya atanmamaktadır. ``b``'nin içerisindeki adres ``a``'ya atanmaktadır.
Çünkü bütün değişkenler adres tutmaktadır. Bu işlemin sonucunda ``a is b`` ifadesi ``True`` değerini verecektir.
Örneğin:

.. code-block:: python

    a = 10

Burada ``a``'nın içerisine ``10`` atanmamaktadır. ``10`` bir ``int`` nesneye yerleştirilip ``a``'ya o ``int``
nesnenin adresi atanmaktadır. Atama operatörü öncelik tablosunun en düşük düzeyinde ve sağdan sola öncelikli
gruptadır.

.. list-table::
   :header-rows: 1
   :widths: 40 30

   * - Operatör
     - Grup
   * - ``()``
     - soldan sağa
   * - ``**``
     - sağdan sola
   * - ``+  -``
     - sağdan sola
   * - ``*  /  //  %``
     - soldan sağa
   * - ``+  -``
     - soldan sağa
   * - ``<  >  <=  >= == !=``
     - soldan sağa
   * - ``not``
     - sağdan sola
   * - ``and``
     - soldan sağa
   * - ``or``
     - soldan sağa
   * - ``=``
     - sağdan sola

Örneğin:

.. code-block:: python

    a = b = 10

.. code-block:: text

    İ1: b = 10
    İ2: a = İ1

Yani burada ``10`` değeri bir nesneye yerleştirilecek, o nesnenin adresi hem ``b``'ye hem de ``a``'ya atanacaktır.

Atama İşleminden Değer Elde Edilememesi
---------------------------------------

Yukarıda da belirttiğimiz gibi Python'da atama işlemi aslında bir operatör olarak değil deyim olarak
değerlendirilmektedir. Dolayısıyla atama işleminden bir değer elde edilmez. Örneğin biz C, C++, Java ve C# gibi
dillerde atama operatörünü parantez içerisine alıp oradan elde edilen değeri diğer operatörlerle işleme sokabiliriz.
Ancak Python'da bunu yapamayız. Aşağıdaki gibi bir ifade C, C++, Java ve C#'ta geçerli olduğu halde Python'da
geçersizdir:

.. code-block:: python

    a = (b = 10) + 20       # C, C++, Java ve C#'ta geçerli, Python'da geçersiz!

Atama işleminden Python'da bir değer elde edilememesi yüzünden diğer dillerde yapılan bazı faydalı işlemler Python'da
atama işlemiyle yapılamamaktadır. Örneğin:

.. code-block:: python

    while (a = int(input())) != 0:      # Python'da geçersiz, ama benzeri diğer dillerde geçerli
        pass

Walrus Operatörü
----------------

Python'a 3.8 versiyonu ile birlikte (2019 Ekim) *Walrus operatörü* diye isimlendirilen değer üreten bir atama
operatörü de eklendi. Bu operatör sayesinde artık diğer dillerde yapılan faydalı birtakım işlemler Python'da da
yapılabilir hale getirilmiştir. Walrus operatörü ``:=`` sembolü ile temsil edilmektedir. Walrus operatörü iki
operandlı araek (binary infix) bir operatördür. Örneğin:

.. code-block:: python

    a = (b := 10) + 5       # Python 3.8 ile birlikte geçerli

    print(a, b)     # 15 10

.. code-block:: python

    a = (b := 10) + 20
    print(a, b)     # 30 10

Python'da tasarımsal bakımdan gereksiz bir biçimde Walrus operatörünün kullanılması istenmemiştir. Bu nedenle atama
operatörünün kullanılabileceği bir bağlamda Walrus operatörü kullanılırsa bu durum error oluşturmaktadır. Başka bir
deyişle walrus operatörü *atamadan elde edilen değerin kullanılması için* dile eklenmiştir. Atamadan elde edilen
değerin kullanılmadığı ifadelerdeki Walrus kullanımı error oluşturmaktadır. Örneğin:

.. code-block:: python

    a := 10

Burada walrus operatörüne hiç gerek yoktur. Bu nedenle bu kullanım error oluşturur. Ancak örneğin:

.. code-block:: python

    a = (b := 10) + 20

Burada walrus operatörü yerine atama operatörünü kullanamayız. Buradaki walrus operatörü doğru kullanılmıştır ve
error oluşturmayacaktır. Örneğin:

.. code-block:: python

    a := b := 10

Burada walrus operatörü gereksiz kullanılmıştır. Error oluşacaktır. Çünkü bu işlem atama operatörleriyle de
yapılabilmektedir. walrus operatörü paranteze alınırsa her zaman geçerli kabul edilmektedir. Örneğin:

.. code-block:: python

    a := 10         # geçersiz!
    (a := 10)       # geçerli

Parantezler aslında *elde edilen değerin kullanılması* anlamına gelmektedir. Örneğin:

.. code-block:: python

    b := (a := 10)              # error!

Fakat örneğin:

.. code-block:: python

    b = (a := 10)           # geçerli
    (b := (a := 10))        # geçerli

Örneğin:

.. code-block:: python

    print(a := 10)          # geçerli parantez zaten vardır

Bu kod aşağıdaki ile eşdeğerdir:

.. code-block:: python

    a = 10
    print(a)

Özetle atama operatörü ile yapabileceğimiz bir işlemi walrus operatörü ile yapmaya çalışırsak bu durum error
oluşturur. Eğer error oluşturmasın istiyorsak walrus operatörünü paranteze almalıyız. Fakat atama operatörü ile
yapamadığımız bir şeyi Walrus operatörüyle yapabiliyorsak bu durum error oluşturmaz. Örneğin:

.. code-block:: python

    print(a := 10)

Biz bu işlemi atama operatörü ile yapamazdık. O halde burada walrus operatörünün kullanılması geçerlidir. Ancak
örneğin:

.. code-block:: python

    a := 10     # error!

Biz bu işlemi atama operatörü ile yapabilirdik. Burada paranteze alınmadan walrus operatörünün kullanılması error
oluşturur.

``if``, ``while`` gibi deyimlerde zaten atama operatörü kullanılamadığı için Walrus operatörünün paranteze alınması
gerekmez. Bu tür deyimlerde atanan değer doğrudan işleme sokulabilmektedir. Örneğin:

.. code-block:: python

    while s := input():
        pass

Biz burada walrus operatörü yerine atama operatörünü kullanamayız. Bu örnekte walrus operatörünün en dıştan ayrıca
paranteze alınması gerekmemektedir.

walrus operatörü öncelik tablosunda atama operatörü ile aynı gruptadır:

.. list-table::
   :header-rows: 1
   :widths: 40 30

   * - Operatör
     - Grup
   * - ``()``
     - soldan sağa
   * - ``**``
     - sağdan sola
   * - ``+  -``
     - sağdan sola
   * - ``*  /  //  %``
     - soldan sağa
   * - ``+  -``
     - soldan sağa
   * - ``<  >  <=  >= == !=``
     - soldan sağa
   * - ``not``
     - sağdan sola
   * - ``and``
     - soldan sağa
   * - ``or``
     - soldan sağa
   * - ``=  :=``
     - sağdan sola

Bu nedenle aşağıdaki gibi bir kodda parantez gereklidir:

.. code-block:: python

    while (a := int(input('Bir değer giriniz:'))) != 0:
        print(a * a)

İşlemli Atama Operatörleri, print Fonksiyonu ve Tür Dönüştürmeleri
==================================================================

Python'da ++ ve -- Operatörlerinin Bulunmaması
----------------------------------------------

Python'da ``++`` ve ``--`` biçiminde operatörler yoktur. ``++`` ve ``--`` operatörleri C, C++, Java ve C# gibi
dillerde vardır ve bu dillerde programcılar bu operatörleri çokça kullanmaktadır. Bu dillerdeki ``++`` operatörü
değişkenin içerisindeki değeri 1 artırmak için, ``--`` operatörü ise değişkenin içerisindeki değeri 1 eksiltmek için
kullanılmaktadır. Python'da bir değişkenin gösterdiği nesne içerisindeki değeri 1 artırmak ya da eksiltmek için iki
yol vardır. Birincisi bu artırmayı ya da eksiltmeyi açıkça yapmaktır. Örneğin:

.. code-block:: python

    a = a + 1
    b = b - 1

İkincisi ise işlemli atama operatörlerini kullanmaktır. Bu operatörleri izleyen paragraflarda ele alacağız. Örneğin:

.. code-block:: python

    a += 1
    b -= 1

İşlemli Atama Operatörleri
--------------------------

Python'da ``+=``, ``-=``, ``*=``, ``/=``, ``//=``, ``%=`` biçiminde bir grup işlemli atama operatörü (augmented
assignment statements) vardır. Bu operatörler iki operand'lı araek operatörlerdir. ``op`` bir operatör belirtmek
üzere:

.. code-block:: python

    a op= b

işlemi aşağıdakiyle eşdeğerdir:

.. code-block:: python

    a = a op b

Bu durumda örneğin ``a += 2`` işlemi ``a = a + 2`` ile, ``a *= 10`` işlemi ``a = a * 10`` ile eşdeğerdir. and, or ve
not operatörlerinin işlemli biçimi yoktur. Python'da bir değişkeni 1 artırmak için en pratik yöntem ``+=``
operatörünü kullanmaktadır. Örneğin:

.. code-block:: python

    a += 1

Benzer biçimde bir değişkeni 1 eksiltmek için en pratik yöntem de ``-=`` operatörünü kullanmaktır:

.. code-block:: python

    a -= 1

Tabii işlemli atama operatörleri temel türlerle kullanıldığında bu temel türler *değiştirilemez (immutable)* olduğu
için işlem yeni nesnelerin yaratılmasına yol açacaktır. Örneğin:

.. code-block:: pycon

    >>> a = 10
    >>> id(a)
    140712253256776
    >>> a += 1
    >>> a
    11
    >>> id(a)
    140712253256808

Biz kursumuzda atama işlemi için kullanılan ``=`` sembolünü ve işlemli atamalar için kullanılan ``op=``
sembollerini birer *operatör* olarak ele alıyoruz. Halbuki bu semboller aslında *Python Language Reference*
içerisinde operatör değil *deyim (statement)* olarak ele alınmaktadır.

İşlemli Atama Operatörlerinin Önceliği
--------------------------------------

İşlemli atama operatörleri atama operatörleriyle sağdan sola aynı öncelik grubunda bulunmaktadır:

.. list-table::
   :header-rows: 1
   :widths: 40 30

   * - Operatör
     - Grup
   * - ``()``
     - soldan sağa
   * - ``**``
     - sağdan sola
   * - ``+  -``
     - sağdan sola
   * - ``*  /  //  %``
     - soldan sağa
   * - ``+  -``
     - soldan sağa
   * - ``<  >  <=  >= == !=``
     - soldan sağa
   * - ``not``
     - sağdan sola
   * - ``and``
     - soldan sağa
   * - ``or``
     - soldan sağa
   * - ``=  := , +=, -=, *=, ...``
     - sağdan sola

``*=``, ``/=`` ve ``//=`` operatörlerinin atama operatörü önceliğinde olduğuna dikkat ediniz.

.. code-block:: python

    a = 10

    a *= 2 + 1

    print(a)        # 30

print Fonksiyonu
----------------

Anımsanacağı gibi ``print`` fonksiyonu çıktıları imlecin (cursor) bulunduğu yerden itibaren ekrana (stdout
dosyasına) yazdırıp imleci yazdırdığı karakter sayısı kadar ilerletmektedir. ``print`` fonksiyonu değişken sayıda
argüman alabilmektedir. Yani biz ``print`` fonksiyonu ile birden fazla ifadeyi yazdırabiliriz. Bu durumda ``print``
fonksiyonu her argümanın değerini yazdırdıktan sonra bir SPACE boşluk bırakır. ``print`` fonksiyonu tüm işlemini
bitirince de ``'\n'`` karakterini ekrana (stdout dosyasına) yazdırmaktadır. Yani ``print`` işleminden sonra imleç
aşağı satırın başına geçmektedir. Örneğin:

.. code-block:: python

    a = 10
    b = 20
    c = 30
    d = 40

    print(a, b, c)
    print(d)

Burada ``print`` önce ``a`` değerini ekrana yazdırır sonra bir SPACE boşluk bırakarak ``b`` değerini ekrana
yazdırır, sonra da yine bir SPACE boşluk bırakarak ``c``'yi ekrana yazdırır. İşini bitirdikten sonra ``'\n'``
karakterini de ekrana yazdırarak sonlanır. Bu ``'\n'`` karakteri imlecin aşağı satırın başına geçmesini
sağlamaktadır. Böylece akış diğer ``print`` çağrısına geldiğinde artık imleç aşağı satırın başında olduğu için ``d``
değeri aşağıdaki satırın başına yazdırılacaktır. Yani yazdırılan değerler şöyle görünecektir:

.. code-block:: text

    10 20 30
    40

Örneğin:

.. code-block:: python

    a = 10
    print('a =', a)

Burada ``print`` önce *a =* yazısını ekrana yazdırır. Sonra bir SPACE boşluk bırakmak için SPACE karakterini ekrana
yazdırır, sonra da ``a``'nın değerini ekrana yazdırır. Şöyle bir görüntü elde edilecektir:

.. code-block:: text

    a = 10

.. code-block:: python

    print('ali', 'veli', 'selami')  # ali veli selami

    a = 10; b = 20; c = 30
    print(a, b, c)                  # 10 20 30

sep Parametresi
~~~~~~~~~~~~~~~

Yukarıda da belirttiğimiz gibi ``print`` fonksiyonuyla birden fazla argümanı yazdırırken her argümandan sonra
``print`` araya bir SPACE karakteri bırakmaktadır. Ancak programcı isterse ``sep`` isimli parametreyle boşluk yerine
argümanlar arasında istenilen yazının bastırılmasını da sağlayabilir. ``sep`` için girilen yazının tek karakter
olması gerekmemektedir. Örneğin:

.. code-block:: python

    a = 10
    b = 20
    c = 30

    print(a, b, c, sep=', ')

Burada artık değerler arasında SPACE yazdırılmayacak ``', '`` yazısı yazdırılacaktır. Böylece aşağıdaki gibi bir
görüntü elde edilecektir:

.. code-block:: text

    10, 20, 30

``sep`` parametresinin aynı çağrıda birden fazla argüman varsa bir etki oluşturacağına dikkat ediniz. Eğer çağrıda
tek bir argüman kullanılıyorsa ``sep`` parametresi zaten hiç kullanılmayacaktır. Örneğin:

.. code-block:: python

    a = 10
    print(a, sep='*')

Burada ``sep`` parametresinin girilmesine hiç gerek yoktur.

.. code-block:: python

    a = 10
    b = 20
    c = 30

    print(a, b, c, sep='***')     # 10***20***30
    print('Ok')

``sep`` parametresi için hiç argüman girilmemesiyle bunun ``sep=' '`` biçiminde girilmesi arasında bir fark
olmadığına dikkat ediniz. Yani ``sep`` parametresinin default değerini ``' '`` olarak düşünebilirsiniz.

Aşağıdaki örnekte her argümandan sonra ``print`` ``', '`` yazısını ekrana (stdout dosyasına) bastırmaktadır.

.. code-block:: python

    a = 10
    b = 20
    c = 30

    print(a, b, c, sep=', ')        # 10, 20, 30
    print('Ok')

Aşağıdaki örnekte her argüman yazdırıldıktan sonra imleç aşağıda satırın başına geçirilecek ve dolayısıyla argümanlar
satır satır alt alta yazdırılmış olacaktır.

.. code-block:: python

    a = 10
    b = 20
    c = 30

    print(a, b, c, sep='\n')

end Parametresi
~~~~~~~~~~~~~~~

``print`` fonksiyonunun ``end`` isimli parametresi tüm yazdırma işlemi bittiğinde ekrana basılacak yazıyı
belirtmektedir. Default durumda bu yazı ``'\n'`` biçimindedir. Yani imleç aşağı satırın başına geçirilir. Ancak biz
``end`` parametresi yoluyla ``print`` fonksiyonunun işlemini bitirdikten sonra istediğimiz bir yazıyı ekrana
yazdırmasını isteyebiliriz. Örneğin:

.. code-block:: python

    print(10, 20, 30, sep='*', end='---')
    print('ankara')

Burada ekranda şunları göreceğiz:

.. code-block:: text

    10*20*30---ankara

``print`` çağrısında ``sep`` ile ``end`` kullanılırken bunların sırası farklı girilebilir. Ancak önce ``sep`` sonra
``end`` parametreleri için argüman girmek daha anlaşılır bir yazım oluşturmaktadır.

.. code-block:: python

    a = 10
    b = 20
    c = 30

    print(a, b, c, sep='xxx', end='yyy')
    print('Ok')

    # 10xxx20xxx30yyyOk

Tür Dönüştürmeleri
------------------

Bilindiği gibi bir değişkenin içerisinde belli bir türden nesnenin adresi olabilir. Örneğin:

.. code-block:: python

    a = 12.3

Burada ``a`` değişkeninin içerisinde ``float`` bir nesnenin adresi vardır. Yani biz ``a``'yı kullandığımızda
``float`` bir değeri işleme sokmuş oluruz. İşte bir nesnenin içerisindeki değeri değiştirerek başka bir türden bir
nesne biçiminde elde etme işlemine programlama dillerinde *tür dönüştürmesi (type conversion / type cast)*
denilmektedir. Örneğin biz yukarıdaki ``a`` değişkeninin gösterdiği nesnenin içerisindeki değeri ``int`` bir nesne
biçiminde elde etmek isteyebiliriz.

Tür dönüştürme işleminin genel biçimi şöyledir:

.. code-block:: text

    <dönüştürülecek tür>(<ifade>)

Örneğin:

.. code-block:: python

    a = 13.2

    b = int(a)

Tür dönüştürme işlemiyle yeni bir nesne yaratılmaktadır. Her tür dönüştürme işlemi yeni bir nesnenin yaratılmasına
yol açmaktadır. Yani tür dönüştürmesi mevcut nesnenin türünü değiştirmemektedir. Mevcut nesnenin değerinden hareketle
arzu edilen türden yeni bir nesnenin yaratılmasını sağlamaktadır. Örneğin:

.. code-block:: python

    a = 10
    b = float(a)

Burada ``a``'nın türü değişmemektedir. Ancak yeni bir ``float`` nesne yaratılacak ve bu ``float`` nesnenin
içerisinde ``10.0`` biçiminde bir değer bulunacaktır.

Aslında ``T`` bir tür belirtmek üzere ``T`` türünden bir nesnenin yaratılması ``T(...)`` biçiminde bir ifadeyle
yapılmaktadır. Bu konu ileride *sınıflar* konusunda ayrıntılarıyla ele alınacaktır.

Eğer bir ifade aynı türe dönüştürülüyormuş gibi yapılırsa ve o tür değiştirilemez bir tür ise (temel türlerin
değiştirilemez olduğunu anımsayınız) yorumlayıcı yeni bir nesne yaratmayabilir. Bu konu yorumlayıcıların
inisiyatifinde bulunan *optimizasyon* ile ilgidir. Örneğin:

.. code-block:: pycon

    >>> a = 10
    >>> b = int(a)
    >>> id(a)
    140708645475400
    >>> id(b)
    140708645475400

Burada CPython yorumlayıcısının zaten ``int`` türünden olan değişkenin ``int`` türüne dönüştürülmesi sırasında yeni
bir nesne yaratmadığı görülmektedir. Yorumlayıcının yeni bir nesne yaratması ya da yaratmaması programın anlamı
bağlamında hiçbir değişikliğe yol açmayacaktır. İşte bu tür durumlarda yorumlayıcılar kodun daha etkin hale
getirilmesi amacıyla durumu istedikleri gibi ele alabilmektedir.

Python'daki tüm temel türler ``T(...)`` sentaksıyla birbirlerine dönüştürülebilmektedir. Python programcısının
``T1`` türünün ``T2`` türüne dönüştürülmesi sonucunda nelerin olacağını bilmesi gerekir. Biz de izleyen
paragraflarda hangi tür hangi türe dönüştürüldüğünde ne olacağını tek tek ele alacağız.

int Türüne Dönüştürme
~~~~~~~~~~~~~~~~~~~~~

1\) ``float`` bir değer ``int`` türüne dönüştürüldüğünde noktadan sonraki kısmı atılmış olan bir ``int`` değer elde
edilir. Burada yuvarlama yapılmadığına ``float`` değer negatif de olsa pozitif de olsa noktadan sonraki kısmın
atıldığına dikkat ediniz. Bir noktalı sayının bu biçimde bir tamsayıya dönüştürülmesine İngilizce
*truncation toward zero* denilmektedir. Örneğin:

.. code-block:: pycon

    >>> a = 3.99
    >>> b = int(a)
    >>> b
    3
    >>> a = -3.99
    >>> b = int(a)
    >>> b
    -3

Buradaki işlemin *floor* ya da *ceil* işlemi olmadığına dikkat ediniz. Yukarıda da belirttiğimiz gibi bu
biçimdeki dönüştürmelere İngilizce *truncation toward zero* denilmektedir.

.. code-block:: python

    a = 13.99

    print(id(a))

    b = int(a)

    print(id(b))

    print(a)        # 13.99
    print(b)        # 13

    a = -13.99

    b = int(a)
    print(b)        # -13

2\) Bir string'i ``int`` türüne dönüştürürken string içerisindeki yazı ``int`` türü için anlamlı sayısal
karakterlerden oluşuyorsa yeni bir ``int`` nesne yaratılır ve yazı ``int`` bir nesne biçiminde ifade edilir. Ancak
yazının içerisindeki karakterler ``int`` türü için anlamlı değilse bu durumda exception (``ValueError``) oluşur. Daha
önceden de belirttiğimiz gibi bir exception oluştuğunda eğer exception programcı tarafından ele alınmadıysa program
çökmektedir. Bir yazının başındaki boşluk karakterlerine İngilizce *leading space*, yazının sonundaki boşluk
karakterlerine ise *trailing space* denilmektedir. Dönüştürme sırasında yazının başındaki ve sonundaki boşluk
karakterleri dikkate alınmamaktadır. Örneğin:

.. code-block:: pycon

    >>> a = '123'
    >>> b = int(a)
    >>> b
    123
    >>> a = '12.3'
    >>> b = int(a)
    Traceback (most recent call last):
    File "<stdin>", line 1, in <module>
    ValueError: invalid literal for int() with base 10: '12.3'
    >>> a = '     -123    '
    >>> b = int(a)
    >>> b
    -123

.. code-block:: python

    a = '123'

    b = int(a)

    print(b)        # 123

    a = 'ali'

    b = int(a)      # exception oluşur!

    print('unreachable code')

Bir string'i ``int`` türüne dönüştürürken string içerisindeki yazının kaçlık sistemde bir sayı belirttiğini de
``int`` fonksiyonunun ikinci parametresiyle belirleyebiliriz. Örneğin:

.. code-block:: python

    a = '100'

    b = int(a)

Default durumda ``a`` içerisindeki yazının 10'luk sistemde bir sayı belirttiği varsayılmaktadır. Fakat örneğin:

.. code-block:: python

    a = '100'

    b = int(a, 16)

Burada artık biz ``'100'`` yazısında belirtilen sayının 16'lık sistemde bir sayı olması gerektiğini belirtiyoruz.
Örneğin:

.. code-block:: python

    a = '100'

    b = int(a, 2)

Burada ``a`` yazısının belirttiği sayı 2'lik sistemde yorumlanacaktır. 16'lık, 8'lik ya da 2'lik sistemden yazı
dönüştürürken yazının başında taban belirten önekler de bulunabilir. Örneğin:

.. code-block:: pycon

    >>> s = '0x1234'
    >>> a = int(s, 16)
    >>> a
    4660
    >>> s = '0o1234'
    >>> a = int(s, 8)
    >>> a
    668
    >>> s = '0b10101'
    >>> a = int(s, 2)
    >>> a
    21

3\) ``bool`` bir değer ``int`` türüne dönüştürülürse eğer değer ``True`` ise 1, ``False`` ise 0 olarak
dönüştürülür. Örneğin:

.. code-block:: pycon

    >>> a = True
    >>> b = int(a)
    >>> b
    1

.. code-block:: python

    a = True

    b = int(a)

    print(b)        # 1

    a = False

    b = int(a)

    print(b)        # 0

4\) Bir ``complex`` türünden değer ``int`` türüne dönüştürülememektedir. Örneğin:

.. code-block:: pycon

    >>> z = 3j+2
    >>> a = int(z)
    Traceback (most recent call last):
    File "<stdin>", line 1, in <module>
    TypeError: int() argument must be a string, a bytes-like object or a real number, not 'complex'

Benzer biçimde ``None`` değeri de ``int`` türüne dönüştürülememektedir.

O halde ``int`` türüne dönüştürme özetle şöyle yürütülmektedir:

- ``float`` bir değer ``int`` türüne dönüştürüldüğünde noktadan sonraki kısım atılır (*truncation toward zero*)

- ``str`` türü ``int`` türüne dönüştürüldüğünde eğer yazının içerisindeki karakterler ``int`` türü için anlamlıysa
  dönüştürme yapılır değilse exception (``ValueError``) oluşur.

- ``bool`` bir değer ``int`` türüne dönüştürüldüğünde ``False`` için 0, ``True`` için 1 elde edilmektedir.

- ``complex`` türü ``int`` türüne dönüştürülemez. Dönüştürülmeye çalışılırsa exception (``TypeError``) oluşur.

- ``None`` değeri (``NoneType`` türü) ``int`` türüne dönüştürülemez. Dönüştürülmeye çalışılırsa exception
  (``TypeError``) oluşur.

float Türüne Dönüştürme
~~~~~~~~~~~~~~~~~~~~~~~

5\) ``int`` bir değer ``float`` türüne dönüştürülürken eğer ``int`` değer ``float`` formatıyla (IEEE 754 long real
format) tam olarak ifade edilebiliyorsa ``.0`` biçiminde ``float`` türüne kayıp olmadan dönüştürülür. Ancak Python'da
``int`` değerlerin bir sınırının olmadığını anımsayınız. Bu nedenle çok büyük ``int`` değerler ``float`` türüne
dönüştürülemeyecektir. İşte bu tür durumlarda exception (``OverflowError``) oluşmaktadır. Bazı ``int`` değerler
mantis kayıplarıyla basamaksal bir kayıp olmadan ``float`` türüne dönüştürülebilmektedir. Bu durumda bir exception
oluşmaz. Sayı ``float`` türüyle tam olarak ifade edilemese bile mantis kaybıyla ona en yakın büyük ya da ona en yakın
küçük ``float`` sayı elde edilmektedir. Ancak yukarıda da belirttiğimiz gibi basamaksal kayıplar exception'a
(``OverflowError``) yol açmaktadır. Örneğin:

.. code-block:: pycon

    >>> a = 12345678901234567890123456789
    >>> b = float(a)
    >>> b
    1.2345678901234568e+28
    >>> int(b)
    12345678901234568227576610816

    >>> a = 1817236817263817263871263871263871263871623876123876128736187263871263817263871263871623812638716238716
    238761238761283761827361872368712638172638712638712638712638172638126387126387123618723618273618273618723681723
    618236182361827361283612836128361872361872361823681726381726387126387126381723687126381726387126387126381723618
    276387126387126387123
    >>> b = float(a)
    Traceback (most recent call last):
    File "<stdin>", line 1, in <module>
    OverflowError: int too large to convert to float

Özetle ``int`` türünden ``float`` türüne dönüştürme şöyle yapılmaktadır:

- Eğer ``int`` değer ``float`` türü ile tam olarak ifade edilebiliyorsa herhangi bir kayıp olmadan sayı ``.0``
  biçiminde dönüştürülür.

- Eğer ``int`` değer ``float`` türüyle tam ifade edilemiyorsa ancak basamaksal bir kayıp oluşmuyorsa bu durumda mantis
  kaybıyla dönüştürme yapılır. Dönüştürme sonucunda orijinal ``int`` değere en yakın o değerden büyük olan ya da o
  değerden küçük olan ``float`` sayı değer elde edilir.

- Eğer ``int`` değer ``float`` türüne basamaksal kayıp olmadan dönüştürülemiyorsa bu durumda exception
  (``OverflowError``) oluşmaktadır.

6\) Bir string ``float`` türüne de dönüştürülebilir. Bu durumda string ``float`` türü ile ifade edilebiliyorsa (yani
string'i oluşturan karakterler ``float`` sayı için anlamlıysa) dönüştürme yapılır. String ``float`` türüyle
ifade edilemiyorsa yani string'in içerisinde ``float`` bir sayı için anlamlı olmayan karakterler varsa exception
(``ValueError``) oluşur. ``float`` fonksiyonu her zaman tek parametrelidir. ``float`` türü ile ifade edilemeyecek çok
büyük ya da küçük yazısal değerlerin ``float`` türüne dönüştürülmesi sırasında ne olacağı konusunda *Python Standard
Library Reference* açık bir şey söylememiştir. Mevcut CPython gerçekleştirimi bu durumda ``+inf`` ya da ``-inf``
değerlerini üretmektedir. Yine yazının başındaki sonundaki boşluk karakterleri (*leading space* ve *trailing space*)
bir sorun oluşturmamaktadır. Örneğin:

.. code-block:: pycon

    >>> s = '123.456'
    >>> f = float(s)
    >>> print(f)
    123.456

.. code-block:: python

    a = '  123.45   '

    b = float(a)
    print(b)

    a = '123.23ali'

    b = float(a)        # exception oluşur
    print(b)

    a = '0x10'

    b = int(a, 16)
    print(b)            # 16

    a = '0b1010'

    b = int(a, 2)
    print(b)            # 10

    a = '0x10'
    b = int(a)          # exception oluşur!

    print(b)

7\) ``complex`` türünden bir değer de ``float`` türüne dönüştürülememektedir. Benzer biçimde ``None`` değeri de
``float`` türüne dönüştürülemez. Bu dönüştürmelerde exception (``TypeError``) oluşmaktadır.

O halde ``float`` türüne dönüştürme özetle şöyle yürütülmektedir:

- ``int`` bir değer ``float`` türüne bilgi kaybı olmadan, mantis kaybıyla dönüştürülebilir. Ancak basamaksal bir kayıp
  oluşacaksa dönüştürme exception (``OverflowError``) ile sonuçlanır.

- ``str`` türü ``float`` türüne dönüştürülebilir. Tabii bunun için yazının karakterlerinin ``float`` türü için
  anlamlı olması gerekir. Aksi takdirde dönüştürme exception (``ValueError``) ile sonuçlanır.

- ``bool`` türü ``float`` türüne dönüştürülürse ``True`` için ``1.0``, ``False`` için ``0.0`` değeri elde edilir.

- ``complex`` türü ``float`` türüne dönüştürülemez. Dönüştürülmek istenirse exception (``TypeError``) oluşur.

- ``None`` değeri (``NoneType`` türü) ``float`` türüne dönüştürülemez. Dönüştürülmek istenirse exception
  (``TypeError``) oluşur.

bool Türüne Dönüştürme
~~~~~~~~~~~~~~~~~~~~~~

8\) ``int`` bir değer ``bool`` türüne dönüştürülürken eğer değer sıfır dışı bir değerse (sıfır dışı değer demekle
0'ın dışında pozitif ya da negatif herhangi bir değer kastedilmektedir.) dönüştürme ``True`` olarak değer 0 ise
dönüştürme ``False`` olarak yapılmaktadır. ``float`` bir değer de ``bool`` türüne aynı biçimde dönüştürülmektedir.
``None`` değeri ``bool`` türüne her zaman ``False`` olarak dönüştürülmektedir. ``complex`` bir değer ``bool``
türüne dönüştürülürken ``complex`` sayının gerçek ya da sanal kısmı sıfır değilse dönüştürme ``True`` olarak, her
iki kısmı da sıfır ise dönüştürme ``False`` olarak yapılmaktadır. Örneğin:

.. code-block:: pycon

    >>> b = bool(123)
    >>> b
    True
    >>> b = bool(0.01)
    >>> b
    True
    >>> b = bool(None)
    >>> b
    False
    >>> b = bool(1j+0)
    >>> b
    True
    >>> b = bool(0j+0)
    >>> b
    False

9\) Bir string ``bool`` türüne dönüştürülürken string'in içerisindeki yazıya bakılmaz. String'in boş mu dolu mu
olduğuna bakılır. Dolu bir string ``bool`` türüne ``True`` olarak, boş bir string ``False`` olarak
dönüştürülmektedir. Örneğin:

.. code-block:: pycon

    >>> s = 'False'
    >>> b = bool(s)
    >>> b
    True
    >>> s = ''
    >>> b = bool(s)
    >>> b
    False

.. code-block:: python

    a = 'ankara'

    b = bool(a)
    print(b)            # True

    a = 'False'

    b = bool(a)
    print(b)            # True

    a = ''

    b = bool(a)
    print(b)            # False

10\) Ayrıca boş listeler, boş demetler, boş sözlükler, boş kümeler ``bool`` türüne ``False`` olarak, dolu listeler,
dolu demetler, dolu sözlükler ve dolu kümeler de ``True`` olarak dönüştürülürler. Listeler, demetler, sözlükler ve
kümeler konusu izleyen bölümlerde ele alınmaktadır.

complex Türüne Dönüştürme
~~~~~~~~~~~~~~~~~~~~~~~~~

11\) Bir ``int`` değer ya da bir ``float`` değer ``complex`` türüne dönüştürülebilir. Bu durumda sanal kısmı 0 olan
bir ``complex`` sayı elde edilir. ``bool`` bir değer ``complex`` türüne dönüştürülürse gerçek kısmı 1 ya da 0 olan
sanal kısmı 0 olan bir ``complex`` sayı elde edilmektedir. Dönüştürülecek tür ne olursa olsun ``complex`` türünün
gerçek ve sanal kısımları ``float`` türdendir. Örneğin:

.. code-block:: pycon

    >>> z = complex(10)
    >>> z
    (10+0j)
    >>> z = complex(3.14)
    >>> z
    (3.14+0j)
    >>> z = complex(True)
    >>> z
    (1+0j)

``complex`` sayılar ``print`` edilirken her gerçek ve sanal kısımları tamsayı ise güzel bir görüntü oluşturmak için
nokta kullanılmamaktadır. Ancak aslında her durumda ``complex`` türünün gerçek ve sanal kısımları ``float`` bir sayı
biçimindedir.

.. code-block:: python

    a = 10

    b = complex(a)
    print(b)            # (10+0j)

    a = 10.5

    b = complex(a)
    print(b)            # (10.5+0j)

    a = True

    b = complex(a)
    print(b)           # (1+0j)

12\) Bir string de ``complex`` türüne dönüştürülebilir. Bunun için yazının ``'a+bj'`` biçiminde olması gerekir.
Yazının başındaki ve sonundaki boşluk karakterleri yine dikkate alınmamaktadır. Ancak yazının arasında boşluk
karakteri bulunamaz. Ayrıca yazı ``'aj+b'`` biçiminde de belirtilemektedir. Örneğin:

.. code-block:: pycon

    >>> s = '2+3j'
    >>> z = complex(s)
    >>> print(z)
    (2+3j)
    >>> s = '10'
    >>> z = complex(s)
    >>> print(z)
    (10+0j)
    >>> s = '3j-2'
    >>> z = complex(s)
    Traceback (most recent call last):
    File "<stdin>", line 1, in <module>
    ValueError: complex() arg is a malformed string

``None`` türü ``complex`` türüne dönüştürülemez.

.. code-block:: python

    a = '3+2j'

    b = complex(a)
    print(b)            # (3+2j)

    a = '10'

    b = complex(a)
    print(b)            # (10+0j)

    a = 10.5

    b = complex(a)
    print(b)            # (10.5+0j)

str Türüne Dönüştürme
~~~~~~~~~~~~~~~~~~~~~

13\) Temel türlerin hepsi ``str`` türüne dönüştürülebilir. Yani örneğin ``int`` bir değer, ``float`` bir değer,
``bool`` bir değer, ``complex`` bir değer, ``None`` değeri ``str`` türüne dönüştürülebilmektedir. Dönüştürme
sonucunda o değere ilişkin bir yazı elde edilmektedir. Örneğin:

.. code-block:: pycon

    >>> a = 10
    >>> s = str(a)
    >>> s
    '10'
    >>> a = 12.34
    >>> s = str(a)
    >>> s
    '12.34'
    >>> a = True
    >>> s = str(a)
    >>> s
    'True'
    >>> a = None
    >>> s = str(a)
    >>> s
    'None'
    >>> a = 3j+2
    >>> s = str(a)
    >>> s
    '(2+3j)'

Parantezlerin İçlerinin Boş Bırakılması
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

14\) Temel türlere dönüştürme yaparken parantezlerin içleri boş bırakılabilir. Bu durumda ``int`` için ``0``,
``float`` için ``0.0``, ``complex`` için ``0+0j``, ``bool`` için ``False`` ve ``str`` için ``''`` elde
edilmektedir. Örneğin:

.. code-block:: pycon

    >>> int()
    0
    >>> float()
    0.0
    >>> str()
    ''
    >>> complex()
    0j
    >>> bool()
    False

input Fonksiyonu ve Tür Dönüştürmesi
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Şimdi artık klavyeden (stdin dosyasından) belli bir tür için okumanın neden tür dönüştürmesi gibi yapıldığını
anlayabiliriz. ``input`` fonksiyonu her zaman string okuması yapmaktadır. Dolayısıyla okunan değerler ``T`` türüne
``T(input(....))`` biçiminde dönüştürülmektedir. Örneğin:

.. code-block:: python

    a = int(input('Bir sayı giriniz:'))

    print(a * a)

Ya da örneğin:

.. code-block:: python

    a = float(input('Bir sayı giriniz:'))

    print(a * a)

Farklı Türlerle İşlem Yapılması
-------------------------------

Programlama dillerinde farklı türler ile işlem yapıldığında nasıl bir sonucun elde edileceği programcı tarafından
biliniyor olması gerekir. C, C++, Java, C# ve Python gibi dillerde farklı türlerle işlem yapılabilmektedir. Ancak
Swift gibi bazı dillerde farklı türlerle işlemler yapılamamaktadır.

Python'da iki ``int`` iki operand'lı aritmetik operatörlerle işleme sokarsak sonuç ``int`` türden çıkar. Benzer
biçimde iki ``float`` değeri de aritmetik operatörlerle işleme sokarsak sonuç ``float`` türden çıkacaktır. Ancak
``int`` bir değer ile ``float`` bir değeri aritmetik işleme sokarsak sonuç yine ``float`` türünden elde
edilmektedir. Yani:

.. code-block:: text

    int <op> int        => int
    float <op> float    => float
    int <op> float      => float
    float <op> int      => float

Tabii özel bir durum olarak ``/`` operatörünün her zaman ``float`` değer ürettiğine dikkat ediniz. Yani biz iki
``int`` değeri ``/`` operatörüyle işleme sokarsak sonuç ``int`` türden değil ``float`` türden çıkacaktır.
Karşılaştırma operatörlerin de her zaman ``bool`` türden değerler ürettiğine dikkat ediniz. Örneğin:

.. code-block:: pycon

    >>> a = 10
    >>> b  = 3.14
    >>> c = a + b
    >>> type(c)
    <class 'float'>
    >>> b = 10 > 2.3
    >>> b
    True

.. code-block:: python

    a = 10
    b = 3.14
    c = a + b
    print(c, type(c))       # 13.14 <class 'float'>

``bool`` türü ile ``int`` türü aritmetik işleme sokulursa sonuç ``int`` türünden, ``bool`` türü ile ``float`` türü
aritmetik işleme sokulursa sonuç ``float`` türünden, ``bool`` türü ile ``complex`` türü işleme sokulursa sonuç
``complex`` türünden elde edilmektedir. Bu tür işlemlerde ``bool`` değer ``True`` ise 1 olarak, ``False`` ise 0
olarak işleme sokulmaktadır. Başka bir deyişle aslında ``bool`` türü aritmetik işlemlere sokulurken yorumlayıcı
tarafından otomatik olarak ``int`` türüne dönüştürülmektedir. Bu nedenle iki ``bool`` türü de aritmetik işlemlere
sokulduğunda sonuç ``int`` türünden elde edilmektedir. (``/`` operatörünün ürettiği değer her zaman ``float``
türdendir.) Örneğin:

.. code-block:: pycon

    >>> a = True + False
    >>> a
    1
    >>> type(a)
    <class 'int'>
    >>> a = True * 3.14
    >>> a
    3.14
    >>> type(a)
    <class 'float'>
    >>> True / True
    1.0
    >>> z = 3j + 2
    >>> a = z + 1.2
    >>> a
    (3.2+3j)
    >>> type(a)
    <class 'complex'>

``bool`` türünün diğer türlerle aritmetik işlemlere sokulabilmesi nedeniyle örneğin ``(a > 0) + 10`` gibi ifadeler
Python'da (tıpkı C'de olduğu gibi) geçerlidir. Java ve C# gibi bazı dillerde ``bool`` türü hiçbir türle aritmetik
işlemlere sokulamamaktadır.

.. code-block:: python

    a = 10
    b = True
    c = a + b
    print(c, type(c))       # 11 <class 'int'>

    a = 12.34
    c = a + b
    print(c, type(c))       # 13.34 <class 'float'>

    a = 3j+2
    c = a + b
    print(c, type(c))       # (3+3j) <class 'complex'>

Yukarıda da belirttiğimiz gibi ``int`` bir değerle ``float`` bir değer işleme sokulduğunda sonuç ``float`` türden
çıkacaktır ancak sonuç üzerinde mantis kayıpları oluşabilir. Eğer oluşan kayıp basamaksal değilse bu bir hata olarak
değerlendirilmez. Gerçek değere en yakın gerçek değerden büyük olan ya da gerçek değerden küçük olan değer elde edilir.
Ancak basamaksal bir kayıp söz konusu olursa exception (``OverflowError``) oluşmaktadır. Örneğin:

.. code-block:: pycon

    >>> result = 1234567890123456789 + 1.0
    >>> result
    1.2345678901234568e+18
    >>> a = 19872398127398172398172398712938719283719872398172398172398712938712983719827398123798127391827398127
    398172398172398712398712938712983719823791827398172398172398712983719283791827398172398172983798273498273498
    723498723984729384792837498273498273498273498723984729384792837498237498237498237498237498237498237123423423
    4234
    >>> b = a * 2.0
    Traceback (most recent call last):
    File "<stdin>", line 1, in <module>
    OverflowError: int too large to convert to float

``complex`` türü ile ``int`` türü, ``float`` türü ve ``bool`` türü aritmetik işleme sokulursa sonuç ``complex``
türünden elde edilmektedir. Örneğin:

.. code-block:: pycon

    >>> a = 3j+2
    >>> b = 1
    >>> c = a + b
    >>> c
    (3+3j)
    >>> b = 1.2
    >>> c = a + b
    >>> c
    (3.2+3j)
    >>> b = True
    >>> c = a + b
    >>> c
    (3+3j)

str Türünün Toplama ve Çarpma İşlemlerine Sokulması
---------------------------------------------------

Python'da iki ``str`` türünden değer toplama işlemine sokulabilir ancak diğer aritmetik işlemlere sokulamaz. İki
``str`` değeri toplandığında yeni bir ``str`` nesnesi yaratılır. Bu yeni ``str`` nesnesinin içerisinde operand olan
iki string'in birleşiminden oluşan string bulunacaktır. Yani iki ``str`` nesnesinin toplanması iki yazının
birleştirilmesi (concatenate edilmesi) anlamına gelmektedir. Java, C# gibi pek çok dilde de bu özellik benzer biçimde
vardır. Örneğin:

.. code-block:: pycon

    >>> s = 'ankara'
    >>> k = 'istanbul'
    >>> result = s + k
    >>> result
    'ankaraistanbul'

Java ve C# gibi bazı dillerde ``+`` operatörünün bir operand'ı string ise diğer operand'ı herhangi bir türden
olabilmektedir. Bu durumda bu dillerde string olmayan operand otomatik olarak string türüne dönüştürülüp yazılar
birleştirilmektedir. Ancak Python'da ``str`` türü ile diğer türler ``+`` operatörüyle işleme sokulamamaktadır. Bu tür
durumlarda programcının diğer operand'ı açıkça ``str`` türüne dönüştürmesi gerekir.

.. code-block:: pycon

    >>> s = 'Ankara-'
    >>> a = 6
    >>> b = s + a
    Traceback (most recent call last):
    File "<stdin>", line 1, in <module>
    TypeError: can only concatenate str (not "int") to str

Örneğin:

.. code-block:: pycon

    >>> s = 'Ankara-'
    >>> a = 6
    >>> b = s + str(a)
    >>> b
    'Ankara-6'

String'lerle ilgili diğer özellikler izleyen bölümlerde ele alınmaktadır.

Python'da bir string ``int`` türden bir değerle çarpılabilir. (Ancak ``int`` türden bir değerle diğer işlemlere
sokulamaz.) Bu işleme Python dünyasında *yineleme (repetition)* denilmektedir. Örneğin:

.. code-block:: python

    s = 'ali' * 3           # Python'da geçerli

Bu işlem Python'da geçerlidir. (Diğer pek çok programlama dilinde geçerli değildir.) Tabii çarpma işleminin değişme
özelliği olduğu için operand'ların yerleri de değiştirilebilmektedir. Örneğin:

.. code-block:: python

    s = 3 * 'ali'          # Python'da geçerli

Bir string ``int`` bir değerle çarpıldığında aslında çarpılan değer kadar toplama yapılmaktadır. Yani örneğin:

.. code-block:: python

    s = 'ali' * 3

işlemi aşağıdaki ile eşdeğerdir:

.. code-block:: python

    s = 'ali' + 'ali' + 'ali'

Örneğin:

.. code-block:: pycon

    >>> s = 'ali' * 3
    >>> s
    'alialiali'
    >>> s = ' ' * 5 + 'Ankara' + ' ' * 5
    >>> s
    '     Ankara     '
    >>> s = '-' * 10
    >>> s
    '----------'

Bir string negatif bir değerle çarpılırsa ya da 0 ile çarpılırsa boş string elde edilmektedir. Örneğin:

.. code-block:: pycon

    >>> s = 'ali' * -3
    >>> s
    ''
    >>> s = 'ali' * 0
    >>> s
    ''

Veri Yapıları ve Dolaşılabilir Nesneler
=======================================

Veri Yapıları
-------------

Aralarında fiziksel ya da mantıksal ilişki olan bir grup nesneden oluşan topluluğa *veri yapısı (data structure)*
denilmektedir. Veri yapısı her ne kadar tekil bir tamlama gibi söyleniyorsa da aslında çoğul bir anlam ifade
etmektedir. Python'da ismine *liste (list)*, *demet (tuple)*, *sözlük (dictionary)*, *küme (set)* ve *string (str)*
denilen built-in biçimde bulunan veri yapıları vardır. Python'daki bu built-in veri yapıları doğrudan dilin
sentaksıyla desteklenmiş durumdadır. Bu da Python programlamayı oldukça kolaylaştırmaktadır. Biz de kursumuzun bu
bölümünde Python'daki built-in veri yapıları üzerinde duracağız.

Dolaşılabilir Nesneler
----------------------

Python'da bazı sınıflara ilişkin nesneler *dolaşılabilir (iterable)* özellik göstermektedir. Bir nesnenin
dolaşılabilir olması dolaşıldıkça o nesneden birtakım değerlerin elde edilmesi anlamına gelmektedir. Yani
dolaşılabilir nesneler üzerinde dolaşım (iteration) işlemi yapılabilir. Dolaşım işlemi sırasında biz dolaşılabilir
nesneden birtakım değerler elde ederiz. Dolaşılabilir nesneler genellikle kendi içlerinde birtakım nesneleri
tutarlar. Dolaşıldıkça da o tuttukları nesneleri bize verirler. Başka nesneleri tutan nesnelere Java ve C# gibi
dillerde *collection*, C++'da ise *container* denilmektedir. Şimdiye kadar görmüş olduğumuz temel türlerden yalnızca
``str`` türü dolaşılabilir bir türdür. Dolayısıyla şimdiye kadar gördüğümüz nesnelerden yalnızca ``str`` nesneleri
dolaşılabilir nesnelerdir. Yukarıda da belirttiğimiz gibi dolaşılabilir bir nesne dolaşıldığında birtakım değerler
elde edilmektedir. Örneğin bir string nesnesi dolaşıldığında string'in içerisindeki karakterler elde edilir.
Örneğin:

.. code-block:: python

    s = 'ankara'

Burada ``s`` dolaşılabilir bir nesnedir. Biz bu ``s`` nesnesini dolaştığımızda sırasıyla ``'a'``, ``'n'``, ``'k'``,
``'a'``, ``'r'`` ve ``'a'`` string'lerini elde ederiz. Özetle:

- Bir nesne dolaşılabilir ise o nesne dolaşıldığında bize nesneler vermektedir.

- Dolaşılabilir nesnelerin dolaşıldığında bize hangi nesneleri vereceği o dolaşılabilir nesne öğrenilirken
  öğrenilmelidir. Örneğin string nesneleri dolaşıldığında yazının karakterleri elde edilmektedir.

Dolaşılabilir (iterable) nesnelere çok benzeyen ismine *dolaşım (iterator)* nesneleri de denilen nesneler vardır.
Dolaşım nesneleri (iterator) de aynı zamanda dolaşılabilir (iterable) nesnelerdir. Dolaşılabilir nesnelerle dolaşım
nesneleri arasında küçük bir fark vardır. Bir dolaşılabilir nesne dolaşıldıktan sonra yeniden dolaşılabilir. Biz ondan
yine aynı nesneleri elde ederiz. Ancak bir dolaşım (iterator) nesnesi bir kez dolaşıldıktan sonra artık biter. Biz onu
bir daha dolaşmak istesek bir şey elde edemeyiz. Başka bir deyişle dolaşılabilir nesneler tekrar tekrar
dolaşılabilir. Bu durumda her dolaşımda biz yeniden aynı değerleri elde ederiz. Ancak bir dolaşım nesnesi bir kez
dolaşıldığında artık biter. Biz o nesneyi bir daha dolaşmak istediğimizde artık bir şey elde edemeyiz.

Listeler
========

Listelerin Yaratılması
----------------------

Python'da en çok kullanılan veri yapısı liste (list) denilen veri yapısıdır. Listeler diğer programlama
dillerindeki *dizilere (arrays)* benzetilebilir. Listeler elemanlara sahiptir. Elemanların birer indeks numarası
vardır. Elimizde bir liste nesnesi varsa biz indeks belirterek onun belli bir elemanına erişebiliriz.

Bir liste yaratmanın çeşitli yolları vardır. Liste yaratmak için en çok kullanılan yöntem köşeli parantez
sentaksıdır. Köşeli parantezler içerisine ``','`` atomu ile ayrılmış ifadeler girilirse bir liste nesnesi
yaratılmaktadır. Örneğin:

.. code-block:: python

    a = [10, 'ali', 2.3, True, 20]

Burada ``a`` değişkeni ``list`` türünden bir nesnenin adresini tutmaktadır. Örneğin:

.. code-block:: pycon

    >>> x = ['ali', 'veli', 123, True, 3.14]
    >>> x
    ['ali', 'veli', 123, True, 3.14]
    >>> type(x)
    <class 'list'>

Köşeli parantezler içerisinde listeler için elemanlar girilirken herhangi birer ifade kullanılabilir. Ancak
programcılar genellikle liste elemanlarını sabit ifadeleri girerek yaratırlar. Örneğin:

.. code-block:: pycon

    >>> x = ['ali', 'veli', 123, True, 3.14]
    >>> x
    ['ali', 'veli', 123, True, 3.14]
    >>> type(x)
    <class 'list'>

.. code-block:: python

    a = [10, 20, 30, 40, 50]
    print(a)                    # [10, 20, 30, 40, 50]
    print(type(a))              # <class 'list'>

Listenin elemanları aynı türden olmak zorunda değildir. (Halbuki C, C++, Java ve C# gibi pek çok dilde diziler aynı
türden elemanlara sahip olmak zorundadır.) Örneğin:

.. code-block:: python

    a = [10, 3.14, 'ankara', True]

Tabii aslında genellikle liste elemanları aynı türden olur. Örneğin:

.. code-block:: python

    names = ['ali', 'veli', 'selami', 'ayşe', 'fatma']

.. code-block:: python

    a = [1, 3.14, 'ankara', False]
    print(a)                # [1, 3.14, 'ankara', False]

Liste Elemanlarına Erişim
-------------------------

Listenin belli bir elemanına ``[]`` operatörü ile erişebiliriz. Yani listelerin elemanları bu sayede sanki bağımsız
nesnelermiş gibi kullanılabilmektedir. Listenin ilk elemanı 0'ıncı indekstedir. Bu durumda ``n`` elemanlı bir listenin
son elemanı ``(n - 1)``'nci indekste olacaktır. Köşeli parantez içerisine bir ifade yerleştirilebilir. Örneğin ``a``
bir liste belirtmek üzere ``a[2]``, ``a[i + 2]``, ``a[i + k - 1]`` gibi kullanımlar geçerlidir. Bu durumda önce
köşeli parantezin içerisindeki ifadenin sayısal değeri hesaplanır. Sonra o değerdeki indekse erişilir. Örneğin:

.. code-block:: pycon

    >>> a = [10, 20, 30, 40, 50]
    >>> a[1 + 2]
    40

.. code-block:: python

    a = [10, 20, 30, 40, 50]

    val = a[2] + 100
    print(val)          # 130

Köşeli parantez içerisindeki indeks belirten ifade ``int`` türden olmak zorundadır. Örneğin:

.. code-block:: pycon

    >>> a[1.2 + 1]
    Traceback (most recent call last):
    File "<stdin>", line 1, in <module>
    TypeError: list indices must be integers or slices, not float

.. code-block:: python

    a = [10, 20, 30, 40, 50]

    i = 1

    val = a[i + 1]      # köşeli parantez içerisindeki ifade int türden geçerli
    print(val)

    i = 1.0
    val = a[i]          # exception! köşeli parantez içerisindeki ifade int türden olmak zorunda

    i = 1

    val = a[i + 2.]     # exception! köşeli parantez içerisindeki ifade int türden olmak zorunda

Bir listenin olmayan bir elemanına erişmeye çalışırsak ``IndexError`` isimli bir exception oluşur. Örneğin:

.. code-block:: pycon

    >>> a = [10, 20, 30, 40, 50]
    >>> a[5]
    Traceback (most recent call last):
    File "<stdin>", line 1, in <module>
    IndexError: list index out of range

.. code-block:: python

    a = [10, 20, 30, 40, 50]

    val = a[100]            # IndexError oluşur

Listelerin Adres Tutması
------------------------

Bir ``list`` nesnesi elemanların kendilerini değil adreslerini tutmaktadır. Örneğin:

.. code-block:: python

    a = [10, 'ali', 12.3]

Aslında burada bu listenin ilk elemanı (yani ``a[0]`` elemanı) içerisinde ``10`` değeri bulunan ``int`` türden
nesnenin adresini, sonraki elemanı (yani ``a[1]`` elemanı) içerisinde *ali* yazısı bulunan ``str`` türünden bir
nesnenin adresini, son elemanı ise (yani ``a[2]`` elemanı) içerisinde ``12.3`` değeri bulunan ``float`` türden
nesnenin adresini tutmaktadır. Yani listeleri biz nesnelerin adreslerinden oluşan bir dizi gibi düşünebiliriz.

.. code-block:: pycon

    >>> a = [10, 'ali', 12.3]
    >>> id(a[0])
    140710430112472
    >>> id(a[1])
    2525876807568
    >>> id(a[2])
    2525876929296

Listelerin Değiştirilebilir Olması
----------------------------------

Listeler *değiştirilebilir (mutable)* türlerdir. Bir türün değiştirilebilir olması demek o türden bir nesnenin
içeriğinde değişiklik yapılabilmesi demektir. Yani ``list`` türü değiştirilebilir olduğu için biz bir listenin
elemanlarını atama yoluyla değiştirebiliriz. Örneğin:

.. code-block:: python

    a = [10, 20, 30, 40, 50]
    print(a[0])                 # 10
    a[0] = 'ali'
    print(a[0])                 # ali
    print(a)                    # ['ali', 20, 30, 40, 50]

Listenin bir elemanına değer atadığımızda aslında o elemanın başka bir nesneyi göstermesini sağlamış oluruz.
Örneğin:

.. code-block:: python

    a = [10, 20, 30]

.. code-block:: text

    a ---------> list_nesnesi
                 a[0] -----------------> 10 (int nesne)
                 a[1] -----------------> 20 (int nesne)
                 a[2] -----------------> 30 (int nesne)

.. code-block:: python

    a[1] = 'ankara'

.. code-block:: text

    a ---------> list_nesnesi
                 a[0] -----------------> 10 (int nesne)
                 a[1] -----------------> 'ankara' (str nesnesi)
                 a[2] -----------------> 30 (int nesne)

Listelerin değiştirilebilir olması liste elemanlarının değiştirilebilir olması anlamına gelmektedir, bu elemanların
gösterdiği nesnelerin değiştirilebilir olduğu anlamına gelmemektedir.

.. code-block:: python

    a = [10, 20, 30, 40, 50]

    print(a)         # [10, 20, 30, 40, 50]

    a[2] = 'ali'

    print(a)         # [10, 20, 'ali', 40, 50]

Yukarıda da belirttiğimiz gibi listelerin değiştirilebilir olması demek liste elemanlarına başka adreslerin
atanabilmesi demektir. Örneğin:

.. code-block:: python

    a = [1, 2, 3]

Burada biz listenin 1'inci indisli elemanını değiştirelim:

.. code-block:: python

    a[1] = 100

Burada biz içerisinde ``2`` değeri olan ``int`` nesneyi değiştirmedik. Listenin 1'inci indisli elemanındaki adresi
değiştirdik. Yani artık listenin 1'inci indisli elemanı içerisinde ``100`` olan başka bir ``int`` nesneyi
göstermektedir. Örneğin:

.. code-block:: pycon

    >>> a = [1, 2, 3]
    >>> id(a[1])
    1667362351440
    >>> a[1] = 100
    >>> id(a[1])
    1667362543056

``len`` Fonksiyonu
------------------

Bir listedeki eleman sayısı built-in ``len`` isimli fonksiyonla elde edilebilir. ``len`` fonksiyonu bize listenin
eleman sayısını ``int`` bir değer olarak vermektedir. Örneğin:

.. code-block:: pycon

    >>> a = [10, 20, 30, 40, 50]
    >>> len(a)
    5
    >>> b = ['ali', 'veli', 'selami']
    >>> len(b)
    3

.. code-block:: python

    a = [10, 20, 30, 40, 50]

    n = len(a)
    print(n)            # 5

Boş Listeler ve ``list`` Fonksiyonu
-----------------------------------

Boş liste de söz konusu olabilir. Boş bir liste 0 eleman uzunluğundadır. Örneğin:

.. code-block:: pycon

    >>> a = []
    >>> len(a)
    0

.. code-block:: python

    a = []

    n = len(a)
    print(n)            # 0

Daha önceden de belirttiğimiz gibi ``T`` bir tür belirtmek üzere ``T(...)`` hem ``T`` türüne dönüştürme anlamına
gelir hem de ``T`` türünden nesne yaratma anlamına gelir. Zaten dönüştürme bir nesne yaratma yoluyla yapılmaktadır.
Biz tür dönüştürme işlemlerini anlatırken parantezlerin içinin boş bırakılabileceğini de belirtmiştik. Örneğin
``int()`` ifadesinden içinde ``0`` olan bir ``int`` nesne, ``float()`` ifadesinden içinde ``0`` olan bir ``float``
nesne elde ederiz. ``bool()`` ifadesi ise bize içerisinde ``False`` değeri olan bir nesne verir. İşte ``list()``
ifadesi de içi boş bir listeyi bize vermektedir. Yani aşağıdaki iki ifade eşdeğerdir:

.. code-block:: python

    a = list()
    a = []

Örneğin:

.. code-block:: pycon

    >>> a = int()
    >>> a
    0
    >>> b = float()
    >>> b
    0.0
    >>> c = bool()
    >>> c
    False
    >>> d = str()
    >>> d
    ''
    >>> e = complex()
    >>> e
    0j
    >>> f = list()
    >>> f
    []

.. code-block:: python

    a = list()

    n = len(a)
    print(n)            # 0

``list`` fonksiyonuna Dolaşılabilir Nesne Verilmesi
---------------------------------------------------

``list`` sınıfının tür fonksiyonu olan ``list`` fonksiyonuna biz dolaşılabilir bir nesne verebiliriz. Bu durumda bu
nesne dolaşılır. Dolaşım sonucunda elde edilen değerlerden liste oluşturulur. Örneğin ``str`` nesneleri dolaşılabilir
nesnelerdir. Yani ``str`` sınıfı dolaşılabilir bir sınıftır. Bir ``str`` nesnesi dolaşıldığında tek tek string'in
karakterleri elde edilmektedir. O halde biz ``list`` fonksiyonuna bir string nesnesi verirsek ``list`` fonksiyonu o
string'i dolaşıp o string'in karakterlerini elde edecek ve o karakterlerden liste oluşturacaktır. Örneğin:

.. code-block:: python

    s = 'ankara'
    a = list(s)

Burada ``s`` string'i dolaşıldığında sırasıyla ``'a'``, ``'n'``, ``'k'``, ``'a'``, ``'r'``, ``'a'`` ``str``
nesneleri elde edilmektedir. İşte bu nesnelerden liste oluşturulmuştur. Örneğin:

.. code-block:: pycon

    >>> s = 'ankara'
    >>> a = list(s)
    >>> a
    ['a', 'n', 'k', 'a', 'r', 'a']

``int`` türü, ``float`` türü, ``bool`` türü, ``complex`` türü, ``NoneType`` türü *dolaşılabilir (iterable)* türler
değildir. Bu nedenle biz ``list`` fonksiyonuna argüman olarak bu türden değerler veremeyiz. Eğer bunu yaparsak
exception (``TypeError``) oluşur. Örneğin:

.. code-block:: pycon

    >>> s = 'ankara'
    >>> a = list(s)
    >>> a
    ['a', 'n', 'k', 'a', 'r', 'a']
    >>> k = 123
    >>> a = list(k)
    Traceback (most recent call last):
    File "<stdin>", line 1, in <module>
    TypeError: 'int' object is not iterable

.. code-block:: python

    s = 'ankara'

    a = list(s)
    print(a)            # ['a', 'n', 'k', 'a', 'r', 'a']

``list`` sınıfının kendisi de dolaşılabilir bir sınıftır. Yani ``list`` nesneleri de dolaşılabilir nesnelerdir. Bir
``list`` nesnesi dolaşıldığında tek tek liste içerisindeki değerler elde edilmektedir. Örneğin:

.. code-block:: python

    a = [1, 2, 3, 4, 5]
    b = list(a)

Burada ``a`` listesi dolaşıldığında sırasıyla ``1``, ``2``, ``3``, ``4``, ``5`` değerleri elde edilecektir. İşte bu
değerlerden yeni bir ``list`` nesnesi oluşturulmuştur. Örneğin:

.. code-block:: pycon

    >>> a = [10, 20, 30, 40, 50]
    >>> b = list(a)
    >>> a
    [10, 20, 30, 40, 50]
    >>> b
    [10, 20, 30, 40, 50]
    >>> id(a)
    2525878408576
    >>> id(b)
    2525878486912

.. code-block:: python

    a = [1, 2, 3, 4, 5]
    b = list(a)

    print(a, id(a))
    print(b, id(b))

Bir liste nesnesi dolaşıldığında listenin elemanları elde edilir demiştik. Tabii burada kastettiğimiz şey listenin
elemanlarındaki adreslerdir. Örneğin:

.. code-block:: python

    a = [10, 20, 30]

Burada biz bu ``a`` listesini dolaştığımızda içerisinde ``10``, ``20``, ``30`` olan ``int`` nesnelerin adreslerini
elde ederiz. Default durumda *listenin elemanları elde edilir* demekle *bu elemanları gösteren adresler elde edilir*
demiş oluruz. Dolayısıyla ``list(a)`` işlemi sonucunda aslında ``a`` listesindeki elemanların adreslerinden bir ``b``
listesi oluşturulmuş olur. Örneğin:

.. code-block:: pycon

    >>> a = [10, 20, 30]
    >>> b = list(a)
    >>> id(a)
    2525878486784
    >>> id(b)
    2525878487104
    >>> id(a[0])
    140710430112472
    >>> id(b[0])
    140710430112472

String'lerin Saklanma Biçimi
----------------------------

Python'da string'ler liste gibi saklanmamaktadır. Örneğin:

.. code-block:: python

    s = 'ali'

Burada ``s``'in gösterdiği yerdeki ``str`` nesnesinin elemanları ``'a'``, ``'l'``, ``'i'`` string'lerini tutan bir
yapıda değildir. Buradaki string doğrudan *ali* yazısının kendisini tutmaktadır. Dolayısıyla string'in bir
karakterine eriştiğimizde Python o karakterden yeni bir ``str`` nesnesi yapıp onun adresini vermektedir.

İç İçe Listeler ve Matrisler
----------------------------

Bir listenin bir elemanı başka bir liste olabilir. Örneğin:

.. code-block:: python

    a = [10, [20, 30, 40], 50]

Burada bu listenin 1'inci indisli elemanı başka bir ``list`` nesnesini göstermektedir. Buradaki organizasyonu
şekilsel olarak şöyle temsil edebiliriz:

.. code-block:: text

    a ------------> list_nesnesi
                    ------------------> 10 (int)
                    ------------------> list_nesnesi
                                        -----------------> 20 (int)
                                        -----------------> 30 (int)
                                        -----------------> 40 (int)
                    ------------------> 50 (int)

Örneğin:

.. code-block:: pycon

    >>> a = [10, [20, 30, 40], 50]
    >>> a[0]
    10
    >>> a[1]
    [20, 30, 40]
    >>> a[2]
    50

Bir listenin içerisindeki listenin elemanlarına ikinci bir köşeli parantez ile erişebiliriz. Yani yukarıdaki örnekte
``a[1]``'in türü ``list`` biçimindedir. O halde örneğin ``a[1][2]`` gibi bir ifade ile biz ``40`` değerine erişiriz.
Tabii aslında listenin 1'inci indisli elemanı diğer listenin adresini tutmaktadır. Örneğin:

.. code-block:: pycon

    >>> a = [10, [20, 30, 40], 50]
    >>> id(a[0])
    140710430112472
    >>> id(a[1])
    2525878486784
    >>> id(a[2])
    140710430113752
    >>> id(a[1][0])
    140710430112792
    >>> id(a[1][1])
    140710430113112
    >>> id(a[1][2])
    140710430113432

``a[i][k]`` ifadesinde iki ``[]`` operatörü vardır. Bu operatörler soldan sağa önceliklidir.

Python'da matrisel bir veri yapısı listenin içerisinde liste ile oluşturulmaktadır. Bunun başkaca bir yolu yoktur.
Örneğin biz 3x3'lük bir matris oluşturmak isteyelim:

.. code-block:: python

    a = [[10, 20, 30], [40, 50, 60], [70, 80, 90]]

Tabii matrisel bir listenin elemanları aynı uzunlukta listelerden oluşmak zorunda değildir. Örneğin:

.. code-block:: python

    a = [[10, 20, 30, 40], [50, 60], [70, 80, 90]]

.. code-block:: python

    a = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]

    print(a)            # [[1, 2, 3], [4, 5, 6], [7, 8, 9]]

    val = a[2][1]
    print(val)          # 8

    val = a[1][2]
    print(val)          # 6

Negatif İndeksler
-----------------

Liste elemanlarına erişirken köşeli parantez içerisindeki indeks belirten değer negatif olabilir. Eğer köşeli
parantez içerisindeki indeks belirten ifade negatif ise bu özel bir anlam ifade etmektedir. Bu durumda efektif indeks
(yani gerçek indeks) bu negatif değerle listenin uzunluğu toplanarak elde edilir ve erişim bu efektif indekse
yapılır. Örneğin ``a[i]`` gibi bir erişimde ``i``'nin negatif bir değerde olduğunu varsayalım. Bu durumda ``a[i]`` ile
``a[i + len(a)]`` tamamen eşdeğerdir. Örneğin:

.. code-block:: python

    a = [10, 20, 30, 40, 50]

Burada ``a[-1]`` ile aslında ``a[-1 + len(a)]`` aynı anlamdadır. ``-1 + len(a)`` burada ``4`` değerini verir. O
zaman ``a[-1]`` ifadesi aslında listenin son elemanını belirtmektedir. O halde ``a[-2]`` ifadesi de listenin sondan
bir önceki elemanını belirtecektir. Yani negatif indeksler sondan başa doğru listeyi indekslemektedir. ``n``
elemanlı bir listenin son negatif indeksinin ``-n`` olduğuna ancak son pozitif indeksinin ``n - 1`` olduğuna dikkat
ediniz. Örneğin:

.. code-block:: pycon

    >>> a = [10, 20, 30, 40, 50]
    >>> a[-1]
    50
    >>> a[-2]
    40
    >>> a[-3]
    30
    >>> a[-4]
    20
    >>> a[-5]
    10

.. code-block:: python

    a = [10, 20, 30, 40, 50]

    print(a[-1])    # 50
    print(a[-2])    # 40
    print(a[-3])    # 30
    print(a[-4])    # 20
    print(a[-5])    # 10

Köşeli parantez içerisindeki negatif değer dizinin uzunluğundan büyük olursa bu durumda efektif indeks gerçekten
negatif olur. Yani bu durum dizide olmayan bir elemana erişmek anlamına gelir. Böylesi durumlarda exception
(``IndexError``) oluşmaktadır. Örneğin:

.. code-block:: python

    a = [10, 20, 30, 40, 50]

Burada köşeli parantez içerisine yazabileceğimiz en küçük negatif değer ``-5``'tir. Bundan daha küçük negatif
değerler exception oluşmasına (``IndexError``) yol açacaktır. Yani biz büyük negatif değerler vererek dizinin
başından daha önceki yerlere erişemeyiz. Örneğin:

.. code-block:: pycon

    >>> a = [10, 20, 30, 40, 50]
    >>> a[-5]
    10
    >>> a[-6]
    Traceback (most recent call last):
    File "<stdin>", line 1, in <module>
    IndexError: list index out of range
    >>> a[5]
    Traceback (most recent call last):
    File "<stdin>", line 1, in <module>
    IndexError: list index out of range

.. code-block:: python

    a = [10, 20, 30, 40, 50]

    print(a[-10])    # exception oluşur! efektif indeks (yani gerçek indeks) -5

Listenin elemanı liste olduğu durumda da negatif indeksler benzer biçimde kullanılabilir. Örneğin:

.. code-block:: pycon

    >>> a = [[10, 20, 30], [40, 50, 60], [70, 80, 90]]
    >>> a[-2][-2]
    50
    >>> a[-2][2]
    60
    >>> a[-1][-1]
    90

.. code-block:: python

    a = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]

    val = a[-2][1]      # 5

    print(val)

    val = a[-2][-1]     # 6
    print(val)

Listelerin negatif indekslenmesi onun son elemanlarına erişme işlemini kolaylaştırmaktadır. Yine bazı algoritmalarda
bu durum daha okunabilir ve kısa yazımlara olanak sağlamaktadır.

Dilimleme
---------

Bir liste içindeki bir grup elemanı bir liste olarak elde edebiliriz. Buna Python'da *dilimleme (slicing)*
denilmektedir. Dilimleme işlemi köşeli parantezlerle yapılmaktadır. Dilimleme sentaksının genel biçimi şöyledir:

.. code-block:: text

    a[start:stop]
    a[start:stop:step]

Görüldüğü gibi dilimlemede ``step`` kısmı hiç belirtilmeyebilir. Dilimleme ile *listenin start indeksli elemanı dahil
olacak biçimde ancak stop indeksli elemanı dahil olmayacak biçimde* listenin elemanlarından yeni bir liste
oluştururuz. ``start``, ``stop`` ve ``step`` ifadeleri ``int`` türden olmak zorundadır. Örneğin:

.. code-block:: pycon

    >>> a = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100]
    >>> b = a[2:7]
    >>> b
    [30, 40, 50, 60, 70]
    >>> b = a[3:5]
    >>> b
    [40, 50]

.. code-block:: python

    a = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100]

    b = a[2:7]
    print(b)            # [30, 40, 50, 60, 70]

Dilimleme işleminde ``start`` ya da ``stop`` değerleri liste uzunluğundan büyük olursa liste uzunluğuna
çekilmektedir. Yani bu durum bir exception oluşturmamaktadır. Örneğin:

.. code-block:: pycon

    >>> a = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100]
    >>> a[3:100]
    [40, 50, 60, 70, 80, 90, 100]
    >>> a[8:11]
    [90, 100]
    >>> a[8:10]
    [90, 100]

Dilimleme sırasında ``start`` ile ``stop`` aynı değerdeyse ya da ``start`` değeri ``stop`` değerinden büyükse boş
liste elde edilmektedir. Örneğin:

.. code-block:: pycon

    >>> a = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100]
    >>> a[7:8]
    [80]
    >>> a[7:7]
    []
    >>> a[7:3]
    []
    >>> a[70:3]
    []
    >>> a[70:3]
    []

.. code-block:: python

    a = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100]

    b = a[3:4]
    print(b)            # [40]

    b = a[3:3]
    print(b)            # []

    b = a[5:2]
    print(b)            # start stop ile aynı olursa ya da stop'tan büyük olursa boş liste elde edilir

    b = a[2:10]
    print(b)            # [30, 40, 50, 60, 70, 80, 90, 100]

    b = a[2:20]
    print(b)            # [30, 40, 50, 60, 70, 80, 90, 100]

Dilimlemede ``start`` ve ``stop`` ifadelerinde negatif indeksler kullanılabilir. Örneğin:

.. code-block:: pycon

    >>> a = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100]
    >>> a[-5:9]
    [60, 70, 80, 90]
    >>> a[-3:-1]
    [80, 90]
    >>> a[-1:10]
    [100]

.. code-block:: python

    a = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100]

    b = a[5:-2]
    print(b)            # [60, 70, 80]

    b = a[-5:-1]
    print(b)            # [60, 70, 80, 90]

Dilimlemede ``start`` ve ``stop`` değerleri negatif girildikten sonra efektif indeks hesaplandığında (yani bu değer
``len(a)`` ile toplandığında) eğer sonuç negatif çıkıyorsa 0 olarak işleme sokulmaktadır. Bu durumda bir exception
oluşmamaktadır. Örneğin biz ``start`` ya da ``stop`` için çok büyük negatif değerler kullanırsak aslında 0
kullanmış gibi oluruz:

.. code-block:: pycon

    >>> a = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100]
    >>> a[-100:3]
    [10, 20, 30]
    >>> a[-100:100]
    [10, 20, 30, 40, 50, 60, 70, 80, 90, 100]

.. code-block:: python

    a = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100]

    b = a[-20:3]        # efektif indeks -10 ama 0 olarak ele alınacak
    print(b)            # [10, 20, 30]

Dilimlemede ``start`` değeri belirtilmezse ``start`` değerinin 0 olarak girildiği kabul edilmektedir. Eğer ``stop``
değeri belirtilmezse ``stop`` değerinin de listenin uzunluğu biçiminde girildiği kabul edilmektedir. Örneğin
``a[:n]`` ifadesi ile ``a[0:n]`` ifadesi eşdeğerdir. ``a[n:]`` ifadesi ile de ``a[n:len(a)]`` ifadesi eşdeğerdir.
Başka bir deyişle dilimlemede ``start`` belirtilmezse bu durum *baştan itibaren*, ``stop`` belirtilmezse bu durum
*geri kalan hepsi* anlamına gelmektedir. Tabii ``start`` da ``stop`` da belirtilmeyebilir. Bu durumda listenin tüm
elemanlarından liste oluşturulur. Yani ``a[:]`` ifadesi ``a[0:len(a)]`` ile eşdeğerdir. Bir listeyi kopyalamak için
bu yöntemi kullanabiliriz. Örneğin:

.. code-block:: pycon

    >>> a = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100]
    >>> a[:5]
    [10, 20, 30, 40, 50]
    >>> a[5:]
    [60, 70, 80, 90, 100]
    >>> a[-3:]
    [80, 90, 100]
    >>> a[: -1]
    [10, 20, 30, 40, 50, 60, 70, 80, 90]
    >>> a[:]
    [10, 20, 30, 40, 50, 60, 70, 80, 90, 100]

.. code-block:: python

    a = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100]

    b = a[:7]       # eğer start belirtilmezse 0 belirtilmiş gibi işlem yapılır.
    print(b)        # [10, 20, 30, 40, 50, 60, 70]

    b = a[2:]       # stop değeri yazılmazsa listenin uzunluğu yazılmış gibi kabul edilir (yani geri kalan hepsi)
    print(b)        # [30, 40, 50, 60, 70, 80, 90, 100]

    b = a[:]        # start ve stop yazılmazsa listenin hepsi elde edilir
    print(b)        # [10, 20, 30, 40, 50, 60, 70, 80, 90, 100]

Dilimlemede step Değeri
~~~~~~~~~~~~~~~~~~~~~~~

Dilimlemede istenirse ikinci ``':'`` atomunun sağına ``step`` değeri yerleştirilebilmektedir. ``step`` değeri
atlama miktarını belirtmektedir. ``step`` hiç belirtilmezse sanki 1 olarak belirtilmiş gibi kabul edilir. Tabii elde
edilecek değerlere hiçbir zaman ``stop`` dahil olmaz. Örneğin:

.. code-block:: python

    a = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100]

Burada şöyle bir dilimleme yapmış olalım:

.. code-block:: python

    b = a[2:7:2]

Burada 2'inci indeksten itibaren (2'inci indeks dahil) 7'inci indekse kadar (7'inci indeks dahil değil) iki iki
atlanarak dilimleme yapılmaktadır:

.. code-block:: text

    10  20  30  40  50  60  70  80  90  100
    0    1   2   3   4   5   6   7   8   9

Burada 2, 4 ve 6 indekslerindeki değerler elde edilecektir. Örneğin:

.. code-block:: python

    b = a[2:8:3]

Burada 2, 5 indekslerindeki değerler elde edilecektir.

.. code-block:: pycon

    >>> a = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100]
    >>> b = a[2:7:2]
    >>> b
    [30, 50, 70]
    >>> b = a[2:8:3]
    >>> b
    [30, 60]

Dilimlemede ``step`` değerinin kullanılması seyrektir.

.. code-block:: python

    a = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100]

    b = a[2:9:2]
    print(b)            # [30, 50, 70, 90]

    b = a[:8:3]
    print(b)            # [10, 40, 70]

``step`` değeri negatif de olabilir. Ancak bu durumda ilerleme yönü ters olur. İlerleme ters olduğu için de ``start``
indeksinin, ``stop`` indeksinden daha büyük olması gerekir. Yine ``start`` indeksi dahil ``stop`` indeksi dahil
değildir. Örneğin:

.. code-block:: pycon

    >>> a = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100]
    >>> a[7:2:-1]
    [80, 70, 60, 50, 40]

Burada ``step`` değeri negatif olduğu için sağdan sola dilimleme yapılacaktır. Artık ``start`` indeks 7 (dahil)
``stop`` indeks 2 (dahil değil) biçimindedir. ``step`` negatif ise bu durumda ``start`` indeksinin boş bırakılması
*listenin uzunluğu - 1* anlamına, ``stop`` indeksinin boş bırakılması *efektif -1* anlamına (yani ilk eleman dahil
olacak biçimde hepsi anlamına) gelmektedir. Örneğin ``a[:2:-1]`` ifadesinde ilerleme yönü terstir. ``start``
indeksi belirtilmemiştir. Bu durumda sanki ``start`` yerine ``len(a) - 1`` yazılmış gibi işlem yapılır. Başka bir
deyişle ifadenin eşdeğeri ``a[len(a) - 1:2:-1]`` biçimindedir. Örneğin ``a[4::-1]`` ifadesinde ilerleme yönü yine
terstir. ``stop`` belirtilmemiştir. Bu durumda sanki efektif -1 gibi, başka bir deyişle ``stop`` indeks
``-len(a) - 1`` gibi ele alınmaktadır. İfadenin eşdeğeri ``a[4:-len(a)-1:-1]`` biçimindedir. Özetle ``step`` değeri
negatif ise ``start`` belirtilmediği durumda *son elemandan itibaren başa doğru*, ``stop`` belirtilmediği durumda
*ilk elemana kadar (o da dahil)* dilimleme anlamı oluşmaktadır. Örneğin:

.. code-block:: pycon

    >>> a = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100]
    >>> a[:2:-1]
    [100, 90, 80, 70, 60, 50, 40]
    >>> a[4::-1]
    [50, 40, 30, 20, 10]

.. code-block:: python

    a = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100]

    b = a[8:2:-1]       # 8 dahil 2 dahil değil ters yönde hareket
    print(b)            # [90, 80, 70, 60, 50, 40]

    b = a[:2:-1]
    print(b)            # [100, 90, 80, 70, 60, 50, 40]

    b = a[4::-1]        # 4'üncü indeksten başa kadar hepsi
    print(b)            # [50, 40, 30, 20, 10]

Python'da bir listeyi tersyüz etmek için ``a[::-1]`` kalıbı sıkça kullanılmaktadır. Örneğin:

.. code-block:: pycon

    >>> a = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100]
    >>> a[::-1]
    [100, 90, 80, 70, 60, 50, 40, 30, 20, 10]

.. code-block:: python

    a = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100]

    b = a[::-1]       # listeyi ters olarak elde ederiz
    print(b)          # [100, 90, 80, 70, 60, 50, 40, 30, 20, 10]

Dilimleme Yoluyla Liste Elemanlarının Güncellenmesi
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Dilimleme yoluyla liste elemanları güncellenebilir. Eğer ``step`` belirtilmezse bu işlemin genel sentaksı şöyledir:

.. code-block:: text

    a[start:stop] = <dolaşılabilir nesne>

Bu durumda önce dilimlenen elemanlar silinir, sonra onların yerine dolaşılabilir nesnedeki elemanlar ``start``
indeksten itibaren insert edilir. Burada silinen eleman sayısı ile dolaşılabilir nesnedeki eleman sayısının aynı
olması gerekmemektedir. (Ayrıca burada atama operatörü yerine Walrus operatörünü kullanamayız.) Örneğin:

.. code-block:: pycon

    >>> a = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100]
    >>> a[2:6] = [100, 200]
    >>> a
    [10, 20, 100, 200, 70, 80, 90, 100]

Burada önce ``a`` listesinin ``2:6`` elemanları silinip aşağıdaki durum elde edilmiştir:

.. code-block:: text

    [10, 20, 70, 80, 90, 100]

Sonra da 2'inci indeksten itibaren ``100`` ve ``200`` değerleri listeye insert edilmiştir. Böylece aşağıdaki gibi bir
durum oluşmuştur:

.. code-block:: text

    [10, 20, 100, 200, 70, 80, 90, 100]

.. code-block:: python

    a = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100]

    a[2:6] = [1, 2, 3, 4, 5, 6, 7]
    print(a)                    # [10, 20, 1, 2, 3, 4, 5, 6, 7, 70, 80, 90, 100]

Dilimleme ile Güncelleme, Sığ Kopyalama ve Liste Metotları
==========================================================

Dilimleme Yoluyla Atama
-----------------------

String'lerin de dolaşılabilir nesneler olduğunu anımsayınız. Örneğin:

.. code-block:: pycon

    >>> a = [10, 20, 30, 40, 50, 60, 70, 80, 90]
    >>> a[2:6] = 'ankara'
    >>> a
    [10, 20, 'a', 'n', 'k', 'a', 'r', 'a', 70, 80, 90]

.. code-block:: python

    a = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100]

    a[2:6] = 'ankara'
    print(a)        # [10, 20, 'a', 'n', 'k', 'a', 'r', 'a', 70, 80, 90, 100]

Dolaşılabilir nesnede hiç eleman yoksa bu durum bir silme anlamına gelecektir. Örneğin:

.. code-block:: pycon

    >>> a = [10, 20, 30, 40, 50, 60, 70, 80, 90]
    >>> a[2:6] = []
    >>> a
    [10, 20, 70, 80, 90]

.. code-block:: python

    a = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100]

    a[2:6] = []
    print(a)        # [10, 20, 70, 80, 90, 100]

Dilimleme yoluyla liste elemanları güncellenirken eğer ``step`` değeri belirtilirse bu durumda atanan dolaşılabilir
nesnenin eleman sayısı dilimleme yoluyla silinecek eleman sayısı ile aynı olmak zorundadır. (Python standard
kütüphane dokümanlarında ``step`` değerinin 1 olması durumunda da atanan dolaşılabilir nesnenin eleman sayısının
dilimlemeden elde edilen eleman sayısı ile aynı olması gerektiği dolaylı olarak belirtilmektedir. Ancak CPython
gerçekleştirimi ``step`` değeri 1 olarak girildiğinde sanki ``step`` değeri hiç belirtilmemiş gibi işlem
yapmaktadır.) Örneğin:

.. code-block:: pycon

    >>> a = [10, 20, 30, 40, 50, 60, 70, 80, 90]
    >>> a[2:8:2] = [1, 2, 3]
    >>> a = [10, 20, 30, 40, 50, 60, 70, 80, 90]
    >>> a[2:8:2] = [1, 2, 3, 4, 5]
    Traceback (most recent call last):
    File "<stdin>", line 1, in <module>
    ValueError: attempt to assign sequence of size 5 to extended slice of size 3

.. code-block:: python

    a = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100]

    # exception oluşur! dilimlemeden 2 eleman elde edildi, ancak dolaşılabilir nesnede 3 eleman var
    a[2:6:2] = [1, 2, 3]

    print(a)

Dilimleme yoluyla atama yapılırken dilimleme sonucunda hiçbir eleman seçilmiyorsa bu durum ``start`` indeks'ten
itibaren insert işlemi anlamına gelmektedir. Örneğin:

.. code-block:: pycon

    >>> a = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100]
    >>> a[3:3] = 'ali'
    >>> a
    [10, 20, 30, 'a', 'l', 'i', 40, 50, 60, 70, 80, 90, 100]

Listenin belli bir elemanına atama yapmak ile dilimleme yoluyla atama yapmak arasındaki farklılığa dikkat ediniz:

.. code-block:: pycon

    >>> a = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100]
    >>> a[0] = [1, 2, 3, 4, 5]
    >>> a
    [[1, 2, 3, 4, 5], 20, 30, 40, 50, 60, 70, 80, 90, 100]
    >>> a = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100]
    >>> a[0:1] = [1, 2, 3, 4, 5]
    >>> a
    [1, 2, 3, 4, 5, 20, 30, 40, 50, 60, 70, 80, 90, 100]

Biz dilimleme yapmadan bir dolaşılabilir nesneyi belli bir indekse atadığımızda listenin o indeksine dolaşılabilir
nesnenin kendisi atanmaktadır. Halbuki dilimleme yoluyla atama yapıldığında dolaşılabilir nesnenin elemanları
dilimlenen elemanların yerlerine insert edilmektedir.

Dilimleme yoluyla güncelleme yapılırken ``step`` değeri negatif ise yine dolaşılabilir nesnedeki eleman sayısı
dilimlenen eleman sayısı kadar olmak zorundadır. Ancak bu durumda elemanlar ters yönde insert edilecektir. Örneğin:

.. code-block:: pycon

    >>> a = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100]
    >>> a[7:2:-1] = [100, 200, 300, 400, 500]
    >>> a
    [10, 20, 30, 500, 400, 300, 200, 100, 90, 100]
    >>> a = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100]
    >>> a[7:2:-2] = [100, 200, 300]
    >>> a
    [10, 20, 30, 300, 50, 200, 70, 100, 90, 100]

Dilimlemenin Sığ Kopyalama Olması
---------------------------------

Listeyi dilimlediğimizde biz yeni bir ``list`` nesnesi oluşturmuş oluruz. Ancak bu yeni oluşturulan ``list`` nesnesi
aslında dilimlenen ``list`` nesnesindeki dilimlenen elemanların adreslerinden oluşmaktadır. Yani dilimleme işlemi
*sığ kopyalama (shallow copy)* biçiminde yapılmaktadır. Sığ kopyalama yeni oluşturulan listenin elemanlarının
dilimlenen listenin dilimlenen elemanlarıyla aynı nesneleri göstermesi anlamına gelmektedir. Yani sığ kopyalama
sırasında dilimlenen listedeki adresler yeni oluşturulan listeye kopyalanmaktadır. Böylece dilimlenen listenin
ilgili elemanlarıyla yeni oluşturulan listenin elemanları aynı nesneleri gösterir hale gelmektedir. Örneğin:

.. code-block:: pycon

    >>> a = [10, 20, 30, 40, 50]
    >>> b = a[2:4]

Burada ``b`` listesi 2 elemanlıdır. ``b`` listesinin 0'ınci indeksli elemanı aslında ``a`` listesinin 2'inci
indeksli elemanı ile aynı nesneyi, ``b`` listesinin 1'inci indeksli elemanı da ``a`` listesinin 3'üncü indeksli
elemanı ile aynı nesneyi gösterecektir. Bu durumu aşağıdaki gibi ispatlayabiliriz:

.. code-block:: pycon

    >>> a = [10, 20, 30, 40, 50]
    >>> b = a[2:4]
    >>> id(a)
    1620015142592
    >>> id(b)
    1620015144768
    >>> id(a[2])
    1619975761104
    >>> id(b[0])
    1619975761104
    >>> id(a[3])
    1619975761424
    >>> id(b[1])
    1619975761424

Burada ``a[2]`` elemanının gösterdiği nesne ile ``b[0]`` elemanının gösterdiği nesnenin, ``a[3]`` elemanının
gösterdiği nesne ile de ``b[1]`` elemanının gösterdiği nesnenin aynı nesneler olduğuna dikkat ediniz.

Eğer dilimleme işleminde asıl listenin elemanlarının gösterdiği yerdeki nesnelerin de kopyasından çıkarılıyor olsaydı
bu durumda *derin kopyalama (deep copy)* söz konusu olurdu. Ancak Python dilimlemesi sığ kopyalama yoluyla
yapılmaktadır.

Listeler değiştirilebilir (mutable) nesneler olduğuna göre listenin elemanı bir liste ise dilimlemede yeni
oluşturulan listeye bu eleman olan listenin adresi kopyalanacaktır. Bu durumda bu eleman olan listede yapılacak
değişiklik her iki listede de görünür olacaktır. Aşağıdaki örneğe dikkat ediniz:

.. code-block:: pycon

    >>> a = [10, [20, 30, 40], 50]
    >>> b = a[0:2]
    >>> b[1][0] = 100
    >>> a
    [10, [100, 30, 40], 50]
    >>> b
    [10, [100, 30, 40]]
    >>> a[1][1] = 200
    >>> a
    [10, [100, 200, 40], 50]
    >>> b
    [10, [100, 200, 40]]

Bu örnekte ``id(a[1])`` ile ``id(b[1])``'in aynı olduğuna dikkat ediniz:

.. code-block:: pycon

    >>> b = a[0:2]
    >>> id(a[1])
    2644868980608
    >>> id(b[1])
    2644868980608
    >>> a[1] is b[1]
    True

Metotlar
--------

Anımsanacağı gibi bir sınıf içerisindeki fonksiyonlara Python'da *metot (method)* denilmekteydi. Bir metodun aynı
sınıf türünden bir değişkenle ``.`` operatörü kullanılarak çağrılması gerektiğini anımsayınız. Örneğin:

.. code-block:: python

    a.foo()

Burada ``a`` hangi sınıf türündense ``foo`` da o sınıfın bir metodudur. Metotlar belli bir nesne üzerinde işlem yapan
fonksiyonlardır. Dolayısıyla ``a.foo()`` ifadesinde ``foo`` metodu ``a`` nesnesi üzerinde (``a`` değişkeninin
gösterdiği nesne üzerinde) işlem yapmaktadır. Örneğin:

.. code-block:: python

    x = [1, 2, 3, 4, 5]

Burada ``x`` ``list`` sınıfı türünden bir değişkendir. ``foo`` ``list`` sınıfının bir metodu olsun:

.. code-block:: python

    x.foo(...)

Burada ``foo`` bu ``x`` nesnesi üzerinde onun elemanları ile ilgili bir işlem yapacaktır. Eğer fonksiyonlar bir sınıf
içerisinde değilse belli bir nesne üzerinde işlem yapmak yerine genel işlemleri yapmak üzere yazılmış olurlar.

append Metodu
~~~~~~~~~~~~~

``list`` sınıfının ``append`` isimli metodu çağrıldığı nesnenin sonuna yeni bir eleman ekler. Örneğin:

.. code-block:: python

    a = [1, 2, 3, 4, 5]             # [1, 2, 3, 4, 5]

    print(a)
    a.append('ankara')              # [1, 2, 3, 4, 5, 'ankara']
    print(a)

Örneğin:

.. code-block:: pycon

    >>> a = ['ali', 'veli', 'selami']
    >>> a.append(100)
    >>> a.append(200)
    >>> a
    ['ali', 'veli', 'selami', 100, 200]

.. code-block:: python

    a = [10, 20, 30]
    print(a)                # [10, 20, 30]

    a.append(100)
    print(a)                # [10, 20, 30, 100]

    a.append('ali')
    print(a)                # [10, 20, 30, 100, 'ali']

    a.append(12.4)
    print(a)                # [10, 20, 30, 100, 'ali', 12.4]

``append`` her zaman tek bir nesnenin eklenmesine yol açmaktadır. Yani ``append`` ile biz listeye liste eklemek
istesek listenin içerisindekiler eklenmeyecektir. Listenin kendisi tek bir eleman olarak eklenecektir. Örneğin:

.. code-block:: pycon

    >>> a.append([100, 200, 300])
    >>> a
    [10, 20, 30, 40, 50, [100, 200, 300]]

.. code-block:: python

    a = [10, 20, 30]
    print(a)                # [10, 20, 30]

    a.append([100, 200, 300])
    print(a)                # [10, 20, 30, [100, 200, 300]]

extend Metodu
~~~~~~~~~~~~~

Bir listenin sonuna birden fazla eleman eklemek için ``extend`` metodu kullanılmaktadır. ``extend`` metodu bizden
dolaşılabilir bir nesne alır. O nesneyi dolaşarak elde ettiği tüm nesneleri listeye ekler. Listelerin ve string'lerin
dolaşılabilir nesneler olduğunu anımsayınız. Eğer ``extend`` metoduna dolaşılabilir olmayan bir argüman girersek
exception (``TypeError``) oluşacaktır. ``extend`` metodu tek bir argüman almaktadır. Örneğin:

.. code-block:: pycon

    >>> a = [10, 20, 30, 40, 50]
    >>> a.extend([100, 200, 300])
    >>> a
    [10, 20, 30, 40, 50, 100, 200, 300]

.. code-block:: python

    a = [10, 20, 30]
    print(a)            # [10, 20, 30]

    a.extend([1, 2, 3, 4, 5])
    print(a)            # [10, 20, 30, 1, 2, 3, 4, 5]

``str`` sınıfı dolaşılabilir bir sınıf olduğuna göre bir string'in karakterlerini ``extend`` metodu ile listeye
ekleyebiliriz. Örneğin:

.. code-block:: pycon

    >>> a = [10, 20, 30, 40, 50]
    >>> a.extend('ankara')
    >>> a
    [10, 20, 30, 40, 50, 'a', 'n', 'k', 'a', 'r', 'a']

.. code-block:: python

    a = [10, 20, 30]
    print(a)            # [10, 20, 30]

    a.extend('ankara')
    print(a)            # [10, 20, 30, 'a', 'n', 'k', 'a', 'r', 'a']

Aşağıdaki örneğe dikkat ediniz:

.. code-block:: pycon

    >>> a = [10, 20, 30, 40, 50]
    >>> a.extend([[100, 200, 300], [400, 500, 600]])
    >>> a
    [10, 20, 30, 40, 50, [100, 200, 300], [400, 500, 600]]

Burada ``extend`` metoduna listelerden oluşan bir liste argüman olarak verilmiştir. Böyle bir durumda tabii ana nesne
dolaşılmaktadır. Örneğimizde bu nesne dolaşıldığında iki ayrı liste elde edilmektedir. Bu iki ayrı liste asıl listeye
eklenmiştir.

index Metodu
~~~~~~~~~~~~

``list`` sınıfının ``index`` isimli metodu parametresiyle aldığı nesneyi listede arar. Eğer bulursa ilk bulduğu
yerin indeks numarasıyla geri döner. Eğer bulamazsa exception (``ValueError``) oluşmaktadır. (Dolayısıyla bu metot
genellikle zaten var olduğunu bildiğimiz bir elemanın yerini aramak için kullanılmaktadır.) Bu metot bize ``int``
türünden index belirten bir değer vermektedir. Örneğin:

.. code-block:: pycon

    >>> a = [10, 2, 7, 8, 19, 41]
    >>> result = a.index(19)
    >>> result
    4
    >>> result = a.index(30)
    Traceback (most recent call last):
    File "<stdin>", line 1, in <module>
    ValueError: 30 is not in list

İleride ayrı bir konuda ele alınacak olsa da şimdiden bir noktayı belirtmek istiyoruz: Python'da farklı sınıflar
türünden (``int``, ``float`` ve ``bool`` haricinde) değişkenler ``==`` ve ``!=`` operatörleriyle karşılaştırıldığında
``==`` işlemi her zaman ``False``, ``!=`` işlemi her zaman ``True`` vermektedir. Örneğin:

.. code-block:: pycon

    >>> 'ali' == 19
    False

Dolayısıyla ``index`` metoduyla arama yapılırken liste içerisinde farklı türlerden nesneler varsa bunlar asla
aradığımız değere eşit olamayacağı için geçilmektedir. ``index`` metodunun her eleman için ``==`` karşılaştırması
yaptığını düşünebilirsiniz. Örneğin:

.. code-block:: pycon

    >>> a = [10, 5, 'ali', 43, 21]
    >>> result = a.index(43)
    >>> result
    3
    >>> result = a.index('ali')
    >>> result
    2

Eğer değer liste içerisinde birden fazla yerde varsa ``index`` metodu değerin listede ilk bulunduğu indeksi
vermektedir. Örneğin:

.. code-block:: pycon

    >>> a = [1, 4, 7, 8, 4, 7]
    >>> result = a.index(4)
    >>> result
    1

``index`` metodu aslında iki argümanla ya da üç argümanla da çağrılabilir. Eğer metodu biz iki argümanla
çağırıyorsak birinci argüman aranacak değeri, ikinci argüman ise aramanın başlatılacağı indeksi belirtir. Örneğin:

.. code-block:: pycon

    >>> a = [10, 4, 5, 8, 9, 4, 8]
    >>> result = a.index(4, 2)
    >>> result
    5

Burada ``4`` değeri aranmıştır. Ancak arama baştan itibaren değil 2'inci indeksten itibaren başlatılmıştır. Eğer
``index`` metodu üç argümanla çağrılırsa üçüncü argüman aramanın bitirileceği indeksi belirtir. Ancak bu indeks
aramaya dahil değildir. Örneğin:

.. code-block:: pycon

    >>> a = [10, 4, 5, 8, 9, 4, 8]
    >>> result = a.index(4, 2, 5)
    Traceback (most recent call last):
    File "<stdin>", line 1, in <module>
    ValueError: 4 is not in list

Burada ``4`` değeri aranmak istenmiştir. Ancak arama 2'inci indeksten başlatılıp 5'inci indekse kadar devam
ettirilmiştir. Fakat 5'inci indeks aramaya dahil olmadığı için exception oluşmuştur. Tabii aramanın başlatılacağı ve
bitirileceği indeks negatif indeks olarak da belirtilebilir. Örneğin:

.. code-block:: pycon

    >>> a = [10, 4, 5, 8, 9, 4, 8]
    >>> result = a.index(8, -6, -1)
    >>> result
    3
    >>> result = a.index(8, -6, 6)
    >>> result
    3

.. code-block:: python

    a = [1, 3, 5, 'ali', 'veli', 7, 'veli']

    result = a.index('veli')
    print(result)               # 4

count Metodu
~~~~~~~~~~~~

``list`` sınıfının ``count`` isimli metodu bizden bir değer alır. Liste içerisinde o değerden kaç tane olduğunu bize
verir. Örneğin:

.. code-block:: pycon

    >>> a = [1, 3, 7, 4, 3, 8, 3, 4, 3]
    >>> result = a.count(3)
    >>> result
    4
    >>> result = a.count(10)
    >>> result
    0
    >>> result = a.count('ali')
    >>> result
    0

.. code-block:: python

    a = [3, 5, 7, 7, 4, 7, 9, 7]

    result = a.count(7)
    print(result)           # 4

    result = a.count(5)
    print(result)           # 1

    result = a.count(70)
    print(result)           # 0

pop Metodu
~~~~~~~~~~

Bir listeden tek bir elemanı silmek için ``pop`` isimli metot kullanılabilir. Bu metot argümansız kullanılırsa son
eleman silinir. Argümanlı olarak kullanılırsa belirtilen indeksteki eleman silinir. Yani metot argümanlı ya da
argümansız kullanılabilmektedir. Metot argümanlı kullanılacaksa argüman index belirtmelidir. ``pop`` silinen
elemanın kendisini de bize geri dönüş değeri olarak vermektedir. ``pop`` metoduna verilen index sınır dışındaysa ya
da liste boşsa exception (``IndexError``) oluşur. ``pop`` metodu negatif indeksleri kabul etmektedir. Bu durumda
negatif indeks değerleri yine ``list`` uzunluğu ile toplanıp efektif indeks elde edilmektedir. Yani örneğin
``a.pop(-2)`` işlemi son elemandan bir önceki elemanı siler. Örneğin:

.. code-block:: pycon

    >>> a = [10, 20, 30, 40, 50]
    >>> result = a.pop()
    >>> result
    50
    >>> a
    [10, 20, 30, 40]
    >>> result = a.pop(2)
    >>> result
    30
    >>> a
    [10, 20, 40]
    >>> result = a.pop(-2)
    >>> result
    20
    >>> a
    [10, 40]
    >>> a.pop(10)
    Traceback (most recent call last):
    File "<stdin>", line 1, in <module>
    IndexError: pop index out of range

.. code-block:: python

    a = [10, 20, 30, 40, 50]
    print(a)                    # [10, 20, 30, 40, 50]

    a.pop()

    print(a)                    # [10, 20, 30, 40]

    a = [10, 20, 30, 40, 50]
    a.pop(2)

    print(a)                    # [10, 20, 40, 50]

remove Metodu
~~~~~~~~~~~~~

``list`` sınıfının ``remove`` metodu da silme yapar. Ancak silinecek eleman ``pop`` metodunda olduğu gibi indeks
numarasıyla değil bizzat değeriyle belirtilmektedir. ``remove`` metodu parametresiyle belirtilen değeri liste
içerisinde arar. Eğer onu bulursa yalnızca ilk bulduğunu siler, eğer bulamazsa exception (``ValueError``) oluşur.
``remove`` metodu bize herhangi bir geri dönüş değeri vermez. Örneğin:

.. code-block:: pycon

    >>> a = [3, 7, 9, 'ali', 3]
    >>> a.remove('ali')
    >>> a
    [3, 7, 9, 3]
    >>> a.remove(3)
    >>> a
    [7, 9, 3]
    >>> a.remove('veli')
    Traceback (most recent call last):
    File "<stdin>", line 1, in <module>
    ValueError: list.remove(x): x not in list

.. code-block:: python

    a = [10, 20, 30, 40, 50, 40]
    print(a)                    # [10, 20, 30, 40, 50, 40]

    a.remove(40)
    print(a)                    # [10, 20, 30, 50, 40]

clear Metodu
~~~~~~~~~~~~

``clear`` isimli metot listenin tüm elemanlarını siler. Yani liste 0 elemanlı boş bir liste haline gelir. ``clear``
metodunun parametresi yoktur.

.. code-block:: python

    a = [10, 20, 30, 40, 50]
    print(a)                    # [10, 20, 30, 40, 50]

    a.clear()
    print(a)                    # []

reverse Metodu
~~~~~~~~~~~~~~

``list`` sınıfının ``reverse`` metodu listeyi ters yüz eder. Bu metot bize bir geri dönüş değeri vermez. Ters yüz
etme işlemi nesnenin üzerinde (*in place* biçimde) yapılmaktadır. ``a`` bir liste belirtmek üzere ``a[::-1]`` ifadesi
de listeyi ters yüz eder. Ancak bu işlem ters yüz edilmiş yeni bir liste vermektedir. Bu işlem sonucunda ``a``
listesinde bir değişiklik olmamaktadır. Bir işlemin *yerinde (in place)* yapılması metodun çağrıldığı nesne üzerinde
işlemin uygulanması anlamına gelmektedir. Örneğin:

.. code-block:: pycon

    >>> a = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100]
    >>> a.reverse()
    >>> a
    [100, 90, 80, 70, 60, 50, 40, 30, 20, 10]

.. code-block:: python

    a = [10, 20, 30, 40, 50]
    print(a)                    # [10, 20, 30, 40, 50]

    b = a[::-1]
    print(a)                    # [10, 20, 30, 40, 50]
    print(b)                    # [50, 40, 30, 20, 10]

    a.reverse()
    print(a)                    # [50, 40, 30, 20, 10]

Yukarıda da belirttiğimiz gibi bir veri yapısının (``list``, ``dict`` vs.) bir metodu işlemi veri yapısının üzerinde
yapıyorsa buna *in place* işlem denilmektedir. Tabii her metot işlemini *in place* yapmayabilir. Metot işlem
yapılmış yeni bir veri yapısını bize verebilir. Bu *in place* bir işlem değildir. Örneğin ``a.reverse()`` ile biz
*in place* bir işlem yapmış olduk. Ancak ``a[::-1]`` işlemi *in place* bir işlem değildir.

sort Metodu
~~~~~~~~~~~

``list`` sınıfının ``sort`` isimli metodu liste elemanlarını *in place* biçimde sıraya dizmektedir. Default durum
küçükten büyüğe sıraya dizmedir. ``sort`` metodu bize bir değer vermez. Bizzat elemanları nesne üzerinde sıraya dizer
(*in place* işlem). ``sort`` metodu *stable* sort yapmaktadır. Stable sort aynı elemanların sort edilmiş listede
orijinal listedeki sırasına göre yan yana sıraya dizilmesi anlamına gelmektedir. Örneğin:

.. code-block:: pycon

    >>> a = [4, 17, 2, 21, 8, -4]
    >>> a.sort()
    >>> a
    [-4, 2, 4, 8, 17, 21]

.. code-block:: python

    a = [3, 6, 2, 8, 16, -4, 9, 22]

    a.sort()
    print(a)            # [-4, 2, 3, 6, 8, 9, 16, 22]

``sort`` metodu sıraya dizme işleminde listenin elemanları arasında ``<`` karşılaştırması yapmaktadır. Eğer listenin
herhangi iki elemanı arasında ``<`` karşılaştırması yapılamazsa bu durumda exception (``TypeError``) oluşur. Örneğin
listenin bir elemanı ``str`` bir elemanı ``int`` türden olsun. Bu iki eleman ``<`` operatörüyle karşılaştırılamaz. Bu
durumda ``sort`` işlemi exception'a yol açacaktır. Tabii string'ler kendi aralarında ``<`` operatörüyle
karşılaştırılabilmektedir:

.. code-block:: pycon

    >>> a = ['veli', 'ali', 'sacit', 'ayşe', 'talat']
    >>> a.sort()
    >>> a
    ['ali', 'ayşe', 'sacit', 'talat', 'veli']

.. code-block:: python

    a = [3, 6, 'ali', 8, 16.2, -4, True, 'veli']

    a.sort()            # exception oluşur!

``sort`` metodu default durumda listeyi küçükten büyüğe (ascending) sıraya dizmektedir. Listeyi büyükten küçüğe
(descending) sıraya dizmek için ``reverse=True`` isimli parametresinin kullanılması gerekir. (Yani ``a.sort()`` ile
``a.sort(reverse=False)`` aynı anlamdadır.)

.. code-block:: python

    a = ['izmir', 'adana', 'samsun', 'kayseri', 'sivas']
    print(a)                    # ['izmir', 'adana', 'samsun', 'kayseri', 'sivas']

    a.sort(reverse=True)        # büyükten küçüğe
    print(a)                    # ['sivas', 'samsun', 'kayseri', 'izmir', 'adana']

    a.sort()
    print(a)                    # ['adana', 'izmir', 'kayseri', 'samsun', 'sivas']

reversed, sorted, in, del ve Liste Toplama
==========================================

reversed Fonksiyonu
-------------------

``list`` sınıfının ``reverse`` metodunun yanı sıra ayrıca ``reversed`` isimli bir built-in fonksiyon (metot değil) da
vardır. Bu ``reversed`` fonksiyonu bizden dolaşılabilir bir nesne alır. Onun ters yüz edilmiş halini bize dolaşım
nesnesi (iterator) biçiminde verir. ``reversed`` fonksiyonu *in place* bir işlem yapmaz. ``reversed`` fonksiyonu bize
bir liste değil bir dolaşım nesnesi vermektedir. Yani biz ters yüz edilmiş değerleri o dolaşım nesnesini dolaşarak
elde edebiliriz. Dolaşım nesnelerinin bir kez dolaşıldığında bittiğini, ancak dolaşım nesnelerinin dolaşılabilir
nesneler gibi de kullanılabildiğini anımsayınız.

``list`` fonksiyonu dolaşılabilir nesneyi alarak ondan bir liste oluşturabildiğine göre biz ``reversed``
fonksiyonundan elde ettiğimiz dolaşım nesnesini ``list`` fonksiyonuna verirsek yine ters yüz edilmiş yeni bir liste
elde edebiliriz:

.. code-block:: pycon

    >>> a = [1, 2, 3, 4, 5]
    >>> result = reversed(a)
    >>> type(result)
    <class 'list_reverseiterator'>
    >>> b = list(result)
    >>> b
    [5, 4, 3, 2, 1]
    >>> a
    [1, 2, 3, 4, 5]

``reversed`` fonksiyonu argüman olarak yalnızca liste almaz. Aslında dolaşılabilir herhangi bir nesneyi argüman
alabilmektedir. Örneğin:

.. code-block:: pycon

    >>> s = 'ankara'
    >>> result = reversed(s)
    >>> type(result)
    <class 'reversed'>
    >>> b = list(result)
    >>> b
    ['a', 'r', 'a', 'k', 'n', 'a']

.. code-block:: python

    a = ['izmir', 'adana', 'samsun', 'kayseri', 'sivas']
    print(a)                    # ['izmir', 'adana', 'samsun', 'kayseri', 'sivas']

    b = reversed(a)
    c = list(b)

    print(c)                    # ['sivas', 'kayseri', 'samsun', 'adana', 'izmir']
    print(a)                    # ['izmir', 'adana', 'samsun', 'kayseri', 'sivas']

Aslında biz ``reversed`` fonksiyonunu her *dolaşılabilir* nesneyle kullanamayız. ``reversed`` fonksiyonu
*tersten dolaşılabilir (reverse iterable)* nesneler ile kullanılabilmektedir. Bu bağlamda listeler, string'ler aynı
zamanda tersten dolaşılabilir biçimdedir. Bu nedenle biz ``reversed`` fonksiyonunu listeler ve string'lerle
kullanabilmekteyiz.

.. code-block:: python

    s = list(reversed('ankara'))
    print(s)            # ['a', 'r', 'a', 'k', 'n', 'a']

sorted Fonksiyonu
-----------------

``sort`` işlemi için ``sorted`` isimli global built-in bir fonksiyon da bulunmaktadır. Bu fonksiyon bize her zaman
sort edilmiş yeni bir liste vermektedir. Fonksiyon dolaşılabilir herhangi bir nesneyi parametre olarak
alabilmektedir. Örneğin:

.. code-block:: pycon

    >>> a = [5, 4, 3, 2, 1]
    >>> b = sorted(a)
    >>> a
    [5, 4, 3, 2, 1]
    >>> b
    [1, 2, 3, 4, 5]
    >>> a = sorted('ankara')
    >>> a
    ['a', 'a', 'a', 'k', 'n', 'r']

.. code-block:: python

    a = [3, 6, 1, 34, 51, 23, 10]
    print(a)            # [3, 6, 1, 34, 51, 23, 10]

    b = sorted(a)
    print(b)            # [1, 3, 6, 10, 23, 34, 51]

    a = 'ankara'
    b = sorted(a)
    print(b)            # ['a', 'a', 'a', 'k', 'n', 'r']

in Operatörü
------------

Python'da pek çok veri yapısı ile kullanılabilen ``in`` isimli iki operandlı araek özel amaçlı bir operatör
bulunmaktadır. ``in`` operatörünün sol tarafındaki operand olup olmadığı kontrol edilecek değeri belirtir. Sağ
tarafındaki operand ise arama yapılacak nesneyi belirtir. Bu operatör eğer sol tarafındaki operand ile belirtilen
değer sağ tarafındaki operand ile belirtilen veri yapısında var ise ``True``, yok ise ``False`` üretmektedir. Yani
``in`` operatörü ``bool`` bir değer üretmektedir. Örneğin:

.. code-block:: pycon

    >>> a = [10, 4, 7, 'ali', 5]
    >>> 5 in a
    True
    >>> 8 in a
    False
    >>> s = 'istanbul'
    >>> 'i' in s
    True
    >>> 'k' in s
    False

String'lerde ``in`` operatörü yazının ardışıl kısımlarını aramak için de kullanılabilmektedir. Örneğin:

.. code-block:: pycon

    >>> s = 'bugün hava çok sıcak'
    >>> 'sıcak' in s
    True

.. code-block:: python

    a = [3, 6, 1, 34, 51, 23, 10]

    result = 34 in a            # 34 değeri a içinde var mı?
    print(result)               # True

    result = 'ali' in a         # 'ali' değeri a içinde var mı?
    print(result)               # False

Biz *bir liste içerisinde başka bir liste var mı* sorusu için de ``in`` operatörünü kullanabiliriz. ``in``
operatörü ``==`` karşılaştırması yapmaktadır. İki listenin bu biçimde karşılaştırılması ileride ele alınacaktır.
Örneğin:

.. code-block:: pycon

    >>> a = [1, 2, [3, 4], 5, 6]
    >>> [3, 4] in a
    True
    >>> [4, 3] in a
    False

Burada ``[4, 3] in a`` ifadesinin ``False`` değer ürettiğine dikkat ediniz. Çünkü ``[4, 3]`` listesi ``[3, 4]``
listesine eşit değildir.

.. code-block:: python

    a = [3, 6, 1, [34, 51], 23, 10]

    result = 34 in a
    print(result)           # False

    result = [34, 51] in a
    print(result)           # True

    result = [51, 34] in a
    print(result)           # False

not in Operatörü
----------------

``not in`` operatörü ise bir elemanın bir listede olmadığını sorgulamak için kullanılmaktadır. Yani ``in``
operatörünün tersini yapmaktadır. Örneğin:

.. code-block:: pycon

    >>> a = [1, 2, 3, 4, 5]
    >>> 5 in a
    True
    >>> 5 not in a
    False

Tabii aslında ``in`` operatörü ``bool`` bir değer ürettiğine göre biz ``not in`` operatörü yerine mantıksal ``not``
operatörünü de kullanabiliriz. Örneğin:

.. code-block:: python

    not 5 in a

ile aşağıdaki ifade eşdeğerdir:

.. code-block:: python

    5 not in a

``not in`` operatörünün ``not`` ve ``in`` operatörü değil ikisi birlikte başka bir operatör olduğuna dikkat ediniz.
Bu tür durumlarda ``not in`` operatörü daha iyi bir okunabilirlik sunmaktadır. ``in`` ve ``not in`` operatörleri
öncelik tablosunda ``not`` operatörünün yukarısında bulunmaktadır:

.. list-table::
   :header-rows: 1
   :widths: 40 30

   * - Operatör
     - Grup
   * - ``()``
     - soldan sağa
   * - ``**``
     - sağdan sola
   * - ``+  -``
     - sağdan sola
   * - ``*  /  //  %``
     - soldan sağa
   * - ``+  -``
     - soldan sağa
   * - ``<  >  <=  >= == !=``
     - soldan sağa
   * - ``in  not in``
     - soldan sağa
   * - ``not``
     - sağdan sola
   * - ``and``
     - soldan sağa
   * - ``or``
     - soldan sağa
   * - ``=  := , +=, -=, *=, ...``
     - sağdan sola

Bu durumda örneğin:

.. code-block:: python

    result = not 5 in a

ifadesinde işlem sıraları şöyle olacaktır:

.. code-block:: text

    İ1: 5 in a
    İ2: not İ1
    İ3: result = İ2

.. code-block:: python

    a = [10, 20, 30, 40, 50]

    result = 30 not in a
    print(result)           # False

    result = 15 not in a
    print(result)           # True

del Deyimi
----------

Veri yapılarından eleman silmek için genel amaçlı ``del`` isiminde bir deyim de kullanılmaktadır. ``del`` deyimi
yalnızca listelerde değil *değiştirilebilir (mutable)* başka nesnelerde de kullanılabilmektedir. ``del`` deyimi
listelerle kullanılırken listenin belli bir elemanı köşeli parantezler ile seçilir. Örneğin ``del a[3]`` gibi.
Örneğin:

.. code-block:: pycon

    >>> a = [10, 20, 30, 40, 50]
    >>> del a[2]
    >>> a
    [10, 20, 40, 50]

Bu örnekte biz aynı işlemi ``pop`` metoduyla da yapabilirdik. Yine biz ``del`` deyimi ile listenin olmayan bir
elemanını silmek istersek ``del`` deyimi exception (``IndexError``) oluşturur. Örneğin:

.. code-block:: pycon

    >>> a = [10, 20, 30, 40, 50]
    >>> del a[30]
    Traceback (most recent call last):
    File "<stdin>", line 1, in <module>
    IndexError: list assignment index out of range

``del`` deyiminde eleman erişim sentaksının kullanıldığına dikkat ediniz. Bu durumda örneğin listenin son elemandan
bir önceki elemanını şöyle silebiliriz:

.. code-block:: pycon

    >>> a = [10, 20, 30, 40, 50]
    >>> del a[-2]
    >>> a
    [10, 20, 30, 50]

.. code-block:: python

    a = ['ali', 3, 'veli', 45, 73, 'ali', 21, 16, 7]
    print(a)            # ['ali', 3, 'veli', 45, 73, 'ali', 21, 16, 7]

    del a[0]
    print(a)            # [3, 'veli', 45, 73, 'ali', 21, 16, 7]

``del`` deyimi ile listelerde silme yapılırken silinecek elemanlar dilimleme ile de belirtilebilmektedir. Bu durumda
önce dilimlenen elemanlar belirlenir sonra hepsi tek hamlede silinir. Örneğin:

.. code-block:: pycon

    >>> a = [10, 20, 30, 40, 50, 60, 70]
    >>> del a[1:6:2]
    >>> a
    [10, 30, 50, 70]

    >>> a = ['ali', 3, 'veli', 45, 73, 'ali', 21, 16, 7]
    >>> del a[:-2]
    >>> a
    [16, 7]

.. code-block:: python

    a = ['ali', 3, 'veli', 45, 73, 'ali', 21, 16, 7]
    print(a)            # ['ali', 3, 'veli', 45, 73, 'ali', 21, 16, 7]

    del a[::2]
    print(a)            # [3, 45, 'ali', 16]

``del`` deyimi ile ``','`` atomuyla ayrılmış birden fazla silme işlemi yapılabilir. Bu durumda silme ayrı ayrı
soldan sağa biçimde yapılmaktadır. Örneğin:

.. code-block:: pycon

    >>> a = [10, 20, 30, 40, 50, 60, 70]
    >>> del a[2], a[3]
    >>> a
    [10, 20, 40, 60, 70]

Burada önce 2'inci indeksli eleman silinmiştir. Bu durumda 3'üncü indeksli eleman artık başlangıçtaki 4'üncü
indeksli eleman durumuna gelmiştir. Halbuki dilimleme yoluyla eleman silerken önce elemanlar belirlenmekte sonra
hepsi tek hamlede silinmektedir. Tabii bu tür silmeler biraz karıştırıcı olduğu için tercih edilmemektedir. Ancak
aşağıdaki gibi bir silme işlemi kafa karıştırıcı değildir:

.. code-block:: python

    del a[3], a[-1]

Burada 3'üncü indeksli eleman silinse de silinmese de ``a[-1]`` listenin son elemanı durumundadır.

.. code-block:: python

    a = ['ali', 3, 'veli', 45, 73, 'ali', 21, 16, 7]
    b = [4, 8, 2]
    print(a)            # ['ali', 3, 'veli', 45, 73, 'ali', 21, 16, 7]


    del a[3], b[0]
    print(a)            # ['ali', 3, 'veli', 73, 'ali', 21, 16, 7]
    print(b)            # [8, 2]

Aynı liste üzerinde silme yapılırken ilk silmeden sonra elemanların indeks numaralarının değişeceğine dikkat ediniz.
Yani:

.. code-block:: python

    del a[i], a[k]

işlemi aşağıdaki ile eşdeğerdir:

.. code-block:: python

    del a[i]
    del a[k]

.. code-block:: python

    a = ['ali', 3, 'veli', 45, 73, 'ali', 21, 16, 7]

    print(a)                # ['ali', 3, 'veli', 45, 73, 'ali', 21, 16, 7]
    del a[0], a[1]
    print(a)                # [3, 45, 73, 'ali', 21, 16, 7]

Listelerin Toplanması
---------------------

Python'da iki liste nesnesi ``+`` operatörü ile toplanabilir. Ancak çıkartılamaz, çarpılamaz ve bölünemez. İki liste
toplandığında bu işlemden yeni bir liste elde edilmektedir. Bu yeni listenin elemanları ``+`` operatörünün solundaki
liste elemanlarına sağındaki liste elemanlarının eklenmesiyle oluşturulmuş bir liste olur. ``a + b`` işleminde önce
``len(a) + len(b)`` kadar uzunlukta yeni bir liste yaratılır. Bu listeye önce ``a`` listesindeki adresler, sonra
``b`` listesindeki adresler eklenir. Böylece ``c`` listesi aslında ``a`` listesindeki adreslerden ve ``b``
listesindeki adreslerden oluşuyor durumda olur. Bu da bir çeşit sığ kopyalama anlamına gelmektedir.

Aşağıdaki örnekte aslında ``id(b[2])`` ile ``id(c[5])`` aynı değerleri vermektedir. Çünkü bunlar aslında aynı nesneyi
gösterirler.

.. code-block:: python

    a = [10, 'ali', 20]
    b = [30, 'veli', 40]

    c = a + b
    print(c)            # [10, 'ali', 20, 30, 'veli', 40]

    print(id(b[2]))
    print(id(c[5]))     # b[2] ile c[5] aynı nesneyi gösteriyorlar

İki ``list`` nesnesi toplanırken oluşturulan liste toplanan iki ``list`` nesnesinin tuttukları adreslerden
oluştuğuna göre ``list`` nesnesinin bir elemanı *değiştirilebilir (mutable)* bir nesne ise orada yapılan değişiklik
dolaylı biçimde toplama işlemiyle elde edilen nesnede de gözükecektir. Aşağıdaki örneği izleyiniz:

.. code-block:: pycon

    >>> a = [1, 2, [3, 4]]
    >>> b = [10, 20]
    >>> c = a + b
    >>> c
    [1, 2, [3, 4], 10, 20]
    >>> a[2][0] = 100
    >>> c
    [1, 2, [100, 4], 10, 20]

Aşağıda da benzer bir örnek verilmiştir. Burada ``b`` listesinin 1'inci indisli elemanı başka bir listenin adresini
tutmaktadır. Toplama sonucunda ``c`` listesinin 4'üncü indisli elemanı da aynı listeyi gösteriyor durumda olur.
Listeler değiştirilebilir (mutable) olduğuna göre biz hem ``b`` hem de ``c`` tarafından gösterilen bu listeyi her iki
liste yoluyla değiştirebiliriz. Örneğin:

.. code-block:: python

    a = [10, 20, 30]
    b = [40, [50, 60], 70]

    c = a + b
    print(c)            # [10, 20, 30, 40, [50, 60], 70]

    c[4][0] = 100
    print(b)            # [40, [100, 60], 70]

İki listeyi toplarken yeni oluşturulan liste her zaman iki listenin uzunlukları toplamı kadar uzunluğa sahip olur.

.. code-block:: python

    a = [[10, 20, 30]]
    b = [[40, 50, 60]]

    c = a + b

    print(c)        # [[10, 20, 30], [40, 50, 60]]

İki listenin toplanması durumunda listelerden biri ya da her ikisi boş liste olsa bile yine de toplama işlemi
sonucunda yeni bir liste yaratılmaktadır. Tabii genel olarak bir programda *gözlemlenebilir bir yan etki (observable
side effects)* oluşmadıktan sonra derleyiciler ve yorumlayıcılar kodu daha hızlı çalışacak biçimde ya da daha az yer
kaplayacak biçimde yeniden düzenleyebilirler. Yani aşağıdaki örnekte aslında yorumlayıcı bu toplama işlemini hiç
yapmayabilir. Çünkü yorumlayıcının bu toplama işlemini yapıp yapmadığı program içerisinde anlaşılamamaktadır. Başka
bir deyişle yorumlayıcı bu toplama işlemini yapsa da yapmasa da biz bunun yapılıp yapılmadığını gözlemleyemeyiz:

.. code-block:: python

    c = [10, 20, 30] + []

    print(c)

Benzer biçimde aşağıdaki örnekte de yorumlayıcı önce iki listeyi oluşturup sonra onları toplamak yerine doğrudan
toplama ilişkin listeyi oluşturabilir. Yorumlayıcı bunu yaptığında bizim kodumuz bundan hiçbir biçimde
etkilenmeyecektir:

.. code-block:: python

    a = [1, 2, 3] + [4, 5]

Burada belki de yorumlayıcı doğrudan ``[1, 2, 3, 4, 5]`` elemanlarına sahip bir liste oluşturup bu listenin adresini
``a``'ya atamıştır. Yani yorumlayıcı bu kodun adeta aşağıdaki gibi yazılmış olduğunu varsayabilir:

.. code-block:: python

    a = [1, 2, 3, 4, 5]

Listelerde += Operatörü
-----------------------

Anımsanacağı gibi ``a += b`` işlemi ``a = a + b`` işlemiyle aynı anlamına gelmektedir. Ancak listelerde bu eşdeğerlik
söz konusu değildir. ``a`` ve ``b`` birer liste olmak üzere ``a += b`` aslında *b listesinin elemanlarının mevcut a
listesinin sonuna eklenmesi* anlamına gelmektedir. Dolayısıyla ``a += b`` aslında listelerde adeta ``a.extend(b)``
gibi bir etki yaratmaktadır. Halbuki ``a = a + b`` işleminde gerçekten ``a + b`` işlemi sonucunda yeni bir liste
yaratılır ve bu yeni listenin adresi ``a``'ya atanır. Örneğin:

.. code-block:: pycon

    >>> a = [1, 2, 3]
    >>> b = [4, 5]
    >>> id(a)
    1570379741824
    >>> a = a + b
    >>> a
    [1, 2, 3, 4, 5]
    >>> id(a)
    1570379772992
    >>> a = [1, 2, 3]
    >>> b = [3, 4]
    >>> id(a)
    1570379782464
    >>> a += b
    >>> a
    [1, 2, 3, 3, 4]
    >>> id(a)
    1570379782464

Burada listeler için ``a = a + b`` işlemi ile ``a += b`` işleminin aynı olmadığını görmekteyiz.

.. code-block:: python

    a = [10, 20, 30]
    b = [40, 50]

    print(id(a))
    a = a + b
    print(a)
    print(id(a))        # a'nın id'si değişiyor, çünkü a artık yeni bir listeyi gösteriyor

    a = [10, 20, 30]
    print(id(a))

    a += b
    print(a)
    print(id(a))        # a'nın id'si değişmiyor. Çünkü ekleme a'ya yapılıyor

Python dokümanlarına göre (Python Standard Library Reference) ``a`` ``list`` türünden olmak üzere ``a.extend(b)`` ile
``a += b`` tamamen eşdeğerdir. ``extend`` metodunda metodun parametresinin herhangi bir dolaşılabilir nesne
olabileceğini belirtmiştik. Aynı durum ``a += b`` operatöründe de geçerlidir. Bu işlemde ``a`` ``list`` türündense
``b`` aslında dolaşılabilir herhangi bir nesne belirtebilir. Örneğin:

.. code-block:: pycon

    >>> a = [1, 2, 3]
    >>> a.extend('ali')
    >>> a
    [1, 2, 3, 'a', 'l', 'i']
    >>> a = [1, 2, 3]
    >>> a += 'ali'
    >>> a
    [1, 2, 3, 'a', 'l', 'i']

Liste Yineleme ve Demetler
==========================

Listelerde Yineleme
-------------------

Bir liste ``int`` bir değerle çarpılabilir. (İki liste çarpılamaz, bölünemez ve çıkartılamaz. Ayrıca bir liste
``int`` değerle toplanamaz ve ``int`` değere bölünemez.) Daha önceden de belirttiğimiz gibi bu işleme Python'da
*yineleme (repetition)* denilmektedir. ``a`` bir liste, ``n`` de ``int`` bir değer belirtmek üzere ``a * n`` ya da
``n * a`` tamamen *n defa a'yı kendisiyle toplamaya* eşdeğerdir. Örneğin ``a * 3`` tamamen ``a + a + a`` anlamına
gelmektedir. Yani ``a`` içerisindeki değerler üç kere yinelenmektedir. Listeler toplanırken oluşturulan yeni listeye
operand olarak kullanılan listelerdeki adreslerin kopyalandığını anımsayınız. Örneğin:

.. code-block:: pycon

    >>> a = [1, 2, 3]
    >>> b = a * 2
    >>> a
    [1, 2, 3]
    >>> b
    [1, 2, 3, 1, 2, 3]
    >>> id(a[0])
    1570340235568
    >>> id(b[0])
    1570340235568
    >>> id(b[3])
    1570340235568
    >>> b = a + a
    >>> b
    [1, 2, 3, 1, 2, 3]

.. code-block:: python

    a = [10, 20, 30]

    b = a * 3       # eşdeğeri a + a + a
    print(b)        # [10, 20, 30, 10, 20, 30, 10, 20, 30]

    b = 3 * a
    print(b)        # [10, 20, 30, 10, 20, 30, 10, 20, 30]

    b = [0] * 10
    print(b)        # [0, 0, 0, 0, 0, 0, 0, 0, 0, 0]

``a * 3`` gibi bir ifade ``a + a + a`` anlamına geldiğine göre aslında burada yeni yaratılacak listenin elemanları
tekrarlı bir biçimde ``a`` listesinin elemanlarındaki adresleri tutacaktır. Yani yineleme işlemi aslında yinelenen
listenin (örneğimizde ``a``) adreslerinin yinelenmesiyle oluşturulmaktadır. Sonuçta bir *sığ kopyalama
(shallow copy)* durumu oluşur. Yani yineleme liste elemanlarının gösterdiği nesnelerin kopyasını oluşturmamaktadır.
Örneğin:

.. code-block:: python

    a = [10, 20]
    b = a * 3

gibi bir işlemde ``b`` listesinin elemanları üç kere ``a`` listesinin elemanlarındaki adreslerden oluşmaktadır.
Örneğin:

.. code-block:: pycon

    >>> a = [10, 20]
    >>> b = a * 3
    >>> id(a[0])
    1672940513872
    >>> id(a[1])
    1672940514192
    >>> id(b[0])
    1672940513872
    >>> id(b[1])
    1672940514192
    >>> id(b[2])
    1672940513872
    >>> id(b[3])
    1672940514192
    >>> id(b[4])
    1672940513872
    >>> id(b[5])
    1672940514192

Yineleme işlemi bazı durumlarda çok pratik olanaklar sağlamaktadır. Örneğin biz her elemanı 0 olan 100 elemanlık bir
listeyi kolay bir biçimde yineleme ile oluşturabiliriz:

.. code-block:: pycon

    >>> a = [0] * 100
    >>> a
    [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
    0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
    0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]

Burada ``a`` 100 elemanlı bir listedir ve bu listenin her elemanında 0 vardır. Tabii aslında ``a`` listesinin her
elemanı içerisinde 0 olan aynı ``int`` nesnenin adresini tutuyor durumdadır:

.. code-block:: pycon

    >>> id(a[0])
    1570340235536
    >>> id(a[1])
    1570340235536
    >>> id(a[99])
    1570340235536

Bu durum bir sorun oluşturmaz. Nasıl olsa ``int`` *değiştirilemez (immutable)* bir türdür. Biz listenin bir elemanına
değer atadığımızda diğer elemanların değeri değişmeyecektir. Örneğin:

.. code-block:: pycon

    >>> a[0] = 100
    >>> id(a[0])
    1570340427216
    >>> id(a[1])
    1570340235536
    >>> id(a[2])
    1570340235536

Yineleme işleminde çarpılan değer 0 ya da negatif bir değerse yineleme işleminden boş bir liste elde edilmektedir.
Örneğin:

.. code-block:: pycon

    >>> a = [1, 2, 3]
    >>> a * 0
    []
    >>> a * -3
    []

Köşeli Parantezle Yaratılan Listeler ve Aynı Listeyi Gösteren Elemanlar
-----------------------------------------------------------------------

Biz Python'da ne zaman bir köşeli parantez kullanarak liste oluştursak her zaman yeni bir liste yaratılmaktadır.
Örneğin:

.. code-block:: pycon

    >>> a = [1, 2, 3]
    >>> b = [1, 2, 3]
    >>> c = [1, 2, 3]
    >>> id(a)
    2557020292160
    >>> id(b)
    2557021639808
    >>> id(c)
    2557021642432

``list`` sınıfı değiştirilebilir olduğu için yorumlayıcının tek bir ``list`` nesnesi yaratması biçiminde bir
optimizasyon yapılmamaktadır. Halbuki değiştirilemez türlerde yorumlayıcılar böylesi optimizasyonları
yapabilmektedir. Örneğin:

.. code-block:: pycon

    >>> a = 10
    >>> b = 10
    >>> c = 10
    >>> id(a)
    140713427794648
    >>> id(b)
    140713427794648
    >>> id(c)
    140713427794648

Burada yorumlayıcı ``int`` türü değiştirilemez olduğu için ``10`` değerini tutan ``int`` nesneyi gereksiz bir biçimde
tekrar tekrar yaratmamıştır. Ancak değiştirilebilir türler için böyle bir optimizasyon yapılamamaktadır. Örneğin:

.. code-block:: python

    a = [[1, 2], [1, 2], [1, 2]]

Burada ``a`` listesinin elemanları farklı listeleri göstermektedir:

.. code-block:: pycon

    >>> a = [[1, 2], [1, 2], [1, 2]]
    >>> id(a[0])
    1570379740736
    >>> id(a[1])
    1570379741760
    >>> id(a[2])
    1570379739776

Ancak aşağıdaki gibi bir listenin her elemanının aynı listeyi göstermesini de sağlayabiliriz:

.. code-block:: python

    a = [1, 2]
    b = [a, a, a]

Burada ``b`` listesinin her elemanı ``a``'yı göstermektedir:

.. code-block:: pycon

    >>> a = [1, 2]
    >>> b = [a, a, a]
    >>> id(b[0])
    1570379735488
    >>> id(b[1])
    1570379735488
    >>> id(b[2])
    1570379735488

Bu örnekte ``b``'nin elemanları oluşturulurken köşeli parantez kullanılmadığına dikkat ediniz. Çünkü her köşeli
parantez yeni bir ``list`` nesnesinin yaratılmasına yol açmaktadır. Aşağıdaki örneği inceleyiniz:

.. code-block:: pycon

    >>> a = [1, 2]
    >>> b = [a, a, a]
    >>> a
    [1, 2]
    >>> b
    [[1, 2], [1, 2], [1, 2]]
    >>> a[0] = 100
    >>> b
    [[100, 2], [100, 2], [100, 2]]

Burada ``b`` listesinin her elemanında ``a`` listesinin adresi vardır. Biz de ``a`` listesinin ilk elemanını
değiştirdiğimizde sanki ``b`` listesinin elemanları değişmiş gibi olmaktadır.

Aşağıdaki gibi boş bir listemiz olsun:

.. code-block:: python

    a = []

Şimdi biz aşağıdaki gibi bir liste oluşturalım:

.. code-block:: python

    b = [a, a, a]

Burada ``b``'nin ilk üç elemanına aslında ``a`` listesinin adresi yerleştirilmiştir. Dolayısıyla aslında ``b``
listesinin elemanlarının hepsi aynı ``a`` listesini göstermektedir. Şimdi aşağıdaki gibi bir işlem uygulayalım:

.. code-block:: python

    b[0].append(100)

biz aslında bu ``100`` değerini ``a`` listesine eklemiş olduk o zaman ``b``'yi yazdırdığımızda şöyle bir görüntü ile
karşılaşırız:

.. code-block:: text

    [[100], [100], [100]]

Yani biz bir listenin elemanına bir değer yerleştirdiğimizde aslında o değeri liste elemanına yerleştirmeyiz. O
elemanın belirttiği nesnenin adresini liste elemanına yerleştirmiş oluruz.

.. code-block:: pycon

    >>> a = []
    >>> id(a)
    1672976339968
    >>> b = [a, a, a]
    >>> id(b[0])
    1672976339968
    >>> id(b[1])
    1672976339968
    >>> id(b[2])
    1672976339968
    >>> b[0].append(100)
    >>> a
    [100]
    >>> b
    [[100], [100], [100]]
    >>> a.append(200)
    >>> b
    [[100, 200], [100, 200], [100, 200]]

Aşağıdaki örneğe dikkat ediniz:

.. code-block:: python

    b = [[], [], []]

Her köşeli parantez yeni bir ``list`` nesnesinin yaratılmasına yol açtığına göre burada ``b`` listesinin elemanları
aslında farklı listelerin adreslerini tutuyor durumdadır. Örneğin:

.. code-block:: pycon

    >>> id(b[0])
    2557021639808
    >>> id(b[1])
    2557021642432
    >>> id(b[2])
    2557020292160

Bu durumda biz ``b[0].append(100)`` gibi bir işlem yaptığımızda bu ``100`` değeri yalnızca ``b`` listesinin ilk
elemanında görünecektir:

.. code-block:: pycon

    >>> b[0].append(100)
    >>> b
    [[100], [], []]

Aşağıdaki koda dikkat ediniz:

.. code-block:: python

    a = [[], [], []]

Burada her köşeli parantez yeni bir listenin yaratılmasına yol açacağı için ``a``'nın elemanları farklı boş
listeleri gösterecektir. Ancak örneğin:

.. code-block:: python

    a = [[]] * 3

Burada yinelemeden dolayı oluşturulan ``a`` listesinin elemanları aynı boş listeyi gösterecektir. Bunu
ispatlayalım:

.. code-block:: pycon

    >>> a = [[], [], []]
    >>> id(a[0])
    1570379711424
    >>> id(a[1])
    1570379736832
    >>> id(a[2])
    1570379738880
    >>> a = [[]] * 3
    >>> id(a[0])
    1570379700800
    >>> id(a[1])
    1570379700800
    >>> id(a[2])
    1570379700800

.. code-block:: python

    a = [[]]
    b = a * 3
    print(b)

    b[0].append(100)
    print(b)            # [[100], [100], [100]]

    b[1].append(200)
    print(b)            # [[100, 200], [100, 200], [100, 200]]

Matris Oluşturma
----------------

Şimdi içerisinde 0 olan 10x10'luk bir matrisi pratik bir yolla oluşturmak isteyelim. Aşağıdaki gibi bir yöntem
istediğimizi tam olarak gerçekleştirmeyecektir:

.. code-block:: pycon

    >>> a = [[0, 0, 0, 0, 0, 0, 0, 0, 0, 0]] * 10
    >>> a
    [[0, 0, 0, 0, 0, 0, 0, 0, 0, 0], [0, 0, 0, 0, 0, 0, 0, 0, 0, 0], [0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
    [0, 0, 0, 0, 0, 0, 0, 0, 0, 0], [0, 0, 0, 0, 0, 0, 0, 0, 0, 0], [0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
    [0, 0, 0, 0, 0, 0, 0, 0, 0, 0], [0, 0, 0, 0, 0, 0, 0, 0, 0, 0], [0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
    [0, 0, 0, 0, 0, 0, 0, 0, 0, 0]]

Her ne kadar burada istediğimiz şeyi yapmışız gibi bir durum oluşmuşsa da aslında burada ``a`` listesinin içerisinde
aynı listenin adresi vardır. Bu durumda bu listelerin birinin üzerinde yapılan değişiklik diğerlerinin hepsinde
görülecektir. Örneğin:

.. code-block:: pycon

    >>> a[0][0] = 100
    >>> a
    [[100, 0, 0, 0, 0, 0, 0, 0, 0, 0], [100, 0, 0, 0, 0, 0, 0, 0, 0, 0], [100, 0, 0, 0, 0, 0, 0, 0, 0, 0],
    [100, 0, 0, 0, 0, 0, 0, 0, 0, 0], [100, 0, 0, 0, 0, 0, 0, 0, 0, 0], [100, 0, 0, 0, 0, 0, 0, 0, 0, 0],
    [100, 0, 0, 0, 0, 0, 0, 0, 0, 0], [100, 0, 0, 0, 0, 0, 0, 0, 0, 0], [100, 0, 0, 0, 0, 0, 0, 0, 0, 0],
    [100, 0, 0, 0, 0, 0, 0, 0, 0, 0]]

Peki ``a`` listesinin her elemanında farklı bir listenin olmasını sağlamanın pratik bir yolu var mıdır? İşte bu
işlem ancak bir döngü kullanarak ya da *liste içlemi (list comprehension)* kullanarak yapılabilir. Örneğin:

.. code-block:: pycon

    >>> a = []
    >>> for _ in range(10):
    ...     a.append([0, 0, 0, 0, 0, 0, 0, 0, 0, 0])
    ...
    >>> a
    [[0, 0, 0, 0, 0, 0, 0, 0, 0, 0], [0, 0, 0, 0, 0, 0, 0, 0, 0, 0], [0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
    [0, 0, 0, 0, 0, 0, 0, 0, 0, 0], [0, 0, 0, 0, 0, 0, 0, 0, 0, 0], [0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
    [0, 0, 0, 0, 0, 0, 0, 0, 0, 0], [0, 0, 0, 0, 0, 0, 0, 0, 0, 0], [0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
    [0, 0, 0, 0, 0, 0, 0, 0, 0, 0]]
    >>> a[0][0] = 100
    >>> a
    [[100, 0, 0, 0, 0, 0, 0, 0, 0, 0], [0, 0, 0, 0, 0, 0, 0, 0, 0, 0], [0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
    [0, 0, 0, 0, 0, 0, 0, 0, 0, 0], [0, 0, 0, 0, 0, 0, 0, 0, 0, 0], [0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
    [0, 0, 0, 0, 0, 0, 0, 0, 0, 0], [0, 0, 0, 0, 0, 0, 0, 0, 0, 0], [0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
    [0, 0, 0, 0, 0, 0, 0, 0, 0, 0]]

Örneğin:

.. code-block:: pycon

    >>> a = [[0, 0, 0, 0, 0, 0, 0, 0, 0, 0] for _ in range(10)]
    >>> a
    [[0, 0, 0, 0, 0, 0, 0, 0, 0, 0], [0, 0, 0, 0, 0, 0, 0, 0, 0, 0], [0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
    [0, 0, 0, 0, 0, 0, 0, 0, 0, 0], [0, 0, 0, 0, 0, 0, 0, 0, 0, 0], [0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
    [0, 0, 0, 0, 0, 0, 0, 0, 0, 0], [0, 0, 0, 0, 0, 0, 0, 0, 0, 0], [0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
    [0, 0, 0, 0, 0, 0, 0, 0, 0, 0]]
    >>> a[0][0] = 100
    >>> a
    [[100, 0, 0, 0, 0, 0, 0, 0, 0, 0], [0, 0, 0, 0, 0, 0, 0, 0, 0, 0], [0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
    [0, 0, 0, 0, 0, 0, 0, 0, 0, 0], [0, 0, 0, 0, 0, 0, 0, 0, 0, 0], [0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
    [0, 0, 0, 0, 0, 0, 0, 0, 0, 0], [0, 0, 0, 0, 0, 0, 0, 0, 0, 0], [0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
    [0, 0, 0, 0, 0, 0, 0, 0, 0, 0]]

Yineleme Operatörünün Öncelik ve Birleşme Özelliği
--------------------------------------------------

``*`` operatörü soldan sağa öncelikli olduğuna göre ``a`` bir liste olmak üzere aşağıdaki ifade de geçerlidir:

.. code-block:: python

    b = a * 2 * 3

Burada önce ``a * 2`` işlemi yapılacak buradan bir liste elde edilecek sonra elde edilen bu liste 3 ile
çarpılacaktır. Yani sonuçta ``a``'nın elemanlarından 6 kez oluşturulmuş olacaktır. Örneğin:

.. code-block:: pycon

    >>> a = [1, 2, 3]
    >>> b = a * 2 * 3
    >>> b
    [1, 2, 3, 1, 2, 3, 1, 2, 3, 1, 2, 3, 1, 2, 3, 1, 2, 3]

Dolayısıyla Python'da çarpmanın değişme özelliği ve birleşme özelliği muhafaza edilmiştir. Örneğin bu işlem
aşağıdakiyle eşdeğerdir:

.. code-block:: pycon

    >>> 3 * 2 * a
    [1, 2, 3, 1, 2, 3, 1, 2, 3, 1, 2, 3, 1, 2, 3, 1, 2, 3]

Listelerde Birleşik Atama İşlemi
--------------------------------

Listelerde ``a = a * n`` ile ``a *= n`` işlemi de aynı anlama gelmemektedir. ``a = a * n`` işleminde ``a * n`` ile
yeni bir liste yaratılır, ``a`` artık bu yeni listeyi gösterir. Halbuki ``a *= n`` işleminde ``(n - 1)`` tane ``a``,
``a``'nın sonuna eklenmektedir. Örneğin:

.. code-block:: pycon

    >>> a = [1, 2, 3]
    >>> id(a)
    1570379775488
    >>> a = a * 2
    >>> a
    [1, 2, 3, 1, 2, 3]
    >>> id(a)
    1570379885120
    >>> a = [1, 2, 3]
    >>> id(a)
    1570379931200
    >>> a *= 2
    >>> id(a)
    1570379931200
    >>> a
    [1, 2, 3, 1, 2, 3]

.. code-block:: python

    a = [10, 20, 30]

    print(a, id(a))
    a = a * 3
    print(a, id(a))     # a'nın adresi değişiyor, a artık a * 3 ile yaratılan listeyi gösteriyor

    a = [10, 20, 30]

    print(a, id(a))
    a *= 3
    print(a, id(a))     # a'nın adresi değişmiyor, ekleme a'nın sonuna yapılıyor

Demetler
--------

Demetler (tuples) listelere benzeyen önemli diğer bir veri yapısıdır. Bir demet tipik olarak normal parantezler
kullanılarak yaratılır. Örneğin:

.. code-block:: python

    t = (10, 20, 30)

Burada ``t`` nesnesi ``tuple`` isimli built-in sınıf türündendir. Python'da demetler ``tuple`` isimli sınıfla temsil
edilmektedir. (*tuple* sözcüğü *tyupıl* gibi de *tapl* gibi de okunabilmektedir. Biz kursumuzda *tyupıl* biçiminde
telaffuz edeceğiz.)

.. code-block:: python

    t = (10, 20, 30)
    print(t)            # (10, 20, 30)

    print(type(t))      # <class 'tuple'>

Bir demet ``tuple`` sınıfının tür fonksiyonu olan ``tuple`` fonksiyonu ile de yaratılabilir. ``tuple`` fonksiyonuna
argüman girilmezse boş bir demet yaratılır. Eğer ``tuple`` fonksiyonuna dolaşılabilir bir nesne argüman olarak
verilirse ``tuple`` fonksiyonu bu nesneyi dolaşarak onun elemanlarından demet oluşturmaktadır. Örneğin:

.. code-block:: pycon

    >>> t = tuple()
    >>> t
    ()
    >>> a = [1, 2, 3, 4, 5]
    >>> t = tuple(a)
    >>> t
    (1, 2, 3, 4, 5)
    >>> t = tuple('ankara')
    >>> t
    ('a', 'n', 'k', 'a', 'r', 'a')

.. code-block:: python

    t = tuple()
    print(t)            # ()

    t = tuple('ankara')
    print(t)            # ('a', 'n', 'k', 'a', 'r', 'a')

    a = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
    t = tuple(a)
    print(t)            # (1, 2, 3, 4, 5, 6, 7, 8, 9, 10)

Demetler de dolaşılabilir nesnelerdir. Bir demet dolaşıldığında sırasıyla onun içerisindeki elemanlar elde
edilmektedir. Böylece biz örneğin bir demetten bir listeyi aşağıdaki gibi elde edebiliriz:

.. code-block:: pycon

    >>> t = (1, 2, 3, 4, 5)
    >>> a = list(t)
    >>> t
    (1, 2, 3, 4, 5)
    >>> a
    [1, 2, 3, 4, 5]

Demetlerin Listelere Benzerliği
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Demetler listelere pek çok bakımdan benzemektedir. Örneğin:

- Demetlerin elemanlarına da ``[]`` operatörüyle erişilir.
- Demetlerde de elemana erişirken negatif indeksler listelerdeki gibi anlam taşır.
- Demetlerde de tamamen listelerde olduğu gibi dilimleme yapılabilir. Tabii dilimleme işleminden demet elde edilir.
- Demetlere de ``len`` fonksiyonu uygulanabilir. Bu durumda demetteki eleman sayısı elde edilir.
- Demetler de dolaşılabilir (iterable) nesnelerdir.

Örneğin:

.. code-block:: pycon

    >>> t = (10, 20, 30, 40, 50, 60, 70, 80, 90, 100)
    >>> t
    (10, 20, 30, 40, 50, 60, 70, 80, 90, 100)
    >>> t[3]
    40
    >>> t[-2]
    90
    >>> t[2:5]
    (30, 40, 50)
    >>> t[:4]
    (10, 20, 30, 40)
    >>> len(t)
    10

.. code-block:: python

    t = (10, 20, 30, 40, 50, 60, 70, 80, 90, 100)

    val = t[3]
    print(val)              # 40

    val = t[-3]
    print(val)              # 80

    result = t[1:6]
    print(result)              # (20, 30, 40, 50, 60)

    result = t[1:6:2]
    print(result)              # (20, 40, 60)

    result = t[::-1]
    print(result)

Boş ve Tek Elemanlı Demetler
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Boş bir demet içi boş bir parantezle oluşturulmaktadır. Örneğin:

.. code-block:: pycon

    >>> t = ()
    >>> type(t)
    <class 'tuple'>
    >>> len(t)
    0

Burada yorumlayıcı bu parantezleri öncelik parantezi olarak değerlendirmez. Çünkü ``()`` biçiminde bir öncelik
parantezi oluşturmak mümkün değildir. Ancak tek elemanlı demetleri oluştururken dikkat etmek gerekir. Çünkü ``(10)``
gibi bir sentaks demet belirtmez. Buradaki parantezler öncelik parantezi anlamına gelir. Yani ``(10)`` ifadesi ile
``10`` ifadesi arasında bir fark yoktur. (Biz her ifadeyi paranteze alabiliriz. İfadeyi paranteze aldık diye ona bir
işlem uygulamak zorunda değiliz.)

Tek elemanlı demetleri oluştururken parantez içerisine ekstra bir ``','`` eklemek gerekir. Örneğin:

.. code-block:: python

    t = (10, )

Aslında listelerde ve demetlerde de zaten son elemandan sonra bir virgül bırakılabilmektedir:

.. code-block:: python

    a = [10, 20, 30, ]          # geçerli
    print(len(a))               # 3

Tabii buradaki son ``','`` atomunun hiçbir işlevi yoktur. Ancak sentaks bakımından bu son ``','`` geçerlidir. Yani
buradaki son ``','`` boş bir eleman oluşturmamaktadır.

.. code-block:: python

    t = (10)
    print(t, type(t))   # 10 <class 'int'>

    t = (10, )
    print(t, type(t))   # (10,) <class 'tuple'>

Demetler de tamamen listelerde olduğu gibi heterojen yani farklı türlerden elemanlara sahip olabilir. Örneğin:

.. code-block:: pycon

    >>> t = (10, 'ali', True, 20.5)
    >>> t
    (10, 'ali', True, 20.5)

.. code-block:: python

    t = ('ali', 12, None, 'velli', 3.14, True)
    print(t)        # ('ali', 12, None, 'velli', 3.14, True)

Bir listenin elemanı bir demet, bir demetin elemanı da bir liste olabilir. Örneğin:

.. code-block:: python

    a = [10, 'ali', ('veli', 20), True]
    t = (10, 'veli', [20, 30], 40)

Demet elemanları da tıpkı listelerde olduğu gibi adreslerden oluşmaktadır. Yani bir demet elemanların kendisini
değil onların adreslerini tutmaktadır. Örneğin:

.. code-block:: python

    t = ('ali', 12)

Burada ``t`` demetinin ilk elemanı içerisinde ``'ali'`` yazısının bulunduğu ``str`` nesnesinin adresini, ikinci
elemanı içerisinde ``12`` değerinin bulunduğu ``int`` nesnesinin adresini tutmaktadır.

Demetlerin Değiştirilemez Olması
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Listelerle demetler arasındaki en önemli farklılık (aslında tek farklılık, diğer farklılıklar bu farklılığın bir
sonucudur) listelerin *değiştirilebilir (mutable)*, demetlerin ise *değiştirilemez (immutable)* olmasıdır. Bir demet
yaratıldıktan sonra artık onun elemanları bir daha değiştirilemez. Örneğin:

.. code-block:: python

    t = (10, 20, 30)
    t[0] = 100          # geçersiz! exception oluşur

Burada demetin bir elemanı değiştirilmeye çalışılmıştır. Demet nesnesi *değiştirilebilir (mutable)* değildir.
Dolayısıyla bir demet yaratıldıktan sonra biz onun herhangi bir elemanını değiştiremeyiz. (Yani onun herhangi bir
elemanına başka bir nesnenin adresini atayamayız.)

``tuple`` sınıfının da çeşitli metotları vardır. Ancak ``list`` sınıfında gördüğümüz elemanlar üzerinde değişiklik
yapan metotlara ``tuple`` sınıfı sahip değildir. Bir demet nesnesi bir kez yaratılır. Sonra onun üzerinde değişiklik
yapılamaz. Ona eleman da eklenemez, ondan eleman da silinemez.

Bu nedenle demetlerde listelerde bulunan aşağıdaki işlemler ve bu işlemleri gerçekleştiren metotlar yoktur:

- Sona eleman ekleme işlemi (``append`` metodu) demetlerde yoktur.
- Sona dolaşılabilir nesnenin elemanlarını ekleme işlemi (``extend`` metodu) demetlerde yoktur.
- Belli bir elemanın silinmesi işlemi (``pop`` ve ``remove`` metotları) demetlerde yoktur.
- Tüm elemanların silinmesi işlemi (``clear`` metodu) demetlerde yoktur.
- Araya eleman ekleme işlemi (``insert`` işlemi) demetlerde yoktur.
- In-place sıraya dizme işlemi (``sort`` metodu) demetlerde yoktur.
- In-place ters yüz etme işlemi (``reverse`` metodu) demetlerde yoktur.
- Demetlerde dilimleme yoluyla atama da yapılamamaktadır.

Ancak demetlerde eleman değişikliği yapmayan ``index`` ve ``count`` metotları bulunmaktadır. Örneğin:

.. code-block:: pycon

    >>> t = (10, 'ali', 20, 'veli', 10)
    >>> t.index(20)
    2
    >>> t.count(10)
    2

.. code-block:: python

    t = (10, 20, 'ali', 20, 40, 'veli')

    result = t.index('veli')
    print(result)                # 5

    result = t.count(20)
    print(result)               # 2

Tabii demetlerin elemanları da aslında nesnelerin adreslerini tutmaktadır. Bu konuda listelerle bir fark yoktur.

.. code-block:: pycon

    >>> t = (10, 'ali', 20)
    >>> id(t)
    1672976258432
    >>> id(t[0])
    1672940513872
    >>> id(t[1])
    1672976339248
    >>> id(t[2])
    1672940514192

hash Kavramı ve Hash'lenebilir Türler
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Bir grup bilgiden elde edilen onu temsil eden kısa bir bilgiye *hash* denilmektedir. Hash değerleri çeşitli amaçlarla
kullanılabilmektedir. Örneğin hash değerleri bazı veri yapıları için anahtar olarak kullanılırlar. Yine hash değerleri
bozulmayı tespit etmek için de bilgi güvenliği ve şifreleme gibi bazı alanlarda da kullanılmaktadır.

Python'da bazı türler *hash'lenebilir (hashable)* iken bazı türler *hash'lenemez (unhashable)* biçimdedir. Genel
olarak değiştirilebilir türler hash'lenebilir değildir. Bu nedenle listeler elemanları ne olursa olsun hash'lenebilir
değildir. Öte yandan demetler değiştirilemez türler olduğu için hash'lenebilir türlerdir. Ancak her demet nesnesi de
hash'lenebilir değildir. Bir demetin hash'lenebilir olması için onun bütün elemanlarının hash'lenebilir olması
gerekir. ``int``, ``float``, ``str``, ``bool``, ``complex``, ``None`` türleri hash'lenebilir türlerdir. Bu durumda
örneğin bir demetin bir elemanı bir liste ise o demet hash'lenebilir olmaz. Ancak listeler hiçbir durumda
*hash'lenebilir* değildir.

Bir nesnenin içerisindeki değerin hash değeri ``hash`` isimli built-in fonksiyonla elde edilebilir. Örneğin:

.. code-block:: pycon

    >>> a = 'ali'
    >>> hash(a)
    3186741938407899844
    >>> t = (1, 2, 3, 4)
    >>> hash(t)
    590899387183067792

Aşağıdaki demet hash'lenebilir değildir:

.. code-block:: pycon

    >>> t = (1, 2, [3, 4], 5)
    >>> hash(t)
    Traceback (most recent call last):
    File "<stdin>", line 1, in <module>
    TypeError: unhashable type: 'list'

Çünkü bu demet bir liste elemanına sahiptir. Çünkü bir demetin hash'lenebilir olması için onun bütün elemanlarının
hash'lenebilir olması gerekir. Ancak bir liste hiçbir zaman hash'lenebilir değildir:

.. code-block:: pycon

    >>> t = (1, 2, [3, 4], 5)
    >>> hash(t)
    Traceback (most recent call last):
    File "<stdin>", line 1, in <module>
    TypeError: unhashable type: 'list'

Aşağıdaki demet hash'lenebilirdir:

.. code-block:: pycon

    >>> t = (1, 2, (3, 4), 5)
    >>> hash(t)
    -2963430713186267524

Aşağıdaki demet de hash'lenebilir değildir:

.. code-block:: pycon

    >>> t = (1, 2, (3, 4, [5, 6]), 7)
    >>> hash(t)
    Traceback (most recent call last):
    File "<stdin>", line 1, in <module>
    TypeError: unhashable type: 'list'

Nesnelerden hash değerlerinin nasıl elde edildiği Python gerçekleştirimine bağlıdır. CPython tipik olarak bazı temel
türlerin hash değerlerini şöyle elde etmektedir:

- ``int`` bir nesnenin hash değeri ilgili ``int`` değerdir. Örneğin:

  .. code-block:: pycon

      >>> a = 1234
      >>> hash(a)
      1234

- Eğer ``float`` bir nesnenin içerisinde noktalı kısmı 0 olan bir değer varsa, o nesnenin hash değeri o tamsayı
  değerdir. Ancak ``float`` nesnenin içerisindeki değerin noktalı kısmı 0 değilse hash değeri farklı bir biçimde elde
  edilmektedir.

- ``bool`` bir nesnenin hash değeri eğer nesnede ``True`` değeri varsa 1, ``False`` değeri varsa 0 biçimindedir.

Demetin bir elemanı bir liste olsun:

.. code-block:: python

    t = (1, [2, 3], 4)

Biz şimdi bu listenin elemanlarını değiştirebiliriz:

.. code-block:: python

    t[1][1] = 100

Burada bu demeti yazdırdığımızda şöyle bir sonuç göreceğiz:

.. code-block:: text

    (1, [2, 100], 4)

Aslında bu durum demetin değiştirildiği anlamına gelmemektedir. Çünkü bu işlemle biz aslında demetin elemanlarında
değişiklik yapmış olmuyoruz. Yani demetin elemanları yine aynı adresleri tutmaktadır. Biz burada değişikliği demetin
elemanı olan liste üzerinde yapmış oluyoruz. Bu durum yanlış yorumlanmamalıdır.

.. code-block:: python

    t = (1, [2, 3], 4)
    print(t)        # (1, [2, 3], 4)

    t[1][1] = 100
    print(t)        # (1, [2, 100], 4)

Parantezsiz Demetler
~~~~~~~~~~~~~~~~~~~~

Aslında demetler oluşturulurken bazı zorunlu durumlar dışında parantezler kullanılmayabilir. Örneğin:

.. code-block:: python

    t = (1, 2, 3)

ile,

.. code-block:: python

    t = 1, 2, 3

aynı anlamdadır. Örneğin:

.. code-block:: python

    t = 10,

ile,

.. code-block:: python

    t = (10, )

aynı anlamdadır. Demet oluştururken pek çok durumda parantez gerekmediğine göre biz de örneklerimizde bazen
parantezleri kullanacağız bazen de kullanmayacağız.

.. code-block:: python

    t = 10, 20, 30

    print(t)

    t = 10, [20, 30, 40], 50
    print(t)

Tabii bazı durumlarda demeti yaratırken parantezleri mecburen kullanırız. Örneğin listenin ya da demetin bir elemanı
demet olacaksa mecburen demet parantezleri kullanılmak zorundadır.

.. code-block:: python

    a = [10, (20, 30, 40), 50]
    print(a)

    t = 10, (30, 40, 50), 50
    print(t)

Örneğin bir fonksiyona argüman olarak bir demet göndermek istiyorsak yine demet parantezini kullanmak zorundayız:

.. code-block:: python

    print(10, 20)       # 10 20
    print((10, 20))     # (10, 20)

Boş bir demet oluştururken boş parantezlerin kullanılması ya da ``tuple`` sınıfının tür fonksiyonunun kullanılması
gerekir. Örneğin:

.. code-block:: python

    t = ()
    print(t)

    t = tuple()
    print(t)

Yani aşağıdaki gibi bir sentaks geçerli değildir:

.. code-block:: text

    t = ,

Tek elemanlı bir demeti parantezsiz de oluşturabiliriz. Tabii bu durumda değerden sonra bir ``','`` atomu da gerekir.
Örneğin:

.. code-block:: python

    t = 10,
    print(t)

Demetlerin Toplanması ve Yinelenmesi
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

İki demet ``+`` operatörü ile toplanabilir. Toplama işleminden yeni bir demet nesnesi elde edilir. Bu yeni demet
nesnesi iki demet nesnesinin elemanlarının uç uca eklenmesinden oluşmaktadır. Yine tıpkı listelerde olduğu gibi yeni
yaratılan demete bu demetlerin içerisindeki adresler kopyalanmaktadır.

.. code-block:: python

    a = (10, 20, 30)
    b = (40, 50, 60)

    c = a + b
    print(c)

    print(id(c[3]), id(b[0]))       # aynı adresler

Listelerde ``a = a + b`` ile ``a += b`` farklı anlamlara geliyordu. Ancak demetlerde bu iki ifade tamamen aynı anlama
gelmektedir. Çünkü demetlerde sona ekleme biçiminde bir işlem yoktur. Örneğin:

.. code-block:: pycon

    >>> a = 1, 2, 3
    >>> id(a)
    1486505308992
    >>> b = 4, 5, 6
    >>> a += b
    >>> id(a)
    1486504943872
    >>> a
    (1, 2, 3, 4, 5, 6)

.. code-block:: python

    a = 10, 20, 30
    b = 40, 50

    print(a, id(a))
    a = a + b
    print(a, id(a))

    a = 10, 20, 30
    print(a, id(a))
    a += b
    print(a, id(a))     # id farklı çıkacak, çünkü demetlerde sona ekleme mümkün değil

Demetlerde de yineleme (repetition) işlemi yapılabilmektedir. Yani bir demet ``int`` bir değerle çarpılabilir. Bu
durumda yine bir demet nesnesi yaratılır. Bu demet nesnesi çarpılan demetin elemanlarının yinelenmesinden oluşur.
Tabii iki demeti çarpamayız, çıkartamayız, bölemeyiz. Yine yineleme işleminde çarpılan değer 0 ya da negatif bir
değerse boş bir demet elde edilmektedir. Operand'lar yine çarpma işleminde yer değiştirebilir. Örneğin:

.. code-block:: pycon

    >>> t = (1, 2, 3)
    >>> k = t * 3
    >>> k
    (1, 2, 3, 1, 2, 3, 1, 2, 3)

Yineleme işleminde demet doğrudan yazılıyorsa bu durumda parantezler zorunludur. Örneğin:

.. code-block:: python

    t = 1, 2, 3 * 2

Burada ``(1, 2, 3)`` demeti 2 ile çarpılmamıştır. Elemanları ``(1, 2, 6)`` olan demet elde edilmiştir. Ancak
örneğin:

.. code-block:: python

    t = (1, 2, 3) * 2

Burada demet 2 ile çarpılmaktadır. Dolayısıyla bu işlemden ``(1, 2, 3, 1, 2, 3)`` demeti elde edilecektir.

.. code-block:: python

    a = (10, 20, 30)

    b = 3 * a               # a * 3 de yazılabilirdi

    print(b)

Listelerde ``a = a * n`` ile ``a *= n`` farklı anlamlara geliyordu. Ancak demetlerde sona ekleme işlemi olmadığı için
bu iki ifade de tamamen aynı anlama gelmektedir. Örneğin:

.. code-block:: pycon

    >>> a = 1, 2, 3
    >>> id(a)
    1486505308992
    >>> a *= 2
    >>> id(a)
    1486504943872
    >>> a
    (1, 2, 3, 1, 2, 3)

.. code-block:: python

    a = 10, 20, 30

    print(a, id(a))
    a = a * 3
    print(a, id(a))

    a = 10, 20, 30
    print(a, id(a))
    a *= 3
    print(a, id(a))     # id farklı çıkacak, çünkü demetlerde sona ekleme mümkün değil

Liste mi, Demet mi?
~~~~~~~~~~~~~~~~~~~

Demetlerle listeler kullanım bakımından birbirine benzemektedir. Peki ne zaman listeleri ne zaman demetleri tercih
etmeliyiz?

1\) Eğer veri yapısı üzerinde onu yarattıktan sonra ekleme, silme gibi değişiklikler yapılacaksa mecburen listeleri
kullanırız. Çünkü demetlerde yaratıldıktan sonra değişiklik yapılamamaktadır.

2\) Liste türünden nesneler demet türünden nesnelere göre daha fazla yer kaplama eğilimindedir. Çünkü onların
değiştirilebilir, büyütülebilir ve küçültülebilir olmaları nedeniyle nesne içerisinde bu işlemler için bazı
bilgilerin bulundurulması gerekmektedir. Bu nedenle eğer veri yapısı içerisindeki elemanlar üzerinde bir değişiklik
yapmayacaksak, veri yapısına eleman ekleyip ondan bir şeyler silmeyeceksek demetleri tercih etmeliyiz.

3\) Demetler değiştirilebilir olmadığı için eğer onların elemanları hash'lenebilir (hashable) ise hash'lenebilir
nesnelerdir. Bu da onların sözlük gibi, küme gibi veri yapılarında kullanılabilmesine olanak sağlamaktadır. Halbuki
listeler hiçbir durumda hash'lenebilir değildir.

Her ne kadar veri yapısı üzerinde değişiklik yapmayacağımız durumda liste yerine demetlerin kullanılması daha uygunsa
da Python programcıları yine de bu tür durumlarda demet yerine listeleri kullanabilmektedir. Çünkü pek çok
uygulamada demetlerle listelerin kapladıkları yerin farklı büyüklükte olmasının önemi yoktur. Bazen programcılar
*değişikliğin yapılmasının istenmediğini vurgulamak* için de demet kullanabilmektedir. Örneğin ileride de göreceğimiz
gibi bir fonksiyonun birden fazla değeri çağıran fonksiyona iletmesi gerektiği durumlarda listeler yerine demetler
hem etkinlik bakımından hem de okunabilirlik bakımından daha uygun bir seçenektir.

Açım (Unpacking) ve range Sınıfı
================================

Açım (Unpacking)
----------------

Dolaşılabilir bir nesnenin elemanları *açım (unpacking)* denilen bir sentaksla değişkenlere atanabilmektedir. Açım
(unpacking) işlemi Ruby, Python gibi dillerde eskiden beri vardı. Daha sonraları C# gibi, Swift gibi dillere ve hatta
C++'a bile eklendi. Açım işlemi eskiden yalnızca demetler üzerinde yapılabiliyordu. Ancak daha sonra dolaşılabilir
her nesne açılabilir hale getirildi. Dolayısıyla açım sentaksı da genelleştirildi. Açım için aşağıdaki üç sentaks
tamamen eşdeğerdir yani aynı anlama gelmektedir:

.. code-block:: text

    1) (x, y, z, ...) = <dolaşılabilir nesne>
    2) x, y, z, ... = <dolaşılabilir nesne>
    3) [x, y, z, ...] = <dolaşılabilir nesne>

Açım işleminde ``=`` operatörünün sağ tarafında *dolaşılabilir (iterable)* bir nesne bulunmak zorundadır. Açım
sırasında bu nesne dolaşılır, elde edilen değerler sol taraftaki değişkenlere sırasıyla atanır. Örneğin:

.. code-block:: python

    t = 10, 20, 30

    x, y, z = t

bu işlem tamamen aşağıdakiyle eşdeğerdir:

.. code-block:: python

    x = t[0]
    y = t[1]
    z = t[2]

Örneğin:

.. code-block:: python

    [x, y, z] = 'ali'

bu işlem tamamen aşağıdaki ile eşdeğerdir:

.. code-block:: python

    x = 'a'
    y = 'l'
    z = 'i'

Yukarıda da belirttiğimiz gibi açım işleminde sol taraftaki sentaksın bir önemi yoktur. Üç sentaks biçimi de tamamen
birbirleriyle eşdeğerdir. Tabii parantezsiz biçim daha az tuşa basımla oluşturulabildiği için tercih edilmektedir.
Örneğin:

.. code-block:: python

    x, y, z = [10, 20, 30]

.. code-block:: python

    t = (10, 20, 30)

    (x, y, z) = t

    print(x, y, z)      # 10 20 30

    x, y, z = t

    print(x, y, z)      # 10 20 30

    [x, y, z] = t

    print(x, y, z)      # 10 20 30

    x, y, z = 'van'
    print(x, y, z)      # v a n

Açım (unpacking) yapılırken ``=`` operatörünün sağındaki dolaşılabilir nesnenin eleman sayısının açımdaki değişken
sayısı ile tamamen aynı olması gerekir. Aksi takdirde exception (``ValueError``) oluşmaktadır. Örneğin:

.. code-block:: python

    x, y = [10, 20, 30]     # exception (ValueError)
    x, y, z = [10, 20]      # exception (ValueError)
    x, y, z = 'ankara'      # exception (ValueError)

.. code-block:: python

    t = (10, 20, 30)

    x, y = t            # geçersiz! exception oluşur

    x, y, z, k = t      # geçersiz! exception oluşur

Açılacak dolaşılabilir nesnedeki elemanlardan bazıları liste, demet gibi başka bir dolaşılabilir nesneler olabilir.
Örneğin:

.. code-block:: pycon

    >>> a, b, c = [10, [20, 30], 40]
    >>> a
    10
    >>> b
    [20, 30]
    >>> c
    40
    >>> a, b, c = 100, 'ankara', 200
    >>> a
    100
    >>> b
    'ankara'
    >>> c
    200

.. code-block:: python

    a = [10, (20, 30), 40]

    x, y, z = a

    print(x, y, z)      # 10 (20, 30) 40

Özyinelemeli Açım
~~~~~~~~~~~~~~~~~

Açım işlemi özyinelemeli (recursive) bir biçimde de yapılabilir. Yani açılan bir eleman dolaşılabilir bir nesne ise o
da açılabilir. Tabii bu durumda ek parantezler kullanılmalıdır. Ancak bu parantezlerin demet parantezi ya da liste
parantezi olması arasında bir farklılık yoktur. Örneğin:

.. code-block:: pycon

    >>> a, (b, c), d = [10, [20, 30], 40]
    >>> a
    10
    >>> b
    20
    >>> c
    30
    >>> d
    40
    >>> a, [b, c], d = [10, [20, 30], 40]
    >>> a
    10
    >>> b
    20
    >>> c
    30
    >>> d
    40

Örneğin:

.. code-block:: pycon

    >>> a, (b, (c, d, e), f), g = [10, [20, (30, 40, 50), 60], 70]
    >>> a, b, c, d, e, f, g
    (10, 20, 30, 40, 50, 60, 70)

Tabii özyinelemenin sonuna kadar devam ettirilmesi gerekmez. Örneğin:

.. code-block:: pycon

    >>> a, b, c  = [10, [20, (30, 40, 50), 60], 70]
    >>> a, (b, c, d), e  = [10, [20, (30, 40, 50), 60], 70]
    >>> print(a, b, c, d, e)
    10 20 (30, 40, 50) 60 70
    >>> a, (b, (c, d, e), f), g  = [10, [20, (30, 40, 50), 60], 70]
    >>> print(a, b, c, d, e, f, g)
    10 20 30 40 50 60 70

.. code-block:: python

    a = [10, 20, 30]

    x, y, z = a

    print(x, y, z)

Tabii açım işlemi aslında bir çeşit atama işlemidir. Yani açım sonucunda değişkenlere aslında dolaşılabilir nesnenin
elemanlarının adresi yerleştirilmektedir. Örneğin:

.. code-block:: python

    a = [10, 20, 30]
    x, y, z = a

Burada ``a[0]`` içerisindeki adres ile ``x`` içerisindeki adres aynıdır. Benzer biçimde ``a[1]`` içerisindeki adresle
``y`` içerisindeki adres, ``a[2]`` içerisindeki adresle ``z`` içerisindeki adresler de aynıdır. Yukarıdaki unpack
işleminin eşdeğerinin aşağıdaki gibi olduğunu anımsayınız:

.. code-block:: python

    a = [10, 20, 30]
    x = a[0]
    y = a[1]
    z = a[2]

.. code-block:: python

    a = [10, 20, 30]

    x, y, z = a

    print(id(a[0]), id(a[1]), id(a[2]))
    print(id(x), id(y), id(z))              # id'ler aynı

İki Değişkenin Değerinin Yer Değiştirilmesi (swap)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Python'da iki değişkenin değerinin yer değiştirilmesi (swap) açım (unpacking) işlemi ile kolay bir biçimde aşağıdaki
gibi yapılabilmektedir:

.. code-block:: python

    a, b = b, a

Burada atama operatörünün sağında bir demet vardır. Demetler dolaşılabilir nesnelerdir. Bu demetin ilk elemanı ``a``
değişkenine, sonraki elemanı da ``b`` değişkenine atanacaktır. Bu da yer değiştirme anlamına gelmektedir. Python'da
*pythonic biçimde* yer değiştirmeyi (swap işlemini) bu biçimde yapabilirsiniz. Örneğin:

.. code-block:: pycon

    >>> a = 10
    >>> b = 20
    >>> a, b = b, a
    >>> print(a, b)
    20 10

Buradaki yer değiştirmede değerlerin bozulacağını sanabilirsiniz. Ancak işlemler aşağıdaki gibi yapılmamaktadır:

.. code-block:: python

    a = b
    b = a

Eğer işlemler böyle yapılıyor olsaydı iki değişkende de ``b``'nin değeri olurdu. Biz eşitliğin sağ tarafında ``b, a``
ifadesini kullandığımızda aslında bir demet yaratmış olmaktayız. Bu demetin ilk elemanı ``b``'yi ikinci elemanı ``a``'yı
göstermektedir. Bundan sonra artık bu atamalar yapıldığında değerler bozulmayacaktır. Yani burada demetin kendisi zaten
geçici nesne işlevini görmektedir.

.. code-block:: python

    a = 10
    b = 20

    print(a, b)     # 10 20

    a, b = b, a

    print(a, b)     # 20 10

range Sınıfı
------------

``range`` isimli fonksiyon (aslında ``range`` bir sınıftır) bize ``range`` isimli bir sınıf türünden dolaşılabilir
bir nesne vermektedir. ``range`` fonksiyonunun bize verdiği dolaşılabilir nesne dolaşıldığında ``start`` değerinden
başlayarak ``stop`` değerine kadar (``start`` dahil ``stop`` dahil değil) ``step`` miktarı artırımlarla ``int``
değerler elde edilmektedir. ``range`` fonksiyonu tek argümanlı, iki argümanlı ya da üç argümanlı
kullanılabilmektedir:

.. code-block:: text

    range(stop)
    range(start, stop)
    range(start, stop, step)

Tek argümanlı kullanımda dolaşım sırasında 0'dan argümanla belirtilen değere kadar ``int`` değerler elde edilir.
Örneğin:

.. code-block:: pycon

    >>> r = range(10)
    >>> a = list(r)
    >>> a
    [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]

Yani tek argümanlı kullanımda aslında ``start`` değeri 0, ``step`` değeri 1 gibiymiş gibi işlem uygulanmaktadır. Bu
durumda tek argümanlı kullanımda biz aslında argüman olarak ``stop`` değerini vermiş oluruz. Dolaşım sırasında
``start`` değeri her zaman dolaşıma dahildir ancak ``stop`` değeri dahil değildir.

.. code-block:: python

    r = range(10)       # start = 0, stop = 10, step = 1

    a = list(r)
    print(a)            # [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]

``range`` fonksiyonunu iki argümanla çağırırsak birinci argüman ``start`` değerini ikinci argüman ``stop`` değerini
belirtir. (``start`` dahil ``stop`` dahil değildir.) Örneğin:

.. code-block:: pycon

    >>> a = list(range(10, 20))
    >>> a
    [10, 11, 12, 13, 14, 15, 16, 17, 18, 19]

.. code-block:: python

    r = range(10, 20)       # start = 10, stop = 20, step = 1

    a = list(r)
    print(a)                # [10, 11, 12, 13, 14, 15, 16, 17, 18, 19]

``range`` fonksiyonu üç argümanla kullanıldığında birinci argüman ``start`` değerini, ikinci argüman ``stop``
değerini ve üçüncü argüman da ``step`` değerini belirtir. Örneğin:

.. code-block:: pycon

    >>> a = list(range(10, 20, 3))
    >>> a
    [10, 13, 16, 19]

.. code-block:: python

    r = range(10, 20, 2)       # start = 10, stop = 20, step = 2

    a = list(r)
    print(a)            # [10, 12, 14, 16, 18]

range ve float Değerler
~~~~~~~~~~~~~~~~~~~~~~~

``range`` fonksiyonunun üç parametresi de ``int`` türden olmak zorundadır. Böylece ``range`` nesnesi
dolaşıldığında nesne her zaman bize ``int`` değerler verir. Bu durum ``range`` fonksiyonu ile noktalı artırımlar
yapamayacağımız anlamına da gelmektedir. Örneğin:

.. code-block:: python

    r = range(0, 1, 0.1)        # exception (TypeError) oluşur

Böyle ``range`` nesnesi yaratmak istersek ``step`` değeri ``float`` olduğu için exception (``TypeError``)
oluşacaktır. Yuvarlama hataları ile kararsız durumların oluşmaması için ``float`` türden artırımlara, ``float``
türden ``start`` ve ``stop`` değerlerine izin verilmemiştir. Örneğin eğer noktalı artırımlara izin verilseydi şöyle
sorunlar ortaya çıkabilirdi:

.. code-block:: python

    a = list(range(a, b, 0.1))      # bu durum geçersizdir, biz burada geçerli olsaydı durumunu değerlendiriyoruz

Burada ``a`` değerinden başlanarak ``b`` değerine kadar 0.1 artırımlarla değerler elde edilmek istenmiştir. Elde
edilen değerlere ``b`` değeri dahil olmayacaktır. İşte eğer bir yuvarlama hatası olursa ve son değer ``b``'ye çok
yakın ama yuvarlama hatasından dolayı ``b``'den küçük olursa bu da dolaşıma dahil edilecektir. Bu durum da farklı
uzunluklarda listelerin elde edilmesine yol açabilecektir.

Fakat örneğin yaygın kullanılan *NumPy* isimli kütüphanede ``arange`` isimli ``float`` parametreler alabilen bir
dolaşılabilir sınıf vardır. NumPy kütüphanesi *Python Uygulamaları* kursunda ayrıntılı biçimde ele alınmaktadır.
Örneğin:

.. code-block:: pycon

    >>> import numpy
    >>> a = numpy.arange(0, 1, 0.1)
    >>> a
    array([0. , 0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7, 0.8, 0.9])

NumPy sayısal analiz, istatistik, matematik, veri bilimi ve makine öğrenmesinde çok yaygın kullanılan üçüncü parti
bir kütüphanedir. Python'un standart kütüphanesine dahil değildir. Aşağıdaki gibi install edilebilir:

.. code-block:: bash

    pip install numpy

Anaconda dağıtımı default olarak NumPy kütüphanesini barındırmaktadır.

Boş ve Ters Yönlü range Nesneleri
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Tabii ``range`` fonksiyonunun argümanları uygun biçimde girilmezse nesne dolaşıldığında hiç eleman elde edilmeyebilir.
Örneğin:

.. code-block:: python

    r = range(10, 5)

Burada ``start`` değeri 10, ``stop`` değeri 5 ve ``step`` değeri 1'dir. 10'dan 5'e 1 artırımlarla varılamaz.
Dolayısıyla bu nesne dolaşıldığında hiçbir değer elde edilemeyecektir. Örneğin:

.. code-block:: pycon

    >>> r = range(10, 5)
    >>> a = list(r)
    >>> a
    []

``range`` fonksiyonunda ``step`` değeri negatif verilebilir. Bu durumda dolaşım sırasında büyükten küçüğe değerler
elde edilir. Tabii eğer ``step`` değeri negatif ise ``start`` değerinin ``stop`` değerinden daha büyük olması gerekir.
Yine ``stop`` değeri dahil değildir. Örneğin:

.. code-block:: pycon

    >>> a = list(range(10, 0, -1))
    >>> a
    [10, 9, 8, 7, 6, 5, 4, 3, 2, 1]
    >>> a = list(range(10, -1, -1))
    >>> a
    [10, 9, 8, 7, 6, 5, 4, 3, 2, 1, 0]

.. code-block:: python

    r = range(10, 0, -1)       # start = 10, stop = 0, step = -1

    a = list(r)
    print(a)                    # [10, 9, 8, 7, 6, 5, 4, 3, 2, 1]

    r = range(10, -1, -1)       # start = 10, stop = -1, step = -1

    a = list(r)
    print(a)                    # [10, 9, 8, 7, 6, 5, 4, 3, 2, 1, 0]

Tabii ``range`` fonksiyonunun ``step`` parametresi 0 olamaz. Eğer bu parametre 0 girilirse exception
(``ValueError``) oluşacaktır. Örneğin:

.. code-block:: pycon

    >>> r = range(0, 10, 0)
    Traceback (most recent call last):
    File "<stdin>", line 1, in <module>
    ValueError: range() arg 3 must not be zero

range Sınıfının Bir Sequence Container Olması
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

``range`` sınıfı Python Standart Kütüphanesinde bir *sequence container* olarak ele alınmıştır. *Sequence container*
terimi Python'da elemanlar arasında öncelik sonralık ilişkisi olan ve elemanlarına ``[]`` operatörü ile erişilen veri
yapılarını betimlemektedir. ``list`` ve ``tuple`` sınıfları da birer *sequence container* grubundadır.

``range`` sınıfı bir *sequence container* belirttiği için listeler ve demetler üzerinde yapılabilen bazı işlemler
``range`` nesneleri üzerinde de yapılabilmektedir. Örneğin bir ``range`` nesnesi dilimlenebilir. Bu işlemden yeni bir
``range`` nesnesi elde edilir:

.. code-block:: pycon

    >>> r = range(100)
    >>> k = r[30:60:3]
    >>> k
    range(30, 60, 3)

Burada biz ``r`` ``range`` nesnesini dilimleyerek ondan başka bir ``range`` nesnesi elde ettik. ``range``
nesnelerinin dilimlenmesine seyrek bir biçimde gereksinim duyulmaktadır.

.. code-block:: python

    r = range(100)

    k = r[30:60:3]
    a = list(k)
    print(a)            # [30, 33, 36, 39, 42, 45, 48, 51, 54, 57]

``range`` nesnesinin belli bir elemanına ``[]`` operatörü ile erişebiliriz. Ancak ``range`` nesnesinin elemanları
değiştirilememektedir. Örneğin:

.. code-block:: pycon

    >>> r = range(100)
    >>> r[23]
    23
    >>> r[23] = 100
    Traceback (most recent call last):
    File "<stdin>", line 1, in <module>
    TypeError: 'range' object does not support item assignment

.. code-block:: python

    r = range(10, 20)

    val = r[3]
    print(val)      # 13

Listelerde ve demetlerde kullandığımız ``in`` ve ``not in`` operatörleri ``range`` nesnelerinde de
kullanılabilmektedir. Örneğin:

.. code-block:: pycon

    >>> r = range(30, 60, 3)
    >>> 39 in r
    True
    >>> 40 in r
    False
    >>> 41 not in r
    True

.. code-block:: python

    r = range(10, 20)

    result = 15 in r
    print(result)           # True

    result = 25 in r
    print(result)           # False

Teknik olarak ``range`` sınıfı *değiştirilemez (immutable)* bir sınıftır. Dolayısıyla bu sınıfta ``append``,
``extend``, ``remove`` gibi metotlar bulunmaz. Ancak ``index`` ve ``count`` metotları sınıfta bulunmaktadır.
Örneğin:

.. code-block:: pycon

    >>> r = range(100)
    >>> r.count(67)
    1
    >>> r = range(30, 60, 3)
    >>> r.index(39)
    3

.. code-block:: python

    r = range(10, 20)

    result = r.index(15)
    print(result)           # 5

    result = r.count(12)
    print(result)           # 1

``range`` nesnelerinin dolaşıldıkları takdirde kaç eleman verecekleri yine built-in ``len`` fonksiyonuyla elde
edilebilir. Örneğin:

.. code-block:: pycon

    >>> r = range(30, 60, 3)
    >>> len(r)
    10

.. code-block:: python

    r = range(10, 20)

    result = len(r)
    print(result)       # 10

``range`` nesnesinde belirtilen ``start``, ``stop`` ve ``step`` değerleri sınıfın ``start``, ``stop`` ve ``step``
örnek öznitelikleri (instance attributes) ile elde edilebilmektedir. Örneğin:

.. code-block:: pycon

    >>> r = range(30, 60, 3)
    >>> r.start
    30
    >>> r.stop
    60
    >>> r.step
    3

.. code-block:: python

    r = range(10, 20, 3)

    print(r.start, r.stop, r.step)      # 10 20 3

Dolaşılabilir Nesne ve Dolaşım Nesnesi Farkı
--------------------------------------------

Anımsanacağı gibi *dolaşılabilir (iterable)* nesneler her dolaşıldığında yeniden aynı değerleri veriyordu. Yani
dolaşılabilir nesneler bir kez dolaşıldığında bitmiyordu. Onları tekrar tekrar dolaşabiliyorduk. Oysa yine
anımsanacağı gibi *dolaşım (iterator)* nesneleri bir kez dolaşıldığında biten, yani ikinci kez dolaşıldığında
bittiği için artık bir değer vermeyen nesnelerdi. Teknik olarak her dolaşım nesnesi dolaşılabilir bir nesne gibi de
kullanılabilmekteydi. Özetle bir dolaşılabilir nesne dolaşıldığında bitiyorsa o nesneye özel olarak *dolaşım
(iterator)* nesnesi denilmektedir.

``range`` nesnesi *dolaşılabilir bir nesnedir, dolaşım nesnesi değildir*. Dolayısıyla aynı ``range`` nesnesini her
dolaştığımızda aynı elemanlarını yeniden elde ederiz. Örneğin:

.. code-block:: pycon

    >>> r = range(10)
    >>> a = list(r)
    >>> a
    [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
    >>> b = list(r)
    >>> b
    [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]

Oysa örneğin built-in ``reversed`` fonksiyonunun verdiği nesne bir dolaşım nesnesidir. Bu nesne bir kez
dolaşıldığında bitmektedir. Örneğin:

.. code-block:: pycon

    >>> a = [1, 2, 3, 4, 5]
    >>> b = reversed(a)
    >>> list(b)
    [5, 4, 3, 2, 1]
    >>> list(b)
    []

Kümeler (set)
=============

Fonksiyona Argüman Olarak Değer Verilmesi
-----------------------------------------

Bir değeri doğrudan fonksiyona argüman olarak vermekle önce onu bir değişkene atayıp değişkeni argüman olarak vermek
arasında işlevsel bir farklılık yoktur. Örneğin:

.. code-block:: python

    r = range(10)
    a = list(r)

Biz bu işlemi kısaca şöyle de yapabilirdik:

.. code-block:: python

    a = list(range(10))

Bu durumda yine bir ``range`` nesnesi yaratılacak ve o nesne (yani onun adresi) ``list`` fonksiyonuna
geçirilecektir. Örneğin:

.. code-block:: python

    a = list((1, 2, 3, 5))

Burada da önce bir demet nesnesi yaratılacak o demet nesnesi ``list`` fonksiyonuna geçirilecektir.

Kümelerin Yaratılması
---------------------

Matematikte farklı (distinct) elemanların oluşturduğu topluluğa küme (set) denilmektedir. Python'da da bu
matematiksel anlamı destekleyecek biçimde bir küme veri yapısı bulunmaktadır.

Bir küme *küme parantezleri içerisinde* eleman listesi girilerek oluşturulmaktadır. Örneğin:

.. code-block:: pycon

    >>> s = {'ali', 'ankara', 100, 3.4}
    >>> s
    {'ali', 'ankara', 3.4, 100}

Kümeler ``set`` isimli sınıfla temsil edilmiştir. Küme türünden bir değişkene ``type`` fonksiyonunu uyguladığımızda
onun ``set`` isimli bir sınıf türünden olduğunu görürüz. Örneğin:

.. code-block:: pycon

    >>> type(s)
    <class 'set'>

.. code-block:: python

    s = {10, 'ali', 20, True, 30.2}

    print(s, type(s))       # {True, 'ali', 20, 10, 30.2} <class 'set'>

Kümelerde Sıra Kavramının Olmaması
----------------------------------

Kümelerde elemanlar arasında öncelik sonralık ilişkisi yoktur. Yani kümelerde bir sıra yoktur. (Matematikteki
kümelerde de bir sıra kavramının olmadığını anımsayınız.) Dolayısıyla biz kümenin elemanlarına ``[]`` operatörü ile
erişemeyiz. Küme elemanlarını ``[]`` operatörü ile dilimleyemeyiz. Bir küme ``print`` fonksiyonu ile
yazdırıldığında onun elemanlarının hangi sırada yazdırıldığının bir önemi yoktur. Yani onun elemanları bizim
girdiğimiz sırada yazdırılmak zorunda değildir. Örneğin:

.. code-block:: pycon

    >>> s = {'ali', 'ankara', 100, 3.4}
    >>> print(s)
    {'ali', 'ankara', 3.4, 100}
    >>> s
    {'ali', 'ankara', 3.4, 100}
    >>> s[1]
    Traceback (most recent call last):
    File "<stdin>", line 1, in <module>
    TypeError: 'set' object is not subscriptable

Küme elemanlarında bir sıra olmadığı için küme elemanlarını yazdırdığımızdaki sıranın da bir önemi yoktur. Bu nedenle
bir kümeyi yazdırırken elemanların bizim girdiğimiz sırada yazdırılması gerekmemektedir.

Kümelerde ``[]`` operatörü kullanılamadığı için kümeler üzerinde dilimleme (slicing) işlemleri de yapılamamaktadır.
Örneğin:

.. code-block:: pycon

    >>> s = {'ali', 'veli', 'selami', 'ayşe', 'fatma'}
    >>> s[2:5]
    Traceback (most recent call last):
    File "<stdin>", line 1, in <module>
    TypeError: 'set' object is not subscriptable

Kümelerin eleman sayısı yine built-in ``len`` fonksiyonuyla elde edilebilmektedir. Örneğin:

.. code-block:: pycon

    >>> s = {'ali', 'ankara', 'veli', 123}
    >>> len(s)
    4

.. code-block:: python

    s = {10, 'ali', 20, True, 30.2}

    result = len(s)
    print(result)           # 5

Kümelerde Yinelenen Elemanlar
-----------------------------

Bir kümeye zaten onda var olan bir elemanı eklemeye çalışmak exception oluşturmaz. Eleman ekleneceği zaman eleman
zaten varsa eklenmemektedir. Dolayısıyla aşağıdaki küme oluşturma işlemi tamamen geçerlidir:

.. code-block:: python

    a = {10, 20, 10, 30, 20}

Burada 10 elemanı ve 20 elemanı birden fazla kez kümenin içerisine yerleştirilmek istenmiştir. Bu durum bir exception
oluşturmaz. Ancak bu 10 ve 20'den küme içerisinde yalnızca bir tane bulunur. Örneğin:

.. code-block:: pycon

    >>> s = {1, 2, 1, 1, 3, 4, 1, 5, 2, 3}
    >>> print(s)
    {1, 2, 3, 4, 5}

Kümeler aynı elemanı tutamadığından dolayı *yinelenenleri ortadan kaldırmak için* sıklıkla kullanılmaktadır.

.. code-block:: python

    s = {10, 'ali', 20, 'ali', 10}

    print(s)        # {10, 'ali', 20}

Boş Küme Oluşturma
------------------

Boş bir küme söz konusu olabilir. Ancak boş bir küme ``{}`` biçiminde oluşturulmaz. Buradaki ``{}`` ifadesi boş bir
küme değil boş bir sözlük (dictionary) oluşturmaktadır. Sözlükler konusu izleyen bölümde ele alınacaktır.

Sözlüklerle kümeler benzer sentakslarla oluşturulmaktadır. Ancak sözlüklere kümelerden daha fazla gereksinim
duyulmaktadır. Bu nedenle boş küme parantezinin boş küme değil boş sözlük belirtmesinin daha anlamlı olduğu
düşünülmüştür. Örneğin:

.. code-block:: pycon

    >>> d = {}
    >>> type(d)
    <class 'dict'>

Kümeler ``set`` isimli sınıfla temsil edilmektedir. Boş bir küme ``set`` fonksiyonunun argümansız çağrılmasıyla
oluşturulabilmektedir. Örneğin:

.. code-block:: pycon

    >>> s = set()
    >>> type(s)
    <class 'set'>
    >>> s
    set()
    >>> len(s)
    0

.. code-block:: python

    a = {}

    print(a, type(a))       # {} <class 'dict'>

    s = set()
    print(s, type(s))       # set() <class 'set'>

set Fonksiyonuna Dolaşılabilir Nesne Verilmesi
----------------------------------------------

``set`` fonksiyonu da tıpkı ``list`` ve ``tuple`` fonksiyonlarında olduğu gibi argüman olarak bizden dolaşılabilir
bir nesne alıp o nesneyi dolaşarak o değerlerden bir küme oluşturabilmektedir. Örneğin:

.. code-block:: pycon

    >>> a = [1, 2, 1, 4, 8, 2, 5, 8, 1]
    >>> s = set(a)
    >>> s
    {1, 2, 4, 5, 8}

Örneğin:

.. code-block:: pycon

    >>> s = set('ankara')
    >>> s
    {'n', 'a', 'k', 'r'}

.. code-block:: python

    a = [10, 'ali', 'veli', 20]
    s = set(a)

    print(s)        # {10, 'ali', 20, 'veli'}

    s = set(range(10))
    print(s)        # {0, 1, 2, 3, 4, 5, 6, 7, 8, 9}

    s = set('ankara')
    print(s)        # {'r', 'k', 'a', 'n'}

Kümeler yinelenen elemanları atmak için iyi bir araç olabilmektedir.

Aşağıdaki örnekte klavyeden girilen bir yazıdaki farklı karakterlerin sayısı yazdırılmaktadır.

.. code-block:: python

    s = input('Bir yazı giriniz:')

    result = len(set(s))
    print(result)

Kümelerin Dolaşılması ve in Operatörü
-------------------------------------

Kümeler de *dolaşılabilir (iterable)* nesnelerdir. Bir kümeyi dolaştığımızda onun elemanlarını elde ederiz. Ancak
elemanların hangi sırada elde edileceği hakkında bir belirleme yapılmamıştır. Yani biz kümeyi dolaştığımızda onun tüm
elemanlarını elde ederiz, ancak sırası konusunda bir garanti verilmemektedir. Örneğin:

.. code-block:: pycon

    >>> s = {'ali', 'ankara', 12, 5, 'istanbul'}
    >>> a = list(s)
    >>> a
    ['istanbul', 'ali', 5, 'ankara', 12]

.. code-block:: python

    s = {'ankara', 10, 20.5, False}
    a = list(s)

    print(a)        # listedeki sıra herhangi bir biçimde olabilir

Bir elemanın küme içerisinde olup olmadığının belirlenmesi için yine ``in`` ve ``not in`` operatörleri
kullanılmaktadır. Genel olarak kümeler gibi veri yapıları arka planda *hash tabloları (hash tables)* ya da *ikili
ağaç (binary trees)* denilen algoritmik veri yapılarıyla gerçekleştirilmektedir. Örneğin CPython yorumlayıcısında
kümeler *hash tabloları* ile gerçekleştirilmiştir. Bu veri yapıları özellikle algoritmik aramalarda en çok tercih
edilen veri yapılarındandır. Bu nedenle kümelerde *var mı yok mu* testi listeler ve demetlere göre çok daha hızlı
yapılabilmektedir. Çok sayıda elemandan oluşan toplulukta ``in`` ve ``not in`` operatörleriyle *var mı yok mu* testi
yapacaksak listeleri ve demetleri değil kümeleri tercih etmeliyiz. Az sayıda eleman için böyle bir hız farkı anlamlı
değildir. Listeler ve demetlerde *var mı yok mu* testi ancak *sıralı arama (sequential search)* denilen yöntemle
yapılabilmektedir. Bunun ise zaman maliyeti yüksektir. (Örneğin 1,000,000 elemandan oluşan bir listede bir elemanın
olup olmadığını belirlemek için ortalama 500,000 karşılaştırmanın yapılması gerekir.)

.. code-block:: python

    s = {'ankara', 10, 20.5, False}

    result = 10 in s
    print(result)       # True

    result = 10 not in s
    print(result)       # False

Kümelerin Elemanlarının Hash'lenebilir Olması
---------------------------------------------

``set`` nesnesinden hash tablosu oluşturabilmek için ``set`` elemanlarının *hashlenebilir (hashable)* olması
gerekmektedir. Temel türlerin hash'lenebilir olduğunu, listelerin hash'lenebilir olmadığını anımsayınız. Yine
anımsayacağınız gibi eğer bir demetin tüm elemanları hash'lenebilir ise demet de hash'lenebilir bir nesnedir. Bu
durumda bir liste bir kümenin elemanı yapılamamaktadır. Ayrıca kümelerin kendisi de hash'lenebilir değildir. Bu
nedenle kümenin bir elemanı bir küme de olamaz. Eğer biz bir kümeye eleman olarak bir liste ya da küme eklemeye
çalışırsak bu durumda exception (``TypeError``) oluşur. Örneğin:

.. code-block:: pycon

    >>> s = {1, (2, 3), 'ankara', 12.3}
    >>> s
    {(2, 3), 1, 'ankara', 12.3}
    >>> k = {'ankara', [1, 2, 3], 'izmir'}
    Traceback (most recent call last):
    File "<stdin>", line 1, in <module>
    TypeError: unhashable type: 'list'
    >>> m = {'ali', 12, {'veli', 'selami'}}
    Traceback (most recent call last):
    File "<stdin>", line 1, in <module>
    TypeError: unhashable type: 'set'

Anımsanacağı gibi bir liste (ve küme) hiçbir zaman hash'lenebilir değildir. Ancak demetler *eğer onların elemanları
hash'lenebilir ise* hash'lenebilir olmaktadır. Yani örneğin bir demetin elemanı bir liste ise artık o demet
hash'lenebilir olmaz:

.. code-block:: pycon

    >>> s = {1, (2, 3, [4, 5]), 6}
    Traceback (most recent call last):
    File "<stdin>", line 1, in <module>
    TypeError: unhashable type: 'list'

Bir elemanın bir kümede olup olmadığına ``==`` karşılaştırmasıyla karar verilmektedir. Aşağıdaki eşitlik
karşılaştırmalarının geçerli ve ``True`` değeri verdiğine dikkat ediniz:

.. code-block:: pycon

    >>> 1 == True
    True
    >>> 1.0 == 1
    True

Dolayısıyla ``bool`` bir değer bir küme elemanı yapılırken eşitlik karşılaştırması yapılacağı için dikkatli olmak
gerekir. Örneğin:

.. code-block:: pycon

    >>> s = {1, 'ali', True}
    >>> s
    {1, 'ali'}

Aynı durum ``float`` ve ``int`` nesneler için de benzer biçimde söz konusudur:

.. code-block:: pycon

    >>> s = {1.0, 'ali', 1}
    >>> s
    {1.0, 'ali'}

Kümelere Eleman Ekleme
----------------------

Kümeler değiştirilebilir (mutable) türlerdir. Yani biz bir ``set`` nesnesi içerisindeki değeri kümeden
çıkartabiliriz, yeni bir değeri kümeye ekleyebiliriz.

add Metodu
~~~~~~~~~~

``set`` sınıfının ``add`` isimli metodu tek bir elemanı kümeye eklemek için kullanılmaktadır. Örneğin:

.. code-block:: pycon

    >>> s = {'ali', 'veli', 10, 20}
    >>> s.add('istanbul')
    >>> s
    {'istanbul', 'ali', 10, 20, 'veli'}

Anımsanacağı gibi listelerde tek bir elemanın eklenmesi ``append`` isimli metotla yapılıyordu. ``append`` sözcüğü
*sona ekleme* anlamında listeler için daha uygun olabilir. Ancak kümelerde *sona ekleme* diye bir kavram olmadığı
için ``append`` ismi yerine ``add`` ismi tercih edilmiştir.

.. code-block:: python

    s = {10, 20, 30, 40, 50}

    s.add(60)
    print(s)        # {50, 20, 40, 10, 60, 30}

    s.add((100, 200, 300))

    print(s)        # {50, 20, (100, 200, 300), 40, 10, 60, 30}

update Metodu
~~~~~~~~~~~~~

Bir grup elemanı kümeye tek hamlede eklemek için ``update`` metodu kullanılmaktadır. (Bu metodu mantıksal olarak
listelerdeki ``extend`` metoduna benzetebiliriz. Tabii ``extend`` sona ekleme yapmaktadır. Kümelerde sıra olmadığına
göre ``update`` metodu sona ekleme yapmaz ekleme yapar.) ``update`` metodu *dolaşılabilir bir nesneyi* parametre olarak
alır. Nesneyi dolaşarak elde edilen değerleri kümeye ekler. Örneğin:

.. code-block:: pycon

    >>> s = {'ali', 10, 'veli', 'istanbul'}
    >>> s.update([30, 'izmir', 'selami'])
    >>> s
    {'istanbul', 'selami', 'ali', 10, 'izmir', 'veli', 30}
    >>> s.update('sakarya')
    >>> s
    {'istanbul', 's', 'selami', 'ali', 'r', 'y', 10, 'a', 'izmir', 'k', 'veli', 30}

.. code-block:: python

    s = {10, 20, 30, 40, 50}

    print(s)        # {50, 20, 40, 10, 30}

    s.update((100, 200, 300))

    print(s)        # {50, 20, 100, 40, 10, 300, 30, 200}

    s.update('ankara')

    print(s)        # {200, 10, 'a', 'k', 20, 30, 'n', 100, 'r', 40, 300, 50}

Tabii daha önceden de belirttiğimiz gibi zaten var olan bir elemanın yeniden kümeye eklenmeye çalışılması bir
exception'a yol açmayacaktır. Örneğin:

.. code-block:: pycon

    >>> s = {10, 20, 30}
    >>> s.add(20)
    >>> s
    {10, 20, 30}

Kümelerden Eleman Silme
-----------------------

remove Metodu
~~~~~~~~~~~~~

Kümedeki bir elemanı silmek için ``remove`` metodu kullanılmaktadır. ``remove`` ile silinecek eleman kümede yoksa
exception (``KeyError``) oluşmaktadır. Örneğin:

.. code-block:: pycon

    >>> s = {'ali', 10, 'veli', 20}
    >>> s.remove(10)
    >>> s
    {'veli', 20, 'ali'}
    >>> s.remove('sacit')
    Traceback (most recent call last):
    File "<stdin>", line 1, in <module>
    KeyError: 'sacit'

discard Metodu
~~~~~~~~~~~~~~

Kümelerden eleman silmek için ``discard`` isimli bir metot da bulunmaktadır. ``discard`` metodu silinmek istenen
eleman yoksa exception oluşturmaz. Sadece silme işlemini yapmaz. ``remove`` metodundan tek farkı budur. Örneğin:

.. code-block:: pycon

    >>> s = {10, 'ali', 20, 'veli'}
    >>> s.discard('veli')
    >>> s
    {'ali', 10, 20}
    >>> s.discard('can')
    >>> s
    {'ali', 10, 20}

pop Metodu
~~~~~~~~~~

``set`` sınıfında eleman silme ile ilgili ``pop`` isimli bir metot da vardır. Ancak ``set`` sınıfının ``pop`` isimli
metodu parametresizdir. Bu metot her çağrıldığında kümeden gelişigüzel bir elemanı siler ve sildiği elemanı bize geri
dönüş değeri olarak verir. Ancak küme boşsa exception (``KeyError``) oluşmaktadır. Örneğin:

.. code-block:: pycon

    >>> s = {'ali', 10, 'selami', 5}
    >>> s.pop()
    10
    >>> s.pop()
    'selami'
    >>> s
    {5, 'ali'}
    >>> s.pop()
    5
    >>> s
    {'ali'}
    >>> s.pop()
    'ali'
    >>> s
    set()
    >>> s.pop()
    Traceback (most recent call last):
    File "<stdin>", line 1, in <module>
    KeyError: 'pop from an empty set'

.. code-block:: python

    s = {10, 'ali', 20, 'veli'}

    val = s.pop()
    print(val)

    val = s.pop()
    print(val)

    val = s.pop()
    print(val)

    val = s.pop()
    print(val)

    print(s)        # set()

Kümelerde eleman silme işlemi listelere göre çok daha hızlı yapılmaktadır. Listelerde bir eleman silme işleminde
listenin elemanlarının kaydırılması (shrink edilmesi) gerekmektedir. Halbuki kümelerde böyle bir kaydırma
yapılmadan çok hızlı bir biçimde eleman silinebilmektedir. Hash tablolarında eleman silme işlemi çok hızlı
yapılmaktadır.

clear Metodu
~~~~~~~~~~~~

``set`` sınıfının ``clear`` metodu kümedeki tüm elemanları silmek için kullanılmaktadır. Metot parametreye sahip
değildir. Örneğin:

.. code-block:: pycon

    >>> s = set(range(10))
    >>> s
    {0, 1, 2, 3, 4, 5, 6, 7, 8, 9}
    >>> s.clear()
    >>> s
    set()

.. code-block:: python

    s = {10, 'ali', 20, 'veli'}

    print(s)        # {10, 'ali', 20, 'veli'}

    s.clear()

    print(s)        # set()

Kümelerin Kopyalanması
----------------------

``set`` sınıfının ``copy`` isimli metodu kümenin bir kopyasını oluşturmak için kullanılmaktadır. Tabii buradaki
kopyalama da aslında yine *sığ kopyalama (shallow copy)* biçiminde yapılmaktadır. Yani aslında küme elemanları da
asıl nesnelerin adreslerini tutmaktadır. Dolayısıyla kopyalamada aslında adresler kopyalanmaktadır. Asıl nesneler
kopyalanmamaktadır. Örneğin:

.. code-block:: pycon

    >>> s = set(range(10))
    >>> s
    {0, 1, 2, 3, 4, 5, 6, 7, 8, 9}
    >>> s.clear()
    >>> s
    set()
    >>> s = set(range(10))
    >>> s
    {0, 1, 2, 3, 4, 5, 6, 7, 8, 9}
    >>> k = s.copy()
    >>> k
    {0, 1, 2, 3, 4, 5, 6, 7, 8, 9}
    >>> id(s)
    2567818069376
    >>> id(k)
    2567817420576

.. code-block:: python

    s = {10, 'ali', 20, 'veli'}
    k = s.copy()

    print(s)            # {10, 'ali', 20, 'veli'}
    print(k)            # {10, 'ali', 20, 'veli'}

    s.add(100)

    print(s)            # {100, 'ali', 10, 20, 'veli'}
    print(k)            # {10, 'ali', 20, 'veli'}

Biz bir ``set`` değişkenini başka bir değişkene atarsak iki farklı değişken aslında aynı nesneyi gösteriyor
durumda olur. Bu durum bir kopyalama anlamına gelmemektedir. Örneğin:

.. code-block:: pycon

    >>> s = set(range(10))
    >>> s
    {0, 1, 2, 3, 4, 5, 6, 7, 8, 9}
    >>> k = s
    >>> k
    {0, 1, 2, 3, 4, 5, 6, 7, 8, 9}
    >>> id(s)
    2567818070048
    >>> id(k)
    2567818070048
    >>> s.add(100)
    >>> s
    {0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 100}
    >>> k
    {0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 100}

.. code-block:: python

    s = {10, 'ali', 20, 'veli'}
    k = s

    print(s, id(s))            # {'ali', 10, 20, 'veli'} 2594897135872
    print(k, id(k))            # {'ali', 10, 20, 'veli'} 2594897135872

    s.add(100)

    print(s)            # {100, 'ali', 10, 20, 'veli'}
    print(k)            # {100, 'ali', 10, 20, 'veli'}

Küme İşlemleri
--------------

Kesişim
~~~~~~~

İki kümenin ortak elemanlarının bulunması işlemine *kesişim (intersection)* denilmektedir. Kesişim işlemi ``set``
sınıfının ``intersection`` metoduyla ya da ``&`` operatörüyle yapılabilmektedir. ``a`` ve ``b`` iki küme olmak
üzere:

.. code-block:: python

    c = a.intersection(b)

işlemi ile

.. code-block:: python

    c = a & b

işlemi aynı sonucu verecektir. Ancak arada şöyle bir farklılık vardır: ``&`` operatöründe sağ taraftaki operand
yalnızca ``set`` ya da ileride görecek olduğumuz ``frozenset`` türünden olmak zorundadır. Ancak ``intersection``
metodunun parametresi herhangi bir dolaşılabilir nesne olabilir. ``intersection`` metodunda parametre olarak verilen
dolaşılabilir nesne dolaşılıp elde edilen değerler sanki bir kümeymiş gibi kesişim işlemine sokulmaktadır. Örneğin:

.. code-block:: pycon

    >>> s = {'ali', 10, 'veli', 'eskişehir'}
    >>> k = {10, 'eskişehir', 'adana', 20}
    >>> result = s.intersection(k)
    >>> result
    {10, 'eskişehir'}
    >>> result = s.intersection(['ali', 'adana', 'eskişehir'])
    >>> result
    {'ali', 'eskişehir'}
    >>> result = s & k
    >>> result
    {10, 'eskişehir'}

.. code-block:: python

    a = {10, 'ali', 20, 'veli', 'selami', 30}
    b = {30, 'veli', 'ayşe', 40, 20, 'fatma'}

    c = a & b
    print(c)        # {'veli', 20, 30}

    c = a.intersection(b)
    print(c)        # {'veli', 20, 30}

    x = [10, 'ali', 100, 200, 'sibel']

    c = a.intersection(x)       # parametre dolaşılabilir nesne olabilir
    print(c)                    # {10, 'ali'}

Aşağıdaki örnekte klavyeden (stdin dosyasından) iki sözcük okunmuştur. Bu iki sözcüğün ortak karakterleri ekrana
yazdırılmıştır.

.. code-block:: python

    word1 = input('Bir sözcük giriniz:')
    word2 = input('Bir sözcük daha giriniz:')

    s = set(word1)

    result = s.intersection(word2)
    print(result)

Aynı örnek aşağıdaki gibi de yapılabilirdi.

.. code-block:: python

    word1 = input('Bir sözcük giriniz:')
    word2 = input('Bir sözcük daha giriniz:')

    result = set(word1) & set(word2)
    print(result)

Aslında ``intersection`` metodunda biz birden fazla dolaşılabilir nesneyi de argüman olarak verebiliriz. Bu durumda
sol taraftaki nesneyle argüman olarak verilmiş dolaşılabilir nesnelerin kesişimleri bulunmaktadır. Örneğin:

.. code-block:: pycon

    >>> s = {'ali', 'veli', 'selami', 'ayşe', 'fatma'}
    >>> k = ['ali', 'fatma', 'hüseyin', 'ayşe']
    >>> m = ['ayşe', 'ali', 'fatma', 'can']
    >>> result = s.intersection(k, m)
    >>> result
    {'ali', 'ayşe', 'fatma'}

Biz aslında ``s.intersection(k, m)`` işlemiyle ``s``, ``k`` ve ``m``'nin kesişimlerini bulmuş olduk. Yani yapmaya
çalıştığımız şey ``s & k & m`` ile aynıdır.

Birleşim
~~~~~~~~

İki kümenin birleşimi ``|`` operatörü ile ya da ``set`` sınıfının ``union`` metodu ile elde edilebilmektedir. Burada
da yine ``|`` operatörünün sağ tarafındaki operand ``set`` ya da ``frozenset`` türünden olabilir. Ancak ``union``
metodunun parametresi herhangi bir dolaşılabilir nesne olabilir. Yine ``union`` metoduna birden fazla dolaşılabilir
nesneyi argüman olarak verebiliriz. Örneğin:

.. code-block:: pycon

    >>> s = {'ali', 'veli', 'selami', 'ayşe', 'fatma'}
    >>> k = {'ali', 'can', 'veli', 'hüseyin', 'sibel'}
    >>> result = s.union(k)
    >>> result
    {'veli', 'fatma', 'sibel', 'can', 'ayşe', 'ali', 'hüseyin', 'selami'}
    >>> result = s | k
    >>> result
    {'veli', 'fatma', 'sibel', 'can', 'ayşe', 'ali', 'hüseyin', 'selami'}
    >>> result = s.union(['kaan', 'ali', 'sacit'])
    >>> result
    {'veli', 'kaan', 'ayşe', 'fatma', 'ali', 'selami', 'sacit'}
    >>> result = s.union(['kaan', 'ali', 'sacit'], ['umut', 'şükran'])
    >>> result
    {'veli', 'şükran', 'fatma', 'kaan', 'ali', 'sacit', 'umut', 'ayşe', 'selami'}

.. code-block:: python

    a = {10, 'ali', 20, 'veli', 'selami', 30}
    b = {30, 'veli', 'ayşe', 40, 20, 'fatma'}

    c = a | b
    print(c)                    # {'ayşe', 'veli', 40, 10, 'selami', 20, 'fatma', 30, 'ali'}

    c = a.union(b)
    print(c)                    # {'ayşe', 'veli', 40, 10, 'selami', 20, 'fatma', 30, 'ali'}

    x = [10, 'ali', 100, 200, 'sibel']

    c = a.union(x)              # parametre dolaşılabilir nesne olabilir
    print(c)                    # {200, 10, 20, 'sibel', 'ali', 30, 'veli', 100, 'selami'}

    c = a.union('ankara')
    print(c)                    # {'k', 10, 20, 'a', 'ali', 30, 'n', 'veli', 'r', 'selami'}

Fark
~~~~

İki kümenin farkı ``-`` operatörü ile ya da ``difference`` metodu ile elde edilebilir. Yine diğerlerinde olduğu gibi
``-`` operatörünün sağ tarafındaki operand ``set`` ya da ``frozenset`` türünden olmak zorundadır. Ancak
``difference`` metodunun parametresi herhangi bir dolaşılabilir nesne olabilir. Örneğin:

.. code-block:: pycon

    >>> s = {'ali', 'veli', 'selami', 'ayşe', 'fatma'}
    >>> k = {'ali', 'sacit', 'fatma', 'hüseyin', 'bora'}
    >>> result = s - k
    >>> result
    {'selami', 'ayşe', 'veli'}
    >>> result = s.difference(k)
    >>> result
    {'veli', 'ayşe', 'selami'}

Yine ``difference`` metodunda birden fazla dolaşılabilir nesne argüman olarak verilebilir.

.. code-block:: python

    a = {10, 'ali', 20, 'veli', 'selami', 30}
    b = {30, 'veli', 'ayşe', 40, 20, 'fatma'}

    c = a - b
    print(c)            # {'selami', 10, 'ali'}

    c = a.difference(b)
    print(c)            # {'selami', 10, 'ali'}

    x = [10, 'ali', 'selami']
    c = a.difference(x)

    print(c)            # {'veli', 20, 30}

Küme İşlemlerinin Devamı, frozenset ve Sözlükler
================================================

Exor (Simetrik Fark) İşlemi
---------------------------

İki kümenin ortak olmayan elemanlarının elde edilmesine *exor* işlemi denilmektedir. Exor işlemi ``^`` operatörü ile
ya da ``symmetric_difference`` isimli metotla yapılmaktadır. Yine ``^`` operatörünün sağ tarafındaki operand ``set``
ya da ``frozenset`` türünden olabilir. Ancak ``symmetric_difference`` metodunun parametresi herhangi bir dolaşılabilir
nesne türünden olabilmektedir. Örneğin:

.. code-block:: pycon

    >>> s = {'ali', 'veli', 'selami', 'ayşe', 'fatma'}
    >>> s
    {'veli', 'ayşe', 'fatma', 'ali', 'selami'}
    >>> k = {'hüseyin', 'ali', 'sacit', 'selami'}
    >>> k
    {'ali', 'hüseyin', 'selami', 'sacit'}
    >>> result = s ^ k
    >>> result
    {'veli', 'fatma', 'sacit', 'ayşe', 'hüseyin'}
    >>> result = s.symmetric_difference(['ali', 'jale', 'mahmut'])
    >>> result
    {'veli', 'fatma', 'jale', 'mahmut', 'ayşe', 'selami'}

``symmetric_difference`` metodunda argüman olarak tek bir dolaşılabilir nesne verilebilmektedir.

.. code-block:: python

    a = {10, 'ali', 20, 'veli', 'selami', 30}
    b = {30, 'veli', 'ayşe', 40, 20, 'fatma'}

    c = a ^ b
    print(c)        # {'ayşe', 40, 10, 'selami', 'fatma', 'ali'}

    c = a.symmetric_difference(b)
    print(c)        # {'ayşe', 40, 10, 'selami', 'fatma', 'ali'}

    x = 'ali', 10, 20, 'ayşe'

    c = a.symmetric_difference(x)
    print(c)        # {'ayşe', 'veli', 'selami', 30}

update'li Küme İşlemleri
------------------------

Yukarıda görmüş olduğumuz temel küme işlemlerinin ``update``'li versiyonları da vardır. Bunlar aşağıda
listelenmiştir:

.. code-block:: text

    a &= b ya da a.intersection_update(b)
    a |= b ya da a.update(b)
    a -= b ya da a.difference_update(b)
    a ^= b ya da a.symmetric_difference_update(b)

Burada yine operatör versiyonlarının sağ tarafındaki operand ``set`` ya da ``frozenset`` türünden olmak zorundadır.
Metot biçimlerinin parametreleri ise herhangi bir dolaşılabilir nesne olabilmektedir. Yine metotlu versiyonlarda
``symmetric_difference_update`` dışındaki metotlara birden fazla dolaşılabilir nesne argüman olarak
verilebilmektedir.

Yukarıdaki işlemlerde sonuç başka bir nesne olarak elde edilmemektedir. Sonuç soldaki nesne değiştirilerek elde
edilmektedir. Yani bu işlemler sonucunda yeni bir nesne yaratılmamaktadır. Örneğin:

.. code-block:: pycon

    >>> a = {10, 'ali', 20, 'veli', 'selami', 30}
    >>> b = {30, 'veli', 'ayşe', 40, 20, 'fatma'}
    >>> id(a)
    4373858784
    >>> id(b)
    4373859008
    >>> a &= b
    >>> a
    {'veli', 20, 30}
    >>> id(a)
    4373858784

Burada aslında ``a |= b`` işlemi ile ``a.update(b)`` işlemi aynıdır. Bu nedenle ``union_update`` isimli bir metot
yoktur. Bu işlem zaten ``update`` metoduyla yapılmaktadır.

.. code-block:: python

    c = a.intersection(b)

işleminde ``a`` ve ``b`` değişmemektedir. Bu işlemden yeni bir ``set`` nesnesi elde edilmektedir. Halbuki örneğin:

.. code-block:: python

    a.intersection_update(b)

Burada ``a`` nesnesi artık ``a`` ve ``b``'nin kesişimlerinden oluşan bir küme haline gelmektedir. Bu işlemden yeni bir
küme elde edilmemektedir.

Alt Küme ve Üst Küme İşlemleri
------------------------------

Bir ``a`` kümesinin tüm elemanları ``b`` kümesinde varsa *a kümesi b kümesinin bir alt kümesidir (subset)*. Alt küme
işleminin tersine *üst küme (superset)* denilmektedir. Öz alt küme (proper subset) kendisi dahil olmayan alt kümedir.
Her küme kendisinin bir alt kümesidir ancak öz alt kümesi değildir. Benzer biçimde her küme kendisinin bir üst
kümesidir ancak öz üst kümesi değildir.

Bir kümenin diğer bir kümenin alt kümesi olup olmadığı ``<=`` operatörü ile ya da ``issubset`` metodu ile
belirlenir. Yine ``<=`` operatöründe sağ taraftaki operand ``set`` ya da ``frozenset`` türünden olabilir. Ancak
``issubset`` metodunda parametre herhangi bir dolaşılabilir sınıf türünden olabilir. Üst küme kontrolü de ``>=`` ya da
``issuperset`` metoduyla yapılabilmektedir. Benzer biçimde ``>=`` operatörünün sol tarafındaki ve sağ tarafındaki
nesneler ``set`` ya da ``frozenset`` türünden olmak zorundadır. Ancak ``issuperset`` metodunun parametresi herhangi
bir dolaşılabilir nesne olabilir.

Öz alt küme ve öz üst küme işlemleri için metotlar yoktur. Bu işlemler yalnızca ``<`` operatörü ve ``>`` operatörü
ile yapılabilmektedir. Örneğin:

.. code-block:: pycon

    >>> s = {'ali', 'veli', 'selami', 'ayşe', 'fatma'}
    >>> k = {'ali', 'veli', 'selami'}
    >>> result = k < s
    >>> result
    True
    >>> result = s < s
    >>> result
    False
    >>> result = s <= s
    >>> result
    True

.. code-block:: python

    a = {10, 20, 30, 40, 50}
    b = {10, 40}

    result = b < a
    print(result)           # True

    result = a < a
    print(result)           # False

    result = a <= a
    print(result)           # True

    result = a > b
    print(result)           # True

    result = a.issubset(range(10, 100, 10))
    print(result)           # True

Ayrık Kümeler
-------------

İki kümenin hiçbir ortak elemanı yoksa bu iki kümeye *ayrık kümeler (disjoint sets)* denilmektedir. Ayrıklık
kontrolü ``set`` sınıfının ``isdisjoint`` metodu ile yapılmaktadır. Bu metodun parametresi herhangi bir dolaşılabilir
nesne olabilir. Disjoint işleminin bir operatör karşılığı yoktur. Tabii işlem ``s & k == set()`` biçiminde de
yapılabilir. Örneğin:

.. code-block:: pycon

    >>> s = {'ali', 'veli', 'selami', 'ayşe', 'fatma'}
    >>> k = {'hasan', 'hüseyin', 'kazım'}
    >>> s.isdisjoint(k)
    True

.. code-block:: python

    a = {10, 20, 30, 40, 50}
    b = {100, 200}

    result = a.isdisjoint(b)
    print(result)       # True

frozenset Sınıfı
----------------

Python'da *seyrek kullanılan* ``set`` sınıfının değiştirilemez (immutable) biçimi olan ``frozenset`` isimli bir sınıf
da vardır. Nasıl ``tuple`` sınıfı ``list`` sınıfının değiştirilemez biçimi gibiyse ``frozenset`` sınıfı da ``set``
sınıfının değiştirilemez biçimi gibidir. ``set`` sınıfı ile ``frozenset`` sınıfı arasındaki farklılıklar
şunlardır:

1\) ``frozenset`` sınıfı değiştirilebilir olmadığı için onun ``add`` gibi, ``update`` gibi, ``intersection_update``
gibi, ``remove`` gibi metotları yoktur. Ancak değiştirme işlemi yapmayan metotları ``set`` sınıfı ile aynıdır.

2\) ``frozenset`` sınıfında ``&=``, ``|=``, ``^=``, ``-=`` gibi operatörler soldaki nesne üzerinde işlem yapmazlar.
Yeni nesne yaratırlar. Yani örneğin ``a |= b`` işlemi tamamen ``a = a | b`` işlemi ile eşdeğerdir.

3\) ``frozenset`` elemanları eğer hash'lenebilir ise ``frozenset`` nesnesi de hash'lenebilir durumdadır.

Bir ``frozenset`` nesnesi küme parantezleriyle yaratılamaz. Ancak ``frozenset`` fonksiyonu ile yaratılabilir. Bu
fonksiyon diğer built-in veri yapılarında olduğu herhangi bir dolaşılabilir nesneyi parametre olarak
alabilmektedir. Örneğin:

.. code-block:: pycon

    >>> fs = frozenset(['ali', 'veli', 'selami', 'ayşe', 'fatma'])
    >>> fs
    frozenset({'veli', 'fatma', 'ayşe', 'ali', 'selami'})

.. code-block:: python

    fs = frozenset([1, 'ali', 'selami', 2])
    print(fs)

    print(len(fs))

``set`` ile ``frozenset`` nesneleri ``|``, ``&``, ``-``, ``^`` işlemlerine sokulabilmektedir. Bu durumda işlemin
sonucu soldaki operandın türüne bağlıdır. Eğer soldaki operand ``set`` türündense sonuç ``set`` türünden,
``frozenset`` türündense sonuç ``frozenset`` türünden olur. Tabii bunların metot karşılıklarında her zaman sonuç
metodun çağrıldığı nesnenin türünden olmaktadır. Başka bir deyişle yukarıdaki operatör işlemlerinde sol taraftaki ya
da sağ taraftaki operand ``set`` ya da ``frozenset`` olabilmektedir. Ancak işlemin sonucu her zaman sol taraftaki
operand türünden olur. Örneğin (sembolik biçimde yazıyoruz):

.. code-block:: text

    set & frozenset => set
    frozenset & set => frozenset
    frozenset & frozenset => frozenset

Örneğin:

.. code-block:: pycon

    >>> fs = frozenset(['ali', 'veli', 'selami', 'ayşe', 'fatma'])
    >>> s = {'ali', 'sacit', 'veli'}
    >>> result = fs & s
    >>> result
    frozenset({'ali', 'veli'})
    >>> result = s & fs
    >>> result
    {'ali', 'veli'}

.. code-block:: python

    fs = frozenset([1, 'ali', 'selami', 2])
    s = {1, 'sibel', 10, 'veli'}

    result = fs & s
    print(result, type(result))     # frozenset({1}) <class 'frozenset'>

    result = s & fs
    print(result, type(result))     # {1} <class 'set'>

Yukarıda da belirttiğimiz gibi ``frozenset`` sınıfında ``&=``, ``|=``, ``^=``, ``-=`` gibi işlemlerde bir update
yapılmamaktadır. Örneğin:

.. code-block:: pycon

    >>> fs = frozenset(['ali', 'veli', 'selami'])
    >>> id(fs)
    1525529415904
    >>> s = {'ali', 'ayşe', 'veli'}
    >>> fs |= s
    >>> fs
    frozenset({'ayşe', 'ali', 'selami', 'veli'})
    >>> id(fs)
    1525529416800
    >>> id(s)
    1525529417024
    >>> s |= fs
    >>> s
    {'ayşe', 'ali', 'selami', 'veli'}
    >>> id(s)
    1525529417024

Kümenin bir elemanı küme olamaz. Çünkü kümeler hash'lenebilir değildir. Ancak kümenin bir elemanı ``frozenset``
olabilir. Çünkü ``frozenset`` hash'lenebilir biçimdedir. Örneğin:

.. code-block:: pycon

    >>> s = {1, 2, {3, 4}, 5}
    Traceback (most recent call last):
    File "<stdin>", line 1, in <module>
    TypeError: unhashable type: 'set'
    >>> s = {1, 2, frozenset({3, 4}), 5}
    >>> s
    {frozenset({3, 4}), 1, 2, 5}

Anımsanacağı gibi bir demetin elemanı bir liste olabiliyordu. Ancak bir ``frozenset``'in elemanlarının hash'lenebilir
olması gerekmektedir. Örneğin:

.. code-block:: pycon

    >>> fs = frozenset([[1, 2, 3], 4, 5])
    Traceback (most recent call last):
    File "<stdin>", line 1, in <module>
    TypeError: unhashable type: 'list'

.. code-block:: python

    s = {10, frozenset((20, 30)), 40}

    print(s)        # {40, 10, frozenset({20, 30})}

Sözlükler (dict)
----------------

Sözlükler (dictionaries) *anahtar-değer* çiftlerini tutan, anahtar verildiğinde değerin hızlı bir biçimde
bulunmasını sağlayan veri yapılarıdır. Sözlükler hızlı aramayı mümkün hale getirmek için özel algoritmik yöntemler
kullanılarak gerçekleştirilmektedir. Programlama dillerinde sözlükler genellikle *hash tabloları (hash tables)*,
*dengelenmiş ikili ağaçlar (balanced binary tree)* ve *sıralı diziler (sorted arrays)* biçiminde
gerçekleştirilebilmektedir. CPython gerçekleştiriminde sözlükler tıpkı kümelerde olduğu gibi *hash tabloları*
yoluyla gerçekleştirilmiştir.

Sözlükler yine küme parantezleri kullanılarak yaratılırlar. Ancak küme parantezlerinin içerisi *anahtar: değer*
çiftlerinden oluşturulmaktadır. Sözlük yaratma işleminin genel biçimi şöyledir:

.. code-block:: text

    { anahtar: değer, anahtar: değer, anahtar: değer, ...}

Burada sözlüklerin küme parantezleri içerisinde anahtardan sonra ``':'`` ile değer belirtilerek yaratıldığını
görüyorsunuz. Örneğin:

.. code-block:: pycon

    >>> d = {'ankara': 6, 'istanbul': 34, 'eskişehir': 26, 'izmir': 35, 'denizli': 20}
    >>> d
    {'ankara': 6, 'istanbul': 34, 'eskişehir': 26, 'izmir': 35, 'denizli': 20}

.. code-block:: python

    d = {'ali': 100, 'veli': 200, 'selami': 300, 'ayşe': 1000, 'fatma': 400}

    print(d)         # {'ali': 100, 'veli': 200, 'selami': 300, 'ayşe': 1000, 'fatma': 400}
    print(type(d))   # <class 'dict'>

Sözlükler ``dict`` isimli sınıfla temsil edilmiştir. Örneğin:

.. code-block:: pycon

    >>> d = {10: 'ali', 20: 'veli', 30: 'selami', 40: 'ayşe', 50: 'fatma'}
    >>> d
    {10: 'ali', 20: 'veli', 30: 'selami', 40: 'ayşe', 50: 'fatma'}
    >>> type(d)
    <class 'dict'>

Bir sözlüğü ``print`` fonksiyonu ile yazdırdığımızda sözlüğün bütün elemanları anahtar-değer çiftleri biçiminde
yazdırılmaktadır. Örneğin:

.. code-block:: pycon

    >>> print(d)
    {10: 'ali', 20: 'veli', 30: 'selami', 40: 'ayşe', 50: 'fatma'}

Sözlüklerde Anahtar ve Değer Türleri
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Sözlüklerde anahtarların hash'lenebilir olması gerekmektedir. Ancak değerler için böyle bir koşul yoktur. Dolayısıyla
anahtarlar ``int``, ``float``, ``str`` gibi türlerden olabilir. Ancak ``list`` ve ``set`` türlerinden olamaz.
Demetlerin ve ``frozenset`` nesnelerinin eğer elemanları hash'lenebilir ise hash'lenebilir olduğunu anımsayınız.
Örneğin:

.. code-block:: pycon

    >>> d = {'eskişehir': ['mihalıççık', 'sivrihisar', 'seyitgazi'], 'istanbul': ['şişli', 'pendik', 'ataşehir'],
    ...      'izmir': ['konak', 'gaziemir', 'karşıyaka']}

Burada ``d`` sözlüğünün anahtarları ``str`` türündendir. ``str`` türü de hash'lenebilir bir türdür. Ancak ``d``
sözlüğünün değerleri birer listedir. Değerlerin hash'lenebilir olması gerekmez. Yani sözlüklerin değerleri herhangi
bir türden olabilir.

Aşağıdaki örnekte sözlüğün anahtarının bir liste yapılamadığına dikkat ediniz.

.. code-block:: pycon

    >>> d = {[10, 20]: 100}
    Traceback (most recent call last):
    File "<stdin>", line 1, in <module>
    TypeError: unhashable type: 'list'

Görüldüğü gibi biz sözlüğün anahtarını hash'lenebilir olmayan bir türden yapmak istersek exception (``TypeError``)
oluşmaktadır.

Demetler hash'lenebilir olabildiği için sözlük anahtarı yapılabilmektedir. Örneğin:

.. code-block:: pycon

    >>> d = {(10, 20): 100}
    >>> d
    {(10, 20): 100}

Sözlüklerde anahtarlar ve değerler herhangi bir türden olabilirler (anahtarlar hash'lenebilir olmak zorundadır).
Anahtarların ve değerlerin aslında aynı sözlük içerisinde hep aynı türden olması gerekmemektedir. Örneğin:

.. code-block:: python

    d = {'ali': 100, 200: 'veli', 20: 30.2}

Bu sözlük geçerlidir. Ancak uygulamada anahtarların ve değerlerin tutarlı biçimde aynı türlerden olması fayda
sağlamaktadır. Bazen bir anahtar verildiğinde birden fazla değerin elde edilmesi istenebilir. Bu durumda değer bir
liste ya da demet nesnesi olabilir. Örneğin:

.. code-block:: python

    d = {'eskişehir': ['alpu', 'mihalıççık', 'seyitgazi'], 'ankara': ['keçiören', 'polatlı', 'çankaya'],
         'izmir': ['konak', 'buca', 'karşıyaka']}

Burada anahtarlar şehir isimlerinden değerler de onların ilçelerini belirten listelerden oluşmaktadır. Programcı bir
şehrin ismini verdiğinde onun ilçelerini hızlı bir biçimde elde etmek istemiş olabilir.

.. code-block:: python

    d = {'eskişehir': ['alpu', 'mihalıççık', 'seyitgazi'], 'ankara': ['keçiören', 'polatlı', 'çankaya'],
         'izmir': ['konak', 'buca', 'karşıyaka']}

    print(d)

Sözlüklerin kendisi de hash'lenebilir değildir. Dolayısıyla bir sözlük başka bir sözlüğe anahtar yapılamaz. Ancak bir
sözlüğün değeri bir sözlük olabilir. Örneğin:

.. code-block:: pycon

    >>> d = {'içanadolu': {'eskişehir': 26, 'konya': 42, 'ankara': 6}, 'ege': {'izmir': 35, 'aydın': 9},
    ...      'marmara': {'istanbul': 34, 'kocaeli': 41}}

Sabit ve Değişken Elemanlar
~~~~~~~~~~~~~~~~~~~~~~~~~~~

Listelerin, demetlerin, kümelerin ve sözlüklerin elemanları sabit olmak zorunda değildir. Elemanlar değişken olarak da
verilebilir. Python'da bu bağlamda sabitle değişken arasında bir farklılık yoktur. Biz bir sabit oluşturduğumuzda
zaten o sabit için önce bir nesne yaratılmakta sonra o nesnenin adresi kullanılmaktadır. Bunun doğrudan yapılmasıyla
dolaylı yapılması arasında bir farklılık yoktur. Örneğin:

.. code-block:: python

    a = [10, 20, 30]

Böyle bir liste nesnesi yaratıldığında listenin elemanları ``10``, ``20`` ve ``30`` değerlerinin tutulduğu ``int``
türden nesnelerin adreslerini tutmaktadır. Bu işlemin aşağıdakinden bir farkı yoktur:

.. code-block:: python

    x = 10
    y = 20
    z = 30
    a = [x, y, z]

Burada da liste elemanlarında yine ``10``, ``20``, ``30`` değerlerinin bulunduğu ``int`` türden nesnelerin adresleri
tutulmaktadır. Yani burada listenin ilk elemanında ``x`` değişkeninin içerisindeki adres, sonraki elemanında ``y``
değişkeninin içerisindeki adres ve sonraki elemanında da ``z`` değişkeninin içerisindeki adres bulunur. Örneğin:

.. code-block:: python

    x = 26
    d = {x: 'eskişehir'}

Burada aslında anahtar ``x`` değişkeninin içerisindeki adresteki nesnedir. Bunun aşağıdakinden bir farkı yoktur:

.. code-block:: python

    d = {26: 'eskişehir'}

Biz her ne kadar atama işlemini bir operatör gibi ele almış olsak da aslında Python'da atama işlemi bir operatör
değil deyim statüsündedir. Dolayısıyla aşağıdaki gibi bir işlem geçerli değildir:

.. code-block:: pycon

    >>> a = [x = 10 + 20, 20]
    File "<stdin>", line 1
        a = [x = 10 + 20, 20]
            ^^^^^^^^^^^
    SyntaxError: invalid syntax. Maybe you meant '==' or ':=' instead of '='?

Tabii walrus operatörü gerçekten atama işlemi yapıp değer üreten bir operatördür. Dolayısıyla aşağıdaki gibi bir
işlem geçerlidir:

.. code-block:: pycon

    >>> a = [x := 10, 20]
    >>> a
    [10, 20]
    >>> x
    10

dict Fonksiyonu ile Sözlük Yaratma
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Yukarıda da belirtildiği gibi sözlükler ``dict`` isimli sınıfla temsil edilmiştir. Tıpkı diğer temel veri yapılarına
ilişkin sınıflarda olduğu gibi ``dict`` fonksiyonu ile de sözlük nesnelerini yaratabiliriz. Örneğin boş bir sözlük
``dict()`` biçiminde yaratılabilir:

.. code-block:: pycon

    >>> d = dict()
    >>> d
    {}

Boş küme parantezleri de boş sözlük yaratmak için kullanılabilmektedir. Örneğin:

.. code-block:: pycon

    >>> d = {}
    >>> d
    {}

Boş küme parantezlerinin boş bir küme yaratmadığına boş bir sözlük yarattığına dikkat ediniz. Boş bir küme yaratmak
için mecburen ``set()`` çağrısı kullanılmaktadır:

.. code-block:: pycon

    >>> s = set()
    >>> s
    set()

.. code-block:: python

    d = dict()
    print(d)        # {}

    d = {}
    print(d)        # {}

``dict`` fonksiyonuna biz iki elemanlı dolaşılabilir nesnelerden oluşan dolaşılabilir bir nesneyi argüman olarak
verirsek, ``dict`` fonksiyonu bu nesneyi dolaşır. Her dolaşımda iki elemanlı bir dolaşılabilir nesne elde eder. O iki
elemanlı dolaşılabilir nesnenin ilk elemanı anahtar ikinci elemanı değer olacak biçimde bir sözlük nesnesi
oluşturur. Örneğin:

.. code-block:: pycon

    >>> a = [('ali', 10), ('veli', 20), ('selami', 30), ('ayşe', 40), ('fatma', 50)]
    >>> d = dict(a)
    >>> d
    {'ali': 10, 'veli': 20, 'selami': 30, 'ayşe': 40, 'fatma': 50}

Burada ``a`` nesnesi dolaşıldığında iki elemanlı dolaşılabilir nesneler elde edilecektir. İşte ``dict`` fonksiyonu
bunlardan sözlük yapmaktadır. Bu örnekte listenin elemanları birer demettir. Ancak önemli olan elemanların iki
elemanlı dolaşılabilir nesnelerden oluşmasıdır.

.. code-block:: pycon

    >>> a = (['ali', 10], ['veli', 20], ('selami', 30), ['ayşe', 40], ('fatma', 50))
    >>> d = dict(a)
    >>> d
    {'ali': 10, 'veli': 20, 'selami': 30, 'ayşe': 40, 'fatma': 50}

Ya da örneğin:

.. code-block:: pycon

    >>> a = (('ali', 10), ('veli', 20), ('selami', 30), ('ayşe', 40), ('fatma', 50))
    >>> d = dict(a)
    >>> d
    {'ali': 10, 'veli': 20, 'selami': 30, 'ayşe': 40, 'fatma': 50}

Örneğin:

.. code-block:: pycon

    >>> a = (['ali', 10], ['veli', 20], ['selami', 30], ('ayşe', 40), ['fatma', 50], 'ak', 'tk', 'xy', range(2))
    >>> d = dict(a)
    >>> d
    {'ali': 10, 'veli': 20, 'selami': 30, 'ayşe': 40, 'fatma': 50, 'a': 'k', 't': 'k', 'x': 'y', 0: 1}

Dolaşılabilir nesnenin elemanlarının iki elemandan daha fazla eleman içeren dolaşılabilir nesne olması durumu geçerli
değildir. Bu durumda exception (``ValueError``) oluşmaktadır. Örneğin:

.. code-block:: pycon

    >>> d = dict([('ali', 10), ('veli', 20, 30)])
    Traceback (most recent call last):
    File "<stdin>", line 1, in <module>
    ValueError: dictionary update sequence element #1 has length 3; 2 is required

.. code-block:: python

    a = [('ali', 10), ('veli', 20), ('selami', 30), ('ayşe', 40), ('fatma', 50)]

    d = dict(a)
    print(d)        # {'ali': 10, 'veli': 20, 'selami': 30, 'ayşe': 40, 'fatma': 50}

    a = [['ali', 10], ['veli', 20], ['selami', 30], ['ayşe', 40], ['fatma', 50]]

    d = dict(a)
    print(d)        # {'ali': 10, 'veli': 20, 'selami': 30, 'ayşe': 40, 'fatma': 50}

    a = (['ali', 10], ['veli', 20], ['selami', 30], ['ayşe', 40], ['fatma', 50])

    d = dict(a)
    print(d)        # {'ali': 10, 'veli': 20, 'selami': 30, 'ayşe': 40, 'fatma': 50}

    s = ['ak', 'sa', 'mk', 're']

    d = dict(s)
    print(d)

``dict`` fonksiyonunda *değişken=değer* biçiminde argümanlar girdiğimizde ``dict`` fonksiyonu bize o değişkenlerin
string halini anahtar, ``'='`` operatörünün sağındakileri de değer yaparak bir sözlük nesnesi oluşturur. Örneğin:

.. code-block:: pycon

    >>> d = dict(x=10, y=20, z=30)
    >>> d
    {'x': 10, 'y': 20, 'z': 30}
    >>> d = dict(eskişehir=26, istanbul=34, izmir=35)
    >>> d
    {'eskişehir': 26, 'istanbul': 34, 'izmir': 35}

Bu biçimde sözlük nesnesi oluşturma işlemi seyrek olarak kullanılmaktadır. Burada değişken ismi yerine başka bir şey
getirilemez. Örneğin aşağıdaki geçerli değildir:

.. code-block:: python

    d = dict('ali'= 10, 'veli'=20, 'selami'=30)         # geçersiz!
    d = dict(10='ali', 20='veli', 30='selami')          # geçersiz!

.. code-block:: python

    d = dict(ali=10, veli=20, selami=30, ayşe=40, fatma=50)

    print(d)    # {'ali': 10, 'veli': 20, 'selami': 30, 'ayşe': 40, 'fatma': 50}

Bir sözlük nesnesi başka bir sözlük nesnesinden hareketle de oluşturulabilmektedir. Bu bir çeşit kopyalama anlamına
gelir. Örneğin:

.. code-block:: pycon

    >>> d = {'ali': 10, 'veli': 20, 'selami': 30, 'ayşe': 40, 'fatma': 50}
    >>> k = dict(d)
    >>> d
    {'ali': 10, 'veli': 20, 'selami': 30, 'ayşe': 40, 'fatma': 50}
    >>> k
    {'ali': 10, 'veli': 20, 'selami': 30, 'ayşe': 40, 'fatma': 50}

Sözlüklerde Anahtardan Değer Elde Etme
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Bir sözlükte anahtarı verip değeri elde etmek için ``[]`` operatörü kullanılır. Köşeli parantezin içerisine anahtar
yazılır. Operatör de bize o anahtarın değerini verir. ``[]`` operatöründe verdiğimiz anahtar sözlükte yoksa exception
(``KeyError``) oluşur. Örneğin:

.. code-block:: pycon

    >>> d = {'ali': 10, 'veli': 20, 'selami': 30, 'ayşe': 40, 'fatma': 50}
    >>> val = d['ayşe']
    >>> val
    40
    >>> val = d['fatma']
    >>> val
    50
    >>> val = d['sacit']
    Traceback (most recent call last):
    File "<stdin>", line 1, in <module>
    KeyError: 'sacit'

.. code-block:: python

    d = {'ali': 10, 'veli': 20, 'selami': 30, 'ayşe': 40, 'fatma': 50}

    print(d)

    val = d['veli']
    print(val)          # 20

    val = d['fatma']
    print(val)          # 50

Yukarıda da belirttiğimiz gibi sözlüklerde anahtarların ve değerlerin türleri hep aynı olmak zorunda değildir.
Örneğin:

.. code-block:: pycon

    >>> d = {'ali': 10, 20: 'veli', 1.5: 'selami'}
    >>> d
    {'ali': 10, 20: 'veli', 1.5: 'selami'}
    >>> d['ali']
    10
    >>> d[20]
    'veli'
    >>> d[1.5]
    'selami'

.. code-block:: python

    d = {10: 'ali', 'veli': 20, 30: False}

    print(d)

    val = d['veli']
    print(val)              # 20

    val = d[10]
    print(val)              # ali

get Metodu
~~~~~~~~~~

``dict`` sınıfının ``get`` isimli metodu da anahtar verildiğinde değerin elde edilmesi için kullanılır. Ancak ``get``
metodu anahtar sözlükte yoksa exception oluşturmaz. İkinci parametresiyle girdiğimiz değere geri döner. Bu ikinci
parametre için argüman girmeyebiliriz. Bu durumda ``get`` anahtar sözlükte bulunamazsa ``None`` değeri ile geri
dönmektedir. Örneğin:

.. code-block:: pycon

    >>> d = {'ali': 10, 'veli': 20, 'selami': 30, 'ayşe': 40, 'fatma': 50}
    >>> val = d.get('ayşe')
    >>> val
    40
    >>> val = d.get('sacit')
    >>> print(val)
    None
    >>> val = d.get('ayşe', 'bulunamadı')
    >>> val
    40
    >>> val = d.get('sacit', 'bulunamadı')
    >>> val
    'bulunamadı'
    >>> val = d.get('sacit', 0)
    >>> val
    0

Sözlüklerde anahtar verildiğinde değer elde edilmektedir, değer verilerek anahtar elde edilemez.

.. code-block:: python

    d = {'ali': 10, 'veli': 20, 'selami': 30, 'ayşe': 40, 'fatma': 50}

    print(d)

    val = d.get('selami', 'anahtar bulunamadı')
    print(val)                          # 30

    val = d.get('sacit', 'anahtar bulunamadı')
    print(val)                          # anahtar bulunamadı

    val = d.get('sacit')
    print(val)                          # None

in, not in Operatörleri ve len Fonksiyonu
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Sözlüklerde ``in`` ve ``not in`` operatörleri belli bir anahtarın sözlükte olup olmadığını anlamak için
kullanılabilir. Sözlüklerde de tıpkı kümelerde olduğu gibi ``in`` ve ``not in`` operatörleri çok hızlı
çalışmaktadır. Bu operatörler anahtarın varlığını sorgulamaktadır, değerlerini değil. Örneğin:

.. code-block:: pycon

    >>> d = {'ali': 10, 'veli': 20, 'selami': 30, 'ayşe': 40, 'fatma': 50}
    >>> d
    {'ali': 10, 'veli': 20, 'selami': 30, 'ayşe': 40, 'fatma': 50}
    >>> 'ayşe' in d
    True
    >>> 20 in d
    False
    >>> 20 not in d
    True

.. code-block:: python

    d = {'ali': 10, 'veli': 20, 'selami': 30, 'ayşe': 40, 'fatma': 50}

    print(d)

    result = 'selami' in d
    print(result)                   # True

    result = 'fehmi' not in d
    print(result)                   # True

Built-in ``len`` fonksiyonuna biz bir sözlük nesnesini verirsek fonksiyon bize sözlükte kaç tane anahtar-değer çifti
olduğunu verir. Örneğin:

.. code-block:: pycon

    >>> d = {'ali': 10, 'veli': 20, 'selami': 30, 'ayşe': 40, 'fatma': 50}
    >>> len(d)
    5
    >>> d = {}
    >>> len(d)
    0

.. code-block:: python

    d = {'ali': 10, 'veli': 20, 'selami': 30, 'ayşe': 40, 'fatma': 50}

    result = len(d)
    print(result)           # 5

    d = {}

    result = len(d)
    print(result)

Sözlüklerin Dolaşılması
~~~~~~~~~~~~~~~~~~~~~~~

Sözlükler de dolaşılabilir (iterable) nesnelerdir. Bir sözlük nesnesi dolaşıldığında yalnızca *anahtarlar* elde
edilir. Ancak bu anahtarların elde edilmesi Python 3.6'ya kadar herhangi bir sırada olabiliyordu. Fakat Python 3.6 ve
sonrasında artık sözlük nesneleri dolaşıldığında anahtarlar eklenme sırasıyla elde edilir hale getirildi. Yani mevcut
Python sürümlerinde bir sözlük nesnesi dolaşıldığında her zaman anahtarlar sözlükteki sıraya göre elde edilmektedir.
Bu durumun Python 3.6'da garanti edilmediğine dikkat ediniz. Örneğin:

.. code-block:: pycon

    >>> d = {'ali': 10, 'veli': 20, 'selami': 30, 'ayşe': 40, 'fatma': 50}
    >>> a = list(d)
    >>> a
    ['ali', 'veli', 'selami', 'ayşe', 'fatma']

.. code-block:: python

    d = {'ali': 10, 'veli': 20, 'selami': 30, 'ayşe': 40, 'fatma': 50}

    a = list(d)
    print(a)            # ['ali', 'veli', 'selami', 'ayşe', 'fatma']

Sözlüğe Eleman Ekleme ve Değer Değiştirme
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Sözlükler değiştirilebilir (mutable) türlerdir. Biz sözlüğe yeni bir anahtar-değer çifti ekleyebiliriz, sözlükten bir
anahtar-değer çiftini silebiliriz. Mevcut bir anahtarın değerini değiştirebiliriz.

Bir sözlükte anahtarlar *tektir (unique)*. Ancak daha önce var olan bir anahtara ilişkin anahtar-değer çiftini sözlüğe
eklemek istersek bu durum herhangi bir soruna yol açmaz. Artık daha önceki anahtarın değeri değiştirilmiş olur.
Örneğin:

.. code-block:: pycon

    >>> d = {'ali': 10, 'veli': 20, 'selami': 30, 'ali': 40, 'selami': 50}
    >>> d
    {'ali': 40, 'veli': 20, 'selami': 50}

.. code-block:: python

    d = {'ali': 10, 'veli': 20, 'selami': 30, 'ayşe': 40, 'fatma': 50, 'ali': 100}

    print(d)        # {'ali': 100, 'veli': 20, 'selami': 30, 'ayşe': 40, 'fatma': 50}

Sözlüğe yeni bir anahtar değer çifti eklemenin en basit yolu aşağıdaki gibi köşeli parantezli atama yapmaktır:

.. code-block:: python

    d[key] = value

Ancak burada eğer anahtar zaten sözlükte varsa anahtarın değeri değiştirilir. Örneğin:

.. code-block:: pycon

    >>> d = {'ali': 10, 'veli': 20, 'selami': 30, 'ayşe': 40, 'fatma': 50}
    >>> d['sacit'] = 60
    >>> d
    {'ali': 10, 'veli': 20, 'selami': 30, 'ayşe': 40, 'fatma': 50, 'sacit': 60}
    >>> d['selami'] = 100
    >>> d
    {'ali': 10, 'veli': 20, 'selami': 100, 'ayşe': 40, 'fatma': 50, 'sacit': 60}

.. code-block:: python

    d = {'ali': 10, 'veli': 20, 'selami': 30, 'ayşe': 40, 'fatma': 50}

    print(d)            # {'ali': 10, 'veli': 20, 'selami': 30, 'ayşe': 40, 'fatma': 50}

    d['sacit'] = 60

    print(d)            # {'ali': 10, 'veli': 20, 'selami': 30, 'ayşe': 40, 'fatma': 50, 'sacit': 60}

    d['veli'] = 100
    print(d)            # {'ali': 10, 'veli': 100, 'selami': 30, 'ayşe': 40, 'fatma': 50, 'sacit': 60}

update Metodu
~~~~~~~~~~~~~

Bir sözlüğe tek hamlede birden fazla anahtar-değer çifti eklemek için ``update`` metodu kullanılmaktadır. ``update``
metoduna argüman tıpkı ``dict`` fonksiyonunda olduğu gibi girilmelidir. Yani metoda dolaşılabilir bir nesne
verilmelidir. Bu dolaşılabilir nesne dolaşıldığında iki elemanlı dolaşılabilir nesneler elde edilmelidir. Bu iki
elemanlı dolaşılabilir nesnelerin ilk elemanı anahtar ikinci elemanı değer olacak biçimde ekleme yapılır. Tabii zaten
anahtar sözlükte bulunuyorsa onun değeri değiştirilecektir. Örneğin:

.. code-block:: pycon

    >>> d = {'ali': 10, 'veli': 20, 'selami': 30, 'ayşe': 40, 'fatma': 50}
    >>> d.update([('sacit', 100), ('mehmet', 200), ('sibel', 300)])
    >>> d
    {'ali': 10, 'veli': 20, 'selami': 30, 'ayşe': 40, 'fatma': 50, 'sacit': 100, 'mehmet': 200, 'sibel': 300}

.. code-block:: python

    d = {'ali': 10, 'veli': 20, 'selami': 30, 'ayşe': 40, 'fatma': 50}

    print(d)            # {'ali': 10, 'veli': 20, 'selami': 30, 'ayşe': 40, 'fatma': 50}

    d.update([('sibel', 60), ('kazım', 70), ('hasan', 90)])

    print(d)
    # {'ali': 10, 'veli': 20, 'selami': 30, 'ayşe': 40, 'fatma': 50, 'sibel': 60, 'kazım': 70, 'hasan': 90}

Yukarıda da belirttiğimiz gibi bir sözlük nesnesi dolaşıldığında anahtarlar her zaman Python'un 3.6 ve sonrasında
sözlüğe eklenme sırası dikkate alınarak elde edilmektedir. Yani biz bir sözlüğe köşeli parantezlerle ya da ``update``
metodu ile ekleme yaptığımızda bu eklenenlerin anahtarları sözlük dolaşıldığında bizim eklediğimiz sırada elde
edilecektir. Örneğin:

.. code-block:: pycon

    >>> d = {'ali': 10, 'veli': 20, 'selami': 30, 'ayşe': 40, 'fatma': 50}
    >>> d['ahmet'] = 100
    >>> d.update([('sacit', 200), ('mehmet', 300), ('sibel', 400)])
    >>> a = list(d)
    >>> a
    ['ali', 'veli', 'selami', 'ayşe', 'fatma', 'ahmet', 'sacit', 'mehmet', 'sibel']

pop Metodu
~~~~~~~~~~

Bir sözlükten bir anahtar-değer çiftini silmek için ``pop`` isimli metot kullanılır. ``pop`` metodu bizden anahtarı
alır. Anahtar-değer çiftini sözlükten siler. Ancak silinen değeri bize geri dönüş değeri olarak verir. ``pop`` metodu
anahtarı bulamazsa ve tek argüman ile çağrılmışsa exception (``KeyError``) oluşturmaktadır. Ancak ``pop`` metodu iki
argümanla da çağrılabilir. Bu durumda anahtar bulunamazsa ikinci argümandaki değer geri döndürülmektedir. Örneğin:

.. code-block:: pycon

    >>> d = {'ali': 10, 'veli': 20, 'selami': 30, 'ayşe': 40, 'fatma': 50}
    >>> val = d.pop('selami')
    >>> val
    30
    >>> d
    {'ali': 10, 'veli': 20, 'ayşe': 40, 'fatma': 50}
    >>> val = d.pop('sibel')
    Traceback (most recent call last):
    File "<stdin>", line 1, in <module>
    KeyError: 'sibel'
    >>> val = d.pop('sibel', 'anahtar yok')
    >>> val
    'anahtar yok'

.. code-block:: python

    d = {'ali': 10, 'veli': 20, 'selami': 30, 'ayşe': 40, 'fatma': 50}

    print(d)            # {'ali': 10, 'veli': 20, 'selami': 30, 'ayşe': 40, 'fatma': 50}

    value = d.pop('ayşe')
    print(value)            # 40

    print(d)                # {'ali': 10, 'veli': 20, 'selami': 30, 'fatma': 50}

    value = d.pop('sacit', 'anahtar yok')
    print(value)            # anahtar yok

keys ve values Metotları
~~~~~~~~~~~~~~~~~~~~~~~~

Bir sözlüğün tüm anahtarlarını ``keys`` isimli metotla, tüm değerlerini ``values`` isimli metotla elde
edebiliriz. Bu metotlar bize dolaşılabilir nesne verir. O nesne dolaşıldığında anahtarlar ve değerler elde
edilecektir. Örneğin:

.. code-block:: pycon

    >>> d = {'ali': 10, 'veli': 20, 'selami': 30, 'ayşe': 40, 'fatma': 50}
    >>> d
    {'ali': 10, 'veli': 20, 'selami': 30, 'ayşe': 40, 'fatma': 50}
    >>> a = list(d.keys())
    >>> a
    ['ali', 'veli', 'selami', 'ayşe', 'fatma']
    >>> b = list(d.values())
    >>> b
    [10, 20, 30, 40, 50]

Yine ``keys`` metodu Python 3.6 ve sonrasında bize anahtarları onların listeye eklenme sırasına göre vermektedir.
Benzer biçimde yine Python 3.6 ve sonrasında ``values`` metodu da bize değerleri anahtarların eklenme sırasına göre
vermektedir. Ancak Python'un önceki sürümleri bunu garanti etmemektedir.

Burada ``keys`` metodunun aslında çok da gerekmediği ancak ``values`` metodunun gerektiği gibi bir sonuç
çıkartabilirsiniz. Çünkü zaten biz sözlük nesnesini dolaştığımızda onun anahtarlarını elde edebiliyorduk.

.. code-block:: python

    d = {10: 'ali', 20: 'veli', 30: 'selami', 40: 'ayşe', 50: 'fatma'}

    result = d.keys()
    a = list(result)
    print(a)                # [10, 20, 30, 40, 50]

    result = d.values()
    a = list(result)
    print(a)                # ['ali', 'veli', 'selami', 'ayşe', 'fatma']

``dict`` sınıfının ``keys`` ve ``values`` metotlarıyla elde edilen nesneler *dolaşım (iterator)* nesneleri değil
*dolaşılabilir (iterable)* nesnelerdir. Yani bunlar bir kere dolaşıldığında bitmezler, tekrar tekrar
dolaşılabilirler. Örneğin:

.. code-block:: python

    d = {10: 'ali', 20: 'veli', 30: 'selami', 40: 'ayşe', 50: 'fatma'}

    result = d.keys()
    a = list(result)
    print(a)                # [10, 20, 30, 40, 50]

    result = d.keys()
    a = list(result)
    print(a)                # [10, 20, 30, 40, 50]

View Nesneleri
~~~~~~~~~~~~~~

Python'da çeşitli konularda karşımıza *view* nesnesi kavramı çıkabilmektedir. View nesnesi ana bir nesnenin bir
bölümünü ya da tamamını temsil eden bir nesnedir. Ancak ana nesne üzerinde değişiklik yapıldığında bu view nesnesi bu
değişikliği görür. Bazı view nesneleri read only, bazıları read/write olabilmektedir. Eğer bir view nesnesi
read/write biçimdeyse o view nesnesi üzerinde değişiklikler yapıldığında bundan ana nesne etkilenecektir.

``keys`` ve ``values`` metotlarının bize verdiği dolaşılabilir nesneler aynı zamanda *view* nesneleridir. Yani biz bu
metotlarla dolaşılabilir nesneleri elde ettikten sonra ana nesne üzerinde ekleme, silme gibi işlemleri yaptığımızda
daha önce elde ettiğimiz view nesnesi son duruma ilişkin bir dolaşım sağlar. Örneğin:

.. code-block:: pycon

    >>> d = {10: 'ali', 20: 'veli', 30: 'selami', 40: 'ayşe', 50: 'fatma'}
    >>> d
    {10: 'ali', 20: 'veli', 30: 'selami', 40: 'ayşe', 50: 'fatma'}
    >>> result = d.keys()
    >>> a = list(result)
    >>> a
    [10, 20, 30, 40, 50]
    >>> d[60] = 'sacit'
    >>> d
    {10: 'ali', 20: 'veli', 30: 'selami', 40: 'ayşe', 50: 'fatma', 60: 'sacit'}
    >>> a = list(result)
    >>> a
    [10, 20, 30, 40, 50, 60]

Burada biz ``keys()`` metodunu çağırarak view nesnesini elde ettik. Daha sonra sözlüğe eleman ekledik. Sonra bu view
nesnesini dolaştığımızda elemanın ekli olduğunu gördük.

.. code-block:: python

    d = {10: 'ali', 20: 'veli', 30: 'selami', 40: 'ayşe', 50: 'fatma'}

    keys = d.keys()
    a = list(keys)
    print(a)                # [10, 20, 30, 40, 50]

    values = d.values()
    a = list(values)
    print(a)                # ['ali', 'veli', 'selami', 'ayşe', 'fatma']

    d[60] = 'nurettin'

    a = list(keys)
    print(a)                # [10, 20, 30, 40, 50, 60]

    a = list(values)
    print(a)                # ['ali', 'veli', 'selami', 'ayşe', 'fatma', 'nurettin']

===========================================
Sözlüklerin Metotları (Devam) ve String'ler
===========================================

dict Sınıfının Metotları (Devam)
================================

items Metodu
------------

``dict`` sınıfının ``items`` isimli metodu dolaşılabilir bir view nesnesi verir. Bu nesne dolaşıldığında anahtar-değer
çiftleri iki elemanlı demetler biçiminde elde edilmektedir. Örneğin:

.. code-block:: pycon

    >>> d = {10: 'ali', 20: 'veli', 30: 'selami', 40: 'ayşe', 50: 'fatma'}
    >>> d
    {10: 'ali', 20: 'veli', 30: 'selami', 40: 'ayşe', 50: 'fatma'}
    >>> items = d.items()
    >>> a = list(items)
    >>> a
    [(10, 'ali'), (20, 'veli'), (30, 'selami'), (40, 'ayşe'), (50, 'fatma')]
    >>> t = tuple(items)
    >>> t
    ((10, 'ali'), (20, 'veli'), (30, 'selami'), (40, 'ayşe'), (50, 'fatma'))
    >>> s = set(items)
    >>> s
    {(30, 'selami'), (40, 'ayşe'), (20, 'veli'), (50, 'fatma'), (10, 'ali')}
    >>> d[60] = 'sacit'
    >>> a = list(items)
    >>> a
    [(10, 'ali'), (20, 'veli'), (30, 'selami'), (40, 'ayşe'), (50, 'fatma'), (60, 'sacit')]

Yine Python 3.6'ya kadar ``items`` metodundan elde edilen dolaşılabilir nesne dolaşıldığında elemanların hangi sırada
elde edileceğinin bir garantisi yoktu. Ancak Python 3.6 ile birlikte artık dolaşımdan elde edilen değerler onların
sözlüğe eklenme sırasına göre olmaktadır.

.. code-block:: python

    d = {10: 'ali', 20: 'veli', 30: 'selami', 40: 'ayşe', 50: 'fatma'}

    result = d.items()

    a = list(result)
    print(a)        # [(10, 'ali'), (20, 'veli'), (30, 'selami'), (40, 'ayşe'), (50, 'fatma')]

    d[60] = 'sacit'

    a = list(result)
    print(a)        # [(10, 'ali'), (20, 'veli'), (30, 'selami'), (40, 'ayşe'), (50, 'fatma'), (60, 'sacit')]

clear Metodu
------------

``dict`` sınıfının ``clear`` isimli metodu sözlük içerisindeki anahtar-değer çiftlerinin hepsini siler. Örneğin:

.. code-block:: pycon

    >>> d = {10: 'ali', 20: 'veli', 30: 'selami', 40: 'ayşe', 50: 'fatma'}
    >>> id(d)
    2500835703104
    >>> d.clear()
    >>> d
    {}
    >>> id(d)
    2500835703104

.. code-block:: python

    d = {10: 'ali', 20: 'veli', 30: 'selami', 40: 'ayşe', 50: 'fatma'}

    print(d, id(d))        # {10: 'ali', 20: 'veli', 30: 'selami', 40: 'ayşe', 50: 'fatma'} 2449660834816

    d.clear()

    print(d, id(d))        # {} 2449660834816

copy Metodu
-----------

``dict`` sınıfının ``copy`` isimli metodu sözlüğün bir kopyasını bize verir. Tabii kopya çıkartma işlemi yine
*sığ kopyalama (shallow copy)* biçiminde yapılmaktadır. Örneğin:

.. code-block:: pycon

    >>> d = {10: 'ali', 20: 'veli', 30: 'selami', 40: 'ayşe', 50: 'fatma'}
    >>> id(d)
    2500835738496
    >>> k = d.copy()
    >>> k
    {10: 'ali', 20: 'veli', 30: 'selami', 40: 'ayşe', 50: 'fatma'}
    >>> id(k)
    2500835703104
    >>> id(d[10])
    2500835729264
    >>> id(k[10])
    2500835729264

Burada ``copy`` metodu ile çıkartılan kopya farklı bir sözlük nesnesidir. Ancak iki sözlük nesnesindeki değerlerin
aynı olduğu görülmektedir. Aynı durum anahtarlar için de geçerlidir.

.. code-block:: python

    d = {10: 'ali', 20: 'veli', 30: 'selami', 40: 'ayşe', 50: 'fatma'}

    k = d.copy()

    print(d, id(d))
    print(k, id(k))

setdefault Metodu
-----------------

Daha önce sözlükten anahtarı verip değer elde etmenin iki yolunu görmüştük: ``[...]`` operatörü ve ``get`` metodu.
Aslında bu iş için üçüncü bir metot daha vardır. O da ``setdefault`` isimli metottur. ``setdefault`` metodu bize her
zaman anahtarın değerini verir. Eğer anahtarı bulamazsa ``setdefault`` o anahtarı bizim verdiğimiz değerle sözlüğe
ekler eklediği anahtarın değerini bize verir. Yani ``setdefault`` anahtarı bulamazsa ikinci parametresiyle belirtilen
değerle anahtarı eklemekte ve bu değeri bize vermektedir. Metotta ikinci parametre için argüman girilmeyebilir. Eğer
ikinci argüman girilmezse ve ``setdefault`` anahtarı bulamazsa anahtar için değer olarak sözlüğe ``None`` eklemektedir.
Tabii bu durumda ``setdefault`` metodu da ``None`` değeri ile geri dönecektir. ``setdefault`` anahtarı sözlükte
bulursa ikinci argümanı hiç kullanmaz. Bu ikinci argüman *eğer anahtar bulamazsa* kullanılmaktadır. Örneğin:

.. code-block:: pycon

    >>> d = {10: 'ali', 20: 'veli', 30: 'selami', 40: 'ayşe', 50: 'fatma'}
    >>> d
    {10: 'ali', 20: 'veli', 30: 'selami', 40: 'ayşe', 50: 'fatma'}
    >>> val = d.setdefault(20, 'kaya')
    >>> val
    'veli'
    >>> val = d.setdefault(60, 'kaya')
    >>> val
    'kaya'
    >>> d
    {10: 'ali', 20: 'veli', 30: 'selami', 40: 'ayşe', 50: 'fatma', 60: 'kaya'}
    >>> val = d.setdefault(30)
    >>> val
    'selami'
    >>> val = d.setdefault(70)
    >>> print(val)
    None
    >>> d
    {10: 'ali', 20: 'veli', 30: 'selami', 40: 'ayşe', 50: 'fatma', 60: 'kaya', 70: None}

.. code-block:: python

    d = {10: 'ali', 20: 'veli', 30: 'selami', 40: 'ayşe', 50: 'fatma'}

    val = d.setdefault(20)
    print(val)                  # veli

    result = d.setdefault(60, 'sacit')
    print(result)           # sacit

    print(d)            # {10: 'ali', 20: 'veli', 30: 'selami', 40: 'ayşe', 50: 'fatma', 60: 'sacit'}

del Deyimi ile Sözlükten Eleman Silmek
--------------------------------------

Biz daha önce sözlükten ``pop`` metodu ile anahtar-değer çiftini silmiştik. Ancak ``del`` deyimi ile de sözlükten bir
anahtar-değer çiftini silebiliriz. Bunu sağlamak için ``del`` deyiminde anahtar yine köşeli parantez içerisinde
belirtilir. Zaten ``del`` deyimi her zaman köşeli parantezle sanki elemana erişiyormuş gibi kullanılmaktadır. Örneğin:

.. code-block:: python

    del d[10]

Burada ``del`` deyimi ``d`` sözlüğündeki 10 anahtarını ve o anahtara karşı gelen değeri sözlükten silecektir. Ancak
anahtar sözlükte yoksa ``del`` deyimi ``pop`` metodunda olduğu gibi exception (``KeyError``) oluşturmaktadır. Örneğin:

.. code-block:: pycon

    >>> d = {10: 'ali', 20: 'veli', 30: 'selami', 40: 'ayşe', 50: 'fatma'}
    >>> d
    {10: 'ali', 20: 'veli', 30: 'selami', 40: 'ayşe', 50: 'fatma'}
    >>> del d[40]
    >>> d
    {10: 'ali', 20: 'veli', 30: 'selami', 50: 'fatma'}
    >>> del d[100]
    Traceback (most recent call last):
    File "<stdin>", line 1, in <module>
    KeyError: 100

.. code-block:: python

    d = {10: 'ali', 20: 'veli', 30: 'selami', 40: 'ayşe', 50: 'fatma'}

    del d[40]

    print(d)            # {10: 'ali', 20: 'veli', 30: 'selami', 50: 'fatma'}

String'ler
==========

String'lerin Genel Özellikleri
------------------------------

Anımsanacağı gibi string'ler Python'da ``str`` isimli bir sınıfla temsil edilmektedir. Yani biz string'leri tek
tırnak, iki tırnak, üç tek tırnak ya da üç çift tırnak ile yarattığımızda aslında ``str`` sınıfı türünden bir nesne
yaratmış olmaktayız. Yine biz ``str`` sınıfının *değiştirilemez (immutable)* bir sınıf olduğunu görmüştük. Biz
string üzerinde onu yarattıktan sonra bir değişiklik yapamamaktayız.

String'lerin Karakterlerine Erişim
----------------------------------

Tıpkı listeler gibi, demetler gibi string'ler de Python'da *sequence type* grubundadır. Yani adeta string'ler onları
oluşturan karakterden oluşan bir dizilim gibi düşünülebilir.

String'lerin de karakterlerine tıpkı listelerde ve demetlerde olduğu gibi ``[...]`` operatörü ile erişebiliriz.
Örneğin:

.. code-block:: pycon

    >>> s = 'ankara'
    >>> result = s[2]
    >>> result
    'k'
    >>> type(result)
    <class 'str'>

Tabii Python'da Java, C# gibi bazı dillerde olduğu gibi tek bir karakteri temsil eden bir tür yoktur. Dolayısıyla biz
Python'da bir string'in belli bir indeksteki karakterini yine bir string olarak (yani ``str`` nesnesi olarak) elde
ederiz.

String'ler değiştirilemez nesneler olduğu için biz bir string'in karakterlerini değiştiremeyiz. Örneğin:

.. code-block:: pycon

    >>> s = 'ankara'
    >>> c = s[2]
    >>> c
    'k'
    >>> s[2] = 'x'
    Traceback (most recent call last):
    File "<stdin>", line 1, in <module>
    TypeError: 'str' object does not support item assignment

String'in Uzunluğu
------------------

Bir string'in karakter uzunluğu built-in ``len`` fonksiyonu ile elde edilebilir. Örneğin:

.. code-block:: pycon

    >>> s = 'ankara'
    >>> result = len(s)
    >>> result
    6
    >>> k = ''
    >>> result = len(k)
    >>> result
    0

.. code-block:: python

    s = 'ankara'

    result = len(s)
    print(result)           # 6

Negatif İndeksler ve Dilimleme
------------------------------

Elemana erişimde yine negatif indeksler liste ve demetlerle aynı biçimde kullanılabilmektedir. Örneğin:

.. code-block:: pycon

    >>> s = 'ankara'
    >>> s[-1]
    'a'
    >>> s[-2]
    'r'

String'lerde dilimleme de tamamen listelerde ve demetlerde olduğu gibi yapılabilmektedir. Tabii bir string
dilimlendiğinde dilimleme işlemi sonucunda yine bir string elde edilmektedir. Örneğin:

.. code-block:: pycon

    >>> s = 'ankara'
    >>> s
    'ankara'
    >>> result = s[2:6]
    >>> result
    'kara'
    >>> result = s[1:3]
    >>> result
    'nk'
    >>> result = s[2:-2]
    >>> result
    'ka'

Örneğin bir string'i ters çevirmek için yine aynı ``s[::-1]`` işlemini uygulayabiliriz:

.. code-block:: pycon

    >>> s = 'ankara'
    >>> k = s[::-1]
    >>> s
    'ankara'
    >>> k
    'arakna'

.. code-block:: python

    s = 'ankara'

    k = s[2:4]
    print(k)            # ka

    k = s[::-1]
    print(k)            # arakna

    k = s[-1]
    print(k)            # a

String'lerin Toplanması
-----------------------

İki string ``+`` operatörü ile toplanabilir. Bu durumda yeni bir string nesnesi yaratılır. Bu yeni string nesnesi iki
string'in birleştirilmesinden oluşur. Örneğin:

.. code-block:: pycon

    >>> s = 'ankara'
    >>> k = 'izmir'
    >>> result = s + k
    >>> result
    'ankaraizmir'

Java, C# gibi bazı dillerde bir string ile başka bir türden nesne toplanabilmektedir. Bu durumda o dillerde string
olmayan tür otomatik olarak string türüne dönüştürülüp string toplamı yapılmaktadır. Ancak Python'da böyle bir özellik
yoktur. Yani biz Python'da örneğin bir string ile ``int`` bir değeri toplayamayız. (Halbuki bu işlem Java ve C# gibi
bazı dillerde yapılabilmektedir.) Bu tür durumlarda bizim açıkça diğer operand'ı ``str`` türüne dönüştürmemiz gerekir.
Örneğin:

.. code-block:: pycon

    >>> a = 10
    >>> s = 'a = ' + a
    Traceback (most recent call last):
    File "<stdin>", line 1, in <module>
    TypeError: can only concatenate str (not "int") to str
    >>> s = 'a = ' + str(a)
    >>> s
    'a = 10'

.. code-block:: python

    a = 'ankara'
    b = 'izmir'

    c = a + b
    print(c)        # ankaraizmir

+= Operatörü ve String'ler
--------------------------

İki string toplandığında yeni bir string elde edilmektedir. Bu yeni string iki string'in uç uca eklenmesinden elde
edilen yazıdan oluşur. Ancak ``s += k`` gibi bir işlem mevcut ``s`` yazısının sonuna ekleme yapma anlamına gelmez.
Çünkü string'ler değiştirilemez (immutable) nesnelerdir. Dolayısıyla ``s += k`` tamamen ``s = s + k`` anlamına gelir.
Anımsanacağı gibi bu durum değiştirilemez olan demetlerde de böyleydi. Ancak listeler değiştirilebilir olduğu için
orada ``+=`` işlemi sona ekleme anlamına geliyordu. Örneğin:

.. code-block:: pycon

    >>> s = 'ali'
    >>> k = 'veli'
    >>> id(s)
    1986218231280
    >>> id(k)
    1986218230640
    >>> s += k
    >>> s
    'aliveli'
    >>> id(s)
    1986218223088

.. code-block:: python

    s = 'ankara'
    k = 'izmir'

    result = s + k
    print(result)           # ankaraizmir

    print(id(s))
    s += k                  # s = s + k
    print(id(s))
    print(s)                # ankaraizmir

String'lerin Yinelenmesi
------------------------

Bir string tıpkı listelerde ve demetler olduğu gibi *yineleme (repetition)* işlemine sokulabilir. Bu durumda string
n defa kendisiyle toplanmaktadır. Yine yineleme işleminde *çarpılan değer* 0 ya da negatif bir değerse boş string
elde edilmektedir. Örneğin:

.. code-block:: pycon

    >>> s = '*' * 20
    >>> s
    '********************'
    >>> s = 'ali' * 5
    >>> s
    'alialialialiali'
    >>> s = 'veli' * 0
    >>> s
    ''

.. code-block:: python

    s = '*' * 10

    print(s)            # **********

    s = 'ali' * 3
    print(s)            # alialiali

Aşağıdaki örnekte klavyeden bir yazı girilmektedir. Sonra o yazı üstte ve altta tireler olacak biçimde afiş gibi ekrana
yazdırılmaktadır.

.. code-block:: python

    s = input('Bir yazı giriniz:')

    print('-' * len(s))
    print(s)
    print('-' * len(s))

str Sınıfının Metotları
=======================

Şimdi de ``str`` sınıfının metotları üzerinde duracağız. Ancak bu konuda bir noktaya dikkat çekmek istiyoruz. ``str``
sınıfının *değiştirilemez* olduğunu yukarıda belirtmiştik. Bu durumda ``str`` sınıfının sanki yazıyı değiştirecekmiş
gibi işlemler yapan metotları aslında mevcut yazıyı değiştirmezler. Bize değiştirilmiş yeni bir yazı verirler. Zaten
yaratılmış bir string nesnesi üzerinde değişiklik yapmanın bir yolu yoktur. İzleyen paragraflarda sanki string nesnesi
üzerinde değişiklik yapılıyormuş gibi anlatımlar görürseniz şaşırmayınız. Biz konunun kolay anlatılması için bazen
cümleleri sanki böyle bir anlam ifade ediliyormuş gibi kullanabileceğiz. Bu tür anlatımlarda söylemek istediğimiz şey
aslında ilgili metotların değiştirilmiş yeni yazı ile geri döndüğüdür.

capitalize Metodu
-----------------

``str`` sınıfının ``capitalize`` isimli metodu parametresizdir. Bu metot bize aynı yazıdan yalnızca ilk harfi büyük
olan yeni bir yazı oluşturup onu vermektedir. Örneğin:

.. code-block:: pycon

    >>> s = 'bu bir denemedir'
    >>> k = s.capitalize()
    >>> k
    'Bu bir denemedir'
    >>> s
    'bu bir denemedir'
    >>> s = '123 üç basamaklı bir sayıdır'
    >>> k = s.capitalize()
    >>> k
    '123 üç basamaklı bir sayıdır'

.. code-block:: python

    s = 'bugün hava çok güzel'

    k = s.capitalize()
    print(k)            # Bugün hava çok güzel
    print(s)            # bugün hava çok güzel

title Metodu
------------

``str`` sınıfının ``title`` isimli metodu yazının tüm sözcüklerinin ilk harfi eğer küçük harfse büyük harf yapar (yani
büyük harf yapılmış yazıyla geri döner.) Bu metot da parametresizdir. Tabii bir sözcük küçük harf değilse ona
dokunmaz. Örneğin:

.. code-block:: pycon

    >>> s = 'list sınıfı'
    >>> k = s.title()
    >>> k
    'List Sınıfı'

.. code-block:: python

    s = 'bugün hava çok güzel'

    k = s.title()
    print(k)            # Bugün Hava Çok Güzel

center Metodu
-------------

``str`` sınıfının ``center`` isimli metodu bir yazıyı belli bir genişlikte ortalar. Metodun birinci parametresi geri
döndürülecek yazının uzunluğunu belirtir. Yani ortalanmış yazı bu uzunlukta olacaktır. Eğer metot tek argümanla
çağrılırsa yazının iki tarafındaki boş alan boşluk karakteriyle doldurulur. Ancak metot iki argümanla da çağrılabilir.
Bu durumda ikinci argüman tek karakterli bir string olarak girilmek zorundadır. Bu ikinci argümanda belirtilen karakter
iki tarafın doldurulacağı karakteri belirtir. Ancak eğer birinci parametre ile belirtilen uzunluktan yazının uzunluğu
çıkarıldığında tek sayı kalıyorsa bu durumda fazlalığın ne tarafa verileceği konusunda
*Python Standard Library Reference* içerisinde bir şey söylenmemiştir. Bu durum herhangi bir garantinin verilmediği
anlamına gelir. Örneğin:

.. code-block:: pycon

    >>> s = 'ankara'
    >>> k = s.center(20)
    >>> print(':' + k + ':')
    :       ankara       :
    >>> s = 'ali'
    >>> k = s.center(7)
    >>> print(':' + k + ':')
    :  ali  :
    >>> k = s.center(6)
    >>> print(':' + k + ':')
    : ali  :
    >>> k = s.center(20, '.')
    >>> print(':' + k + ':')
    :........ali.........:

.. code-block:: python

    s = 'ankara'

    k = s.center(20);
    print(':' + k + ':')

    k = s.center(20, 'x');
    print(':' + k + ':')

    k = s.center(11, 'x');
    print(':' + k + ':')

find Metodu
-----------

``str`` sınıfının ``find`` metodu bir yazı içerisinde bir yazıyı aramak ve yerini bulmak için kullanılmaktadır. Eğer
yazı bulunursa ``find`` metodu bize yazının *ilk bulunduğu yerin* asıl yazıdaki indeks numarasıyla geri döner. Eğer
yazı bulunamazsa ``find`` -1 değeri ile geri dönmektedir. Örneğin:

.. code-block:: pycon

    >>> s = 'ankara'
    >>> result = s.find('k')
    >>> result
    2
    >>> result = s.find('ar')
    >>> result
    3
    >>> result = s.find('a')
    >>> result
    0
    >>> result = s.find('x')
    >>> result
    -1

.. code-block:: python

    s = 'bugün hava çok güzel, evet evet hava çok güzel'

    index = s.find('hava')
    print(index)            # 6

    index = s.find('yarın')
    print(index)            # -1

``find`` metodu iki argümanlı da çağrılabilir. Bu durumda arama ikinci argümanla belirtilen indeksten başlatılır.

.. code-block:: python

    s = 'bugün hava çok güzel, evet evet hava çok güzel'

    index = s.find('hava', 10)
    print(index)            # 32

``find`` metodu üç argümanla da çağrılabilir. Bu durumda üçüncü argüman aramanın bitirileceği indeksi belirtir. Ancak
bu indeks aramaya dahil değildir.

.. code-block:: python

    s = 'bugün hava çok güzel, evet evet hava çok güzel'

    index = s.find('z', 10, 20)
    print(index)          # 17

rfind Metodu
------------

``rfind`` isimli metot tamamen ``find`` metodu gibidir. Ancak son bulunan yerin indeks numarasını verir. Başka bir
deyişle aramayı sondan başa doğru yapar. Yine metot iki ve üç argümanlı çağrılabilir. Argümanlar yine yazının başından
itibaren indeks belirtir. Yani bu durumda ikinci ve üçüncü argümanlar sanki aranacak kısmın başını ve sonunu belirtiyor
gibidir. (Bunu sanki önce dilimleme yapılıp bu dilimlemenin içerisinde ``rfind`` uygulanıyor gibi de düşünebilirsiniz.)
Örneğin:

.. code-block:: pycon

    >>> s = 'adıyaman'
    >>> pos = s.rfind('a', 1, 6)
    >>> pos
    4
    >>> pos = s.rfind('a', 1)
    >>> pos
    6
    >>> pos = s.rfind('a')
    >>> pos
    6

Aşağıdaki örnekte Windows'taki bir yol ifadesinin hedefindeki dosya ismi elde edilmiştir. Bu örnekte eğer yol
ifadesinde ``'\'`` karakteri yoksa ``rfind`` -1 ile geri döndüğünden tüm yol ifadesinin elde edileceğine dikkat
ediniz.

.. code-block:: python

    path = r'c:\windows\system\test.dll'

    index = path.rfind('\\')
    fname = path[index + 1:]

    print(fname)        # test.dll

Yukarıdaki programı girişi klavyeden isteyecek biçimde de değiştirebiliriz.

.. code-block:: python

    path = input('Bir yol ifadesi giriniz:')

    index = path.rfind('\\')
    fname = path[index + 1:]

    print(fname)

index ve rindex Metotları
-------------------------

``str`` sınıfının ``find`` metodu ile aynı işlemleri yapan ``index`` isimli bir metodu, ``rfind`` metodu ile aynı
işlemleri yapan ``rindex`` isimli bir metodu da vardır. Yine ``index`` ve ``rindex`` de tek argümanla, iki argümanla
ya da üç argümanla çağrılabilmektedir. Bu bakımdan bunların ``find`` metotlarından bir farkı yoktur. ``index`` ve
``rindex`` metotlarının ``find`` ve ``rfind`` metotlarından tek farkları başarısızlık durumunda -1 ile geri dönmek
yerine exception (``ValueError``) oluşturmalarıdır. Örneğin:

.. code-block:: pycon

    >>> s = 'ankara'
    >>> pos = s.index('a')
    >>> pos
    0
    >>> pos = s.rindex('a')
    >>> pos
    5
    >>> pos = s.rindex('x')
    Traceback (most recent call last):
    File "<stdin>", line 1, in <module>
    ValueError: substring not found

.. code-block:: python

    s = 'bugün hava çok güzel'

    result = s.index('çok')
    print(result)                   # 11

    result = s.rindex('a')
    k = s[result:]
    print(k)                        # a çok güzel

    result = s.index('izmir')       # exception oluşur
    print(result)

count Metodu
------------

``count`` metodu belli bir karakterin ya da yazının asıl yazı içerisinde kaç tane olduğu bilgisini bize verir.
Örneğin:

.. code-block:: pycon

    >>> s = 'ankara'
    >>> result = s.count('a')
    >>> result
    3
    >>> s = 'bugün hava çok güzel, evet hava çok güzel'
    >>> result = s.count('hava')
    >>> result
    2

Yine ``count`` metodu da tek argümanla, iki argümanla ya da üç argümanla kullanılabilmektedir. İkinci ve üçüncü
argümanlar yine aramanın yapılacağı başlangıç ve bitiş indekslerini belirtmektedir. Bitiş indeksi dahil değildir.
Örneğin:

.. code-block:: pycon

    >>> s = 'ankara'
    >>> result = s.count('a', 2, 5)
    >>> result
    1

.. code-block:: python

    s = 'istanbul\'da iş buldum'

    result = s.count('bul')
    print(result)       # 2

isxxx Metotları
---------------

``str`` sınıfının ``isxxx`` isimli bir grup metodu vardır. Bu metotlar yazının tüm karakterlerinin belirtilen koşulu
sağlayıp sağlamadığına bakmaktadır. Örneğin ``isalpha`` metodu yazının tüm karakterlerinin alfabetik karakter olup
olmadığına bakar. Python 3'lü versiyonlardan sonra tamamen UNICODE sisteme geçmiştir. Yani bu metotlar UNICODE
tablodaki bütün dillerin harflerini bu testte dikkate alırlar. Önemli ``isxxx`` metotları şunlardır:

* ``isalpha`` (alfabetik mi?)
* ``isupper`` (büyük harf mi?)
* ``islower`` (küçük harf mi?)
* ``isspace`` (boşluk karakterlerinden mi?)
* ``isalnum`` (alfanümerik karakter mi?)
* ...

Örneğin:

.. code-block:: pycon

    >>> s = 'ankara'
    >>> s.islower()
    True
    >>> s.isupper()
    False
    >>> s = '1234'
    >>> s.isdigit()
    True
    >>> s = 'ali Ankara'
    >>> s.islower()
    False
    >>> s = '1abc'
    >>> s.isidentifier()
    False
    >>> s = 'abc1'
    >>> s.isidentifier()
    True
    >>> s = '    \t    \n    '
    >>> s.isspace()
    True

.. code-block:: python

    s = 'ağrı-04'
    k = 'AĞRIDağı'
    m = '1293456789'
    r = '             '

    result = s.islower()
    print(result)       # True

    result = k.isupper()
    print(result)       # False

    result = m.isdigit()
    print(result)       # True

    result = k.isalpha()
    print(result)       # True

    result = r.isspace()
    print(result)       # True

String Nesneleri ile Doğrudan Metot Çağırmak
--------------------------------------------

Biz string nesnesi ile bir metot çağırmak için önce onu bir değişkene atamak zorunda değiliz. Doğrudan tırnaklarla
oluşturulmuş string nesneleri ile metotlar çağrılabilir. Örneğin:

.. code-block:: pycon

    >>> 'bugün hava çok güzel'.islower()
    True
    >>> 'bugün hava çok güzel'.count('a')
    2

join Metodu
-----------

``str`` sınıfının ``join`` isimli metodu argüman olarak dolaşılabilir bir nesne alır. Ancak bu dolaşılabilir nesne
dolaşıldıkça string'ler elde edilmelidir. ``join`` metodu bu dolaşılabilir nesnenin elemanlarını aralarına metodun
çağrılmasında belirtilen yazıyı ayraç yaparak bir yazı biçiminde birleştirir ve bize böyle bir yazı verir. Örneğin:

.. code-block:: pycon

    >>> s = ', '
    >>> result = s.join(['ali', 'veli', 'selami'])
    >>> result
    'ali, veli, selami'
    >>> result = ', '.join(['ali', 'veli', 'selami'])
    >>> result
    'ali, veli, selami'
    >>> result = '\n'.join(['adana', 'adıyaman', 'afyon'])
    >>> result
    'adana\nadıyaman\nafyon'
    >>> print(result)
    adana
    adıyaman
    afyon
    >>> result = ''.join(['ali', 'veli', 'selami'])
    >>> result
    'aliveliselami'
    >>> result = '-'.join('ankara')
    >>> result
    'a-n-k-a-r-a'

.. code-block:: python

    names = ['ali', 'veli', 'selami', 'ayşe', 'fatma']
    s = 'xxx'

    k = s.join(names)
    print(k)            # alixxxvelixxxselamixxxayşexxxfatma

    s = ', '
    k = s.join(names)
    print(k)            # ali, veli, selami, ayşe, fatma

    k = ' '.join(names)
    print(k)            # ali veli selami ayşe fatma

    k = ''.join(names)
    print(k)            # aliveliselamiayşefatma

    k = ' '.join('ankara')
    print(k)            # a n k a r a

    k = '\n'.join(names)
    print(k)

    """
    ali
    veli
    selami
    ayşe
    fatma
    """

split Metodu
------------

``str`` sınıfının ``split`` metodu adeta ``join`` metodunun tersi gibidir. ``split`` yazının ayrıştırılacağı yazıyı
parametre olarak alır. Bu parametre yazıyı ayraç kabul ederek yazıyı parçalara ayırır ve bu parçalardan bir string
listesi yapar bize o string listesini verir. ``split`` parametresiz kullanılırsa tüm boşluk karakterlerini ayraç kabul
etmektedir. Yani bir yazıyı tüm boşluklardan ayrıştırmak için ``split`` parametresiz kullanılabilir. Örneğin:

.. code-block:: pycon

    >>> s = 'ali, veli, selami, ayşe, fatma'
    >>> result = s.split(', ')
    >>> result
    ['ali', 'veli', 'selami', 'ayşe', 'fatma']
    >>> result = s.split(',')
    >>> result
    ['ali', ' veli', ' selami', ' ayşe', ' fatma']
    >>> result = s.split(' ')
    >>> result
    ['ali,', 'veli,', 'selami,', 'ayşe,', 'fatma']
    >>> result = s.split('xxx')
    >>> result
    ['ali, veli, selami, ayşe, fatma']
    >>> s = 'ali,,,veli,,,selami'
    >>> result = s.split(',')
    >>> result
    ['ali', '', '', 'veli', '', '', 'selami']
    >>> s = '   ali     veli   \n\n\t \t    selami \t   '
    >>> result = s.split()
    >>> result
    ['ali', 'veli', 'selami']
    >>>

``join`` ile ``split`` metotlarının adeta ters işlemler yaptıklarına dikkat ediniz:

.. code-block:: pycon

    >>> names = ['ali', 'veli', 'selami', 'ayşe', 'fatma']
    >>> result = ', '.join(names).split(', ')
    >>> result
    ['ali', 'veli', 'selami', 'ayşe', 'fatma']

.. code-block:: python

    s = 'ali, veli, selami, ayşe, fatma'

    a = s.split(',')
    print(a)            # ['ali', ' veli', ' selami', ' ayşe', ' fatma']

    a = s.split(', ')
    print(a)            # ['ali', 'veli', 'selami', 'ayşe', 'fatma']

    a = s.split(' ')
    print(a)            # ['ali,', 'veli,', 'selami,', 'ayşe,', 'fatma']

    s = 'ali,,,veli,,,selami'
    a = s.split(',')
    print(a)            # ['ali', '', '', 'veli', '', '', 'selami']

    s = 'ali   veli   selami'
    a = s.split(' ')
    print(a)            # ['ali', '', '', 'veli', '', '', 'selami']

    s = 'ali   veli   \t\t\t     selami'
    a = s.split()
    print(a)            # ['ali', 'veli', 'selami']

    s = 'ali, veli, selami'
    a = s.split('xxx')
    print(a)            # ['ali, veli, selami']

    s = 'ali, veli, selami, ayşe, fatma'
    a = s.split(', ')
    k = ', '.join(a)
    print(k)            # ali, veli, selami, ayşe, fatma

    d = '13/06/2022'
    a = d.split('/')
    print(a)            # ['13', '06', '2022']

strip Metodu
------------

``str`` sınıfının ``strip`` isimli metodu argümansız çağrılırsa metot yazının başındaki ve sonundaki boşluk
karakterlerini (white space) atar. Bu işlev pek çok programlama dilinde *trim* isimli metotlarla yapılmaktadır.
``strip`` metodu parametreli kullanılırsa strip edilecek karakteri de belirlememize olanak sağlar. Burada argüman
birden fazla karakter biçiminde girilirse tüm bu karakterler bireysel olarak strip karakterleri olarak ele
alınmaktadır. Örneğin:

.. code-block:: pycon

    >>> s = '     Ali Serçe    '
    >>> k = s.strip()
    >>> print(':' + k + ':')
    :Ali Serçe:
    >>> s = '........Ali Serçe.......'
    >>> k = s.strip('.')
    >>> print(':' + k + ':')
    :Ali Serçe:
    >>> s = '.,.,.,.,.,Ali Serçe.,.,.,.,.'
    >>> k = s.strip('.,')
    >>> print(':' + k + ':')
    :Ali Serçe:
    >>> k = s.strip(',.')
    >>> print(':' + k + ':')
    :Ali Serçe:

``strip`` metodunu parametresiz çağırmakla boşluk karakteri parametresiyle çağırmak arasındaki farka dikkat ediniz:

.. code-block:: pycon

    >>> '  \t\t  ankara \t\t  '.strip()
    'ankara'
    >>> '  \t\t  ankara \t\t  '.strip(' ')
    '\t\t  ankara \t\t'

.. code-block:: python

    s = '   ankara    '

    k = s.strip()
    print(':' + k + ':')        # :ankara:

    s = 'xxxyyyyyyyyxxxankaraxxxxxxxxxxxxxyyyyyy'
    k = s.strip('xy')
    print(':' + k + ':')        # :ankara:

    s = '    ankara    izmir    '
    k = s.strip()
    print(':' + k + ':')        # :ankara    izmir:

Kişinin adını soyadını okumak isteyelim. Bu ad ve soyadı veritabanına yazacak olalım. Burada yanlışlıkla girilmiş
baştaki ve sondaki boşluk karakterlerinin atılması uygundur. Peki ya kullanıcı ad ile soyad arasında birden fazla
boşluk karakteri bırakmışsa onu tek boşluk karakterli hale nasıl getirebiliriz. Örneğin:

.. code-block:: python

    s = '     Kaan      Aslan    '

Biz burada ``'Kaan Aslan'`` yazısını elde etmek isteyelim. Bunu nasıl yapabiliriz? Burada ``strip`` metodu aradaki
boşluk karakterlerini atamayacaktır. O halde en pratik yöntem önce boşluklardan ``split`` yapmak ve sonra tek boşlukla
``join`` yapmak olabilir. Örneğin:

.. code-block:: pycon

    >>> s = '     Kaan      Aslan    '
    >>> ' '.join(s.split())
    'Kaan Aslan'

.. code-block:: python

    name = input('Adı soyadı:')
    name = ' '.join(name.split())

    print(name)

lstrip ve rstrip Metotları
--------------------------

``strip`` metodunun ``lstrip`` ve ``rstrip`` isimli biçimleri de vardır. ``lstrip`` (left strip) yalnızca sol
taraftaki strip karakterlerini atar, ``rstrip`` (right strip) ise yalnızca sağ taraftaki strip karakterlerini atar.
(``strip`` her iki taraftaki strip karakterlerini atmaktadır). Örneğin:

.. code-block:: pycon

    >>> s = '    Ali Serçe   '
    >>> k = s.lstrip()
    >>> print(':' + k + ':')
    :Ali Serçe   :
    >>> k = s.rstrip()
    >>> print(':' + k + ':')
    :    Ali Serçe:
    >>> s = '......,,,,,,,Ali Serçe,,,,,.....'
    >>> k = s.lstrip('.,')
    >>> print(':' + k + ':')
    :Ali Serçe,,,,,.....:
    >>> k = s.rstrip('.,')
    >>> print(':' + k + ':')
    :......,,,,,,,Ali Serçe:
    >>> s = '     Kaan Aslan    '
    >>> s.lstrip()
    'Kaan Aslan    '
    >>> s.rstrip()
    '     Kaan Aslan'
    >>> s.lstrip().rstrip()
    'Kaan Aslan'

.. code-block:: python

    s = '    bugün hava çok güzel    '

    result = s.lstrip()
    print(':' + result + ':')       # :bugün hava çok güzel    :

    result = s.rstrip()
    print(':' + result + ':')       # :    bugün hava çok güzel:

partition Metodu
----------------

``str`` sınıfının ``partition`` isimli metodu yazı içerisinde aranacak bir yazıyı parametre olarak alır. Yazıyı bulursa
üçlü bir demete geri döner. Demetin ilk elemanı yazıda bulunan yerin sol tarafındaki yazıdan, sonraki elemanı bulunan
yazının kendisinden ve sonraki elemanı da bulunan yazının sağ tarafındaki yazıdan oluşacaktır. ``partition`` eğer
parametresiyle belirtilen yazıyı bulamazsa birinci elemanı tüm yazı olan, ikinci ve üçüncü elemanları boş string olan
yine üçlü bir demete geri dönmektedir. Örneğin:

.. code-block:: pycon

    >>> s = 'aliveliselami'
    >>> result = s.partition('veli')
    >>> result
    ('ali', 'veli', 'selami')
    >>> s = 'ali   veli selami'
    >>> s = '  ali  veli  selami  '
    >>> result = s.partition('veli')
    >>> result
    ('  ali  ', 'veli', '  selami  ')
    >>> s = 'aliveliselami'
    >>> result = s.partition('selami')
    >>> result
    ('aliveli', 'selami', '')
    >>> result = s.partition('ali')
    >>> result
    ('', 'ali', 'veliselami')
    >>> result = s.partition('xxx')
    >>> result
    ('aliveliselami', '', '')

Burada eğer yazı asıl yazının başında bulunursa demetin ilk elemanının boş string olduğuna, sonunda bulunursa demetin
son elemanın boş string olduğuna dikkat ediniz. Eğer yazı asıl yazıda bulunamazsa demetin ilk elemanı asıl yazıdan
ikinci ve üçüncü elemanları boş string'ten oluşmaktadır.

.. code-block:: python

    s = 'ankaraizmiristanbul'

    t = s.partition('izmir')
    print(t)        # ('ankara', 'izmir', 'istanbul')

    left, center, right = s.partition('izmir')
    print(left)         # ankara
    print(center)       # izmir
    print(right)        # istanbul

replace Metodu
--------------

``str`` sınıfının ``replace`` isimli metodu bir yazı içerisinde belli bir yazıyı başka yazıyla yer değiştirir.
Metodun iki parametresi vardır. Birinci parametre aranacak yazıyı, ikinci parametre yer değiştirilecek yazıyı
belirtir. Örneğin:

.. code-block:: pycon

    >>> s = 'ali top at, ali ip atla'
    >>> k = s.replace('ali', 'veli')
    >>> k
    'veli top at, veli ip atla'
    >>> s
    'ali top at, ali ip atla'

Tabii istersek ``replace`` metodunu yazıdan belli kısımları atmak amacıyla da kullanabiliriz. Örneğin yazıdaki bütün
``'a'`` karakterlerinin atılmak istendiğini varsayalım:

.. code-block:: pycon

    >>> s = 'ankara ankara güzel ankara seni görmek ister her bahtı kara'
    >>> k = s.replace('a', '')
    >>> k
    'nkr nkr güzel nkr seni görmek ister her bhtı kr'

.. code-block:: python

    s = 'istanbul istanbul güzel istanbul'

    k = s.replace('istanbul', 'ankara')
    print(k)            # ankara ankara güzel ankara

``replace`` metodunun isteğe bağlı bir üçüncü parametresi de vardır. Bu parametre girilecekse ``int`` bir sayı olarak
girilmelidir. Bu durumda ``replace`` yalnızca burada belirtilen sayıda değiştirme yapar. Örneğin:

.. code-block:: pycon

    >>> s = 'istanbul istanbul güzel istanbul'
    >>> k = s.replace('istanbul', 'ankara', 2)
    >>> k
    'ankara ankara güzel istanbul'

startswith Metodu
-----------------

``str`` sınıfının ``startswith`` isimli metodu yazının parametresiyle belirtilen yazı ile başlayıp başlamadığını
belirlemek için kullanılmaktadır. Metodun geri dönüş değeri ``bool`` türündendir. Örneğin:

.. code-block:: pycon

    >>> s = '- bu bir denemedir'
    >>> result = s.startswith('-')
    >>> result
    True
    >>> result = s.startswith('- ')
    >>> result
    True
    >>> result = s.startswith('- xxx')
    >>> result
    False

.. code-block:: python

    s = 'ankara'

    result = s.startswith('an')
    print(result)               # True

    result = s.startswith('anka')
    print(result)               # True

    result = s.startswith('anki')
    print(result)               # False

endswith Metodu
---------------

``str`` sınıfının ``endswith`` isimli metodu yazının parametresiyle belirtilen yazı ile bitip bitmediğini belirlemek
için kullanılmaktadır. Bu metot da ``bool`` değerle geri dönmektedir. Örneğin:

.. code-block:: pycon

    >>> s = 'bu bir denemedir...'
    >>> result = s.endswith('...')
    >>> result
    True

.. code-block:: python

    s = 'ankara'

    result = s.endswith('ra')
    print(result)               # True

    result = s.endswith('kara')
    print(result)               # True

    result = s.endswith('an')
    print(result)               # False

upper ve lower Metotları
------------------------

``str`` sınıfının ``upper`` metodu yazıdaki küçük harfleri büyük harflere ``lower`` metodu da büyük harfleri küçük
harflere dönüştürür. Ancak ``upper`` ve ``lower`` büyük ya da küçük harf olmayan karakterleri olduğu gibi bırakır.
Örneğin:

.. code-block:: pycon

    >>> s = 'AnKaRa-06'
    >>> k = s.upper()
    >>> k
    'ANKARA-06'
    >>> k = s.lower()
    >>> k
    'ankara-06'

Türkçe'deki küçük harf ``'i'``'nin UNICODE büyük harf karşılığı ``'I'`` biçimindedir. Benzer biçimde büyük harf
``'I'`` karakterinin de küçük harf karşılığı ``'i'`` biçimindedir. Bu da bazen Türkçe yazılar için istediğimiz sonucun
elde edilmesini engeller. Örneğin:

.. code-block:: pycon

    >>> s = 'iznik gölü'
    >>> k = s.upper()
    >>> k
    'IZNIK GÖLÜ'

Bu problem şöyle çözülebilir:

.. code-block:: pycon

    >>> s = 'iznik gölü'
    >>> k = s.replace('i', 'İ').upper()
    >>> k
    'İZNİK GÖLÜ'

.. code-block:: python

    s = 'AğRı dAğI-04'

    k = s.upper()
    print(k)            # AĞRI DAĞI-04

    k = s.lower()
    print(k)            # ağrı daği-04

=================================================================
String Karşılaştırması, ord / chr Fonksiyonları ve Formatlı Yazım
=================================================================

String'lerin Karşılaştırılması
==============================

İki string ``>``, ``>=``, ``<``, ``<=``, ``==`` ve ``!=`` operatörleriyle karşılaştırılabilir. Karşılaştırma
leksikografik olarak yapılmaktadır. Leksikografik karşılaştırma sözlükteki sıraya göre karşılaştırma anlamına gelir.
Yani iki yazıda karşılıklı karakterler aynı olduğu sürece ilerlenir. İlk aynı olmayan karakterlerin UNICODE sıra
numaralarına bakılır. Hangi karakterin UNICODE sıra numarası büyükse o yazı diğerinden büyüktür. Tabii aslında daha
çok iki string'in eşit olması ya da eşit olmaması biçiminde karşılaştırmalar kullanılmaktadır.

.. code-block:: python

    password = 'maviay'
    s = input('Enter password:')

    result = s == password
    print(result)

Karşılaştırmanın Türkçe'ye göre değil UNICODE tabloya göre yapıldığına dikkat ediniz. Örneğin:

.. code-block:: pycon

    >>> s = 'aysel'
    >>> k = 'ayçe'
    >>> result = s > k
    >>> result
    False

Burada eğer karşılaştırma Türkçe karakterlere göre yapılsaydı *aysel* yazısı *ayçe* yazısından büyük olurdu. Ancak
UNICODE tabloda ``'ç'`` karakteri ``'s'`` karakterinden daha ileride bulunmaktadır. Türkçeye özgü ``'ç'``, ``'ü'``,
``'ö'``, ``'ı'``, ``'ğ'``, ``'ş'`` karakterleri ve bunların büyük harf karşılıkları (``'I'`` hariç) UNICODE tabloda
tüm İngilizce karakterlerden daha ileride bulunmaktadır.

.. code-block:: python

    s = 'aysel'
    k = 'ayçe'

    result = s > k
    print(result)           # False 's'nin UNICODE numarası 'ç'nin UNICODE numarasından küçük

Tabii bir yazı diğer yazıyı baştan sona kapsıyorsa bu durumda uzun olan yazı daha büyük olur. Yani örneğin ``'aliye'``
yazısı ``'ali'`` yazısından daha büyüktür.

.. code-block:: python

    s = 'ali'
    k = 'aliye'

    result = k > s
    print(result)           # True

UNICODE tabloda önce büyük harfler sonra küçük harfler gelmektedir. Zaten UNICODE tablonun ilk 128 karakteri standart
ASCII tablosu ile aynıdır. Sonraki 128 karakteri ASCII Latin-1 Code Page'i ile aynıdır. Büyük harflerin tabloda önce
gelmesi ASCII tablosundan kaynaklanmaktadır.

.. code-block:: python

    s = 'ali'
    k = 'Ali'

    result = s > k
    print(result)           # True

ord Fonksiyonu
==============

Bir karakterin UNICODE tablodaki sıra numarası ``ord`` isimli built-in fonksiyonla elde edilebilmektedir. Örneğin:

.. code-block:: pycon

    >>> result = ord('A')
    >>> result
    65
    >>> result = ord('a')
    >>> result
    97
    >>> result = ord('0')
    >>> result
    48
    >>> result = ord('5') - ord('0')
    >>> result
    5

``ord`` fonksiyonuna biz tek karakterli bir string'i argüman olarak verebiliriz. Aksi takdirde exception
(``TypeError``) oluşur. Örneğin:

.. code-block:: pycon

    >>> result = ord('ali')
    Traceback (most recent call last):
    File "<stdin>", line 1, in <module>
    TypeError: ord() expected a character, but string of length 3 found

(Bize göre fonksiyonun birden fazla karakter için ``TypeError`` ile exception oluşturması ve exception mesajı biraz
uygunsuz olmuştur. Zira Python'da ``char`` diye bir tür yoktur. Dolayısıyla fonksiyonun ``TypeError`` yerine
``ValueError`` exception'ı oluşturması daha uygun gözükmektedir.)

C, C++, Java ve C# gibi dillerde bir karakteri tek tırnak içerisine aldığımızda zaten bu ifade o karakterin ilgili
tablodaki sıra numarasını belirtmektedir. Bu dillerde tek karakterden oluşan yazılar *char* isimli bir türdendir. Bu
``char`` türü de zaten bu dillerde aritmetik işlemlere sokulabilmektedir. Dolayısıyla bu dillerde ``ord`` gibi bir
fonksiyona gereksinim duyulmamaktadır.

.. code-block:: python

    s = input('Bir karakter giriniz:')
    result = ord(s)
    print(result)

chr Fonksiyonu
==============

``ord`` fonksiyonunun yaptığı şeyin tersi ``chr`` fonksiyonuyla yapılmaktadır. ``chr`` fonksiyonu bizden ``int`` bir
değeri parametre olarak alır. Onun UNICODE tablodaki karakter karşılığını tek elemanlı bir string olarak verir.

.. code-block:: python

    n = int(input('Bir karakter numarası giriniz:'))
    result = chr(n)
    print(result)

    k = ord(result)
    print(k)

Formatlı Yazım
==============

Formatlı Yazım Nedir?
---------------------

Aşağıdaki gibi üç değişken olsun:

.. code-block:: python

    a = 10
    b = 20
    c = 30

Burada ``a``, ``b``, ``c``'nin değerlerini bilmediğimizi varsayalım ve aşağıdaki gibi bir yazıyı ekrana basmak
isteyelim:

.. code-block:: text

    a = 10, b = 20, c = 30

Bunu şimdiye kadarki bilgilerimizle ancak string'leri toplayıp yapabiliriz:

.. code-block:: python

    a = 10
    b = 20
    c = 30

    s = 'a = ' + str(a) + ', b = ' + str(b) + ', c = ' + str(c)
    print(s)

Ya da örneğin:

.. code-block:: python

    print('a = ' + str(a) + ', b = ' + str(b) + ', c = ' + str(c))

Bu tür yazımlara *formatlı yazım* denilmektedir. Formatlı yazım işlemleri çok sık karşımıza çıkmaktadır. Ancak
görüldüğü gibi string toplamlarıyla formatlı yazıların oluşturulması oldukça zordur. Formatlı yazım için Python'da
zaman içerisinde üç değişik yöntem standart kütüphaneye ve dile dahil edilmiştir:

1) ``%`` operatör metodu yoluyla formatlı yazım
2) ``str`` sınıfının ``format`` metoduyla formatlı yazım
3) string enterpolasyonu yoluyla formatlı yazım

String enterpolasyonu Python'a çok sonra 3.6 versiyonuyla girmiştir. String enterpolasyonu diğer iki yönteme göre hem
daha pratik hem de daha hızlı bir formatlama sunmaktadır. Bu nedenle artık programcılar hemen her zaman string
enterpolasyonu ile formatlama yapmaktadır. Biz kursumuzda ağırlıklı olarak string enterpolasyonu ile formatlama
yapacağız. Ancak diğer iki yöntemi de göreceğiz.

format Metodu
-------------

``str`` sınıfının ``format`` isimli metodu istenildiği kadar çok argüman alabilmektedir. Bu metot yazı içerisindeki
``{n}`` kalıbını (burada ``n`` bir sayı belirtmek zorundadır) yer tutucu olarak kabul eder ve bu ``{n}`` yer tutucusu
yerine ``format`` metodunun n'inci argümanının değerini yerleştirir. ``format`` metodunun ilk argümanı 0'ıncı
argümanıdır. Örneğin:

.. code-block:: pycon

    >>> a = 10; b = 20; c = 30
    >>> s = 'a = {0}, b = {1}, c = {2}'.format(a, b, c)
    >>> print(s)
    a = 10, b = 20, c = 30

Burada ``{0}`` ``a`` ile, ``{1}`` ``b`` ile ve ``{2}`` ``c`` ile eşleştirilmiştir. Genellikle programcılar bu
``format`` metodunu doğrudan ``print`` fonksiyonunun içerisine yerleştirirler. Örneğin:

.. code-block:: pycon

    >>> print('a = {0}, b = {1}, c = {2}'.format(a, b, c))
    a = 10, b = 20, c = 30

Format sentaksındaki sayıların peşi sıra gelme gibi bir zorunluluğu yoktur. Örneğin:

.. code-block:: pycon

    >>> print('a = {2}, b = {1}, c = {0}'.format(a, b, c))
    a = 30, b = 20, c = 10

Örneğin:

.. code-block:: pycon

    >>> a = 10; b = 20; c = 30
    >>> print('{0}{1}{2}'.format(a, b, c))
    102030

Uygunsuz durumlarda exception oluşmaktadır. Örneğin yer tutucu içerisindeki sayı argüman sayısından büyükse exception
oluşur:

.. code-block:: pycon

    >>> print('a = {10}, b = {1}, c = {2}'.format(a, b, c))
    Traceback (most recent call last):
    File "<stdin>", line 1, in <module>
    IndexError: Replacement index 10 out of range for positional args tuple

Ancak ``format`` metodundaki argümanlar string'te kullanılmamışsa bu durum bir soruna yol açmamaktadır. Örneğin:

.. code-block:: pycon

    >>> a = 10; b = 20; c = 30
    >>> print('{0}'.format(a, b, c))
    10

.. code-block:: python

    a = 10
    b = 20
    c = 30

    s = 'a = {0}, b = {1}, c = {2}'
    k = s.format(a, b, c)
    print(k)            # a = 10, b = 20, c = 30

    s = '{2} {0} {1}'
    k = s.format(a, b, c)
    print(k)            # 30 10 20

    print('a = {0}, b = {1}, c = {2}'.format(a, b, c))      # a = 10, b = 20, c = 30

Aynı numaralı yer tutucu yazı içerisinde birden fazla kez kullanılabilir. Örneğin:

.. code-block:: pycon

    >>> a = 10
    >>> b = 20
    >>> print('{0}, {1}, {0}'.format(a, b))
    10, 20, 10

.. code-block:: python

    a = 10
    b = 20
    c = 30

    print('{2} {2} {1} {0} {1}'.format(a, b, c))      # 30 30 20 10 20

``format`` metodundaki argüman türleri herhangi bir türden olabilir.

.. code-block:: python

    city = 'Eskişehir'
    plate = 26
    region = 'İç Anadolu'

    print('{0}-{1}-{2}'.format(city, plate, region))        # Eskişehir-26-İç Anadolu

Numarasız Yer Tutucular
-----------------------

Yer tutucularda küme parantezinin içi boş bırakılabilir. Bu durumda her boş küme parantezi argümanlarla sırasıyla
eşleştirilir. Ancak yazıdaki bir yer tutucu numaralı diğeri numarasız olamaz. Ya tüm yer tutucular numaralı olmalı ya
da hiçbiri numaralı olmamalıdır. Örneğin:

.. code-block:: pycon

    >>> a = 10
    >>> b = 20
    >>> c = 30
    >>> print('a = {}, b = {}, c = {}'.format(a, b, c))
    a = 10, b = 20, c = 30
    >>> print('a = {}, b = {}, c = {}'.format(a, b, c))

Numarasız yer tutucu kullanımı genellikle tercih edilmektedir. Ancak tabii bu biçimde aynı argüman birden fazla kez
kullanılamamaktadır.

.. code-block:: python

    a = 10
    b = 20
    c = 20

    print('a = {}, b = {}, c = {}'.format(a, b, c))     # a = 10, b = 20, c = 20

Ayrıntılı Formatlama
--------------------

``format`` metodunda aslında daha ayrıntılı belirlemeler yapılabilmektedir. Biz şimdilik ``format`` metodunun bu
ayrıntıları üzerinde durmayacağız. Bunun için Internet'te çeşitli kaynaklara ya da Python Library Reference
içerisindeki aşağıdaki kısma göz gezdirebilirsiniz:

https://docs.python.org/3/library/string.html#formatspec

Ayrıntılı formatlama işlemi küme parantezi içerisinde ``':'`` sentaksı ile yapılmaktadır. Örneğin:

.. code-block:: python

    day = 8
    month = 5
    year = 2007

    print('{0:02d}/{1:02d}/{2:04d}'.format(day, month, year))       # 08/05/2007

Burada formattaki ``:0nd`` sentaksı *n karakterlik alana başına 0 getirerek yazıyı oluştur* anlamına gelmektedir.

Örneğin biz değerleri değişik sayı sistemlerinde yazdırabiliriz:

.. code-block:: python

    x = 100

    print('{:X}'.format(x))     # 64

Bazen birtakım değerlerin bıçakla kesilmiş gibi alt alta gelmesini isteyebiliriz. Örneğin:

.. code-block:: python

    a = 123
    b = 6
    c = 123456

    print('{}    {}'.format(a, a * a))
    print('{}    {}'.format(b, b * b))
    print('{}    {}'.format(c, c * c))

Bu program çalıştırıldığında aşağıdaki gibi bir çıktı oluşacaktır:

.. code-block:: text

    123    15129
    6    36
    123456    15241383936

Fakat örneğin ``{:<n}`` formatı ile biz ilgili çıktı için n karakter yer ayrılıp yazının sola dayalı bir biçimde
oluşturulmasını sağlayabiliriz:

.. code-block:: python

    print('{:<20} {}'.format(a, a * a))
    print('{:<20} {}'.format(b, b * b))
    print('{:<20} {}'.format(c, c * c))

Burada şöyle çıktı elde edilmiştir:

.. code-block:: text

    123                  15129
    6                    36
    123456               15241383936

Klavyeden önce bir sayı sonra da alan uzunluğunu alıp o sayıyı bu alan uzunluğuna sağa dayalı olarak hizalamak
isteyelim. Bu durumda bizim ``{:>n}`` gibi (``n`` burada bir sayı belirtiyor) yazıyı oluşturmamız gerekir. Bu işlem
aşağıdaki gibi yapılabilir.

.. code-block:: python

    a = int(input('Sayı giriniz:'))
    n = int(input('Sağa hizalanacak değeri giriniz:'))

    fstr = '{:>' + str(n) + '}'
    print(fstr.format(a))

Küme Parantezlerinin Yazıda Kullanılması
----------------------------------------

``format`` metodu yazı içerisindeki küme parantezlerini normal küme parantezi olarak değil yer tutucu olarak ele
almaktadır. Eğer gerçekten yazı içerisinde küme parantezi oluşturulacaksa ``{{`` ya da ``}}`` biçiminde iki küme
parantezi kullanılmalıdır. Örneğin klavyeden okunan sayıyı küme parantezleri içerisinde yazdırmak isteyelim. Bu işlem
aşağıdaki gibi yapılamaz:

.. code-block:: python

    val = int(input('Sayı giriniz:'))
    print('{{}}'.format(val))

Bu işlemin şöyle yapılması gerekir:

.. code-block:: python

    val = int(input('Sayı giriniz:'))
    print('{{{}}}'.format(val))

String Enterpolasyonu
---------------------

Python'a 3.6 ile birlikte *string enterpolasyonu* denilen bir özellik de eklenmiştir. Aslında string
enterpolasyonları bazı programlama dillerinde uzun süredir bulunmaktaydı. Artık Python'un yanı sıra pek çok
programlama diline bu özellik eklenmiştir.

String enterpolasyonu bir string'e ona yapışık bir ``'f'`` ya da ``'F'`` öneki getirilerek oluşturulmaktadır. String
enterpolasyonunda yapılanlar string sınıfının ``format`` metoduna benzerdir. Ancak string enterpolasyonunda küme
parantezleri içerisinde bir ifade bulunmak zorundadır. Yorumlayıcı akış sırasında string enterpolasyonu ile
karşılaştığında bizzat kendisi bu ifadenin değerini o anda hesaplayarak yer tutucu yerine yerleştirir ve yeni bir
string oluşturur. Örneğin:

.. code-block:: python

    a = 10
    b = 20

    print(f'a = {a}, b = {b}')          # yorumlayıcı buradaki string'i 'a = 10, b = 20' halinde dönüştürür.

``str`` sınıfının ``format`` metodu ismi üzerinde bir metottur. Yani bu metot yoluyla formatlama yapılacağı zaman
formatlama program çalışırken metot tarafından yapılmaktadır. Oysa string enterpolasyonları doğrudan yorumlayıcı
tarafından program çalıştırılırken işleme sokulur. Bu nedenle string enterpolasyonları hem daha kolay bir yazım
sunmakta hem de göreli olarak daha hızlı sonuç vermektedir. Dolayısıyla artık Python programcıları bu tarz
formatlamalar için her zaman string enterpolasyonlarını tercih etmelidir. Örneğin:

.. code-block:: pycon

    >>> a = 10; b = 20; c = 30
    >>> s = f'a = {a}, b = {b * b}, c = {c}'
    >>> s
    'a = 10, b = 400, c = 30'
    >>> print(s)
    a = 10, b = 400, c = 30

.. code-block:: python

    a = 10
    b = 20

    print(f'a = {a}, b = {b}')      # a = 10, b = 20

Tabii string enterpolasyonlarında küme parantezlerinin içerisinde aslında herhangi bir ifade olabilir. Örneğin:

.. code-block:: python

    import math

    x = 10
    print(f"karekök {x} = {math.sqrt(x)}")          # karekök 10 = 3.1622776601683795

.. code-block:: python

    import math

    a = 10
    b = 20

    print(f"a'nın karesi = {a * a}, b'nin karesi = {b * b}")
    print(f"a'nın karekökü = {math.sqrt(a)}, b'nin karekökü = {math.sqrt(b)}")

String enterpolasyonunda küme parantezlerinin içerisinde gerçek tırnaklar kullanılacaksa asıl string'in tırnağının bu
tırnaklarla karışması engellenmelidir. Örneğin:

.. code-block:: pycon

    >>> s = f'{', '.join(a)}'
    File "<stdin>", line 1
        s = f'{', '.join(a)}'
                ^
    SyntaxError: f-string: expecting '}'

Burada ``f'{', '.join(a)}'`` biçimindeki string enterpolasyonu geçerli değildir. Çünkü küme parantezlerinin içerisinde
de tek tırnak karakteri kullanılmıştır. Tabii biz bu tür durumlarda string'in tırnaklarını çift tırnak ya da üç tırnak
yaparak sorunu çözebiliriz. Örneğin:

.. code-block:: pycon

    >>> s = f"{', '.join(a)}"
    >>> s
    'ali, veli, selami, ayşe, fatma'

String enterpolasyonunda küme parantezleri içerisinde ters bölü karakteri kullanılamamaktadır. Yani aşağıdaki gibi bir
string enterpolasyonu geçerli değildir:

s = f'{\', \'.join(a)}'

.. code-block:: python

    a = ['ali', 'veli', 'selami', 'ayşe', 'fatma']

    print(f"{', '.join(a)}")        # ali, veli, selami, ayşe, fatma

Yukarıda da belirttiğimiz gibi artık (3.6 ve sonrasında) string enterpolasyonu ``str`` sınıfının ``format`` metoduna
göre tercih edilmelidir. Ancak yine de seyrek bazı durumlarda ``str`` sınıfının ``format`` metodu daha kolay bir
kullanım sunabilmektedir. Örneğin string içerisinde aynı ifadenin değerinin birden fazla kez kullanılması durumunda
string enterpolasyonunda küme parantezleri içerisinde bu ifadenin tekrar tekrar yazılması gerekir. Halbuki ``str``
sınıfının ``format`` metodunda bu işlem daha az tuşa basılarak yapılabilir. Örneğin:

.. code-block:: python

    x = 10

    print(f'{x * x}, {x * x}, {x * x}, {x * x}, {x * x}')

    print('{0}, {0}, {0}, {0}, {0}'.format(x * x))

String enterpolasyonundaki format kuralları ``str`` sınıfının ``format`` metodundaki gibidir. Örneğin:

.. code-block:: python

    day = 8
    month = 7
    year = 2009

    print(f'{day:02d}/{month:02d}/{year:04d}')

.. code-block:: python

    a = 10
    b = 20

    print(f'{a:<20}{b:>20}')    # 10                                    20

% Operatörü ile Formatlama
--------------------------

Python'un 2'li versiyonlarında string formatlama string sınıfının ``%`` operatör metodu ile yapılıyordu. O zamanlar C
Programlama Dili bütün programlama dillerini etkisi altına almıştı ve bu biçimdeki formatlama aslında C Programlama
Dilindeki *printf* gibi, *scanf* fonksiyonlardan esinlenerek oluşturulmuştu. Bu çeşit formatlamada yer tutucular C'nin
``printf`` fonksiyonunda olduğu gibi ``%`` karakterleriyle oluşturulmaktadır. Örneğin ``%d`` *int türünü 10'luk
sistemde yazdır*, ``%f`` *float türünü 10'luk sistemde yazdır* anlamına gelmektedir. Bu yöntemde string içerisindeki
``%`` karakterleri ``%`` operatörünün sağındaki demetin elemanlarıyla eşleştirilmektedir. Bu formatlama biçiminde yine
``printf`` fonksiyonundaki formatlama biçimleri (``%8.3f`` gibi) kullanılabilmektedir. Tipik kullanılan format
karakterleri şunlardır:

* ``%d`` ---> ``int`` türünü 10'luk sistemde yazdırmak için
* ``%x`` ---> ``int`` türünü 16'lık sistemde yazdırmak için
* ``%f`` ---> ``float`` türünü 10'luk sistemde yazdırmak için
* ``%s`` ---> string yazdırmak için

Ancak artık bu yöntem Python'da eski bir yöntem olarak değerlendirilmektedir. Yeni programlarda artık bu tarzda
formatlama tercih edilmemektedir. Örneğin:

.. code-block:: pycon

    >>> x = 10
    >>> y = 20
    >>> print('x = %d, y = %d' % (x, y))
    x = 10, y = 20

Bu biçimdeki formatlamada ``%`` operatörünün solunda string'in sağında ise bir demetin bulunduğuna dikkat ediniz.
Örneğin:

.. code-block:: pycon

    >>> import math
    >>> x = 0.5
    >>> print('sin(%.1f) = %.2f' % (x, math.sin(x)))
    sin(0.5) = 0.48

Bu formatlama biçiminde ``%`` operatörünün sağında ya tek bir ifade bulundurulur ya da bir demet biçiminde birden
fazla ifade bulundurulur. Yani başka bir deyişle tek bir değeri formatlamak için demet kullanmaya gerek yoktur. Ancak
birden fazla değeri formatlamak için demet kullanmak gerekir. Demet yerine liste ya da başka bir dolaşılabilir nesne
kullanamayız. Örneğin:

.. code-block:: pycon

    >>> a = 10
    >>> print('a = %d' % a)
    a = 10

Burada string içerisinde tek bir yer tutucu olduğu için ``%`` operatörünün sağında demet yerine doğrudan bir ifade
kullanılmıştır.

.. code-block:: python

    a = 10
    b = 20

    s = 'a = %d, b = %d' % (a, b)
    print(s)                        # a = 10, b = 20

    s = 'a = %x, b = %x' % (a, b)
    print(s)                        # a = a, b = 14

    c = 12.3456

    print('%-10.3f' % c)            # 12.346

=========================================================
del Deyimi, Karşılaştırmalar, Girinti Düzeyi ve if Deyimi
=========================================================

del Deyimi
==========

Değişkenlerin Silinmesi
-----------------------

Daha önce de belirttiğimiz gibi Python'da genel bir silme semantiği için ``del`` isimli bir deyim bulundurulmuştur.
``del`` deyiminin genel biçimi şöyledir:

.. code-block:: text

    del <değişken listesi>
    del a[ifade], ...

``del`` deyimi değişkenleri de silebilmektedir. Burada silmek demekle sanki o değişken hiç yaratılmamış gibi bir durum
oluşturma kastedilmektedir. Yani bir değişkeni ``del`` deyimi ile sildikten sonra o değişkeni kullanırsak bu durum
exception'a yol açar. Örneğin:

.. code-block:: pycon

    >>> a = 10
    >>> print(a)
    10
    >>> del a
    >>> print(a)
    Traceback (most recent call last):
    File "<stdin>", line 1, in <module>
    NameError: name 'a' is not defined

Tabii ``del`` deyiminde ``','`` atomu ile tek hamlede birden fazla değişkeni silebiliriz. Örneğin:

.. code-block:: pycon

    >>> a = 10; b = 20
    >>> print(a, b)
    10 20
    >>> del a, b
    >>> print(a, b)
    Traceback (most recent call last):
    File "<stdin>", line 1, in <module>
    NameError: name 'a' is not defined

Anımsanacağı gibi Python'da *değişken (variable)* kavramı ile *nesne (object)* kavramı farklı anlamlara gelmektedir.
Python'da adres tutan yani bir nesneyi gösteren isimlere değişken denmektedir. Değişkenin gösterdiği yere nesne
denilmektedir. ``del`` deyimi değişkenleri siler. Nesnelerin silinmesi yorumlayıcı tarafından
*çöp toplama (garbage collection)* mekanizması yoluyla otomatik olarak sağlanmaktadır. Bir nesneyi gösteren hiçbir
değişken kalmadıysa Python'un çöp toplama mekanizması devreye girer ve o nesne silinir. Örneğin:

.. code-block:: python

    s = 'ankara'
    s = 'izmir'

Burada ``s`` değişkeni önce *ankara* yazısının bulunduğu nesneyi gösterirken sonra *izmir* yazısının bulunduğu nesneyi
gösterir hale gelmiştir. İşte Python'un çöp toplayıcı mekanizması devreye girip *ankara* yazısının bulunduğu nesneyi
otomatik olarak silecektir. Her ne kadar ``del`` deyimi nesneleri silmiyorsa da nesnelerin silinmesi için bir zemin de
oluşturabilmektedir. Örneğin:

.. code-block:: python

    s = 'ankara'
    del s

Burada ``del`` deyimi ile ``s`` değişkeni silindiği için artık *ankara* yazısına ilişkin nesneyi gösteren bir değişken
kalmayacaktır. Dolayısıyla ``del`` deyimi dolaylı da olsa bu nesnenin silinmesine de önayak olacaktır.

Veri Yapılarının Elemanlarının Silinmesi
----------------------------------------

Anımsanacağı gibi ``del`` deyimi ile köşeli parantez ile erişebildiğimiz veri yapılarının elemanları da
silinebilmektedir. Örneğin:

.. code-block:: pycon

    >>> a = [1, 2, 3, 4, 5, 6, 7, 8, 9, 100]
    >>> del a[3]
    >>> a
    [1, 2, 3, 5, 6, 7, 8, 9, 100]
    >>> a = [1, 2, 3, 4, 5, 6, 7, 8, 9, 100]
    >>> del a[2:5]
    >>> a
    [1, 2, 6, 7, 8, 9, 100]

Tabii ``del`` ile biz ancak değiştirilebilir veri yapılarında silme yapabiliriz. Örneğin bir demet değiştirilemez
olduğuna göre demetin bir elemanını ``del`` deyimi ile silemeyiz.

``del`` deyimi ile bu biçimde silme yapılırken silme işleminin soldan sağa yürütüldüğüne dikkat ediniz. Örneğin:

.. code-block:: python

    del a[2], a[5]

Burada önce listenin 2'inci indeksli elemanı silinecektir. Bu silinme işleminden sonra 5'inci indeksli eleman bu
silinmeden sonra oluşan listenin 5'inci indeksli elemanı olacaktır. Yani:

.. code-block:: python

    del a[2], a[5]

işlemi ile aşağıdaki işlem eşdeğerdir:

.. code-block:: python

    del a[2]
    del a[5]

Örneğin:

.. code-block:: pycon

    >>> a = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
    >>> del a[2], a[5]
    >>> a
    [1, 2, 4, 5, 6, 8, 9, 10]

Anımsanacağı gibi ``del`` deyimi ile dilimleme yapılarak da birden fazla eleman silinebilmektedir. Örneğin:

.. code-block:: pycon

    >>> a = [1, 2, 3, 4, 5, 6, 7, 8, 9, 100]
    >>> del a[2:6]
    >>> a
    [1, 2, 7, 8, 9, 100]

``del`` deyimi ile sözlüklerden de elemanlar silinebilir. Çünkü sözlük elemanlarına da aslında köşeli parantez sentaksı
ile erişilebilmektedir. Tabii bu durumda sözlüğün yalnızca anahtarı ya da değeri değil anahtar-değer çifti silinir.
Örneğin:

.. code-block:: pycon

    >>> d = {'ali': 10, 'veli': 20, 'selami': 30}
    >>> del d['veli'], d['selami']
    >>> d
    {'ali': 10}

Farklı Türlerin Karşılaştırılması
=================================

== ve != Operatörleri
---------------------

Python'da farklı türler her zaman ``==`` ve ``!=`` operatörüyle karşılaştırılabilirler. ``int``, ``float`` ve ``bool``
türlerinin dışındaki farklı türler ``==`` ve ``!=`` operatörleriyle karşılaştırıldığında ``==`` operatörü ile
karşılaştırma her zaman ``False``, ``!=`` operatör ile karşılaştırma her zaman ``True`` değerini verir. Örneğin:

.. code-block:: pycon

    >>> a = [1, 2, 3]
    >>> b = (1, 2, 3)
    >>> a == b
    False
    >>> a != b
    True
    >>> a == 10
    False
    >>> b != 10
    True

Burada ``a`` ``list`` türünden ``b`` de ``tuple`` türündendir. Dolayısıyla ``a == b`` hiçbir zaman eşit olamayacağı
için ``False`` değerini vermiştir. Benzer biçimde biz bir ``list`` ya da demet ile örneğin ``int``, ``float`` gibi
türleri ``==`` ve ``!=`` operatörleriyle karşılaştırabiliriz. Bu durumda ``==`` yine her zaman ``False`` değerini,
``!=`` ise ``True`` değerini verir. (Yani biz Python'da *elma* ile *armutu* ``==`` ile karşılaştırdığımızda her zaman
``False``, ``!=`` ile karşılaştırdığımızda her zaman ``True`` değerini elde ederiz.)

Tabii daha önceden de belirttiğimiz gibi ``int``, ``float`` ve ``bool`` türleri kendi aralarında tüm karşılaştırma
operatörleriyle karşılaştırılabilir. Bu durumda sayıların değerleri karşılaştırılmaktadır. Örneğin:

.. code-block:: pycon

    >>> a = 10
    >>> b = 10.0
    >>> a == b
    True
    >>> a = 1.0
    >>> b = True
    >>> a == b
    True

İki string'i karşılaştırabileceğimizi görmüştük. Ancak bir string ile farklı türden bir değişken ``==``
operatörüyle karşılaştırıldığında her zaman ``False`` değeri, ``!=`` operatörüyle karşılaştırıldığında her zaman
``True`` değeri elde edilir. Örneğin:

.. code-block:: pycon

    >>> s = 'ankara'
    >>> s == 123
    False
    >>> s != 123
    True

.. code-block:: python

    a = [10, 20]
    b = (10, 20)

    result = a == b
    print(result)           # False

    result = a != b
    print(result)           # True

>, <, >= ve <= Operatörleri
---------------------------

Ancak ``int``, ``float`` ve ``bool`` türlerinin dışındaki türlerin ``>``, ``<``, ``>=`` ve ``<=`` operatörleriyle
karşılaştırılması geçersiz bir durumdur ve exception'a yol açar. Örneğin:

.. code-block:: pycon

    >>> a = [10, 20]
    >>> b = (10, 20)
    >>> a > b
    Traceback (most recent call last):
    File "<stdin>", line 1, in <module>
    TypeError: '>' not supported between instances of 'list' and 'tuple'

Özetle ``int``, ``float`` ve ``bool`` dışındaki farklı türleri ``==`` ve ``!=`` operatörleriyle karşılaştırabiliriz
ancak ``>``, ``<``, ``>=``, ``<=`` operatörleriyle karşılaştıramayız.

Yukarıda da belirttiğimiz gibi ``int``, ``float`` ve ``bool`` türleri farklı tür olsalar da birbirleriyle
karşılaştırılabilmektedir. Örneğin:

.. code-block:: pycon

    >>> a = 10
    >>> b = 3.7
    >>> a > b
    True
    >>> c = True
    >>> a > c
    True

Listelerin ve Demetlerin Karşılaştırılması
------------------------------------------

İki listeyi ve iki demeti kendi aralarında tüm karşılaştırma operatörleriyle karşılaştırabiliriz. Bu durumda
karşılaştırma string'lerde olduğu gibi *leksikografik* biçimde yapılır. Yani karşılıklı elemanlar eşit olduğu sürece
ilerlenir. İlk eşit olmayan elemanların durumlarına bakılarak karar verilir. Örneğin:

.. code-block:: pycon

    >>> a = [1, 2, 3, 4, 5]
    >>> b = [1, 2, 3, 5, 1]
    >>> a > b
    False
    >>> a < b
    True
    >>> a = [1, 2, 3, 4, 5]
    >>> b = [1, 2, 3, 4, 5]
    >>> a == b
    True
    >>> a = [1, 2, 3, 4, 5]
    >>> b = [1, 2, 3, 4, 5, 6]
    >>> a == b
    False
    >>> a > b
    False
    >>> a < b
    True

.. code-block:: python

    a = [10, 20, 30, 40, 50]
    b = [10, 20, 40, 3, 5]

    result = a > b
    print(result)           # False

    result = b > a
    print(result)           # True

    result = a == b
    print(result)           # False

Tabii listeler ve demetler heterojen türlere sahip olabildiğine göre karşılıklı elemanların kullanılan operatöre göre
karşılaştırılabilir olması gerekmektedir. Eğer karşılıklı elemanlar karşılaştırılabilir değilse exception oluşur.
Örneğin:

.. code-block:: pycon

    >>> a = [10, 'ali', 20]
    >>> b = [10, 20, 30]
    >>> a > b
    Traceback (most recent call last):
    File "<stdin>", line 1, in <module>
    TypeError: '>' not supported between instances of 'str' and 'int'

Aşağıdaki gibi bir durumda exception oluşmadığına dikkat ediniz:

.. code-block:: pycon

    >>> a = [10, 'ali', 20]
    >>> b = [20, 30, 40]
    >>> a > b
    False

Çünkü burada ``str`` ile ``int`` türleri karşılaştırılmadan zaten karşılaştırmanın sonucu tespit edilebilmiştir.

Tabii listenin elemanları liste ya da demet, demetin elemanları da liste ya da demet olabilir. Bu durumda karşılaştırma
özyinelemeli biçimde yapılır. Örneğin:

.. code-block:: pycon

    >>> a = [1, [2, 3, 4], 5]
    >>> b = [1, [2, 3, 5], 2]
    >>> a > b
    False
    >>> a < b
    True

Örneğin:

.. code-block:: pycon

    >>> a = [1, [2, 3, 4], 5]
    >>> b = [1, (2, 3, 4), 2]
    >>> a == b
    False
    >>> a > b
    Traceback (most recent call last):
    File "<stdin>", line 1, in <module>
    TypeError: '>' not supported between instances of 'list' and 'tuple'

Sözlüklerin Karşılaştırılması
-----------------------------

İki sözlük nesnesi kendi aralarında yalnızca ``==`` ve ``!=`` operatörleriyle karşılaştırılabilir. Bu durumda iki
sözlüğün anahtar-değer çiftlerinin bire bir aynı olup olmadığına bakılmaktadır (yani yalnızca anahtarlara
bakılmamaktadır). Örneğin:

.. code-block:: pycon

    >>> d1 = {'ali': 10, 'veli': 20, 'selami': 30}
    >>> d2 = {'ali': 10, 'veli': 20, 'selami': 50}
    >>> d1 == d2
    False
    >>> d1 > d2
    Traceback (most recent call last):
    File "<stdin>", line 1, in <module>
    TypeError: '>' not supported between instances of 'dict' and 'dict'

İki sözlük nesnesinin ``>``, ``<``, ``>=`` ve ``<=`` operatörleriyle karşılaştırılmasının geçersiz olduğuna dikkat
ediniz.

Her ne kadar Python'da 3.7 ve sonrasında sözlük elemanlarında dolaşım sırasında bir sıra söz konusu olsa da ``==`` ve
``!=`` operatörlerinde bu biçimde leksikografik bir karşılaştırma yapılmamaktadır. Yani eşitlik koşulu için karşılıklı
anahtar-değer çiftlerinin eşitliğine değil tüm anahtar-değer çiftlerinin eşitliğine bakılmaktadır. Örneğin:

.. code-block:: pycon

    >>> d = {'ali': 30, 'veli': 30, 'selami': 40}
    >>> k = {'ali': 30, 'selami': 40, 'veli': 30}
    >>> d == k
    True

Kümelerin Karşılaştırılması
---------------------------

İki küme ``==`` ve ``!=`` operatörleriyle karşılaştırılabilir. Bu durumda iki kümenin elemanlarının tamamen aynı olup
olmadığına bakılmaktadır. Örneğin:

.. code-block:: pycon

    >>> s = {'ali', 100, 'veli', 120}
    >>> k = {100, 120, 'veli', 'ali'}
    >>> s == k
    True
    >>> s != k
    False

Kümelerde ``>``, ``>=``, ``<``, ``<=`` operatörlerinin küme işlemi yaptığını anımsayınız. (Kümelerde ``'<'`` öz alt
küme, ``'>'`` öz üst küme, ``'<='`` alt küme ve ``'>='`` üst küme işlemlerini yapmaktadır.) Örneğin:

.. code-block:: pycon

    >>> a = {10, 'ali', 'veli'}
    >>> b = {10, 'veli'}
    >>> a > b
    True
    >>> b < a
    True
    >>> c = set()
    >>> c < a
    True

Girinti Düzeyi
==============

Bir satırın başından itibaren ilk boşluk olmayan karaktere kadarki SPACE sayısına *girinti düzeyi (indent level)*
denilmektedir. Bir satırın girinti düzeyi eğer satırın başında hep SPACE karakteri varsa SPACE karakterlerinin toplamı
olarak hesaplanır. Ancak satırın başında SPACE ve TAB karakterleri varsa hesap şöyle yapılmaktadır: Her TAB karakteri
görüldüğünde bu TAB karakterlerinin o zamana kadarki SPACE sayısını 8'in katlarına tamamlamak için n tane SPACE anlamına
geldiği kabul edilir. (n hiçbir zaman 0 olamamaktadır.) Bu biçimdeki SPACE'lerin sayısı satırın girinti düzeyini
vermektedir. Örneğin:

.. code-block:: text

    SPACE SPACE SPACE

Bu satırın girinti düzeyi 3'tür. Örneğin:

.. code-block:: text

    SPACE TAB SPACE

Bu satırın girinti düzeyi 9'dur. Çünkü:

.. code-block:: text

    SPACE (1) TAB (7) SPACE

Örneğin:

.. code-block:: text

    SPACE TAB TAB SPACE

Bu satırın girinti düzeyi 17'dir. Çünkü:

.. code-block:: text

    SPACE (1) TAB (7) TAB (8) SPACE (1)

Örneğin:

.. code-block:: text

    TAB TAB TAB SPACE

Bu satırın girinti düzeyi 25'tir. Örneğin aşağıdaki iki satırın girinti düzeyleri editörde bu iki satır alt alta
gözükmüyor olsa bile Python yorumlayıcısına göre aynıdır:

.. code-block:: text

    SPACE SPACE SPACE SPACE SPACE SPACE SPACE SPACE SPACE
    SPACE TAB SPACE

Buradaki hesabın editörün tab ayarıyla ilgili olmadığına dikkat ediniz. Yukarıdaki iki satır editörde alt alta
gözükmüyor olsa bile aynı girinti düzeyine sahiptir.

Daha önceden de belirttiğimiz gibi Python editörlerinin hemen hepsi zaten TAB yerine n tane SPACE karakterini dosyaya
yazmaktadır. Bu durumda yorumlayıcı zaten artık TAB karakterlerini görmez, çünkü dosyada yalnızca SPACE karakterleri
bulunmaktadır. Haliyle girinti düzeyi hesabı oldukça kolay hale gelmektedir. Tabii Python editörünüzün TAB yerine SPACE
basması yönünde bir zorunluluk yoktur.

Eğer TAB yerine editörünüz n tane SPACE yerleştiriyorsa bu durumda alt alta gelen iki satırın girinti düzeyi her
zaman aynı olur. Eğer TAB yerine editörünüz n tane SPACE yerleştirmiyorsa bu durumda TAB ayarı 8 olduğunda da aynı
girinti düzeyine sahip olan iki satır alt alta gözükecektir. PEP 8'de Python editörlerinin TAB ayarlarının 8 yapılması
tavsiye edilmektedir. Ancak 8'lik TAB'lar programlama dünyasında pek kabul görmemiştir.

Python programlarında girinti düzeyi 0 ile başlamak zorundadır. Yani Python programları en soldaki sütuna dayalı bir
biçimde yazılır.

Deyimler
========

Basit ve Bileşik Deyimler
-------------------------

Bir programlama dilinde çalıştırma birimlerine *deyim (statement)* denilmektedir. Yani *imperative dillerde* programın
çalışması deyimlerin çalıştırılmasıyla sağlanmaktadır. Python yorumlayıcısı yukarıdan aşağıya doğru deyimleri tek tek
sırasıyla çalıştırır. C, C++, Java ve C# gibi pek çok dilde program ``main`` ya da ``Main`` isimli özel bir
fonksiyondan çalışmaya başlamaktadır. Ancak Python gibi bazı dillerde program kaynak kodun tepesinden çalışmaya başlar.

Her programlama dilinde deyimlerin sınıflandırılması o dile özgü bir biçimde yapılır. Python'da deyimler iki gruba
ayrılmaktadır:

1) Basit Deyimler (Simple Statements)
2) Bileşik Deyimler (Compound Statements)

Python'da basit deyimler tek parçadan oluşan deyimlerdir. Bu deyimler tek satır üzerine yazılabilmektedir. Ancak
bileşik deyimler birden fazla parçadan oluşan ve tek satır üzerinde yazılamayan ya da yazılmak zorunda olmayan
deyimlerdir. Basit deyimlerin en önemli özellikleri birden fazla basit deyimin aynı satıra aralarına ``';'`` atomu
getirilerek yazılabilmesidir. Ancak bileşik deyimlerle diğer deyimler hiçbir zaman aynı satıra yazılamazlar. Örneğin
``if`` gibi ``for`` gibi deyimler Python'da bileşik deyimler grubundandır. Python'da basit deyimlerin de bileşik
deyimlerin de çeşitli biçimleri vardır.

İfadesel Deyim ve Atama Deyimi
------------------------------

Python'daki en yalın basit deyim *ifadesel deyimdir (expression statement)*. Bir ifade programın parçası halinde
bulundurulduğunda bu artık deyim olur. Bu tür deyimlere ifadesel deyim denir. Örneğin:

.. code-block:: python

    print(z)
    input('Bir yazı giriniz:')

Bu iki deyim ifadesel deyimdir. Bir ifadeyi bir satıra yazdığımızda artık o ifadenin bir deyim haline geldiğine dikkat
ediniz. Örneğin:

.. code-block:: python

    print(a + b)

Tabii ifadeler başka deyimlerin parçalarını da oluşturabilmektedir. Örneğin:

.. code-block:: python

    if val % 2 == 0:
        print('çift')
    else:
        print('tek')

Burada ``if`` cümlesinin tamamı tek bir deyimdir. ``val % 2 == 0`` bir ifadedir ancak burada deyim değildir. Bir ifade
bağımsız olarak bir satıra yazıldığında deyim olmaktadır.

Python'da atama işlemi aslında bir operatör değil bir deyim statüsündedir. Buna *atama deyimi (assignment statement)*
denilmektedir. Örneğin:

.. code-block:: python

    x = 10
    y = 20
    z = x + y
    print(z)

Burada ilk üç deyim atama deyimidir. Son deyim ise ifadesel deyimdir. Ancak bunların hepsi kategorik olarak basit deyim
statüsündedir.

Yukarıda da belirttiğimiz gibi biz basit deyimleri istersek tek satır üzerinde onların aralarına ``';'`` getirerek de
yazabiliriz:

.. code-block:: python

    x = 10; y = 20; z = x + y; print(z)

Bloklama ve Girinti Düzeyi Tekniği
----------------------------------

Programlama dillerinde bileşik deyimlerin parçalarını oluşturan deyimlerin nasıl yazılması gerektiğine yönelik çeşitli
biçimler bulunmaktadır. Örneğin C, C++, Java ve C# gibi diller bloklama tekniğini kullanırlar. Bu dillerde bileşik
deyimin parçalarını oluşturan deyimler bloklanarak belirlenir. Bloklama bu dillerde küme parantezleri ile
yapılmaktadır. Örneğin:

.. code-block:: text

    if (koşul) {
        ifade1;
        ifade2;
        ifade3;
    }
    ifade4;

Ancak Python'da bloklama için girinti düzeyi tekniği kullanılmaktadır. Bir bileşik deyimin içindeki deyimlerin neler
olduğu o deyimlerin girinti düzeylerine bakılarak belirlenir. Örneğin:

.. code-block:: text

    if koşul:
        ifade1
        ifade2
        ifade3
    ifade4

Burada ``ifade1``, ``ifade2`` ve ``ifade3`` aynı girinti düzeyine sahip olduğu için bileşik deyimin parçalarını
oluşturmaktadır. Yani burada ``ifade1``, ``ifade2`` ve ``ifade3`` ``if`` deyiminin *doğruysa kısmını*
oluşturmaktadır. ``ifade4`` ise ``if`` deyiminin dışındadır.

Bir bileşik deyimin içindeki deyimlerin aynı girinti düzeyine sahip olması gerekir. Örneğin:

.. code-block:: text

    if koşul:
        ifade1;
          ifade2
          ifade3
    ifade4

Bu yazım geçersizdir. Tabii yukarıda açıkladığımız girinti düzeyi kuralına göre editörde alt alta gözükmediği halde iki
satır aslında aynı girinti düzeyine sahip olabilir. Ancak daha önceden de belirttiğimiz gibi Python editörünüz eğer TAB
yerine belli miktar SPACE basıyorsa zaten o koddaki bileşik deyimin parçaları hep aynı hizada görüntülenecektir.

Python'da bileşik deyimler genel olarak bir anahtar sözcükle başlatılır, sonra bunu bir ya da birden fazla ifade
izler sonra da bir ``':'`` atomu bulundurulur.

Suit Kavramı
------------

Python'da bileşik deyimin anahtar sözcüğü ile aynı satıra yazılan birden fazla basit deyime ya da farklı satırlara
aynı girinti düzeyiyle yazılan birden fazla deyime *suit* denilmektedir. Pek çok deyim bir suit içermek durumundadır.
Örneğin:

.. code-block:: text

    while ifade: ifade1; ifade2; ifade3

Burada ``ifade1``, ``ifade2`` ve ``ifade3`` bir suit belirtmektedir. Örneğin:

.. code-block:: text

    while ifade:
        ifade1
        ifade2
        ifade3

Burada da ``ifade1``, ``ifade2`` ve ``ifade3`` bir suit belirtir. Örneğin:

.. code-block:: text

    while ifade: ifade1
        ifade2
        ifade3

Burada ``ifade1``, ``ifade2`` ve ``ifade3`` bir suit belirtmemektedir. Çünkü suit ya deyimin anahtar sözcüğü ile aynı
satıra yazılmış birden fazla deyimi belirtir ya da farklı satırlara aynı girinti düzeyiyle yazılmış birden fazla
deyimi belirtir. Örneğin:

.. code-block:: text

    while ifade:
        ifade1
        ifade2; ifade3

Bu bir suit belirtmektedir. Görüldüğü gibi farklı satırlara yazılmış deyimlerdeki satırlarda birden fazla basit deyim
olabilmektedir. Örneğin:

.. code-block:: text

    while ifade:
        ifade1
          ifade2
        ifade3

Burada ``ifade1``, ``ifade2`` ve ``ifade3`` bir suit belirtmez. Çünkü aynı girinti düzeyine sahip değildir.

Suit'i oluşturan *farklı satırlardaki aynı girinti düzeyine sahip deyimler* arasında boş satırlar olabilir. Bu suit
kuralını bozmaz. Örneğin:

.. code-block:: text

    while ifade:
        ifade1
        ifade2

        ifade3
        ifade4

Buradaki suit yazımı geçerlidir.

if Deyimi
=========

Genel Biçim
-----------

Artık gerekli hazırlıkları tamamladık. Şimdi Python'un bileşik deyimlerini tek tek ele alıp açıklayacağız.

``if`` deyimi bir ifadenin doğru ya da yanlış olması durumuna göre farklı işlemlerin yapılmasını sağlayan en temel
bileşik deyimdir. Genel biçimi şöyledir:

.. code-block:: text

    if <ifade>: <suite>
    [else: <suite>]

Buradan da görüldüğü gibi ``if`` deyiminin *doğruysa* ve *yanlışsa* kısmında ayrı suite'ler vardır. ``if`` deyiminin
``else`` kısmı hiç olmayabilir. Aşağıdaki ``if`` deyimi yazım bakımından geçerlidir:

.. code-block:: text

    if ifade:
        ifade1
        ifade2
    else:
        ifade3
        ifade4

``else`` anahtar sözcüğü ile ``if`` anahtar sözcüğünün aynı girinti düzeyine sahip olması gerekmektedir. Aşağıdaki
``if`` deyimi de geçerlidir:

.. code-block:: text

    if ifade: ifade1; ifade2
    else:
        ifade3
        ifade4

Aşağıdaki ``if`` deyimi de geçerlidir:

.. code-block:: text

    if ifade:
        ifade1; ifade2
    else:
        ifade3
        ifade4

``if`` deyiminin *doğruysa* ve *yanlışsa* kısmındaki suit'lerin aynı girinti düzeyine sahip olması gerekmez. Örneğin:

.. code-block:: text

    if ifade:
            ifade1
            ifade2
    else:
        ifade3
        ifade4

Bu yazım geçerlidir. Tabii böyle bir yazımda okunabilirlik bozuk olacaktır. Bu nedenle Python programcıları her ne
kadar zorunlu olmasa da ``if`` deyiminin doğruysa ve yanlışsa kısımlarındaki suit'leri aynı girinti düzeyine sahip
olacak biçimde yazarlar. Örneğin:

.. code-block:: text

    if ifade:
        ifade1
        ifade2
    else:
        ifade3
        ifade4

Yukarıda da belirttiğimiz gibi Python'da genel olarak bileşik deyimlerde deyimin kontrol kısmının sonunda ``':'``
atomu bulunmaktadır. Bu atom ifadeye yapışık olmak zorunda değildir. Ancak aynı satırda bulunmak zorundadır. Örneğin:

.. code-block:: text

    if ifade                   :
            ifade1; ifade2
    else                  : ifade3; ifade4

Bu ``if`` deyimi geçerlidir. Tabii bu yazım iyi bir görüntüye sahip değildir. ``':'`` atomunun boşluk bırakılmadan
yapışık yazılması tavsiye edilmektedir.

Geçersiz Yazımlar
-----------------

Suit *aynı satır üzerine yazılmış olan birden fazla basit deyim ya da farklı satırlara yazılmış olan aynı girinti
düzeyine sahip birden fazla deyim* anlamına geldiğine göre aşağıdaki ``if`` sentaksı geçersizdir:

.. code-block:: text

    if ifade: ifade1
        ifade2
    else: ifade3; ifade4

Çünkü ``if`` deyiminin doğruysa kısmındaki deyimler suit oluşturmamaktadır. Örneğin:

.. code-block:: text

    if ifade:
        ifade1
            ifade2
    else: ifade3

Bu yazım da yanlıştır. Çünkü ``if`` deyiminin doğruysa kısmındaki ifadeler suit belirtmemektedir. Örneğin:

.. code-block:: text

    if ifade: ifade1; ifade2
    else: ifade3; ifade4
    ifade5

Bu yazım doğrudur. Burada ``ifade5`` ``if`` deyiminin ``else`` kısmında değildir. Yani buradaki ``ifade5`` ``if``
deyimi ile aynı girinti düzeyine sahip olduğu için artık ``if`` deyimi içerisinde değildir. Örneğin:

.. code-block:: text

    if ifade:
        ifade1
        ifade2
    else:
        ifade3
        ifade4
      ifade5

Bu yazım geçersizdir. Çünkü burada ``ifade5`` ``if`` dışında değildir. ``ifade5``'in ``if`` dışında olabilmesi için
``if`` ile aynı hizada yazılması gerekirdi. Öte yandan ``ifade5`` ``else`` kısmındaki suite yazımına da aykırıdır.

Örneğin:

.. code-block:: text

    if ifade: ifade1 else: ifade2

Bu ``if`` deyimi geçersizdir. ``else`` anahtar sözcüğü ``if`` ile aynı girinti düzeyinde yazılmak zorundadır.

if Deyiminin Çalışması
----------------------

``if`` deyimi şöyle çalışmaktadır: Önce yorumlayıcı ``if`` anahtar sözcüğünün yanındaki ifadenin türüne bakar. Eğer bu
ifade ``bool`` türden değilse onu ``bool`` türüne dönüştürür. Bu dönüşümden sonra eğer bu ifade ``True`` ise yalnızca
``if`` deyiminin doğruysa kısmındaki suite çalıştırılır eğer bu ifade ``False`` ise yalnızca ``if`` deyiminin yanlışsa
kısmındaki suit çalıştırılır. Böylece ``if`` deyiminin çalışması biter. Program ``if`` deyiminden sonraki deyiminden
çalışmaya devam eder. Örneğin:

.. code-block:: python

    x = 10
    if x > 0:
        print('ankara')
        print('izmir')
    else:
        print('adana')
    print('eskişehir')

Burada toplam üç deyim vardır. İlk deyim atama deyimidir ve basit bir deyimdir. İkinci deyim ``if`` deyimidir. Üçüncü
deyim ``'eskişehir'``'i ekrana yazdıran basit deyimdir. ``x > 0`` ifadesi zaten ``bool`` türdendir. Bu ifade ``True``
ise ``'ankara'`` ve ``'izmir'`` yazıları ``False`` ise ``'adana'`` yazısı ekrana çıkacaktır. ``'eskişehir'`` yazısını
basan basit deyim ``if`` içerisinde değildir. Çünkü bu deyim ``if`` ile aynı girinti düzeyinde yazılmıştır.

.. code-block:: python

    x = int(input('Bir sayı giriniz:'))

    if x % 2 == 0:
        print('çift')
    else:
        print('tek')

    print('program sonlanıyor')

if Deyiminde bool Dönüşümü
--------------------------

Boş bir listenin, boş bir demetin ve boş bir string'in ``bool`` türüne ``False`` olarak, dolu bir listenin, dolu bir
demetin ve dolu bir string'in ``bool`` türüne ``True`` olarak dönüştürüldüğünü anımsayınız. Örneğin:

.. code-block:: text

    a = []
    if a:
        ifade1
        ifade2
    else:
        ifade3
        ifade4

Bu ``if`` deyimi yanlışsa kısmından sapacaktır. Benzer biçimde sıfırdan farklı ``int`` ve ``float`` değerlerin
``bool`` türüne ``True`` olarak, 0 değerinin ``False`` olarak dönüştürüldüğünü de anımsayınız. Örneğin:

.. code-block:: python

    a = int(input('Bir değer giriniz:'))
    if a:
        print('girilen değer sıfır değil')
    else:
        print('girilen değer sıfır')

İkinci Derece Denklemin Kökleri
-------------------------------

Aşağıda ikinci derece bir denklemin köklerini bulan program verilmiştir.

.. code-block:: python

    import math

    a = float(input('a:'))
    b = float(input('b:'))
    c = float(input('c:'))

    delta = b ** 2 - 4 * a * c
    if delta < 0:
        print('kök yok')
    else:
        x1 = (-b + math.sqrt(delta)) / (2 * a)
        x2 = (-b - math.sqrt(delta)) / (2 * a)

    print(f'x1 = {x1}, x2 = {x2}')

else Kısmı Olmayan if Deyimi
----------------------------

Yukarıdaki genel biçimden de görüldüğü gibi ``if`` deyiminin ``else`` kısmı olmayabilir. ``if`` deyiminin doğruysa
kısmındaki suite'ten sonra ``else`` anahtar sözcüğü gelmezse derleyici bunun *else kısmı olmayan bir if* olduğunu kabul
eder. Örneğin:

.. code-block:: text

    if ifade:
        ifade1
        ifade2
    ifade3

Burada toplamda iki deyim vardır. ``if`` deyimi ve ``ifade3``'ten oluşan basit deyim. Buradaki ``if`` deyiminin
``else`` kısmı bulunmamaktadır. ``ifade3`` ``if`` deyiminin dışında olan başka bir basit deyimdir. Örneğin:

.. code-block:: python

    a = int(input('Bir sayı giriniz:'))

    if a > 0:
        print('Pozitif')
    print('Program sonlanıyor')

Burada ``if`` deyiminin ``else`` kısmı bulundurulmamıştır.

.. code-block:: python

    a = int(input('Bir sayı giriniz:'))

    if a > 0:
        print('Pozitif')
    print('Program sonlanıyor')

====================================
if Deyimi (Devam) ve while Döngüleri
====================================

if Deyimi (Devam)
=================

Koşul İfadesinin Parantez İçerisinde Olması
-------------------------------------------

C, C++, Java ve C# gibi dillerde ``if`` anahtar sözcüğünden sonra ``if`` koşul ifadesinin parantezler içerisinde
olması zorunludur. Örneğin:

.. code-block:: text

    if (a > 0)
        ifade1;
    else
        ifade2;

Peki neden Python'da böyle bir zorunluluk yoktur? Bu dillerde bu zorunluluğun olmasının asıl nedeni ``if`` ifadesi ile
``if``'in doğruysa kısmının ayrıştırılmasının sağlanmak istenmesidir. Örneğin C'de bu parantezlerin gerekmediğini
varsayalım:

.. code-block:: text

    if a > 10 b = 20;

Görüldüğü gibi koşul ifadesiyle ``if`` deyiminin doğruysa kısmında ifade derleyici tarafından ayrıştırılamayacaktır.
Parantezler bu ayrıştırmayı sağlamaktadır:

.. code-block:: text

    if (a > 10) b = 20;

Artık her şey çok açıktır. Python'da zaten ``if`` deyiminin koşul ifadesinden sonra ``':'`` atomu gelmek zorunda
olduğu için bu ayrıştırma parantezlere gereksinim duyulmadan da yapılabilmektedir. Örneğin:

.. code-block:: python

    if a > b: b = 20

Swift gibi Kotlin gibi yeni bazı dillerde küme parantezleri zorunlu tutulduğu için o dillerde de koşul ifadesinin
paranteze alınması gerekmemiştir. Örneğin:

.. code-block:: text

    if a > 10 {
        b = 20;
    }

Tabii Python'da biz istersek ``if`` deyiminin koşul ifadesinde de parantezleri kullanabiliriz. Ne de olsa parantezler
her ifadede kullanılabilir. Örneğin:

.. code-block:: python

    if (a > 10):
        b = 20

deyimi Python'da sentaks olarak geçerlidir. Tabii gerekmeyen parantezlerin kullanılmasının da anlamı yoktur.

İç İçe if Deyimleri
-------------------

``if`` deyiminin doğruysa kısmında başka bir ``if`` deyimi olabilir. Örneğin:

.. code-block:: text

    ifade1
    if ifade2:
        ifade3
        if ifade4:
            ifade5
            ifade6
        else:
            ifade7
        ifade8
    else:
        ifade9
    ifade10

Burada toplamda dışarıdan bakıldığında üç deyim vardır. Dıştaki ``if`` deyiminin doğruysa kısmında başka bir ``if``
deyimi vardır.

C/C++, Java ve C# gibi dillerde hizalamanın (girinti düzeyinin) bir önemi olmadığı için programcılar *dangling else*
denilen bir durumda bazen hata yapabilmektedir. *Dangling else* iki ``if`` için tek bir ``else`` bulunması durumudur.
Ancak Python'da girinti düzeylerine bakılarak ``else``'in aslında hangi ``if`` deyiminin ``else`` kısmı olduğu zaten
anlaşılmaktadır. Örneğin:

.. code-block:: text

    if ifade1:
        if ifade2:
            ifade3
            ifade4
    else:
        ifade5

Buradaki ``else`` dıştaki ``if``'in ``else`` kısmıdır. Fakat örneğin:

.. code-block:: text

    if ifade1:
        if ifade2:
            ifade3
            ifade4
        else:
            ifade5

Buradaki ``else`` artık içteki ``if``'in ``else`` kısmıdır.

Aşağıdaki örnekte üç sayının en büyüğü bulunmuştur.

.. code-block:: python

    a = int(input('Sayı giriniz:'))
    b = int(input('Sayı giriniz:'))
    c = int(input('Sayı giriniz:'))

    if a > b:
        if a > c:
            print(a)
        else:
            print(c)
    else:
        if b > c:
            print(b)
        else:
            print(c)

Yukarıdaki örnekte üç sayıyı aynı satırda bir yazı olarak da girebiliriz:

.. code-block:: python

    s = input('Üç sayıyı yan yana giriniz:')

    vals = s.split()
    a = int(vals[0])
    b = int(vals[1])
    c = int(vals[2])

    if a > b:
        if a > c:
            print(a)
        else:
            print(c)
    else:
        if b > c:
            print(b)
        else:
            print(c)

Ayrık Koşullar
--------------

Bir grup koşuldan bir tanesi doğru iken diğerlerinin doğru olma olasılığı yoksa bu koşullara
*ayrık (discrete) koşullar* denilmektedir. Örneğin:

.. code-block:: text

    a > 0
    a < 0

Bu iki koşul ayrıktır. Örneğin:

.. code-block:: text

    a > 0
    a < 0
    a == 0

Bu üç koşul da ayrıktır. Örneğin:

.. code-block:: text

    a > 0
    a > 5

Bu koşullar ayrık değildir. Örneğin:

.. code-block:: text

    a == 1
    a == 2
    a == 3

Buradaki üç koşul da ayrıktır.

Programlamada ayrık koşulların ayrı ``if``'lerle ifade edilmesi kötü bir tekniktir. Örneğin:

.. code-block:: text

    if a > 0:
        ifade1
    if a < 0:
        ifade2
    if a == 0:
        ifade3

Burada ``a > 0`` durumunda gereksiz bir biçimde diğer iki karşılaştırma da yapılacaktır. Bu karşılaştırmalar önemsiz
olsa da bir bilgisayar zamanının harcanmasına yol açar. Örneğin:

.. code-block:: text

    if a == 1:
        ifade1
    if a == 2:
        ifade2
    if a == 3:
        ifade3

Bu da benzer biçimde kötü bir tekniktir. Ayrık koşulların ayrı ``if``'lerle değil ``else-if`` biçiminde organize
edilmesi doğru tekniktir. Örneğin:

.. code-block:: text

    if a == 1:
        ifade1
    else:
        if a == 2:
            ifade2
        else:
            if a == 3:
                ifade3

.. code-block:: python

    a = int(input('Bir değer giriniz:'))

    if a == 1:
        print('bir')
    else:
        if a == 2:
            print('iki')
        else:
            if a == 3:
                print('üç')
            else:
                if a == 4:
                    print('dört')
                else:
                    if a == 5:
                        print('beş')
                    else:
                        print('hiçbiri')

    print('program sonlanıyor')

elif Kısmı
----------

Yukarıdaki örnekte görüldüğü gibi ``else-if`` merdivenlerinin kaydırmalı bir biçimde yazılması gerektiği için görüntüyü
bozmaktadır. Bu görüntünün bozulmaması ve bu tür ``else-if`` merdivenlerinin daha kolay yazılması için Python'da ``if``
deyiminin bir parçası olarak ``elif`` kısmı da bulundurulmuştur. ``elif`` (``else if``'ten kısaltma) tamamen
``else if`` anlamına gelmektedir. Ancak yazımda ``if`` ile aynı girinti düzeyine sahip olmak zorundadır. ``elif`` bir
koşul ifadesiyle birlikte bulundurulur. ``elif`` kısımlarından sonra son bir ``else`` kısmı da bulundurulabilmektedir.
Örneğin:

.. code-block:: python

    if a == 1:
        print('bir')
    elif a == 2:
        print('iki')
    elif a == 3:
        print('üç')
    elif a == 4:
        print('dört')
    elif a == 5:
        print('beş')
    else:
        print('hiçbiri')

``if``, ``elif`` ve ``else`` anahtar sözcüklerinin aynı girinti düzeyine sahip olması gerektiğine dikkat ediniz.

.. code-block:: python

    a = int(input('Bir değer giriniz:'))

    if a == 1:
        print('bir')
    elif a == 2:
        print('iki')
    elif a == 3:
        print('üç')
    elif a == 4:
        print('dört')
    elif a == 5:
        print('beş')
    else:
        print('program sonlanıyor')

Döngü Deyimleri
===============

Bir program parçasının yinelemeli olarak çalıştırılmasını sağlayan deyimlere döngü deyimleri denilmektedir. Python
döngü deyimleri bakımından minimalist biçimde tasarlanmıştır. Python'da iki döngü deyimi vardır:

1) ``while`` Döngüleri
2) ``for`` Döngüleri

C/C++, Java ve C# gibi dillerde ``while`` döngüleri kendi aralarında *kontrolün başta yapıldığı while döngüleri* ve
*kontrolün sonda yapıldığı while döngüleri (do-while)* olmak üzere ikiye ayrılmaktadır. Ancak Python'da kontrolün sonda
yapıldığı ``while`` döngüleri yoktur.

while Döngüleri
===============

Genel Biçim ve Çalışma Şekli
----------------------------

``while`` döngüsünün genel biçimi şöyledir:

.. code-block:: text

    while <ifade>: <suite>
    [else: <suite>]

``while`` anahtar sözcüğünden sonra bir ifade ve sonra da ``':'`` atomu bulunmak zorundadır. Bu ``':'`` atomundan sonra
da bir *suite* bulunmalıdır.

``while`` döngüsü şöyle çalışır: Yorumlayıcı önce ``while`` anahtar sözcüğünün sağındaki ifadenin türüne bakar. Eğer bu
ifade ``bool`` türden değilse onu ``bool`` türüne dönüştürür. Sonra ifadenin değerine bakar. Eğer ifade ``True`` ise
suit'i oluşturan deyimleri çalıştırır ve başa döner. Eğer ifade ``False`` ise döngü deyiminin çalışması sonlandırılır.
Program döngü deyiminden sonraki deyimle çalışmaya devam eder. Yani ``while`` döngüleri
*bir ifade doğru olduğu sürece yinelenen* döngülerdir.

.. code-block:: python

    i = 0
    while i < 10:
        print(i)
        i += 1

Aşağıdaki örnekte bir listenin elemanları ``while`` döngüsü ile yazdırılmaktadır.

.. code-block:: python

    a = [10, 20, 30, 40, 50]

    i = 0
    while i < len(a):
        print(a[i])
        i += 1

Aşağıdaki örnekte de bir listenin elemanları ``while`` döngüsü ile sondan başa doğru yazdırılmaktadır.

.. code-block:: python

    a = [10, 20, 30, 40, 50]

    i = len(a) - 1
    while i >= 0:
        print(a[i], end=' ')
        i -= 1

Aşağıdaki örnekte 1'den klavyeden girilen sayıya kadar olan tamsayıların toplamı yazdırılmıştır. (Tabii aslında bu
toplam ``(n * (n + 1)) / 2`` biçimindedir.)

.. code-block:: python

    n = int(input('Bir sayı giriniz:'))

    i = 1
    total = 0

    while i <= n:
        total += i
        i += 1

    print(total)

while Döngüsünde bool Dönüşümü
------------------------------

``while`` ifadesi ``bool`` türünden değilse ``bool`` türüne dönüştürülmektedir. Boş bir string'in ya da listenin
``bool`` türüne ``False`` olarak, dolu bir string'in ya da listenin ``True`` olarak dönüştürüldüğünü anımsayınız.

.. code-block:: python

    s = 'ankara'

    while s:
        print(s)
        s = s[:-1]

``int`` ya da ``float`` bir değerin ``bool`` türüne sıfır dışı ise ``True`` olarak sıfır ise ``False`` olarak
dönüştürüldüğünü anımsayınız. Dolayısıyla aşağıdaki örnekte ``i`` değeri 0'a geldiğinde döngüden çıkılacaktır.

.. code-block:: python

    i = 10
    while i:
        print(i)
        i -= 1

Walrus Operatörünün Kullanımı
-----------------------------

Python'da atama operatörünün değer üretmediğini bunun için dile Walrus operatörünün eklendiğini anımsayınız. Aşağıdaki
``while`` döngüsünde girilen sayının karesi ekrana yazdırılmaktadır. Ancak 0 girildiğinde döngü sonlandırılmaktadır.

.. code-block:: python

    while (n := int(input('Bir değer giriniz:'))) != 0:
        print(n * n)

Yukarıdaki kalıp çokça kullanılmaktadır. Peki Walrus operatörü olmasaydı (yani eski Python sürümlerinde çalışıyor
olsaydık) aynı şeyi nasıl yapabilirdik? Aşağıdaki gibi bir çözüm akla gelebilir:

.. code-block:: python

    val = int(input('Bir değer giriniz:'))

    while val != 0:
        print(val * val)
        val = int(input('Bir değer giriniz:'))

Yukarıdaki çözümde rahatsız edici bir nokta vardır. ``input`` satırı kodda tekrarlanmaktadır. Bu tekrarın aşağıdaki gibi
engellenmesi de aklınıza gelebilir:

.. code-block:: python

    val = 1
    while val != 0:
        val = int(input('Bir değer giriniz:'))
        print(val * val)

Ancak kodun bu biçimde organize edilmesi yine okunabilirliği bozmaktadır. Koda bakan kişi ne yapılmak istendiğini
hemen anlayamayacaktır. Burada ayrıca 0'ın karesinin de ekrana yazdırılacağına dikkat ediniz. O halde Walrus'lu kalıp
gerçekten iyi işlev görmektedir:

.. code-block:: python

    while (val := int(input('Bir değer giriniz:'))) != 0:
        print(val * val)

Aslında zaten ``int`` değerler 0'dan farklıysa ``bool`` türüne ``True`` olarak dönüştürüldüğüne göre ifadedeki
karşılaştırma kısmını da atabiliriz:

.. code-block:: python

    while val := int(input('Bir değer giriniz:')):
        print(val * val)

Fakat bu yazım biçimi yerine açıkça karşılaştırma yapmak kodu daha anlaşılabilir hale getirecektir.

İç İçe Döngüler
---------------

İç içe döngüler söz konusu olabilir. Yani bir suit içerisinde başka bir döngü de olabilir.

.. code-block:: python

    i = 0

    while i < 10:
        k = 0
        while k < 10:
            print(f'({i}, {k})')
            k += 1
        i += 1

Aşağıda da benzer bir iç içe döngü örneği verilmiştir. Bu örnekte klavyeden bir sayı istenmiştir. İlk satırı bir tane
``*``, ikinci satırı 2 tane ``*``, ..., n'inci satıra n tane ``*`` bastırılmıştır.

.. code-block:: python

    n = int(input('Bir sayı giriniz:'))

    i = 1
    while i <= n:
        k = 0
        while k < i:
            print('*', end='')
            k += 1
        print()
        i += 1

Tabii yukarıdaki örneği aslında *yineleme (repetition)* ile çok daha kolay biçimde aşağıdaki gibi yapabilirdik.

.. code-block:: python

    n = int(input('Bir sayı giriniz:'))

    i = 1
    while i <= n:
        print('*' * i)
        i += 1

Asal Çarpanların Bulunması ve Algoritma Kavramı
-----------------------------------------------

Bilindiği gibi her sayı asal sayıların çarpımı biçiminde yazılabilir. Buna sayının *asal çarpanları (prime factors)*
denilmektedir. Örneğin 100'ün asal çarpanları ``2 * 2 * 5 * 5`` biçimindedir. Bir sayının asal çarpanlarını bulmak
*düz mantıkla (brute force)* oldukça kolaydır. Sayı 1 olmadığı sürece döngüye sokulur. Sayının bölüneceği sayı bir
değişkende tutulur ve başlangıçta bu değişkenin içerisinde 2 vardır. Sayı bu sayıya bölündüğü sürece bölünerek
ilerlenir. Sayı bu sayıya bölünmezse sonraki sayı ile devam edilir. Aşağıda bu algoritma uygulanmıştır.

.. code-block:: python

    n = int(input('Bir sayı giriniz:'))

    divider = 2
    while n != 1:
        if n % divider == 0:
            print(divider, end=' ')
            n //= divider
        else:
            divider += 1
    print()

Bir problemi kesin çözüme götüren adımlar topluluğuna *algoritma (algorithm)* denilmektedir. Tabii söz konusu problemi
çözebilecek birden fazla alternatif algoritmalar söz konusu olabilir. Bu durumda bunların kıyaslanması
gerekebilmektedir. Algoritmaları kıyaslamak için en çok kullanılan iki temel ölçüt *hız* ve *kaynak kullanımı*'dır.
Ancak default ölçüt olarak her zaman *hız* kullanılmaktadır. Alternatif algoritmaların hızlarını karşılaştırmak da o
kadar kolay olmayabilir. Çünkü algoritmalar listeler gibi birtakım veri yapıları üzerinde işlemler yapıyor olabilir.
Onların çalışma hızı o veri yapısının dağılımına göre değişebilir. Örneğin falanca sort algoritması filance biçimdeki
dizilerde daha hızlı çalışırken başka dizilerde daha yavaş çalışıyor olabilir. Algoritmaların kıyaslanması sürecine
genel olarak *algoritma analizi (analysis of algorithm)* denilmektedir.

Bazen algoritmaların kesin sonucu bulması mevcut bilgisayarlarla seneler sürüyor olabilir. Bu tür durumlarda kesin
sonucu bulmak yerine *nispeten tatmin edici* bir sonucun bulunması da arzu edilebilmektedir. Genellikle kesin çözümü
bulmayan bu tür adımlar topluluğuna *sezgisel yöntemler (heuristics)* denilmektedir.

Sonsuz Döngüler
---------------

Python'da sonsuz döngü oluşturmak için ``while`` anahtar sözcüğünün yanındaki ifadeyi ``True`` yapabiliriz. Örneğin:

.. code-block:: python

    while True:
        ...

Burada koşul her zaman sağlanacağına göre bu döngü de her zaman yinelenecektir. Tabii bir döngünün sürekli dönmesi çoğu
kez arzu edilen bir durum değildir. Şüphesiz sonsuz döngü için ``while`` yanındaki ifadeyi sıfır dışı herhangi bir sayı
biçiminde de yazabiliriz. Örneğin:

.. code-block:: python

    while 1:
        ....

Ancak sonsuz döngü oluşturmak için ``while`` anahtar sözcüğünün yanındaki ifadeyi açıkça ``True`` yapmak daha
anlaşılabilir bir durum oluşturur. Sonsuz döngüye giren bir programı sonlandırmak için IDE'lerde özel sonlandırma
düğmeleri bulundurulmaktadır. Eğer program komut satırından çalıştırılıyorsa sonlandırma *Ctrl+C* tuş kombinasyonuyla
yapılabilir.

.. code-block:: python

    i = 0
    while True:
        print(i)
        i += 1

Kontrolün Sonda Yapıldığı while Döngüleri
-----------------------------------------

Yukarıda da belirttiğimiz gibi Python'da C/C++, Java ve C# gibi dillerde bulunan
*kontrolün sonda yapıldığı while döngüleri (do-while döngüleri)* yoktur. Bazı algoritmik problemlerde kontrolün sonda
yapıldığı ``while`` döngüleri işlemleri kolaylaştırabilmektedir.

while Döngüsünün else Kısmı
---------------------------

Aslında ``while`` deyiminde isteğe bağlı olarak bir ``else`` kısmı da bulundurulabilmektedir. Bu ``else`` kısmı
``while`` döngüsünden ``break`` dışında ya da exception dışında normal bir biçimde çıkılırken bir kez
çalıştırılmaktadır. ``else`` anahtar sözcüğü yine ``while`` anahtar sözcüğü ile aynı girinti düzeyine sahip olacak
biçimde yazılmalıdır. Örneğin:

.. code-block:: python

    i = 0
    while i < 5:
        print(i)
        i += 1
    else:
        print('ends', i)

Burada ``while`` döngüsünden koşul sağlanmaması nedeniyle çıkılırken en sonunda döngünün ``else`` kısmı da
çalıştırılacaktır. Dolayısıyla programı çalıştırdığınızda ekranda şunları göreceksiniz:

.. code-block:: text

    0
    1
    2
    3
    4
    ends 5

``while`` döngüsüne girilir girilmez koşul sağlanmıyor olsa da yine deyimin ``else`` kısmı çalıştırılmaktadır. Peki
yukarıdaki döngünün aşağıdakinden farkı nedir?

.. code-block:: python

    i = 0
    while i < 5:
        print(i)
        i += 1
    print('ends', i)

İşte döngüden ``break`` deyimi ile ya da exception oluştuğundan dolayı çıkılırsa bu ``else`` kısmı
çalıştırılmamaktadır. Örneğin:

.. code-block:: python

    i = 0
    while i < 5:
        print(i)
        val = input('break (y/n)?')
        if val == 'y':
            break
        i += 1
    else:
        print('ends', i)

Burada klavyeden *y* girildiğinde programın akışı ``break`` deyimini görecektir. Böylece döngü kırılacaktır. Ancak
``else`` kısmı çalıştırılmayacaktır. Tabii ``while`` deyiminin ``else`` kısmı çok seyrek kullanılmaktadır. ``break``
deyimi ve exception konusu ileride ele alınacaktır.

==========================================
for Döngüleri, break ve continue Deyimleri
==========================================

for Döngüleri
=============

Genel Biçim ve Çalışma Şekli
----------------------------

``for`` döngülerinin genel biçimi şöyledir:

.. code-block:: text

    for <değişken> in <dolaşılabilir nesne>: <suite>
    [else: <suite>]

Python'da ``for`` döngüleri C/C++, Java ve C#'taki belli bir miktar yinelemeye yol açan tarzda ``for`` döngüleri gibi
değildir. Python'daki ``for`` döngüleri diğer bazı dillerdeki *foreach* döngülerine benzemektedir. Python'da ``for``
döngüleri aslında dolaşılabilir nesneleri dolaşan bir döngüdür.

``for`` döngüleri şöyle çalışır: Döngünün her yinelenmesinde dolaşılabilir nesnenin sıradaki elemanı döngü değişkenine
atanır. (Tabii bu aslında onun adresinin döngü değişkenine atandığı anlamına gelmektedir.) Sonra suit çalıştırılır.
Böylece elemanlar sırasıyla tek tek ``for`` döngüsündeki değişkene atanmış olur. Dolaşılabilir nesne bittiğinde dolaşım
da biter. Örneğin:

.. code-block:: python

    a = [10, 20, 30, 40, 50]
    for x in a:
        print(x)

Burada döngünün her yinelenmesinde ``x``'e listenin elemanları (yani o elemanların adresleri) atanacaktır. Liste
elemanları bittiğinde döngü de bitecektir. Tabii aslında döngü değişkenine atama bir adres atamasıdır. Yani yukarıdaki
örnekte aslında ``x``'e sırasıyla 10, 20, 30, 40, 50 nesnelerinin adresleri atanmaktadır.

.. code-block:: python

    a = [10, 20, 30, 40, 50]

    for x in a:
        print(x, end=' ')

    print()

    i = 0
    while i < len(a):
        print(id(a[i]))
        i += 1

    print()

    for x in a:
        print(id(x))

Dolaşılabilir Nesnelerin Dolaşılması
------------------------------------

Biz ``for`` döngüleri ile dolaşılabilir olan her nesneyi dolaşabiliriz. Örneğin:

.. code-block:: python

    s = 'ankara'

    for c in s:
        print(c)

Burada yazının karakterleri ekrana bastırılmaktadır.

.. code-block:: python

    s = 'ankara'

    for c in s:
        print(c)

``for`` döngüleri dolaşılabilir nesneleri dolaşmak için kullanılan temel bir deyimdir. Biz daha önceden zaten ``list``,
``tuple``, ``set``, ``dict`` gibi sınıflar türünden nesneler yaratırken bu fonksiyonlara dolaşılabilir nesneler
verdiğimizde bu fonksiyonlar o nesneleri dolaşıp bize ilgili türden dolaşılabilir nesneler veriyordu. Yani bu
fonksiyonlar dolaşımı kendileri yapıyordu. Oysa ``for`` döngüleriyle biz doğrudan dolaşılabilir nesneleri
dolaşabilmekteyiz.

Dolaşılabilir olmayan nesnelere ``for`` döngüsüyle dolaşılamazlar. Örneğin:

.. code-block:: python

    a = 10

    for x in a:
        print(x)

Burada ``in`` anahtar sözcüğünün yanındaki ifade ``int`` türdendir. ``int`` türü de dolaşılabilir bir tür değildir.
Dolayısıyla burada bir error oluşacaktır.

Sözlüklerin Dolaşılması
-----------------------

Bir sözlük dolaşıldığında sözlüğün anahtarlarının elde edildiğini anımsayınız. Örneğin:

.. code-block:: python

    d = {'ali': 10, 'veli': 20, 'selami': 30, 'ayşe': 40, 'fatma': 50}
    for x in d:
        print(x)

Burada sözlüğün anahtarları elde edilip ekrana yazdırılmaktadır.

.. code-block:: python

    d = {'ali': 58, 'veli': 87, 'selami': 59, 'ayşe': 98, 'fatma': 81}

    for x in d:
        print(x)

``dict`` sınıfının ``items`` metodunun dolaşılabilir bir nesne verdiğini, o nesne dolaşıldığında anahtar-değer
çiftlerine ilişkin demetlerin elde edildiğini anımsayınız. Örneğin:

.. code-block:: python

    d = {'ali': 10, 'veli': 20, 'selami': 30, 'ayşe': 40, 'fatma': 50}

    for t in d.items():
        print(t)

Burada sözlüğün anahtar-değer çiftleri ekrana yazdırılmaktadır. Program çalıştırıldığında ekranda şunları
göreceksiniz:

.. code-block:: text

    ('ali', 10)
    ('veli', 20)
    ('selami', 30)
    ('ayşe', 40)
    ('fatma', 50)

.. code-block:: python

    d = {'ali': 10, 'veli': 20, 'selami': 30, 'ayşe': 40, 'fatma': 50}

    for t in d.items():
        print(t)

range Fonksiyonu ile Klasik for Döngüsünün Emüle Edilmesi
---------------------------------------------------------

Biz Python'da C, C++, Java ve C# gibi dillerdeki ``for`` döngülerini ``range`` fonksiyonu ile emüle edebiliriz.
Örneğin:

.. code-block:: python

    for i in range(n):
        ...

Bu ``for`` döngüsü C'deki aşağıdaki ``for`` döngüsüne benzemektedir:

.. code-block:: text

    for (i = 0; i < n; ++i) {
        ...
    }

Örneğin:

.. code-block:: python

    for i in range(10):
        print(i, end=' ')

.. code-block:: python

    for i in range(10):
        print(i, end=' ')

Tabii diğer dillerdeki klasik ``for`` döngülerine benzer bir döngü ``while`` ile de oluşturabilir. Örneğin:

.. code-block:: python

    i = 0
    while i < 10:
        print(i)
        i += 1

Buradaki kod işlevsel olarak aşağıdaki ile eşdeğerdir:

.. code-block:: python

    for i in range(10):
        print(i)

İndeks Yoluyla ve Doğrudan Dolaşma
----------------------------------

Bir liste, demet ya da string'i dolaşmak isteyelim. ``for`` döngüsü ile iki alternatif yöntem kullanılabilir.
Birincisi indeks yoluyla dolaşma olabilir. Örneğin:

.. code-block:: python

    a = [10, 20, 30, 40, 50]

    for i in range(len(a)):
        print(a[i], end=' ')

İkincisi onu doğrudan dolaşmak olabilir. Örneğin:

.. code-block:: python

    for x in a:
        print(x, end=' ')

.. code-block:: python

    a = [10, 20, 30, 40, 50]

    for i in range(len(a)):
        print(a[i], end=' ')

    print()

    for x in a:
        print(x, end=' ')

Döngü Değişkeninin Değiştirilmesi
---------------------------------

``for`` döngüsünde biz döngü değişkenini değiştirmekle dolaşılabilir nesneyi değiştirmiş olmayız. Örneğin bir listenin
elemanlarını onların kareleriyle değiştirmek isteyelim. Bunu şöyle yapamayız:

.. code-block:: python

    for x in a:
        x = x ** 2

Çünkü biz burada ``x``'i değiştiriyoruz, ``a``'da bir değişiklik yapmıyoruz. ``int`` türü değiştirilemez olduğu için
burada aslında ``x`` yeni yaratılan başka bir ``int`` nesneyi gösteriyor olmaktadır. Ancak örneğin:

.. code-block:: python

    for i in range(len(a)):
        a[i] = a[i] ** 2

Burada gerçekten liste elemanları değiştirilmiştir.

.. code-block:: python

    a = [1, 2, 3, 4, 5]

    for x in a:
        x = x ** 2

    print(a)

    for i in range(len(a)):
        a[i] = a[i] ** 2

    print(a)

Dolaşılabilir Nesnelerden Oluşan Dolaşılabilir Nesneler
-------------------------------------------------------

Tabii dolaşılabilir bir nesne de dolaşılabilir nesnelerden oluşuyor olabilir. Örneğin bir demet listesi söz konusu
olabilir. Bu durumda biz listeyi dolaştığımızda demetleri elde ederiz:

.. code-block:: python

    a = [('ali', 100, 'eskişehir'), ('veli', 200, 'konya'), ('selami', 300, 'nevşehir'),
     ('ayşe', 400, 'sivas'), ('fatma', 700, 'istanbul')]

    for t in a:
        print(t)

Burada her dolaşımda elde edilen demetler de iç bir ``for`` döngüsüyle dolaşılabilir. Örneğin:

.. code-block:: python

    a = [('ali', 100, 'eskişehir'), ('veli', 200, 'konya'), ('selami', 300, 'nevşehir'),
     ('ayşe', 400, 'sivas'), ('fatma', 700, 'istanbul')]

    for t in a:
        for x in t:
            print(x, end=' ')
        print()

.. code-block:: python

    a = [(1, 2), (3, 4), (5, 6), (7, 8), (9, 10)]

    for t in a:
        print(t)

    print()

    for t in a:
        for k in t:
            print(k, end=' ')
        print()

Tabii listenin elemanı bir liste ise listeler dolaşılabilir nesneler olduğu için biz döngü değişkeni yoluyla eleman
olan listelerde değişiklikler yapabiliriz. Örneğin:

.. code-block:: python

    a = [['ali', 100, 'eskişehir'], ['veli', 200, 'konya'], ['selami', 300, 'nevşehir'],
        ['ayşe', 400, 'sivas'], ['fatma', 700, 'istanbul']]

    for x in a:
        x.append(100)

Burada listenin her elemanındaki listelere ekleme yapılmıştır.

Açım (Unpacking) İşleminin for Döngüsünde Yapılması
---------------------------------------------------

Eğer ``for`` döngüsü ile dolaşımda dolaştıkça elde edilen nesneler de dolaşılabilir ise biz *açım (unpacking)*
işlemini ``for`` döngüsünün içerisinde yapabiliriz. Örneğin:

.. code-block:: python

    a = [(1, 2), (3, 4), (5, 6), (7, 8), (9, 10)]

    for t in a:
        x, y = t
        print(x, y)

Aslında bu açım doğrudan ``for`` döngüsünün sentaksında da yapılabilmektedir. Örneğin:

.. code-block:: python

    for x, y in a:
        print(x, y)

Yani biz dolaşılabilir bir nesneyi ``for`` ile dolaşırken eğer dolaşımdan elde ettiğimiz nesneler de dolaşılabilir ise
doğrudan ana nesneyi açım yaparak dolaşabiliriz. Tabii bu açım işleminde köşeli parantezler ya da normal parantezler de
kullanılabilir. Ancak gereksizdir. Örneğin:

.. code-block:: python

    for [x, y] in a:
        print(x, y)

    for (x, y) in a:
        print(x, y)

.. code-block:: python

    a = [(1, 2), (3, 4), (5, 6), (7, 8), (9, 10)]

    for t in a:
        x, y = t
        print(x, y)

    print()

    for x, y in a:
        print(x, y)

_ Değişkeninin Kullanımı
------------------------

Python'da ``_`` normal bir değişken ismi olarak kullanılabilmektedir. Ancak genel olarak programcılar ``_`` ismini
*ben bu değişkenle ilgilenmiyorum, yalnızca bu değişkeni yer tutucu olarak kullanıyorum* anlamında kullanmaktadır.
Örneğin biz 1000 kere dönen bir döngüde bir şeyler yapacak olalım. Ancak döngü değişkenini döngü içerisindeki suit'te
hiç kullanmayacak olalım. Bu durumu vurgulamak için döngü değişkeni için ``_`` ismini kullanabiliriz. Örneğin:

.. code-block:: python

    for _ in range(1000):
        ...

.. code-block:: python

    for _ in range(1000):
        pass

Sözlüklerin Dolaşılması (Devam)
-------------------------------

Sözlüklerin de dolaşılabilir olduğunu, sözlükleri dolaştıkça anahtarların elde edildiğini anımsayınız. Tabii elimizde
bir anahtar varsa biz onun değerini de elde edebiliriz. Python'da eskiden sözlük nesneleri dolaşıldığında anahtarların
hangi sırada dolaşılacağının bir garantisi yoktu. Ancak 3.7 ile birlikte artık dolaşımın anahtarların sözlüğe
eklendiği sırayla yapılması garanti edilmiştir.

.. code-block:: python

    d = {10: 'ali', 20: 'veli', 5: 'selami'}

    d[100] = 'sacit'
    d[300] = 'fehmi'

    for x in reversed(d):
        print(x)

.. code-block:: python

    d = {'ali': 10, 'veli': 20, 'selami': 30, 'ayşe': 40, 'fatma': 50}

    for key in d:
        print(key, d[key])

``dict`` sınıfının ``items`` isimli metodunun bize dolaşılabilir bir nesne verdiğini, o nesne dolaşıldığında da anahtar
değer çiftlerinden oluşan demetlerin elde edildiğini anımsayınız. O zaman biz sözlükteki anahtar değer çiftlerini şöyle
de elde edebiliriz:

.. code-block:: python

    for key, value in d.items():
        print(key, value)

.. code-block:: python

    d = {'ali': 10, 'veli': 20, 'selami': 30, 'ayşe': 40, 'fatma': 50}

    for t in d.items():
        print(t)

    print()

    for key, value in d.items():
        print(key, value)

Kümelerin Dolaşılması
---------------------

Küme nesnelerinin dolaşılabilir olduğunu belirtmiştik. Ancak bir küme nesnesi dolaşıldığında dolaşımın hangi sırada
yapılacağının bir garantisi yoktur. Örneğin:

.. code-block:: python

    s = {'ali', 'veli', 'selami', 'ayşe', 'fatma'}

    for name in s:
        print(name)

Burada isimlerin hangi sırada ekranda görüneceğinin bir garantisi yoktur.

.. code-block:: python

    s = {'ali', 'veli', 'selami', 'ayşe', 'fatma'}

    for name in s:
        print(name)

Walrus Operatörünün for Döngüsünde Kullanılması
-----------------------------------------------

``for`` döngüsünde ``in`` anahtar sözcüğünün yanındaki ifadede walrus operatörü kullanılabilir. Ancak ifadenin parantez
içerisine alınması gerekmektedir. Örneğin:

.. code-block:: python

    for x in (b := a):
        pass

Burada hem ``a`` ``b``'ye atanmış hem de ``for`` döngüsüyle dolaşılmıştır.

Tersten Dolaşım
---------------

Dolaşılabilir bir nesneyi tersten dolaşabilir miyiz? Bunun yanıtı
*o nesneye ilişkin sınıfı yazan kişi buna izin verdiyse dolaşabiliriz* biçimindedir. Tabii ``str`` gibi, ``list``
gibi, ``tuple`` gibi nesneler ters indekslemeyle ya da ters çeviren dilimleme ile tersten dolaşılabilirler. Bu türlere
daha önceden de belirttiğimiz gibi *sequence type* denilmektedir.

Aşağıda bir listenin tersten dolaşımına bir örnek görüyorsunuz.

.. code-block:: python

    a = [10, 20, 30, 40, 50]

    for i in range(len(a) - 1, -1, -1):
        print(a[i], end=' ')

    print()

    for x in a[::-1]:
        print(x, end=' ')

Tersten dolaşım daha önce görmüş olduğumuz built-in ``reversed`` fonksiyonu ile yapılabilmektedir. Anımsanacağı gibi
``reversed`` fonksiyonu bize tersten dolaşılabilir bir nesne vermekteydi. O zaman tersten dolaşımı aşağıdaki gibi de
yapabiliriz:

.. code-block:: python

    a = [10, 20, 30, 40, 50]

    for x in reversed(a):
        print(x, end=' ')

.. code-block:: python

    a = [10, 20, 30, 40, 50]

    for x in reversed(a):
        print(x, end=' ')

Tabii biz her dolaşılabilir nesneyi ``reversed`` fonksiyonuna sokamayız. Bir dolaşılabilir nesnenin tersten
dolaşılabilirliği o sınıfı yazanlar tarafından sağlanmaktadır. Örneğin kümeler dolaşılabilir nesnelerdir. Kümeler
dolaşıldığında elemanların hangi sırada elde edileceğinin bir garantisi yoktur. Ancak kümeler tersten dolaşılabilir
değildir. Dolayısıyla biz bir küme nesnesini ``reversed`` fonksiyonuna sokamayız.

Python'da 3.7 versiyonundan önce sözlük nesnelerinin tıpkı küme nesnelerinde olduğu gibi hangi sırada dolaşılacağının
bir garantisi yoktu. Dolayısıyla eskiden sözlük nesneleri tersten dolaşılabilir değildi. Ancak 3.7 ile birlikte sözlük
nesnelerinin anahtarlarının onların eklenme sırasına göre dolaşılması garanti edilmiştir. Dolayısıyla 3.7 ile birlikte
artık sözlük nesneleri de tersten dolaşılabilir hale getirilmiştir. Örneğin:

.. code-block:: python

    d = {'ali': 10, 'veli': 20, 'selami': 30, 'ayşe': 40, 'fatma': 50}

    for x in reversed(d):
        print(x)

Burada anahtarlar ters sırada ekrana yazdırılmaktadır.

.. code-block:: python

    d = {'ali': 10, 'veli': 20, 'selami': 30, 'ayşe': 40, 'fatma': 50}

    for x in reversed(d):
        print(x)

for Döngüsü ile Sonsuz Döngü
----------------------------

Peki ``for`` döngüsüyle sonsuz döngüler oluşturabilir miyiz? Bu işlem ancak sonsuz sayıda değer veren özel dolaşılabilir
nesnelerle yapılabilmektedir. Örneğin ``itertools`` modülündeki ``count`` isimli fonksiyon bize 0'dan itibaren sonsuza
kadar ardışık ``int`` değerler vermektedir. Biz de bu ``count`` ile bir sonsuz döngü etkisi yaratabiliriz. Örneğin:

.. code-block:: python

    for _ in count():
        ...

Tabii aslında sonsuz döngülerin ``for`` ile değil ``while`` ile oluşturulması daha uygundur. Örneğin:

.. code-block:: python

    while True:
        ...

for Döngüsünün else Kısmı
-------------------------

``for`` döngüsünün de isteğe bağlı olarak bir ``else`` kısmı olabilir. Döngünün ``else`` kısmı döngünün normal
sonlanmasında bir kez çalıştırılmaktadır. Ancak tıpkı ``while`` döngülerinde olduğu gibi eğer döngüden ``break`` deyimi
ya da exception nedeniyle çıkılırsa bu ``else`` kısmı çalıştırılmamaktadır. Yine ``else`` anahtar sözcüğü ``for``
anahtar sözcüğü ile aynı girinti düzeyine sahip olmalıdır. Örneğin:

.. code-block:: python

    for i in range(10):
        print(i)
    else:
        print('ends')

Aşağıdaki örnekte döngü ``break`` deyimi ile kırıldığında ``else`` kısmı çalıştırılmayacaktır:

.. code-block:: python

    for i in range(10):
        print(i)
        val = input('break (y/n)?')
        if val == 'y':
            break
    else:
        print('ends')

``for`` döngüsünün de ``else`` kısmı çok seyrek kullanılmaktadır.

break Deyimi
============

``break`` deyimi yalnızca döngüler içerisinde (yani ``while`` ve ``for`` döngüleri içerisinde) kullanılabilir. Genel
biçimi şöyledir:

.. code-block:: python

    break

Programın akışı ``break`` anahtar sözcüğünü gördüğünde döngü deyimi sonlandırılır ve akış döngüden sonraki ilk deyim
ile devam eder. Tabii genellikle ``break`` bir koşul ile birlikte kullanılır. Örneğin:

.. code-block:: python

    while True:
        ...
        if koşul:
            break
        ...

Örneğin:

.. code-block:: python

    while True:
        val = float(input('Bir sayı giriniz:'))
        if val == 0:
            break
        print(val * val)

Burada bir sonsuz döngü içerisinde girilen değerin karesi yazdırılmaktadır. Ancak klavyeden 0 girildiğinde ``break``
ile döngü deyimi sonlandırılacaktır.

.. code-block:: python

    while True:
        val = float(input('Bir sayı giriniz:'))
        if val == 0:
            break
        print(val * val)

Örneğin kullanıcıdan parola isteyelim. Eğer kullanıcı parolayı yanlış girmişse en fazla üç deneme hakkı olsun. Böyle
bir kod parçasını nasıl yazabiliriz? Burada ilk akla gelen yöntem en fazla 3 kez dönecek bir döngü oluşturmak ancak
parola doğru girilmişse döngüden erken bir biçimde çıkmaktır:

.. code-block:: python

    for i in range(3):
        passwd = input('Enter password:')
        if passwd == 'maviay':
            print('ok')
            break
        else:
            print('invalid password!')

    if passwd != 'maviay':
        print('try again later...')

Tabii aslında ``if`` deyiminin doğruysa kısmında ``break`` var ise o ``if`` deyiminin ``else`` kısmına gerek yoktur.
Yani ``else`` kısmı aslında ``if`` deyiminin dışına alınabilir. Örneğin:

.. code-block:: python

    for i in range(3):
        passwd = input('Enter password:')
        if passwd == 'maviay':
            print('ok')
            break
        print('invalid password!')

Burada zaten ``if`` deyimi doğruysa döngü kırılacağı için akış aşağıya hiç geçmeyecektir.

İç İçe Döngülerde break
-----------------------

İç içe döngülerde ``break`` yalnızca kendi döngüsünü sonlandırmaktadır. Örneğin:

.. code-block:: python

    for i in range(10):
        for k in range(10):
            print(f'({i}, {k})')
            response = input('break? (y/n):')
            if response == 'y':
                break
    print('program continues...')

Burada ``'y'`` tuşuna basıldığında içteki döngü sonlanacak ancak dıştaki döngü sonlanmayacaktır. C, C++, C# gibi
dillerde tüm döngülerden tek hamlede çıkabilmek için ``goto`` deyimi kullanılmaktadır. Ancak Python'da ``goto`` deyimi
yoktur. Dolayısıyla iç döngüden çıktıktan sonra dış döngüde de yeniden ``break`` uygulanması gerekir. Örneğin:

.. code-block:: python

    for i in range(10):
        for k in range(10):
            print(f'({i}, {k})')
            response = input('break? (y/n):')
            if response == 'y':
                break
        if response == 'y':
            break

    print('program continues...')

.. code-block:: python

    for i in range(10):
        for k in range(10):
            print(f'({i}, {k})')
            response = input('break? (y/n):')
            if response == 'y':
                break
        if response == 'y':
            break

    print('program continues...')

continue Deyimi
===============

Döngüler içerisinde kullanılan diğer bir deyim de ``continue`` deyimidir. Deyimin genel biçimi şöyledir:

.. code-block:: python

    continue

Programın akışı ``continue`` anahtar sözcüğünü gördüğünde döngü başa sararak yeni bir yinelemeye geçilir. ``break``
deyimi döngünün kendisini sonlandırırken ``continue`` deyimi döngü içerisindeki suite'i sonlandırmaktadır. Yani akış
``continue`` deyimini gördüğünde sanki suit bitmiş de yeni bir yineleme yapılıyormuş gibi bir etki oluşur. Ancak
``continue`` deyimine ``break`` deyiminden çok daha seyrek gereksinim duyulmaktadır. Örneğin:

.. code-block:: python

    for i in range(10):
        if i % 2 == 0:
            continue
        print(i)

Burada çift sayılarda programın akışı ``continue`` deyimini göreceği için döngü başa saracaktır. Dolayısıyla ekrana
yalnızca tek sayılar basılacaktır. Tabii biz bu örneği ``continue`` deyiminin çalışmasını açıklamak için verdik. Yoksa
amacımız tek sayıları yazdırmak olsaydı onu şöyle de yapabilirdik:

.. code-block:: python

    for i in range(10):
        if i % 2 == 1:
            print(i)

.. code-block:: python

    for i in range(10):
        if i % 2 == 0:
            continue
        print(i)

Komut Yorumlayıcı Örnekleri
---------------------------

Aşağıdaki örnekte bir imleç çıkartılmakta ve bu imleç eşliğinde kullanıcının komut girmesi istenmektedir. Eğer
kullanıcı hiçbir komut girmeden ENTER tuşuna basarsa ``continue`` deyimi ile döngü başa sarılmaktadır. *quit* komutu
girildiğinde ise komut yorumlayıcı sonlandırılmaktadır.

.. code-block:: python

    while True:
        cmd = input('CSD>').strip()
        if cmd == 'quit':
            break
        if cmd == '':
            continue
        if cmd == 'dir':
            print('dir command executes...')
        elif cmd == 'del':
            print('del command executes...')
        elif cmd == 'cls':
            print('cls command executes...')
        else:
            print(f'invalid command: {cmd}')

Aşağıda bir imleç eşliğinde dört işlem yapan bir program örneği verilmiştir. Bu programda kullanıcı imleçte
*"3 \* 2"* gibi dört işlemden birini yazıp ENTER tuşuna basmaktadır. Program da işlemin sonucunu ekrana yazdırmaktadır.
*quit* ile programdan çıkılmaktadır. Ancak bu programda operatörler ile operand'lar arasında en az bir boşluk
karakterinin bulunması gerekir. Örneğin *"3\*   2"* gibi bir komut geçerli değildir. Ayrıca programda operand'ların
``float`` sayılara uygun olup olmadığı bizim henüz görmediğimiz exception mekanizmasıyla kontrol edilmiştir.

.. code-block:: python

    while True:
        cmd = input('CSD>').strip()
        if cmd == 'quit':
            break
        if cmd == '':
            continue
        terms = cmd.split()
        if len(terms) != 3:
            print('invalid command')
            continue
        try:
            op1 = float(terms[0])
            op2 = float(terms[2])
        except:
            print('invalid float number!')
            continue

        if terms[1] == '*':
            result = op1 * op2
        elif terms[1] == '/':
            result = op1 / op2
        elif terms[1] == '+':
            result = op1 + op2
        elif terms[1] == '-':
            result = op1 - op2
        else:
            print('invalid operator!')
            continue
        print(result)

================================================
continue ve pass Deyimleri, match Deyimine Giriş
================================================

continue Deyiminin Kullanımı
============================

``continue`` deyimi genellikle döngü içerisindeki uzun ``if`` bloklarını elimine etmek için kullanılmaktadır. Örneğin:

.. code-block:: python

    while True:
        a = int(input())
        if a % 7 == 0:
            ...
            ...
            ...
            ...
            ...

Bu döngü ``continue`` ile daha anlaşılabilir bir hale getirilebilir:

.. code-block:: python

    while True:
        a = int(input())
        if a % 7 != 0:
            continue
        ...
        ...
        ...
        ...
        ...

Bir Sayının Basamak Sayısının Bulunması
=======================================

Bir sayının basamak sayısını bulmak isteyelim. Bunu nasıl yapabiliriz? Klasik çözüm sayıyı 0 olmayana kadar sürekli
tamsayılı biçimde (floordiv operatörüyle) 10'a bölmek ve bir sayaçla bu işlemin kaç kez yapıldığını hesaplamaktır.
Örneğin:

.. code-block:: python

    a = int(input('Bir sayı giriniz:'))

    count = 0
    while a:
        count += 1
        a //= 10

    print(count)

.. code-block:: python

    a = int(input('Bir sayı giriniz:'))

    count = 0
    while a:
        count += 1
        a //= 10

    print(count)

Tabii aslında sayının basamak sayısı hiç döngü kullanmadan 10 tabanına göre logaritmasının 1 fazlası olarak elde
edilebilir. 10 tabanına göre logaritma hesabı yapan standart ``math`` modülünde ``log10`` isimli bir fonksiyon vardır.
Bu fonksiyon sonucu bize ``float`` olarak verir. ``float`` sayıyı noktadan kurtarmak için ``int`` dönüştürmesi
yapılabilir. Örneğin:

.. code-block:: python

    import math

    a = int(input('Bir sayı giriniz:'))
    result = int(math.log10(a)) + 1
    print(result)

.. code-block:: python

    import math

    a = int(input('Bir sayı giriniz:'))
    result = int(math.log10(a)) + 1
    print(result)

Alternatif bir çözüm de ``int`` türden sayıyı önce yazıya yani ``str`` türüne dönüştürmek sonra karakter uzunluğuna
bakmak olabilir. Örneğin:

.. code-block:: python

    val = int(input('Bir sayı giriniz:'))

    result = len(str(val))
    print(result)

Tabii eğer sayı negatifse ``-`` sembolünden dolayı uzunluk 1 fazla çıkacaktır. Bu durumda önce mutlak değer alınabilir
ya da aşağıdaki gibi bir çıkartım terimi eklenebilir:

.. code-block:: python

    result = len(str(val)) - (val < 0)

.. code-block:: python

    val = int(input('Bir sayı giriniz:'))

    result = len(str(val)) - (val < 0)
    print(result)

pass Deyimi
===========

Python'da ``pass`` deyimi *boş deyim* anlamına gelmektedir. Normalde ``if`` gibi ``while`` gibi ``for`` gibi
deyimlerde bir suite bulundurmak zorunludur. Ancak bazen biz içi boş bir suit oluşturmak isteyebiliriz. İşte o zaman
``pass`` deyimi kullanılır. Örneğin:

.. code-block:: python

    for _ in range(10000000):
        pass

Burada programcı ``for`` döngüsünün içerisinde bir şey yapmak istememiştir. Programcının belki de amacı akışı bir süre
meşgul bir döngüde bekletmektir. C, C++, Java ve C# gibi dillerde ``';'`` boş deyim anlamına gelir. Ancak Python'da
böyle bir kullanım yoktur.

.. code-block:: python

    for i in range(10):
        print(i)
        for k in range(10000000):
            pass

Örneğin biz kullanıcıyı pozitif bir değer girme konusunda zorlamak isteyebiliriz. Bunu bir ``while`` döngüsü içerisinde
Walrus operatörü kullanarak sağladığımızı düşünelim. Ancak bu durumda gerçekten de döngünün içerisinde yapacak bir şey
kalmamaktadır. O halde biz de ``pass`` deyimini sentaksın gereksinim duyduğu suite yerine yerleştirebiliriz. Örneğin:

.. code-block:: python

    import math

    while (val := float(input('Pozitif bir sayı giriniz:'))) < 0:
        pass

Burada ``while`` döngüsü klavyeden negatif değer girildiği sürece yinelenecektir.

.. code-block:: python

    import math

    while (val := float(input('Pozitif bir sayı giriniz:'))) < 0:
        pass

    result = math.sqrt(val)
    print(result)

pass ve continue Deyimlerinin Karşılaştırılması
-----------------------------------------------

Yukarıdaki örneklerde kişiler sanki ``pass`` deyimi gereksizmiş gibi bir izlenime kapılabilmektedir. ``continue`` bir
deyim olduğuna göre ve sonraki yinelemeye geçmeyi sağladığına göre yukarıdaki örneklerde ``pass`` yerine ``continue``
yerleştirsek aynı durumu oluşturabiliriz. Örneğin:

.. code-block:: python

    for _ in range(10000000):
        pass

ile aşağıdaki deyim arasında işleyiş bakımından gerçekten bir fark yoktur:

.. code-block:: python

    for _ in range(10000000):
        continue

Ancak ``continue`` deyimi ``pass`` deyiminin yerini tutamamaktadır. Çünkü ``continue`` deyimi yalnızca döngülerde
kullanılabilmektedir. Halbuki ``pass`` deyimi normal bir deyimdir. Her yerde kullanılabilir. Örneğin ilerleyen
zamanlarda fonksiyonlar konusunu göreceğiz. Fonksiyonlar da suit içermektedir. Dolayısıyla örneğin içi boş bir
fonksiyon yazmak için ``continue`` deyimini kullanamayız. Fakat ``pass`` deyimini kullanabiliriz:

.. code-block:: python

    def foo():
        pass

pass Deyiminin Diğer Kullanımları
---------------------------------

Tabii aslında ``pass`` deyimi suite içerisinde kullanılmak zorunda değildir. Herhangi bir yerde kullanılabilir.
``pass`` deyimi hiçbir işleme yol açmaz. Şüphesiz herhangi bir yerde gereksiz ``pass`` kullanımı da kötü bir tekniktir.
Örneğin:

.. code-block:: python

    x = 10
    pass                # gerek yok, kötü teknik!
    print(x)
    pass                # gerek yok, kötü teknik!
    print(x * x)

``pass`` deyimi ileride görecek olduğumuz fonksiyonlar, sınıflar gibi deyimlerde de boş suit oluşturmak amacıyla da
kullanılabilmektedir:

.. code-block:: python

    def foo():      # içi boş fonksiyon
        pass

    class Sample:   # içi boş sınıf
        pass

match Deyimine Giriş
====================

Python'da diğer bazı dillerdeki gibi bir ``switch`` deyimi yoktu. Ancak Python'un 3.10 versiyonuyla birlikte dile
``match`` adı altında ``switch`` benzeri bir deyim eklenmiştir. Kursun yapıldığı sırada Python'un son versiyonu
3.12.7'dir. Dolayısıyla aşağıda açıklanacak olan ``match`` deyiminin çalıştırılması için yorumlayıcınızın versiyonuna
dikkat ediniz. Eğer Anaconda dağıtımında çalışıyorsanız, *Environment* sekmesinden yeni bir *Virtual Environment*
yaratıp Python'un en güncel versiyonunu yükleyebilirsiniz. Spyder IDE'sinde *durum çubuğunda (status bar)* kullanılan
Python'un versiyon numarası yazmaktadır. Komut satırında Python'un versiyon numarasını aşağıdaki gibi
öğrenebilirsiniz:

.. code-block:: text

    python --version

Python'daki ``match`` deyimi diğer bazı dillerdeki ``switch`` deyiminden daha ayrıntılı ve daha yeteneklidir.
``match`` deyimi *Structural Pattern Matching* başlığı altında PEP-634 dokümanında açıklanmıştır. PEP-636 dokümanı da
eğitici (tutorial) biçimde hazırlanmıştır.

===============================
match Deyimi ve Koşul Operatörü
===============================

match Deyimi
============

Genel Biçim ve Çalışma Şekli
----------------------------

``match`` deyiminin genel biçimi şöyledir:

.. code-block:: text

    match <ifade>:
        case <kalıp>:
            <suit>
        case <kalıp>:
            <suit>
        case <kalıp>:
            <suit>
        ....

``match`` deyimi şöyle çalışmaktadır: Yorumlayıcı önce ``match`` anahtar sözcüğünün yanındaki ifadeyi inceler. Sonra
``case`` bölümlerini sırasıyla gözden geçirir. ``match`` ifadesi ile bir ``case`` bölümündeki kalıp uyuşursa ilk
uyuşumun ilk sağlandığı ``case`` bölümündeki suite'i çalıştırır.

Diğer bazı dillerde olduğu gibi Python'da ``case`` bölümleri ``break`` gibi bir deyimle sonlandırılmamaktadır.
``match`` deyiminde zaten bir ``case`` kalıbı ile uyuşum sağlandığında yalnızca o ``case`` bölümündeki deyimler
çalıştırılmaktadır. ``match`` deyiminde diğer bazı dillerde olduğu gibi *aşağıya düşme (fall through)* mekanizması da
yoktur. Bir ``case`` bölümü uyuşumu sağlarsa yalnızca o ``case`` bölümü çalıştırılır. Sonra ``match`` deyimi biter ve
programın akışı sonraki deyim ile devam eder.

Python'un ``match`` deyiminde ``case`` bölümlerinde birden fazla uyuşum söz konusu olabilir. Bu durumda yukarıdan
aşağıya doğru ilk uyuşan ``case`` bölümü çalıştırılmaktadır. Örneğin:

.. code-block:: python

    a = int(input('Bir değer giriniz:'))

    match a:
        case 1:
            print('bir')
        case 2:
            print('iki')
        case 3:
            print('üç')
        case 4:
            print('dört')
        case 5:
            print('beş')

Burada eğer ``a`` ifadesi hangi değere eşitse o değere ilişkin ``case`` bölümünün suit'i çalıştırılır.

``match`` deyiminde ``case`` bölümleri aynı girinti düzeyine sahip olmak zorundadır. Ancak farklı ``case``
bölümlerinin suit'lerinin aynı girinti düzeyine sahip olması gerekmez.

.. code-block:: python

    a = int(input('Bir değer giriniz:'))

    match a:
        case 1:
            print('bir')
        case 2:
            print('iki')
        case 3:
            print('üç')
        case 4:
            print('dört')
        case 5:
            print('beş')

_ Kalıbı (Default Bölüm)
------------------------

Diğer bazı dillerde ``switch`` deyiminin eğer hiçbir ``case`` bölümü uyuşum sağlamazsa çalıştırılan bir *default*
bölümü vardır. Python'un ``match`` deyiminde *default* bölüm yoktur. Ancak onunla aynı anlama gelen ``_`` kalıbı
vardır. Bu kalıp eğer yukarıdaki kalıpların hiçbiri uyum sağlamazsa uyum sağlar. ``_`` kalıbı ``case`` bölümlerinin
sonuna yerleştirilmek zorundadır. (C, C++, Java ve C# gibi dillerde ``default`` bölümün sonda bulundurulmak zorunda
olmadığını anımsayınız.)

.. code-block:: python

    a = int(input('Bir değer giriniz:'))

    match a:
        case 1:
            print('bir')
        case 2:
            print('iki')
        case 3:
            print('üç')
        case 4:
            print('dört')
        case 5:
            print('beş')
        case _:
            print('hiçbiri')

Kalıp Türleri
-------------

Yukarıda belirttiğimiz gibi Python'a eklenen ``match`` deyimi oldukça detaylı ve yetenekli bir deyimdir. ``case``
bölümlerindeki kalıplar değişik biçimde oluşturulabilmektedir. ``case`` bölümlerinde kullanılan kalıplar şunlardır:

* ``as`` Kalıbı (As Pattern)
* Veya Kalıbı (Or Pattern)
* Sabit Kalıbı (Literal Pattern)
* Capture Kalıbı (Capture Pattern)
* Joker Kalıbı (Wildcard Pattern)
* Değer Kalıbı (Value Pattern)
* Grup Kalıbı (Group Pattern)
* Dizilim Kalıbı (Sequence Pattern)
* Sözlük Kalıbı (Mapping Pattern)
* Sınıf Kalıbı (Class Pattern)

Biz kursumuzda bu kalıpları karışık sırada gözden geçireceğiz. Deyimin ayrıntılı açıklaması PEP 634'te öğretici
örnekler (tutorial) PEP 635'te verilmiştir.

``match`` deyiminde önce yorumlayıcı ``match`` anahtar sözcüğünün yanındaki ifadenin değerini elde eder. Sonra
sırasıyla yukarıdan aşağıya doğru bu değerle uyuşan bir ``case`` bölümü var mı diye ``case`` bölümlerini gözden
geçirir. Akış ilk uyuşan ``case`` bölümüne aktarılmaktadır. O ``case`` bölümündeki suite çalıştırıldıktan sonra
``match`` deyiminin çalışması biter. Program sonraki deyimle çalışmaya devam eder. Python'da aynı ifadeye uyum sağlayan
birden fazla ``case`` bölümünün bulunabileceğine dikkat ediniz. Statik tür sistemine sahip programlama dillerinde genel
olarak böyle bir durum söz konusu değildir.

Sabit Kalıbı
------------

Yukarıdaki örneklerde biz ``case`` anahtar sözcüğünün yanına birer sabit yazdık. (Buraya diğer dillerdeki gibi sabit
ifadeleri yazamayız. Tek bir sabit yazmak zorundayız). Bu tür kalıplara *sabit kalıpları (literal patterns)*
denilmektedir. Sabit kalıpları tek bir sabitten oluşur. Bu sabitler string de olabilir.

Sabit kalıbında ``match`` anahtar sözcüğünün yanındaki ifadenin türü ``int`` ise ``case`` ifadelerinin de ``int``
türden olması gerekmektedir. ``match`` anahtar sözcüğünün yanındaki ifadenin türü ``float`` ise ``case`` bölümündeki
sabit ``int`` ya da ``float`` olabilir. Anımsanacağı gibi ``float`` değerlerin tam eşitliğinin karşılaştırılması sorunlu
bir durumdur. Bu nedenle her ne kadar yasak değilse de ``case`` bölümlerinde ``float`` sabitlerin kullanılması iyi bir
teknik değildir.

``match`` anahtar sözcüğünün yanındaki ifade ``case`` bölümünde sabit kalıbı kullanılıyorsa ``==`` operatörüyle
karşılaştırılmaktadır.

.. code-block:: python

    s = input('Bir şehir giriniz:')

    match s:
        case 'ankara':
            print('06')
        case 'eskişehir':
            print('26')
        case 'kocaeli':
            print('41')
        case 'adana':
            print('01')
        case 'izmir':
            print('35')
        case _:
            print('hiçbiri')

Veya Kalıbı
-----------

Bir ``case`` bölümünde *veya* biçiminde birden fazla kalıp ``|`` atomu ile oluşturulabilmektedir. Bu kalıba
*veya kalıbı (or pattern)* denilmektedir. Örneğin:

.. code-block:: text

    case 1 | 2 | 3:
        pass

Burada bu kalıplardan herhangi biri uyuşum sağlarsa ilgili ``case`` bölümü çalıştırılır.

.. code-block:: python

    while True:
        cmd = input('CSD>').strip()
        if cmd == '':
            continue
        match cmd:
            case 'copy':
                print('copy executes')
            case 'rename':
                print('rename executes')
            case 'del' | 'erase' | 'remove':
                print('delete executes...')
            case 'quit' | 'exit':
                break
            case _:
                print(f'invalid command: {cmd}')

as Cümleceği
------------

Veya kalıbında kalıbı parantez içerisine alarak ``case`` bölümüne bir ``as`` cümleceği de ekleyebiliriz. Eklediğimiz bu
``as`` cümleceğini bir değişken izlemelidir. Bu değişken hangi veya kalıbı uyuşum sağladıysa onun değerini barındırır.
Örneğin:

.. code-block:: text

    case ('del' | 'erase' | 'remove') as as_cmd:
        print(f'{as_cmd} executes...')

Burada *del*, *erase* ya da *remove* komutlarından hangisi yazılmışsa ``as_cmd`` onu belirtecektir. Eğer ilgili
``case`` bölümü uyuşum sağlamazsa ``as`` anahtar sözcüğünün yanındaki değişken hiç yaratılmamış olacağına dikkat
ediniz. Bu nedenle buradaki ``as`` değişkenini ``match`` deyimi dışında kullanırken dikkat ediniz.

Aşağıdaki örnekte veya kalıbında ``as`` cümleceği kullanılmıştır. Bu örnekte zaten ``match`` ifadesi uyuşum sağlayan
komutu içerdiğine göre ``as`` cümleceğinin gereksiz olduğunu düşünebilirsiniz. Ancak ``as`` cümleceği daha geneldir ve
diğer kalıplarda da kullanılabilmektedir. Diğer kalıplarda ``as`` cümleciği faydalı durumlara yol açabilmektedir.

.. code-block:: python

    while True:
        cmd = input('CSD>').strip()
        if cmd == '':
            continue
        match cmd:
            case 'copy':
                print('copy executes')
            case 'rename':
                print('rename executes')
            case ('del' | 'erase' | 'remove') as as_cmd:
                print(f'{as_cmd} executes...')
            case 'quit' | 'exit':
                break
            case _:
                print(f'invalid command: {cmd}')

Dizilim Kalıbı
--------------

``case`` bölümlerinde kullanılabilen diğer önemli bir kalıp da *dizilim (sequence)* kalıbıdır. Eğer ``match`` anahtar
sözcüğünün yanındaki ifade bir *dizilim türünden (sequence type)* ise (burada string dizilim türünden kabul
edilmemektedir) bu durumda ``case`` bölümleri dizilim kalıbına sahip olabilir. Standartlarda ve PEP 634'te dizilim
türlerinin neler olduğu açıklanmıştır. Burada ``list`` ve ``tuple`` türlerini dizilim türü olarak kullanabiliriz. O
halde özetle bizim bir dizilim kalıbını kullanabilmemiz için ``match`` yanındaki ifadenin bir liste ya da demet olması
gerekir. Bu durumda ``case`` yanındaki ifade de bir liste ya da demet olabilir. ``match`` anahtar sözcüğünün yanındaki
ifade ile ``case`` anahtar sözcüğünün yanındaki ifadenin aynı türden olması da gerekmemektedir. Bu durumda dizilim
kalıbında ``case`` anahtar sözcüğünün yanındaki ifade aşağıdaki biçimlerden birine ilişkin olabilir:

.. code-block:: text

    case [val1, val2, val3, ..., valn]:
    case (val1, val2, val3, ..., valn):
    case val1, val2, val3, ..., valn:

Bu biçimlerin hepsi birbirleriyle eşdeğerdir. Aralarında hiçbir farklılık yoktur. Burada uyuşum için dizilimdeki
elemanların sırasıyla ``val1``, ``val2``, ``val3``, ..., ``valn`` ile aynı olması gerekmektedir.

Aşağıdaki örnek yukarıdaki örneğin dizilim kalıplı biçimidir. Ancak aslında dizilim kalıbının kullanılma nedeni
aşağıdaki örnekle örtüşmemektedir. Dizilim kalıplarında ``as`` cümleceği ``match`` anahtar sözcüğünün yanındaki ifade
hangi türden dizilim olursa olsun her zaman bir listedir.

.. code-block:: python

    while True:
        cmd = input('CSD>').split()
        if len(cmd) == 0:
            continue
        match cmd:
            case 'copy', :
                print('copy executes')
            case ['rename']:
                print('rename executes')
            case (['del'] | ['erase'] | ['remove']) as as_cmd:
                print(f'{as_cmd[0]} executes...')
            case ['quit'] | ['exit']:
                break
            case _:
                print(f'invalid command: {cmd[0]}')

Dizilim kalıbında dizilimin elemanları olarak sabit yerine değişken isimleri de bulundurulabilir. Bu durumda uyuşum her
zaman sağlanır ve dizilimin ilgili elemanı o değişkene atanır. Örneğin:

.. code-block:: text

    case ['del', path]:
        pass

Buradaki dizilim kalıbı şu anlama gelmektedir: *Dizilimin birinci elemanı del yazısı, ikinci elemanı herhangi bir şey
olabilir. Ancak bu herhangi bir şey her ne ise path değişkenine atanacaktır.* Dolayısıyla bu kalıp aşağıdaki gibi
dizilimlerle eşleşebilir:

.. code-block:: text

    ['del', 'a.txt']
    ('del', 'b.txt')
    ['del', 123]
    ...

Burada biz hem *del* eşleşmesini sağlıyoruz hem de *del* komutunun yanındaki yazıyı elde etmiş oluyoruz. Tabii
yukarıdaki kalıp aşağıdaki gibi bir dizilimle uyuşmaz:

.. code-block:: text

    ['del', 'a.txt', 'b.txt']

Çünkü kalıptaki ``path`` tek bir eleman anlamına gelmektedir. Yukarıdaki kalıp aşağıdakiyle de eşleşmez:

.. code-block:: text

    ['del']

.. code-block:: python

    while True:
        cmd = input('CSD>').split()
        if len(cmd) == 0:
            continue
        match cmd:
            case 'copy', source_path, dest_path:
                print(f'copy {source_path} {dest_path} executes')
            case 'rename', source_path, dest_path:
                print(f'rename {source_path} {dest_path} executes')
            case (['del', path] | ['erase', path] | ['remove', path]) as as_cmd:
                print(f'{as_cmd[0]} {path} executes')
            case ['quit'] | ['exit']:
                break
            case _:
                print(f'invalid command: {cmd[0]}')

Dizilim Kalıbında '*' Elemanı
-------------------------------

Dizilim kalıbında dizilimin yalnızca bir elemanı ``*``'lı bir isimden oluşabilir. ``*``'lı eleman sıfır ya da daha
fazla elemanla uyuşum sağlar. ``*``'lı elemanda ``*``'ın yanındaki değişken her zaman ``list`` türünden olmaktadır. Bu
değişken uyuşum sağlayan elemanları barındıran bir ``list`` nesnesi biçimindedir. Dizilimde yalnızca tek bir ``*``'lı
eleman belirtilebilir. Örneğin:

.. code-block:: python

    a = [10, 20, 30, 40, 50]

    match a:
        case 10, 20, *others:
            print(others)         # [30, 40, 50]
        #....

Burada birinci ``case`` uyuşum sağlayacaktır. Dizilimin 30, 40, 50 elemanları bir liste olarak ``others`` değişkenine
atanacaktır. Yukarıda da belirttiğimiz gibi burada dizilim ne olursa olsun ``*``'lı eleman her zaman liste olur.
Yukarıda da belirttiğimiz gibi ``case`` anahtar sözcüğünün yanında birden fazla ``*``'lı eleman içeren dizilim
kullanılamaz. Ancak ``*``'lı eleman tipik olarak sonda bulunuyor olsa da aslında sonda bulunmak zorunda değildir.
Örneğin:

.. code-block:: python

    a = [10, 20, 30, 40, 50]

    match a:
        case 10, *others, 50:
            print(others)               # [20, 30, 40]

Dizilim kalıbında uyuşumun sağlanması için her zaman dizilimin tüm elemanlarının ``case`` içerisinde eşleştirilmiş
olması gerekmektedir. Örneğin aşağıdaki ``case`` uyuşum sağlamaz:

.. code-block:: python

    a = [10, 20, 30, 40, 50]

    match a:
        case 10, *others, 40:
            print(others)

Ancak aşağıdaki ``case`` uyuşum sağlar:

.. code-block:: python

    a = [10, 20, 30, 40, 50]

    match a:
        case 10, *others, 40, 50:
            print(others)           # [20, 30]

Dizilim kalıbında ``case`` bölümünde birtakım değişken isimleri yazılabilir. Bu durumda bu değişken isimleri her zaman
uyuşum sağlar ve uyuşum sağlandığında bu değişken isimlerine dizilimin ilgili elemanları atanmış olur. Örneğin:

.. code-block:: python

    a = [10, 20, 30, 40, 50]

    match a:
        case 10, x, y, 40, 50:
            print(x, y)         # 20 30

Burada ``x`` ve ``y`` her zaman uyuşum sağlayacaktır ve ``x``'ya 20, ``y``'ye de 30 atanacaktır.

Eğer buradaki değişkenin önemi yoksa bu durumda genellikle ``_`` tercih edilir. Normalde Python'da ``_`` aslında geçerli
bir değişken ismidir. Ancak ``match`` deyiminde ``_`` bir değişken olarak değil *wildcard pattern* denilen, *her zaman
uyuşum sağlama* anlamında kullanılmaktadır. Örneğin:

.. code-block:: python

    a = [10, 20, 30, 40, 50]

    match a:
        case 10, _, _, 40, 50:
            print('matched')        # Artık _ değişkenini burada kullanamayız, özel anlamı var

Capture Kalıbı
--------------

``case`` anahtar sözcüğünün yanındaki ifade bir değişken olursa buna *capture pattern* denilmektedir. Bu durumda bu
değişkenin içerisindeki değere bakılmaz. Uyuşumun her zaman sağlandığı kabul edilir ve ``match`` ifadesi bu değişkene
atanır. Tabii *capture pattern* her şeye uyum sağladığı için ``case`` bölümlerinin sonuna yerleştirilmek zorundadır.
Eğer *capture pattern* ``case`` bölümlerinin sonuna yerleştirilmezse sentaks hatası oluşur. Ancak alt tireli ``case``
özel bir anlamdadır. Buradaki alt tire bir değişken belirtmemektedir.

.. code-block:: python

    a = int(input('Bir değer giriniz:'))
    match a:
        case 10:
            print('on')
        case 20:
            print('yirmi')
        case x:     # capture pattern
            print(f'x = {x}')            # a neyse o yazdırılır

Burada bir noktaya dikkat çekmek istiyoruz. Örneğin biz ``match`` anahtar sözcüğünün yanına bir ``list`` nesnesi
getirmiş olalım. Burada dizilim kalıbı oluşturabilmek için ``case`` anahtar sözcüğünün yanındaki liste ya da demet
açıkça parantezlerle ya da virgülle ayrılmış değerlerle belirtilmiş olması gerekir. Buraya eğer bu türlere ilişkin bir
değişken getirilirse bu ``case`` kalıbı artık dizilim kalıbı olmaz, capture kalıbı olur. Örneğin:

.. code-block:: python

    a = [1, 2, 3, 4, 5]
    b = [1, 2, 3, 4, 5, 6]
    match a:
        case [1, 2, 3, *args]:
            print('sequence pattern')
        case b:
            print('capture pattern')

Burada ``case b`` kalıbındaki ``b`` bir liste nesnesi olsa da bu kalıp bir dizilim kalıbı değildir, capture
kalıbıdır. Dizilim kalıbındaki listelerin ve demetlerin doğrudan parantezlerle ya da virgüllerle ayrılmış değerlerle
belirtilmesi gerekmektedir.

Sözlük Kalıbı
-------------

Diğer bir ``case`` kalıbı da *sözlük kalıbı (mapping pattern)* denilen kalıptır. Bu kalıpta ``match`` yanındaki ifade
bir sözlük türündendir. Bu durumda ``case`` anahtar sözcüğünün yanında da küme parantezleriyle sözlük belirten bir
ifade bulunmalıdır. Bu durumda ``case`` bölümüne yazılan sözlük ifadesinde anahtar-değer çiftleri uyuşursa ``case``
uyuşumu sağlanmış kabul edilir. Dizilim kalıbına benzemeyen biçimde sözlük kalıbında ``match`` ifadesindeki sözlüğün
her elemanının ``case`` bölümündeki sözlükle uyuşması gerekmemektedir. Önemli olan ``case`` bölümündeki sözlükte
belirtilen elemanların uyuşumudur. Uyuşum hem anahtar hem değer ile yapılmaktadır. Örneğin:

.. code-block:: python

    d = {'ali': 10, 'veli': 20, 'selami': 30, 'ayşe': 40, 'fatma': 50}
    match d:
        case {'ali': 10, 'fatma': 50}:
            print('bir')
        case {'sacit': 100, 'hüseyin': 200}:
            print('iki')

Burada birinci ``case`` kalıbı uyum sağlayacaktır. Çünkü bu ``case`` kalıbındaki sözlük ifadesinde bulunan
anahtar-değer çiftlerinin hepsi ``match`` anahtar sözcüğünün yanındaki sözlükte bulunmaktadır. Sözlükteki sıraların bir
önemi yoktur.

.. code-block:: python

    d = {'ali': 10, 'veli': 20, 'selami': 30, 'ayşe': 40, 'fatma': 50}

    match d:
        case {'ali': 10, 'veli': 60}:
            print('match etmeyecek')
        case {'selami': 30, 'ayşe': 40}:
            print('match edecek')       # match edecek

Sözlük kalıbında değerde alt tire kullanılırsa değerin her zaman uyuştuğu kabul edilir. Ancak buradaki alt tire bir
değişken anlamına gelmemektedir. Örneğin:

.. code-block:: text

    case {'ali': 10, 'veli': _}:
        pass

Burada anahtar ``'veli'`` ancak değer ne olursa olsun uyuşum sağlanmaktadır. ``_`` karakteri yalnızca sözlüğün
değerlerinde kullanılabilmektedir, anahtarlarında kullanılamamaktadır.

.. code-block:: python

    d = {'ali': 10, 'veli': 20, 'selami': 30, 'ayşe': 40, 'fatma': 50}

    match d:
        case {'ali': 10, 'veli': _}:
            print('match edecek')           # match edecek

Aslında kalıptaki sözlüğün değer kısmında bir değişken ismi de belirtilebilir. Bu durumda anahtar uygunsa değer her
zaman uyuşma sağlar ve değer de aynı zamanda buradaki değişkene yerleştirilir. Örneğin:

.. code-block:: text

    case {'ali': 10, 'veli': x}:
        print(x)

Burada ``'veli'`` anahtarı uyuşursa bunun değeri de uyuşmuş kabul edilir. Dolayısıyla ``'veli'`` anahtarının değeri
``x`` değişkenine yerleştirilecektir. Ancak anahtar yerine bir değişken ismi getirilememektedir.

.. code-block:: python

    d = {'ali': 10, 'veli': 20, 'selami': 30, 'ayşe': 40, 'fatma': 50}

    match d:
        case {'ali': 10, 'veli': x}:
            print(x)           # 20

Sözlük kalıbında sözlük elemanı olarak ``**``'lı bir değişken kullanılabilir. Bu ``**``'lı değişkene geri kalan tüm
sözlük elemanlarına uyuşum sağlayan bir sözlük yerleştirilmektedir. Ancak ``**``'lı değişkenin bir tane olması ve
sözlüğün sonunda bulunması zorunludur. Örneğin:

.. code-block:: text

    d = {'ali': 10, 'veli': 20, 'selami': 30, 'ayşe': 40, 'fatma': 50}

    match d:
        case {'selami': 30, 'fatma': 50, **others}:

Burada ``d`` sözlüğünün diğer elemanları bir sözlük nesnesine yerleştirilip o sözlük nesnesi de ``others`` elemanına
atanacaktır. Yani yukarıdaki ``case`` kalıbı uyuşum sağlayacak ve ``others`` değişkeninde
``{'ali': 10, 'veli': 20, 'ayşe': 40}`` sözlüğü bulunacaktır.

.. code-block:: python

    d = {'ali': 10, 'veli': 20, 'selami': 30, 'ayşe': 40, 'fatma': 50}

    match d:
        case {'selami': 30, 'fatma': 50, **others}:
            print(others)           # {'ali': 10, 'veli': 20, 'ayşe': 40}

``case`` ifadelerinde ``*``'lı değişkeninin liste ve demetler için kullanıldığına, ``**``'lı değişkenin sözlükler için
kullanıldığına dikkat ediniz. Aslında ``*``'lı ve ``**``'lı değişkenler zaten Python'un ileride göreceğimiz başka
konularında da karşımıza çıkacaktır. ``match`` deyimi dile eklendiğinde zaten var olan ``*``'lı ve ``**``'lı
sentakslar burada da kullanılmaya başlanmıştır.

Sınıf Kalıbı
------------

Aslında ``match`` deyiminde *sınıf kalıbı (class pattern)* da kullanılabilmektedir. Ancak henüz sınıf konusunu ele
almadığımızdan dolayı bu kalıp üzerinde burada durmayacağız. Aşağıda basit bir örnek verilmiştir.

.. code-block:: python

    class Sample:
        def __init__(self, a, b):
            self.a = a
            self.b = b

    s = Sample(10, 20)
    match s:
        case Sample(a = 10, b = 20):
            print('match edecek')   # match edecek

Koruma (Guard)
--------------

``match`` deyiminde ``case`` bölümlerinde *koruma (guard)* da oluşturulabilmektedir. ``case`` bölümlerinde ``if``
anahtar sözcüğüyle ayrı bir koşul belirtilebilir. Bu durumda bu ``case`` bölümünün uyuşum sağlaması için o ``if``
koşulunun da sağlanması gerekir. Guard oluşturmanın genel biçimi şöyledir:

.. code-block:: text

    case <kalıp> if <koşul>:
        ...

Örneğin:

.. code-block:: python

    match a:
        case 10 if x > 0:
            pass

Burada ``case`` bölümünün uyuşum sağlaması için ``a``'nın 10 olmasının yanı sıra aynı zamanda ``x``'in de 0'dan büyük
olması gerekmektedir. Tabii buradaki ``if`` cümleceği ``if`` deyimi anlamına gelmemektedir. Buradaki ``if``
cümleceğinde yalnızca bir koşul belirtilebilir. Bu cümleceğin ``else`` kısmı olamaz.

.. code-block:: python

    a = int(input('Bir sayı giriniz:'))
    x = -2

    match a:
        case 10 if x > 0:
            print('Ok')
        case _:
            print('cannot match...')

``case`` bölümündeki koruma kısmı bazı durumlarda pratik kullanımlara yol açabilmektedir. Örneğin uyuşum dışında ek
başka koşulların kontrolü bu sayede yapılabilmektedir.

.. code-block:: python

    cmds = input('Komut giriniz:').split()

    match cmds:
        case ['delete', *args] if len(cmds) == 2:
            print('delete command')
        case _:
            print('cannot match...')

Koşul Operatörü
===============

Genel Biçim ve Çalışma Şekli
----------------------------

Koşul operatörü (conditional operator) üç operandlı (ternary) bir operatördür. Operatör ``if`` deyimine benzemekle
birlikte değer üretmektedir. Bu bağlamda ifadelerin içerisinde kullanılabilir. C, C++, Java ve C# gibi dillerde bu
operatörün benzeri ``?:`` biçiminde bulunmaktadır. Koşul operatörü -ismi üzerinde- bir deyim değildir. Bir operatördür.
Yani bir değer üretmektedir. Genel biçimi şöyledir:

.. code-block:: text

    <ifade1> if <ifade2> else <ifade3>

Koşul operatörü şöyle çalışmaktadır: ``if`` anahtar sözcüğünün sağındaki ifade (``ifade2``) ``bool`` türünden değilse
``bool`` türüne dönüştürülür. Eğer bu ifade ``True`` ise yalnızca ``ifade1`` yapılır ve operatör bu değeri üretir. Eğer
bu ifade ``False`` ise yalnızca ``ifade3`` yapılır ve operatör bu değeri üretir. Örneğin:

.. code-block:: python

    b = 100 if a % 2 == 0 else 200

Burada koşul operatöründen eğer ``a`` çift ise 100 değeri, tek ise 200 değeri elde edilecektir. Elde edilen bu değer de
``b``'ye atanmıştır. Burada ``if`` anahtar sözcüğünü ``if`` deyimiyle karıştırmayınız.

.. code-block:: python

    a = int(input('Bir sayı giriniz:'))

    b = 100 if a % 2 == 0 else 200

    print(b)

Şüphesiz koşul operatörü ile yapılan şeyler aslında ``if`` deyimiyle de yapılabilir. Ancak koşul operatörü bazı
durumlarda okunabilirliği artırmakta ve pratik bazı kullanımlara olanak sağlamaktadır. Örneğin:

.. code-block:: python

    b = 100 if a % 2 == 0 else 200

Biz bu işlemi ``if`` deyimi ile aşağıdaki gibi de yapabilirdik:

.. code-block:: python

    if a % 2 == 0:
        b = 100
    else:
        b = 200

Ancak yukarıdaki ifade daha kısa ve daha özlü biçimde aynı işlemi yapmaktadır.

Koşul Operatörünün Doğru ve Yanlış Kullanımı
--------------------------------------------

Koşul operatörünü ``if`` deyimi gibi kullanmak kötü bir tekniktir. Örneğin:

.. code-block:: python

    a = int(input('Bir sayı giriniz:'))

    print('çift') if a % 2 == 0 else print('tek')       # kötü teknik!

Koşul operatörü bir koşula bağlı olarak elde edilen değerin ifadenin devamında kullanılması gerekir. Yukarıdaki gibi bir
işlem geçerli olsa da kötü bir tekniktir. Çünkü burada koşul operatörü ``if`` gibi kullanılmıştır. Buradan elde edilen
değerden faydalanılmamıştır.

Yukarıda da belirttiğimiz gibi koşul operatörünün ürettiği değerin bir biçimde aynı ifadede kullanılması gerekir.
Örneğin bir karşılaştırma sonucunda bir değişkene değer atama işleminde koşul operatörünü kullanabiliriz:

.. code-block:: python

    days = 366 if isleap(year) else 365        # doğru kullanım

Koşul operatörü özellikle üç durumda tercih edilmelidir:

1) Bir karşılaştırma sonucunda elde edilen değerin bir değişkene atandığı durumlarda. Örneğin:

.. code-block:: python

    result = 100 if val % 2 == 0 else 200

Aynı işlemi ``if`` deyimiyle şöyle de yapabilirdik:

.. code-block:: python

    if val % 2 == 0:
        result = 100
    else:
        result = 200

2) Fonksiyon ya da metot çağrımlarında argüman olarak koşul operatörü bazen yazımı kısaltmak için
   kullanılabilmektedir. Örneğin:

.. code-block:: python

    val = int(input('Bir sayı giriniz:'))

    print('çift' if val % 2 == 0 else 'tek')

Bu örnekte ``val`` değişkeninin çift ya tek olmasına göre ``print`` fonksiyonuna ``'çift'`` ya da ``'tek'`` yazısı
argüman olarak gönderilmiştir.

Aslında burada yapılmak istenen aşağıdakiyle tamamen eşdeğerdir:

.. code-block:: python

    if val % 2 == 0:
        print('çift')
    else:
        print('tek')

3) ``return`` ifadelerinde de koşul operatörü bazı durumlarda tercih edilmektedir. Örneğin:

.. code-block:: text

    return 100 if a % 2 == 0 else 200

Bu işlemin eşdeğeri şöyledir:

.. code-block:: text

    if a % 2 == 0:
        return 100
    else:
        return 200

``return`` işlemi fonksiyonların anlatıldığı izleyen bölümlerde ele alınmaktadır.

Koşul operatörü olmasaydı biz ``if`` deyimini kullanarak yine yapmak istediğimiz şeyleri yapardık. Koşul operatörü bazı
ifadelerin daha kompakt yazılabilmesine olanak sağlamaktadır. Örneğin 0'dan 100'e kadar sayıları aşağıdaki gibi beşer
beşer yazdırmak isteyelim:

.. code-block:: text

    0 1 2 3 4
    5 6 7 8 9
    ...

İlk aklımıza gelen şöyle bir döngü olacaktır:

.. code-block:: python

    for i in range(100):
        if i % 5 == 4:
            print(i, end='\n')
        else:
            print(i, end=' ')

Oysa koşul operatörü kullanarak bu kod parçasını daha kompakt bir biçimde yazabiliriz:

.. code-block:: python

    for i in range(100):
        print(i, end='\n' if i % 5 == 4 else ' ')

Burada ``i``'nin durumuna göre ``print`` fonksiyonunun ``end`` parametresi ``'\n'`` olarak ya da ``' '`` olarak
girilmiştir.

.. code-block:: python

    for i in range(100):
        print(i, end='\n' if i % 5 == 4 else ' ')

=================================================
Koşul Operatörü (Devam) ve Listelerin Yinelenmesi
=================================================

Koşul Operatörünün Önceliği
===========================

Koşul operatörü öncelik tablosunda tablonun en aşağısında hemen atama işlemlerinin yukarısında bulunmaktadır. Yani
koşul operatörü düşük öncelikli bir operatördür.

.. code-block:: text

    ()                          soldan sağa
    **                          sağdan sola
    +  -                        sağdan sola
    *  /  //  %                 soldan sağa
    +  -                        soldan sağa
    <  >  <=  >= == !=          soldan sağa
    not                         sağdan sola
    and                         soldan sağa
    or                          soldan sağa
    if else                     sağdan sola
    =  := , +=, -=, *=, ...     sağdan sola

Aşağıdaki örnekte ``+`` operatörü koşul operatörünün dışında değildir. Onun bir parçasını oluşturmaktadır:

.. code-block:: python

    result = 100 if val % 2 == 0 else 200 + 300

Burada ``val`` çift ise ``result`` değişkenine 100 değeri, ``val`` tek ise ``200 + 300`` değeri atanacaktır. Eğer
buradaki ``+`` operatörü koşul operatöründen ayrıştırılmak isteniyorsa parantezler kullanılmalıdır. Örneğin:

.. code-block:: python

    result = (100 if val % 2 == 0 else 200) + 300

Artık buradaki ``+`` operatörü ayrı bir operatördür. Yani ``val`` çiftse de tekse de elde edilen değere 300
toplanmaktadır. Birtakım operatörleri koşul operatörünün operand'ları olmaktan çıkartmak için parantezlerin
kullanılması gerektiğine dikkat ediniz.

İki Değerden Büyüğünün Bulunması
================================

Örneğin iki değerden büyük olanını bir değişkene atamak istediğimizde koşul operatörünü tercih edebiliriz:

.. code-block:: python

    maxval = a if a > b else b

.. code-block:: python

    a = int(input('Bir değer giriniz:'))
    b = int(input('Bir değer giriniz:'))

    result = a if a > b else b
    print(result)

Tabii yukarıdaki örnekte aslında biz büyük olan değeri doğrudan da ``print`` ile yazdırabilirdik:

.. code-block:: python

    print(a if a > b else b)

.. code-block:: python

    a = int(input('Bir değer giriniz:'))
    b = int(input('Bir değer giriniz:'))

    print(a if a > b else b)

max ve min Fonksiyonları
------------------------

Aslında bir grup değer içerisindeki en büyük ve en küçük değerler Python'un standart kütüphanesinde ``max`` ve ``min``
isimli iki built-in fonksiyon ile de bulunabilir. Bu fonksiyonlar bir grup değeri argüman olarak alıp onların en büyük
ya da en küçük değerini vermektedir. Örneğin:

.. code-block:: pycon

    >>> max(32, 12, 5, 21)
    32
    >>> min(32, 12, 5, 21)
    5

Bu fonksiyonlara biz dolaşılabilir bir nesne verirsek bu fonksiyonlar bu dolaşılabilir nesnedeki en büyük ya da en
küçük elemanları bulmaktadır. Örneğin:

.. code-block:: pycon

    >>> a = [3, 7, 21, 6, 14]
    >>> max(a)
    21
    >>> min(a)
    3

Biz bu fonksiyonları birden fazla argümanla çağırırsak bu fonksiyonlar argümanları karşılaştırmaktadır. Örneğin:

.. code-block:: pycon

    >>> a = [3, 7, 21, 6, 14]
    >>> b = [4, 9, 12, 6]
    >>> c = [3, 2, 17]
    >>> max(a, b, c)
    [4, 9, 12, 6]
    >>> min(a, b, c)
    [3, 2, 17]

Burada listelerin karşılaştırıldığına dikkat ediniz.

İç İçe Koşul Operatörü
======================

Koşul operatörü de iç içe kullanılabilir. İç içe kullanımda parantez kullanmak zorunlu değildir. Ancak parantezsiz
yazım kodu okuyanlar için kafa karıştırıcı olabilmektedir. Örneğin ``a``, ``b`` ve ``c`` değerlerinin en büyüğünü elde
etmek isteyelim:

.. code-block:: python

    result = a if a > c else c if a > b else b if b > c else c

Burada koşul operatörünün doğruysa kısmında da yanlışsa kısmında da başka bir koşul operatörü vardır. İfadenin yazımı
geçerlidir. Ancak bu tür durumlarda gerekmediği halde parantezleri kullanarak kodumuzun daha anlaşılabilir olmasını
sağlamalıyız:

.. code-block:: python

    result = (a if a > c else c) if a > b else (b if b > c else c)

.. code-block:: python

    a = int(input('Bir değer giriniz:'))
    b = int(input('Bir değer giriniz:'))
    c = int(input('Bir değer giriniz:'))

    result = (a if a > c else c) if a > b else (b if b > c else c)
    print(result)

Listelerin Yinelenmesi ve Adres Kopyalaması
===========================================

Sınıfta şöyle bir soru soruldu: Aşağıdaki kodda neden ben matrisin tek bir elemanını değiştirdiğim halde matrisin tüm
satırlarının elemanı değişmiş oluyor?

.. code-block:: python

    a = [[0] * 5]
    b = a * 5
    print(b)
    b[0][0] = 100
    print(b)

Buradan öyle bir çıktı elde edilmiştir:

.. code-block:: text

    [[0, 0, 0, 0, 0], [0, 0, 0, 0, 0], [0, 0, 0, 0, 0], [0, 0, 0, 0, 0], [0, 0, 0, 0, 0]]
    [[100, 0, 0, 0, 0], [100, 0, 0, 0, 0], [100, 0, 0, 0, 0], [100, 0, 0, 0, 0], [100, 0, 0, 0, 0]]

Bunun nedeni *yineleme (repetition)* işleminde aslında adres kopyalaması yapılmasıdır. Burada yineleme yapıldığında
artık ``b`` listesinin her elemanı aslında ``a`` listesini göstermektedir. Dolayısıyla ``a`` listesinde bir değişiklik
yapıldığında ``b``'nin her elemanı ``a``'yı gösterdiği için bu değişiklik sanki ``b``'nin her elemanında yapılmış gibi
bir durum oluşmaktadır. Burada eğer istenen şey ``b``'nin farklı listeleri göstermesi ise bu durum bir döngü ile
sağlanmalıdır:

.. code-block:: python

    b = []

    for _ in range(5):
        a = [0] * 5
        b.append(a)

    print(b)

    b[0][0] = 10
    print(b)

Tabii aslında yukarıdaki işlem *liste içlemiyle (list comprehension)* tek satırda da yapılabilmektedir. Liste içlemleri
konusu ileride ele alınmaktadır:

.. code-block:: python

    b = [[0] * 5 for _ in range(5)]

    print(b)

    b[0][0] = 100
    print(b)

===========================================
Fonksiyonların Tanımlanması ve Kullanılması
===========================================

Fonksiyonların Tanımlanması
===========================

Genel Biçim
-----------

Şimdiye kadar biz hep var olan fonksiyonları çağırdık. Şimdi kendimiz fonksiyonlar yazacağız. Bir fonksiyonun
yazılmasına *fonksiyonun tanımlanması (function definition)* da denilmektedir. Python'da fonksiyon tanımlamanın genel
biçimi şöyledir:

.. code-block:: text

    def <fonksiyon ismi> ([parametre listesi]): <suite>

Buradaki ``def`` bir anahtar sözcüktür, mutlaka bulundurulması gerekir. Fonksiyon ismi isimlendirme kurallarına uygun
herhangi bir isim olabilir. Fonksiyonlar parametre değişkenlerine sahip olabilirler ya da olmayabilirler. Her fonksiyon
bir *suit* içermelidir. Örneğin:

.. code-block:: python

    def foo():
        print('foo')

Burada fonksiyonun ismi ``foo`` biçimindedir. Fonksiyonun parametresi yoktur. Örneğin:

.. code-block:: python

    def bar(a, b):
        print(a, b)

Burada fonksiyonun ismi ``bar`` biçimindedir. ``a`` ve ``b`` bu fonksiyonun parametre değişkenleridir. Burada
parametre değişkenleri için tür belirtilmediğine yalnızca onların isimlerinin yazıldığına dikkat ediniz. Dinamik tür
sistemine sahip programlama dillerinde zaten bildirim yoktur.

Biz örneklerimizde fonksiyon ismi uydurmak istediğimizde genellikle ``foo``, ``bar``, ``tar``, ``zar`` gibi isimleri
kullanacağız. Bu isimlerin hiçbir özel anlamı yoktur. Bunlar öylesine uydurulmuş isimlerdir. Özellikle ``foo`` ve
``bar`` isimleri son yirmi yıldır bu amaçla çokça kullanılır olmuştur.

.. code-block:: python

    def foo():
        print('foo')

    def bar(): print('bar'); print('yes bar')

    foo()
    bar()

Fonksiyon Nesneleri ve Birinci Sınıf Vatandaşlık
------------------------------------------------

Aslında Python'da fonksiyon tanımlama işlemi bir deyim statüsündedir. Yorumlayıcı bir fonksiyonun tanımlandığını
gördüğünde önce bir *fonksiyon nesnesi (function object)* oluşturur. Sonra o fonksiyon nesnesinin içerisine
fonksiyonun kodlarını (yani suit deyimlerini) yerleştirir. Fonksiyon nesnesinin adresini de fonksiyon ismine atar.
Böylece aslında fonksiyon isimleri sıradan birer değişkendir. Fonksiyon isimleri fonksiyon nesnelerini göstermektedir.
Bir fonksiyonu ``(...)`` operatörü ile çağırdığımızda aslında biz bu operatörün operand'ı olan değişkenin içerisindeki
adreste bulunan fonksiyon nesnesinin içerisindeki kodları çalıştırmış oluruz. Örneğin:

.. code-block:: python

    def foo():
        print('foo')

Bu tanımlamayı yorumlayıcı gördüğünde önce bir fonksiyon nesnesi oluşturup ``foo``'nun kodlarını (yani suit
deyimlerini) o nesnenin içerisine yerleştirir. O nesnenin adresini de ``foo`` değişkenine atar. Artık ``foo``
değişkeni fonksiyon nesnesini göstermektedir. Biz fonksiyonu aşağıdaki gibi çağırmış olalım:

.. code-block:: python

    foo()

Aslında burada yapılan şey ``foo`` değişkeninin içerisindeki adreste bulunan fonksiyon nesnesinin kodlarının
çalıştırılmasıdır. Örneğin:

.. code-block:: pycon

    >>> def foo():
    ...     print('foo')
    ...
    >>> id(foo)
    4312805088
    >>> type(foo)
    <class 'function'>
    >>> foo()
    foo

Mademki fonksiyon isimleri aslında sıradan birer değişkendir ve her atama aslında birer adres atamasıdır. O halde biz
bir fonksiyon ismini başka bir değişkene atayabiliriz. Bu durumda aynı fonksiyonu o değişkenle de çağırabiliriz.
Örneğin:

.. code-block:: pycon

    >>> def foo(): print('foo')
    ...
    >>> bar = foo
    >>> foo()
    foo
    >>> bar()
    foo
    >>> id(foo)
    4312805232
    >>> id(bar)
    4312805232

Fonksiyonların da aslında böyle normal değişkenler gibi davranmasına ve atanabilmesine yazılım dünyasında
*fonksiyonların da birinci sınıf vatandaş (functions are first class citizens)* olması denilmektedir. Python'da
fonksiyonlar da birinci sınıf vatandaştır.

Aşağıdaki örnekte ``f`` değişkeninin içerisindeki fonksiyon nesnesinin adresi ``g`` değişkenine atanmıştır. Artık ``f``
ve ``g`` aynı fonksiyon nesnesini gösterir duruma gelmiştir. Dolayısıyla artık ``f()`` ve ``g()`` aslında aynı
fonksiyonun çağrılmasına yol açmaktadır.

.. code-block:: python

    def f():
        print('test function')

    g = f

    f()
    g()

Geri Dönüş Değeri
=================

Bir fonksiyon çağrıldığında onu çağıran fonksiyona iletilen değere *geri dönüş değeri (return value)* denilmektedir.
Fonksiyonların geri dönüş değerleri ``return`` deyimiyle oluşturulmaktadır. ``return`` deyiminin genel biçimi
şöyledir:

.. code-block:: text

    return [ifade]

Programın akışı ``return`` deyimini gördüğünde fonksiyon sonlanır ve geri dönüş değeri ``return`` anahtar sözcüğünün
yanındaki ifade olacak biçimde oluşturulur. Örneğin:

.. code-block:: python

    def foo():
        print('foo')
        return 100

Bu fonksiyon çağrıldığında ekrana *foo* yazısı çıkacak ve çağrımdan 100 değeri elde edilecektir.

.. code-block:: python

    def foo():
        print('foo')
        return 100

    a = foo()
    print(a)

Fonksiyon çağırma operatörü tek operand'lı sonek bir operatördür ve anımsanacağı gibi fonksiyon çağırma operatörü
öncelik tablosunun en yüksek düzeyinde bulunmaktadır. Örneğin:

.. code-block:: python

    result = foo() * 2

Burada önce fonksiyon çağrılır, geri dönüş değeri elde edilir. Bu değer 2 ile çarpılır ve ``result`` değişkenine
atanır.

Fonksiyonun geri dönüş değeri kullanılmak zorunda değildir. Yani isteğe bağlı (optional) bir bilgidir. Biz fonksiyonu
çağırıp geri dönüş değerini hiç kullanmayabiliriz.

.. code-block:: python

    def foo():
        print('foo')
        return 100

    foo()

Geri Dönüş Değerinin Türü
-------------------------

C, C++, Java ve C# gibi statik tür sistemine sahip olan programlama dillerinde fonksiyonların geri dönüş değerlerinin
türleri vardır. Fonksiyonlar aynı türden değerlerle geri dönebilirler. Ancak Python dinamik tür sistemine sahip bir
programlama dili olduğu için Python'da bir fonksiyon duruma göre farklı türlerle geri dönebilir. Python'da fonksiyonun
geri dönüş değerinin türü diye bir kavram yoktur. ``return`` deyiminde ``return`` anahtar sözcüğünün yanındaki ifade
hangi türdense fonksiyon o türden bir değerle geri dönecektir. Fonksiyon içerisinde koşula bağlı olarak farklı
``return`` deyimleri bulundurulabilir. Fonksiyon da farklı türden değerlerle geri dönebilir.

Aşağıdaki örnekte klavyeden girilen değer pozitif bir değerse fonksiyon onun karesiyle geri dönmektedir. Eğer klavyeden
girilen değer pozitif değilse fonksiyon *error* yazısıyla geri dönecektir.

.. code-block:: python

    def foo():
        a = int(input('Bir değer giriniz:'))
        if a > 0:
            return a * a
        return 'error'

    result = foo()
    print(result, type(result))

return Deyiminin Görülmemesi ve None Değeri
-------------------------------------------

Akış ``return`` deyimini görmeden fonksiyonu bitirirse geri dönüş değeri olarak ``None`` değeri elde edilmektedir.
Örneğin:

.. code-block:: python

    def foo():
        print('foo')

    val = foo()

Burada geri dönüş değeri olarak ``None`` değeri elde edilecektir.

Tabii fonksiyonun bazı akışları ``return`` deyimini görürken bazı akışları görmeyebilir.

.. code-block:: python

    def foo():
        print('foo')

    result = foo()
    print(result)           # None

``return`` anahtar sözcüğünün yanına bir ifade yazılmayabilir. Bu durumda fonksiyonun sonlandırılması istenmiştir
ancak bir geri dönüş değeri belirtilmemiştir. Eğer ``return`` anahtar sözcüğünün yanına bir ifade yazılmazsa sanki
``None`` yazılmış gibi etki oluşmaktadır. Yani başka bir deyişle:

.. code-block:: python

    return

kullanımı ile aşağıdaki kullanım eşdeğerdir:

.. code-block:: python

    return None

.. code-block:: python

    def foo():
        print('foo')
        return

    result = foo()
    print(result)           # None

Birden Fazla Değerle Geri Dönmek
--------------------------------

Bir fonksiyonun tek bir geri dönüş değeri vardır. Yani fonksiyon tek bir değerle geri dönebilir. Eğer fonksiyonun
birden fazla değer iletmesi isteniyorsa geri dönüş değeri demet, liste gibi bileşik bir nesne yapılmalıdır. Demetler bu
bağlamda listelere tercih edilmelidir. Örneğin:

.. code-block:: python

    def foo():
        print('foo')
        return 10, 20

Burada ``foo`` fonksiyonu bir demetle geri dönmektedir. Yani biz fonksiyonu çağırdığımızda bir demet elde ederiz:

.. code-block:: python

    t = foo()
    print(t[0], t[1])

Tabii geri döndürülen demet doğrudan açılabilir. Örneğin:

.. code-block:: python

    a, b = foo()
    print(a, b)

.. code-block:: python

    def foo():
        print('foo')
        return 100, 200

    a, b = foo()
    print(a, b)

Aşağıda ikinci derece denklemin kökleri ile geri dönen ``getroots`` isimli bir fonksiyon örneği verilmiştir. Fonksiyon
eğer kök yoksa ``None`` değerine, eğer kök varsa ikili bir demete geri dönmektedir.

.. code-block:: python

    import math

    def getroots():
        a = float(input('a:'))
        b = float(input('b:'))
        c = float(input('c:'))

        delta = b ** 2 - 4 * a * c
        if delta < 0:
            return None
        x1 = (-b + math.sqrt(delta)) / (2 * a)
        x2 = (-b - math.sqrt(delta)) / (2 * a)
        return x1, x2

    result = getroots()

    if result:
        x1, x2 = result
        print(f'x1 = {x1}, x2 = {x2}')
    else:
        print('no real root!')

Tabii fonksiyon bir listeyle, bir kümeyle ya da bir sözlükle de geri dönebilir. Aşağıdaki örnekte 0'dan klavyeden
girilen değere kadar değerlerin kareleri bir listede toplanmış ve fonksiyon bu listeyle geri dönmüştür.

.. code-block:: python

    def foo():
        val = int(input('Bir sayı giriniz:'))
        a = []
        for i in range(val):
            a.append(i * i)
        return a

    a = foo()
    print(a)

Parametreler ve Argümanlar
==========================

Fonksiyonların dış dünyadan aldıkları değerlere *parametre (parameter)* denilmektedir. Fonksiyonlar parametrelere
sahip olabilirler. Bu durumda parametrelerin isimleri parametre parantezinin içerisinde ``','`` atomu ile ayrılarak
belirtilmektedir. Örneğin:

.. code-block:: python

    def foo(a, b):
        pass

Burada ``a`` ve ``b`` ``foo`` fonksiyonunun parametreleridir. Parametre terimi yerine bazen *parametre değişkeni*
terimi de kullanılabilmektedir.

Diğer statik tür sistemine sahip programlama dillerinde olduğu gibi bir parametre bildirimi Python'da yoktur.
Python'da parametre parantezinin içerisine yalnızca parametre değişkenlerinin isimlerinin yazıldığına dikkat ediniz.
Örneğin:

.. code-block:: python

    def foo(a, b, c):
        print(a, b, c)

Fonksiyonun parametre değişkenlerine *parametre (parameter)*, fonksiyon çağrılırken girilen ifadelere ise
*argüman (argument)* denilmektedir. ``n`` tane parametreye sahip olan bir fonksiyon ``n`` tane argümanla
çağrılmalıdır. Fonksiyon çağrılırken önce argümanların değerleri hesaplanır. Sonra argümanlardan parametre
değişkenlerine karşılıklı bir atama yapılır. Sonra akış fonksiyona aktarılır. Yani parametreli bir fonksiyonun
çağrılması parametre değişkenlerine gizli bir atama işleminin yapılması anlamına gelmektedir. Python'da her türlü
atamanın bir adres ataması olduğuna dikkat ediniz. Dolayısıyla aslında buradaki atama sırasında aslında argüman olan
nesnelerin adresleri atanmaktadır. Örneğin:

.. code-block:: python

    def foo(a, b):
        pass

    foo(10 + 20, 30 + 40)

Burada önce 10 ile 20 toplanıp değeri 30 olan bir ``int`` nesne oluşturulur. Sonra 30 ile 40 toplanıp değeri 70 olan
bir ``int`` nesne oluşturulur. Sonra bu ``int`` nesnelerin adresleri sırasıyla ``a`` ve ``b`` değişkenlerine atanır.
Örneğin:

.. code-block:: python

    def foo(a):
        pass

    x = 10
    foo(x)

Burada önce içerisinde 10 değeri olan ``int`` türden bir nesne yaratılır. Bu nesnenin adresi ``x``'e atanır. Sonra
``foo`` fonksiyonu çağrılınca ``x``'in içerisindeki adres parametre değişkeni olan ``a``'ya atanacaktır. Yani
aşağıdaki örnekte ``x``'in ``id`` değeri ile ``a``'nın ``id`` değeri (yani adresi) aynı olacaktır:

.. code-block:: python

    def foo(a):                     # a = x
        print(a, id(a))

    x = 10
    print(x, id(x))

    foo(x)

.. code-block:: python

    def foo(a, b, c):
        print(a, b, c)

    foo(10 + 20, 'ali', 12.3)

Aşağıdaki örnekte argümanlara ilişkin nesnenin adresinin aslında parametre değişkenine yerleştirildiğini göreceksiniz.

.. code-block:: python

    def foo(a):
        print(a, id(a))

    x = 10
    print(id(x))
    foo(x)

Tabii aynı durum ``return`` işlemi için de geçerlidir. Yani ``return`` işleminde de aslında çağıran fonksiyona iletilen
değer ``return`` ifadesindeki nesnenin adresidir. Örneğin:

.. code-block:: python

    def foo():
        a = 10
        print(id(a))
        return a

Biz burada ``foo`` fonksiyonunun geri dönüş değerini aşağıdaki gibi bir değişkene atamış olalım:

.. code-block:: python

    result = foo()
    print(id(result))

Aslında burada ``result`` değişkenine ``return`` ifadesindeki nesnenin adresi atanmaktadır. Dolayısıyla program
çalıştırıldığında ekrana aynı ``id`` değerleri basılacaktır.

.. code-block:: python

    def foo():
        a = 10
        print(id(a))
        return a

    result = foo()
    print(id(result))

Fonksiyonun parametre değişkenleri yalnızca o fonksiyonun içerisinde kullanılabilir. Dışarıdaki aynı isimli başka bir
değişken ile karışmaz. Örneğin:

.. code-block:: python

    def foo(a):
        pass

    a = 10
    foo(a)

Buradaki ``a`` ile fonksiyonun parametre değişkeni olan ``a`` tamamen farklı iki değişkendir.

İki fonksiyonun parametre değişkenlerinin aynı isimde olması da bir soruna yol açmamaktadır. Örneğin:

.. code-block:: python

    def foo(a):
        pass

    def bar(a):
        pass

Burada hem ``foo`` fonksiyonunun hem de ``bar`` fonksiyonunun parametre değişkeninin ismi ``a``'dır. Bunlar
birbirleriyle karışmaz. Çünkü ``foo``'nun parametre değişkeni olan ``a`` yalnızca ``foo`` içerisinde, ``bar``'ın
parametre değişkeni olan ``a`` ise yalnızca ``bar``'ın içerisinde kullanılabilmektedir.

Fonksiyonların parametre değişkenleri onlar hangi türden argümanla çağrılmışsa o türden olurlar. Yani onların belli bir
türü yoktur. Daha önce de belirttiğimiz gibi statik tür sistemine sahip C, C++, Java, C# gibi dillerde parametre
değişkenlerinin belli bir türü vardır. Bu tür hiç değişmez.

.. code-block:: python

    def foo(a):
        print(a, type(a))

    foo(10)
    foo(1.2)
    foo('ali')
    foo(True)
    foo([1, 2, 3])

Fonksiyon Yazmanın Gerekçeleri
==============================

Peki biz neden fonksiyon yazmak isteriz? İşte fonksiyon oluşturmanın gerekçeleri şunlardır:

1) Fonksiyonlar *yeniden kullanılabilirliği (reusability)* sağlarlar. Yani belli bir amacı gerçekleştiren fonksiyon
   başka projelerde yeniden yazılmadan çağrılarak kullanılabilmektedir. Biz bir işi yapan bir fonksiyon yazdığımızda onu
   değişik projelerde kullanabiliriz. Örneğin Python'un standart kütüphanesindeki fonksiyonlar çok değişik projelerde
   çağrılarak kullanılabilmektedir.

2) Fonksiyonlar kod tekrarını engellemektedir. Bir işlem programın çeşitli yerlerinde yineleniyor olabilir. Eğer
   fonksiyonlar olmasaydı o işlemlerin tekrar tekrar yapılması gerekirdi. Bu da kodun büyümesine ve karmaşıklaşmasına
   yol açardı. Halbuki fonksiyonlar kod tekrarını engellemektedir. Biz bir işi yapan kodu bir fonksiyon olarak yazarsak
   onu programın çeşitli yerlerinde çağırarak kod tekrarını engellemiş oluruz.

3) Karmaşık bir problem parçalarına ayrılarak daha kolay çözülebilir. Parçalarına ayırma işlemi genellikle fonksiyonlar
   yoluyla yapılmaktadır. Yani işin belli kısımlarını yapan fonksiyonlar tanımlanır sonra karmaşık iş o fonksiyonların
   belli sırada çağrılmasıyla gerçekleştirilir. İlk bakışta karmaşık gibi gelen pek çok olgu aslında parçalara
   ayrıştırıldığında çok daha yönetilebilir bir hale gelmektedir.

4) Fonksiyonların isimleri vardır. Dolayısıyla yapılmak istenen şey fonksiyon çağrılarıyla daha iyi ifade
   edilebilmektedir.

İşte programlamada bir işlemin fonksiyonlara ayrılarak fonksiyonların birbirlerini çağırması biçiminde
gerçekleştirilmesine *prosedürel programlama modeli (procedural paradigm)* denilmektedir.

Fonksiyonların Veri Yapılarında Kullanılması
============================================

Fonksiyonlar listelerin, demetlerin, sözlüklerin elemanları olabilir. Örneğin:

.. code-block:: python

    def add(a, b):
        return a + b

    def mul(a, b):
        return a * b

    def sub(a, b):
        return a - b

    def div(a, b):
        return a / b

    fs = [add, mul, sub, div]

    for f in fs:
        result = f(20, 10)
        print(result)

Burada listenin elemanları fonksiyon nesnelerini (yani onların adreslerini) tutmaktadır. ``[]`` operatörü ile ``()``
operatörü soldan-sağa aynı öncelik grubunda bulunmaktadır:

.. code-block:: python

    fs = [add, mul, sub, div]

    for i in range(len(fs)):
        result = fs[i](20, 10)
        print(result)

``fs[i](20, 10)`` ifadesine dikkat ediniz. Burada önce ``fs`` listesinin i'inci indeksli elemanına erişilecek sonra
onun belirttiği fonksiyon çağrılacaktır.

.. code-block:: python

    def foo():
        print('foo')

    def bar():
        print('bar')

    def tar():
        print('tar')

    a = [foo, bar, tar]

    for i in range(len(a)):
        a[i]()

    for f in a:
        f()

Bir süre önceye kadar fonksiyon nesneleri hash'lenebilir değildi. Dolayısıyla sözlüklere anahtar yapılamıyordu. Sonra
hashable hale getirildi. Artık fonksiyon nesneleri sözlüklere anahtar yapılabilmektedir. Tabii daha çok fonksiyonların
sözlüklerde anahtar değil değer olarak kullanıldığını görürüz. Örneğin:

.. code-block:: python

    def dir_proc():
        print('dir command')

    def copy_proc():
        print('copy command')

    def del_proc():
        print('del command')

    cmd_dict = {'dir': dir_proc, 'copy': copy_proc, 'del': del_proc}

Burada komut yazıları anahtar onların çağrılması düşünülen fonksiyonlar da değer olarak sözlükte bulundurulmuştur.

.. code-block:: python

    def dir_proc():
        print('dir command')

    def copy_proc():
        print('copy command')

    def del_proc():
        print('del command')

    cmd_dict = {'dir': dir_proc, 'copy': copy_proc, 'del': del_proc}

    while True:
        cmd = input('CSD>').strip()
        if cmd == 'quit':
            break
        if cmd not in cmd_dict:
            print('invalid command!')
            continue
        cmd_dict[cmd]()

Tabii aşağıdaki iki listede yapılan şeyler tamamen farklıdır:

.. code-block:: python

    a = [foo, bar, tar]
    b = [foo(), bar(), tar()]

``a`` listesinde listenin her elemanı bir fonksiyon nesnesini tutmaktadır. Ancak ``b`` listesinde listenin elemanları
bu fonksiyonların geri dönüş değerlerinden oluşmaktadır.

.. code-block:: python

    def foo():
        print('foo')
        return 10

    def bar():
        print('bar')
        return 20

    def tar():
        print('tar')
        return 30

    a = [foo(), bar(), tar()]

    for x in a:
        print(x)

Örnek Fonksiyonlar
==================

İkinci Derece Denklemin Kökleri
-------------------------------

Aşağıdaki örnekte ikinci derece bir denklemin köklerini bulan bir fonksiyon yazılmıştır. Fonksiyon eğer kök yoksa
``None`` değerine geri döner, kök varsa ``x1`` ve ``x2`` köklerini bir demet olarak geri döndürmektedir.

.. code-block:: python

    import math

    def get_roots(a, b, c):
        delta = b ** 2 - 4 * a * c
        if delta < 0:
            return None
        x1 = (-b + math.sqrt(delta)) / (2 * a)
        x2 = (-b - math.sqrt(delta)) / (2 * a)
        return x1, x2

    a = float(input('a:'))
    b = float(input('b:'))
    c = float(input('c:'))

    result = get_roots(a, b, c)
    if result != None:
        x1, x2 = result
        print(f'x1 = {x1}, x2 = {x2}')
    else:
        print('Kök yok!')

banner Fonksiyonu
-----------------

Aşağıdaki örnekte ``banner`` fonksiyonu tireler arasında parametresiyle aldığı yazıyı ekrana basmaktadır.

.. code-block:: python

    def banner(s):
        print('-' * len(s))
        print(s)
        print('-' * len(s))

    banner('ankara')
    banner('izmir')

Asal Sayı Testi
---------------

Bir algoritmanın düz mantık çözümüne İngilizce *brute force* çözüm de denilmektedir. Örneğin bir sayının asal olup
olmadığını test eden bir fonksiyon yazacak olalım. Fonksiyon parametre olarak bir sayı alsın. Eğer sayı asalsa ``True``
değerine, asal değilse ``False`` değerine geri dönsün. Burada akla ilk gelen düz mantık çözüm sayının 2'den itibaren
herhangi bir sayıya tam bölünüp bölünmediğinin kontrol edilmesidir:

.. code-block:: python

    def isprime(val):
        for i in range(2, val - 1):
            if val % i == 0:
                return False
        return True

Burada eğer sayı herhangi bir sayıya tam bölünüyorsa fonksiyon ``False`` ile geri döndürülmüştür.

.. code-block:: python

    def isprime(val):
        for i in range(2, val - 1):
            if val % i == 0:
                return False
        return True

    val = int(input('Bir sayı giriniz:'))

    print('Asal' if isprime(val) else 'Asal değil')

Yukarıdaki fonksiyonu kullanarak 100'e kadar tüm asal sayıları aşağıdaki gibi yazdırabiliriz.

.. code-block:: python

    def isprime(a):
        for i in range(2, a):
            if a % i == 0:
                return False
        return True

    for i in range(2, 100):
        if isprime(i):
            print(i, end=' ')

Aslında asallık testi daha hızlı bir biçimde aşağıdaki gibi yapılabilir. Aşağıdaki programda iki önemli matematiksel
özellikten faydalanılmıştır:

1) Sayı çift ise ama 2'ye eşit değilse asal değildir. Başka çift sayıların kontrol edilmesine gerek yoktur.
2) Asal olmayan her sayının kareköküne kadar bir asal çarpanı vardır. (Öklit teoremi). Dolayısıyla sayının kareköküne
   kadar kontrol yapılması yeterlidir.

.. code-block:: python

    import math

    def isprime(a):
        if a % 2 == 0:
            return a == 2
        for i in range(3, int(math.sqrt(a)) + 1, 2):
            if a % i == 0:
                return False
        return True

    for i in range(2, 100):
        if isprime(i):
            print(i, end=' ')

Faktöriyel Hesabı
-----------------

Aşağıda parametresiyle girilen değerin faktöriyeline geri dönen fonksiyon örneği verilmiştir.

.. code-block:: python

    def factorial(n):
        total = 1
        for i in range(2, n + 1):
            total *= i
        return total

    result = factorial(5)
    print(result)

Aslında ``math`` modülü içerisinde ``factorial`` fonksiyonu hazır olarak bulunmaktadır.

.. code-block:: pycon

    >>> import math
    >>> math.factorial(5)
    120

PEP Dokümanları
===============

Python dilinin tasarımı ve sürdürülmesi ve CPython gerçekleştiriminin yazımı Python Software Foundation (python.org)
tarafından yapılmaktadır. PSF içerisinde çeşitli alt gruplar vardır. Dile ilişkin sentaks ve semantik yenilikler ve
standart kütüphaneye yapılacak eklemeler *PEP (Python Enhancement Proposals)* denilen dokümanlarla yürütülmektedir. Bir
kişi taslak biçiminde bir PEP dokümanı hazırlar. Önerisini oraya belli bir formatta yazar. Sonra bu öneri tartışılıp
sonuca bağlanır. Eğer kabul edilirse resmi bir biçimde PEP dokümanı olarak yayınlanır. Dolayısıyla PEP dokümanları
Python diline ilişkin pek çok *gerekçeyi (rationale)* de barındırmaktadır. PEP dokümanlarına numaralar verilmiştir.
Dolayısıyla bir dil özelliğinin geniş bir açıklamasını elde etmek istiyorsanız bu PEP dokümanlarına başvurmalısınız.
Python'un tüm PEP dokümanlarına aşağıdaki bağlantıdan erişebilirsiniz:

https://peps.python.org/

Yazım Biçimleri
===============

Python kodlarını yazarken peşi sıra gelen atomlar arasında nasıl boşluklar bulundurulacağı, kodun güzel gözükmesi için
nasıl hizalamalar yapılacağı, değişken isimlendirmelerde hangi kuralların izleneceği gibi konuları kapsayan çeşitli
yazım biçimleri oluşturulmuştur. Yazım biçimleri (style guides) proje grupları arasında ve kurumlar arasında
farklılaşmaktadır. Örneğin Python Software Foundation tarafından PEP 8 dokümanı ile açıklanan yazım biçimine pek çok
Python programcısı uymamaktadır. Google firmasının da Python için önerdiği kendine özgü bir yazım stili de
bulunmaktadır. Biz kursumuzda CSD'ye özgü bir yazım stilini kullanmaktayız. Ancak dahil olduğunuz proje grubunun yazım
biçimine kendinizi uydurmanız gerekebilir. Aşağıda iki yazım biçiminin bağlantısını veriyoruz:

https://peps.python.org/pep-0008/

https://google.github.io/styleguide/pyguide.html

=====================================================
Default Argümanlar, Tür Kontrolü ve İsimli Argümanlar
=====================================================

Default Argümanlar
==================

Genel Kullanım
--------------

Python'da diğer bazı dillerde olduğu gibi default argüman kullanımı vardır. Yani parametre değişkenleri Python'da
default değer alabilmektedir. Bir parametre değişkeni default değer almışsa çağrı sırasında o parametre değişkeni için
argüman girilmezse sanki o parametre için o default değer girilmiş gibi işlem yapılır. Örneğin:

.. code-block:: python

    def foo(a, b, c=10):
        print(a, b, c)

Biz burada ``foo`` fonksiyonunu çağırırken ``c`` için default değer girmezsek sanki ``c`` için 10 değerini girmiş gibi
oluruz. Örneğin:

.. code-block:: python

    foo(100, 200)

Bu çağrı aşağıdakiyle tamamen eşdeğer etkiye yol açacaktır.

.. code-block:: python

    foo(100, 200, 10)

Ancak default değer almış olan parametre için argüman girilirse artık o default değerin bir etkisi kalmaz. Örneğin:

.. code-block:: python

    foo(100, 200, 300)

Burada artık ``c`` için 300 değeri girilmiştir. Dolayısıyla ``c`` parametre değişkenine verilen default değerin bir
önemi kalmamıştır. Yani parametre değişkenine verilen default değer *eğer o parametre değişkeni için argüman
girilmezse* devreye girmektedir. Default değer almamış olan parametre değişkenleri için argüman girilmek zorundadır.

.. code-block:: python

    def foo(a, b, c = 10):
        print(f'a = {a}, b = {b}, c = {c}')

    foo(100, 200)           # foo(100, 200, 10)
    foo(100, 200, 300)      # foo(100, 200, 300)

Tabii fonksiyonun birden fazla parametresi default değer alabilir.

.. code-block:: python

    def foo(a, b, c=10, d=20):
        print(f'a = {a}, b = {b}, c = {c}')

    foo(100, 200)               # foo(100, 200, 10, 20)
    foo(100, 200, 300)          # foo(100, 200, 300, 20)
    foo(100, 200, 300, 400)     # foo(100, 200, 300, 400)

    def bar(a = 10, b = 20):
        print(f'a = {a}, b = {b}')

    bar()           # bar(10, 20)
    bar(100)        # bar(100, 20)
    bar(100, 200)   # bar(100, 200)

Yazım Stili
-----------

Yazım stili olarak PEP8'e göre parametre ismi ile default değer arasında boşluk karakteri önermemektedir. Örneğin:

.. code-block:: python

    def foo(a, b=10, c=20):
        pass

Siz PEP8'in tavsiyesine uyabilirsiniz ya da uymayıp ``'='`` atomunun iki yanına boşluk bırakabilirsiniz:

.. code-block:: python

    def foo(a, b = 10, c = 20):
        pass

Biz önceki kurslarda PEP8'e uymayıp yukarıdaki gibi ``'='`` atomunun iki yanına boşluk bırakıyorduk. Ancak bu kursta
PEP8 önerisini de kullanacağız.

Default Değerlerin Seçimi
-------------------------

Parametrelere verilen default değerlerin çok kullanılan değerler olması gerekir. Yoksa öylesine değerleri default değer
olarak vermek kötü bir tekniktir. Fonksiyonu inceleyen kişiler default değerlerin yaygın değerler olduğunu
varsaymaktadır. Örneğin farklı türden bir değeri ``int`` türüne dönüştürmek için kullandığımız ``int`` fonksiyonunun
aslında ikinci bir parametresi vardır. Bu parametre birinci parametredeki yazının kaçlık sistemde yazılmış olduğunu
belirten ``base`` isimli parametredir. Biz günlük yaşamımızda 10'luk sistemi kullandığımıza göre bu parametrenin
default değerinin 10 olması oldukça makuldür. Böylece kişiler fonksiyonu çağırırken boşuna bu ikinci parametre için
her defasında 10 değerini girmezler. (``int`` fonksiyonunun bu ikinci parametresi ancak birinci parametre bir yazı ise
anlamlıdır. Eğer birinci parametre bir yazı değilse ikinci parametre için argüman girmek Exception'a (``TypeError``) yol
açmaktadır.) Default argümanlar bu örnekte olduğu gibi fonksiyonu çağıracak kişilere kolaylık sağlamaktadır. Hatta
bazen bir fonksiyonun çok parametresi olabilir. Ancak bunların önemli bir bölümü default değer almış olabilir. Meşgul
bir programcı da yalnızca default değer almamış parametrelerin anlamlarını öğrenip onlar için argüman girebilir.

.. code-block:: python

    s = '123'

    val = int(s)        # int(s, 10)
    print(val)          # 123

    val = int(s, 16)
    print(val)          # 291

Default Değer Alan Parametrelerin Sonda Toplanması
--------------------------------------------------

Fonksiyonda default değer alan parametre değişkenlerinin parametre listesinin sonunda toplanmış olması gerekir. Başka
bir deyişle *eğer bir parametre değişkeni default değer almışsa onun sağındakilerin hepsinin default değer almış
olması* gerekir. Örneğin:

.. code-block:: text

    def foo(a, b=10, c):            # geçerli değil!
        pass

Böyle bir fonksiyon tanımlaması geçerli değildir. Programcının fonksiyonu şöyle tanımlaması gerekirdi:

.. code-block:: python

    def foo(a, c, b=10):
        pass

.. code-block:: python

    def banner(s, ch='-'):
        print(ch * len(s))
        print(s)
        print(ch * len(s))

    banner('ankara')
    banner('ankara', '*')

Default Değerlerin Yalnızca Bir Kez İşleme Sokulması
----------------------------------------------------

Python'da fonksiyon parametrelerine verilen default değerler fonksiyonun bir deyim olarak çalıştırılması sırasında
yalnızca bir kez işleme sokulmaktadır. Bu davranış C++, Java ve C# gibi dillerdeki davranıştan farklıdır. Örneğin:

.. code-block:: python

    def foo(a=[1, 2, 3]):
        print(a, id(a))

Burada ``[1, 2, 3]`` elemanlarına sahip olan liste nesnesi yorumlayıcı ``foo`` fonksiyonunu gördüğünde yalnızca bir
kez yaratılacaktır. Yani fonksiyon her çağrıldığında yaratılmayacaktır. Bunu basit bir biçimde şöyle test
edebilirsiniz:

.. code-block:: python

    foo()
    foo()
    foo()

Buradan elde edilen örnek bir çıktı şöyledir:

.. code-block:: text

    [1, 2, 3] 1560817328576
    [1, 2, 3] 1560817328576
    [1, 2, 3] 1560817328576

Aslında Python yorumlayıcıları parametre değişkenlerine verilen ilkdeğerleri (yani onların adreslerini) fonksiyon için
oluşturdukları fonksiyonun nesnesinin içerisinde saklamaktadır.

Benzer biçimde örneğin:

.. code-block:: python

    def foo():
        print('foo')
        return 10

    def bar(a=foo() + 2):
        pass

Burada da ``foo`` fonksiyonu ``bar`` deyimi çalıştırılırken yalnızca bir kez çağrılacaktır. ``bar`` fonksiyonu her
çağrıldığında çağrılmayacaktır. Yani program yukarıdaki kadar olsa bile ``foo`` fonksiyonu çağrılacaktır. Çünkü
yorumlayıcı ``bar`` fonksiyonunun tanımlamasını gördüğünde ``a`` parametre değişkenine verilecek ilkdeğeri daha
``bar`` çağrılmadan belirleyip fonksiyon nesnesinin içerisinde saklamaktadır. Şimdi ``bar`` fonksiyonunu çağırmış
olalım:

.. code-block:: python

    bar()
    bar()
    bar()

Artık ``foo`` fonksiyonu çağrılmayacaktır. Zaten ``bar`` fonksiyonunun parametre değişkenine atanacak default değer
``bar`` fonksiyonu görüldüğünde hesaplanıp saklanmıştır.

Bu tür durumlarda default argüman olarak *değiştirilebilir (mutable)* nesne kullanırken dikkat etmek gerekir. Örneğin:

.. code-block:: python

    def foo(a=[]):
        a.append(10)
        print(a)

    foo()
    foo()
    foo()

Burada yorumlayıcı ``foo`` fonksiyonunu gördüğünde henüz fonksiyon çağrılmadan parametre değişkeni için listeyi
yaratmıştır. Dolayısıyla bu fonksiyon her çağrıldığında aslında aynı listeye eleman eklemektedir. Python programcıları
bu mantıksal yanılgıları sıkça yapmaktadır. Örneğin:

.. code-block:: python

    def foo(a=[]):
        a.append(10)
        return a

Burada ``foo`` fonksiyonu aslında hep aynı listeyi geri döndürmektedir. Aşağıdaki örneğe dikkat ediniz:

.. code-block:: python

    x = []

    def foo(a=x):
        a.append(10)

    foo()
    foo()
    foo()

    print(x)        # [10 10 10]

Burada ``a`` parametre değişkenine ``x`` listesinin adresi yorumlayıcı ``foo`` fonksiyonunu gördüğünde atanmaktadır.
Dolayısıyla fonksiyon her çağrıldığında ``x`` listesine ekleme yapılmaktadır.

Fonksiyon Aşırı Yükleme Özelliğinin Olmaması
--------------------------------------------

Python'da C++, Java ve C# gibi dillerdeki *function/method overloading* özelliği yoktur. Dolayısıyla bu tür bir etki
default argüman alan parametre değişkenleriyle sağlanmaktadır. Örneğin biz ``range`` fonksiyonunu (aslında bu bir
sınıftır) tek parametreyle, iki parametreyle ve üç parametreyle kullanabiliyorduk. Aslında üç ayrı ``range`` fonksiyonu
yoktur. Tek bir ``range`` fonksiyonu vardır. ``range`` fonksiyonu aşağıdaki gibi bir mantıkla yazılmıştır.

.. code-block:: python

    def disp_range(start, stop=None, step = 1):
        if stop == None:
            stop = start
            start = 0

        i = start
        while i < stop:
            print(i, end=' ')
            i += step
        print()

.. code-block:: python

    def disp_range(start, stop=None, step = 1):
        if stop == None:
            stop = start
            start = 0

        i = start
        while i < stop:
            print(i, end=' ')
            i += step
        print()

    disp_range(10)
    disp_range(10, 20)
    disp_range(10, 20, 2)

Daha önceden de belirttiğimiz gibi Python'da bir fonksiyonu ikinci kez tanımlamak aslında aynı değişkene ikinci kez
atama yapmak gibi bir etki oluşturmaktadır. Örneğin:

.. code-block:: python

    def foo(a):
        pass

    def foo(a, b):
        pass

C++, Java ve C# gibi dillerde aynı isimli farklı parametrik yapılara sahip fonksiyonlar bir arada bulunabilmektedir.
Oysa Python'da böyle bir durum yoktur. Yukarıdaki kod parçasında ``foo`` fonksiyonunu çağırırsak artık ikinci
fonksiyonu çağırmış oluruz. Yani yukarıdaki işlem aslında aşağıdaki gibi bir işlemdir:

.. code-block:: python

    foo = 10
    foo = 20

Parametre Değişkeninin Default Argüman Olarak Kullanılamaması
-------------------------------------------------------------

Bazı programlama dillerinde parametre listesinde bulunan bir değişken daha sonra default argüman olarak
kullanılabilmektedir. Python'da böyle bir kullanım geçerli değildir. Örneğin:

.. code-block:: text

    def foo(a, b=a):        # geçersiz!
        pass

Burada biz ``b`` parametre değişkenine ``a``'yı default argüman olarak veremeyiz. Bu durum bir sentaks hatası
oluşturacaktır.

Fonksiyon Parametreleri Üzerinde Tür Kontrolü
=============================================

Python gibi dinamik tür sistemine sahip programlama dillerinde fonksiyonların parametre değişkenlerinin belli bir türü
olmadığı için fonksiyonlar yanlış türden argümanlarla çağrılırsa programın çalışma zamanı sırasında exception oluşarak
program çökebilir ya da program çökmeden yanlış bir biçimde çalışabilir. Genel olarak programlamada bir kodun hiç
çalışmaması yanlış çalışmasına tercih edilmektedir. (Yani kodun hatalı çalışmasındansa exception oluşarak hiç
çalışmaması daha tercih edilir bir durumdur.) Örneğin daha önceden yazmış olduğumuz ``banner`` fonksiyonunun normal
olarak bir string ile çağrılması gerekir. Ancak biz bu fonksiyonu bir string ile çağırmazsak programımız exception ile
çökecektir. İşte Python'da fonksiyon çağrılarında argümanların uygun bir biçimde girilmesi programcının
sorumluluğundadır. Benzer biçimde bu ``banner`` örneğinde fonksiyonun ikinci parametresinin bir karakter uzunluğunda
bir string olarak girilmesi gerekmektedir. Aksi takdirde ya exception oluşacak ya da program yanlış çalışacaktır.
Örneğin:

.. code-block:: python

    def banner(s, ch='-'):
        print(ch * len(s))
        print(s)
        print(ch * len(s))

    banner('ankara')            # program normal çalışacak
    banner('ankara', 10)        # program çökmeyecek ama istenildiği gibi çalışmayacaktır
    banner(10)                  # burada exception oluşacak, çünkü len fonksiyonu int türüne uygulanamaz!

.. code-block:: python

    def banner(s, ch='-'):
        print(ch * len(s))
        print(s)
        print(ch * len(s))

    banner('ankara')            # program normal çalışacak
    banner('ankara', 10)        # program çökmeyecek ama istenildiği gibi çalışmayacaktır
    banner(10)                  # burada exception oluşacak, çünkü len fonksiyonu int türüne uygulanamaz!

isinstance Fonksiyonu
---------------------

Bir fonksiyon yazarken programcı yine de fonksiyon parametreleri üzerinde programın çalışma zamanı sırasında tür
kontrolü uygulayabilir. Bunun için ``isinstance`` isimli built-in fonksiyon kullanılmaktadır. ``isinstance``
fonksiyonunun birinci parametresi bir ifade, ikinci parametresi ise bir tür ismi olarak girilir. Fonksiyon birinci
parametresiyle belirtilen ifadenin ikinci parametresiyle belirtilen türden (ya da o türden türemiş bir sınıf türünden)
olup olmadığına ilişkin ``bool`` bir değer geri döndürmektedir. Örneğin:

.. code-block:: python

    if isinstance(s, str):
        pass

Burada ``s`` değişkeninin ``str`` türünden olup olmadığına bakılmaktadır. Fonksiyonun ikinci parametresi türlerden
oluşan bir demet biçiminde de girilebilir. Bu durum *veya* anlamına gelmektedir. Örneğin:

.. code-block:: python

    if isinstance(a, (int, float, complex)):
        pass

Burada ``a`` değişkeni ``int``, ``float`` ya da ``complex`` türündense ``isinstance`` ``True`` değerine geri
dönecektir. Python 3.10 ile birlikte birden fazla türün kontrolü artık ``'|'`` operatörü ile de yapılabilmektedir.
Örneğin:

.. code-block:: python

    if isinstance(a, int|float|complex):
        pass

Python programcıları eğer fonksiyonun parametreleri üzerinde tür kontrolü yapıp onların uygun türlerden olmadığını
görürlerse genellikle exception oluşturup fonksiyonun çalışmasını engellerler. Exception ``raise`` isimli bir deyimle
oluşturulmaktadır. Bu konu ileride ayrıntılarıyla ele alınmaktadır. Örneğin:

.. code-block:: python

    def disp_square(a):
        if not isinstance(a, (int, float)):
            raise TypeError('argument must be either int or float')
        print(a * a)

Burada ``disp_square`` fonksiyonuna programcının ``int`` ya da ``float`` türden bir argüman geçmesi istenmektedir.
Eğer programcı ``int`` ya da ``float`` türden argüman geçmezse exception oluşturulmuştur.

Ancak Python programcıları fonksiyon yazarken çoğu kez fonksiyon içerisinde ``isinstance`` ile parametreler üzerinde
tür kontrolü yapmazlar. Bu durumda eğer fonksiyon uygunsuz türlerle çağrılırsa muhtemelen bir biçimde bir exception
oluşacaktır. Fonksiyonun doğru türlerle çağrılması onu çağıran kişinin sorumluluğundadır. Yani eğer fonksiyon doğru
türlerle çağrılmazsa sonucuna onu çağıran programcı katlanacaktır.

Aşağıdaki örnekte ``banner`` fonksiyonunda ``isinstance`` fonksiyonu ile tür kontrolü uygulanmıştır. Burada eğer
programcı ``banner`` fonksiyonunu çağırırken birinci parametreye ``str`` türünden bir argüman geçmezse ya da ikinci
parametreye tek karakterli bir ``str`` türünden argüman geçmezse exception oluşturulmuştur.

.. code-block:: python

    def banner(s, ch='-'):
        if not isinstance(s, str):
            raise TypeError('first argument must be string')
        if not isinstance(ch, str) or len(ch) != 1:
            raise TypeError('second argument must be one character string')
        print(ch * len(s))
        print(s)
        print(ch * len(s))

    banner('ankara', 'ali')

Bazen programcılar fonksiyon içerisinde parametre türlerini kontrol edip o türlere uygun bir çalışma sunabilirler.
Aşağıdaki örnekte ``banner`` fonksiyonunun birinci parametresi ``int`` ya da ``float`` ise önce o yazıya
dönüştürülmüş sonra ``banner`` işlemi yapılmıştır.

.. code-block:: python

    def banner(s, ch='-'):
        if isinstance(s, (int, float)):
            s = str(s)
        print(ch * len(s))
        print(s)
        print(ch * len(s))

    banner('ankara')
    banner(10)
    banner(12.4)

İsimli Argümanlar
=================

Genel Kullanım
--------------

Bir fonksiyon çağrılırken argümanlara isim verilerek o argümanların hangi parametreler için girildiği
belirtilebilmektedir. Bu tür argümanlara Python referans kitabında *keyword arguments* denilmektedir. Ancak biz
kursumuzda bunlara *isimli argümanlar* diyeceğiz. İsimli argümanlar ``parametre_ismi=ifade`` sentaksıyla
kullanılmaktadır. PEP 8 stilinde ``'='`` atomunun iki yanında boşluk bırakılmamaktadır. Örneğin:

.. code-block:: python

    def foo(a, b, c):
        pass

    foo(c=100, a=200, b=300)

Normal argümanlara (yani isimli olmayan argümanlara) Python referans kitabında *positional arguments* denilmektedir.
Biz kursumuzda bunları vurgulamak için *pozisyonel argümanlar* diyeceğiz.

.. code-block:: python

    def foo(a, b, c):
        print(f'a = {a}, b = {b}, c = {c}')

    foo(10, 20, 30)                 # a = 10, b = 20, c = 30
    foo(c=100, a=200, b=300)        # a = 200, b = 300, c = 100

Pozisyonel argümanlarla isimli argümanlar fonksiyon çağrısında bir arada kullanılabilir. Ancak çağrıda isimli
argümanların sonda toplanmış olması gerekir. Başka bir deyişle bir argüman isimli olarak girilmişse onun
sağındakilerin hepsinin isimli olarak girilmiş olması gerekmektedir. Örneğin:

.. code-block:: python

    def foo(a, b, c):
        pass

    foo(100, c=300, b=200)      # geçerli

.. code-block:: text

    foo(100, c=300, 200)        # error!

.. code-block:: python

    def foo(a, b, c):
        print(f'a = {a}, b = {b}, c = {c}')

    foo(100, c=200, b=300)        # a = 100, b = 300, c = 200

Bir fonksiyon çağrısında default argümanlar da dikkate alınarak *tüm parametre değişkenlerine bir ve yalnızca bir kez
değer verilmiş* olmalıdır. Eğer bir parametre değişkenine hiç değer verilmemişse ya da birden fazla kez değer
verilmişse bu durum error ile sonuçlanır. Örneğin:

.. code-block:: python

    def foo(a, b, c):
        pass

    foo(10, 20)                     # error! c değer almamış
    foo(10, a=20, c=30)             # error! a iki kez değer almış, b değer almamış
    foo(100, 200, b=300, c=400)     # error! b iki kez değer almış.

Örneğin:

.. code-block:: python

    def bar(a, b, c = 10, d = 20):
        pass

    bar(10, 20)                         # geçerli, tüm parametreler bir ve yalnızca bir kez değer almış
    bar(b=100, a=200, d=300)            # geçerli, tüm parametreler bir ve yalnızca bir kez değer almış
    bar(100, 200, 300, c=400, d=500)    # error! c iki kez değer almış
    bar(100, 200, 300)                  # geçerli, c iki kez değer almamış, c'nin değerini biz vermişiz

İsimli argümana verilen değer aynı isimli bir değişken de olabilir. Fonksiyonun parametre değişkenleri yalnızca
fonksiyon içerisinde kullanıldığı için bu durum bir sorun oluşturmamaktadır. Örneğin:

.. code-block:: python

    def foo(a):
        print(a)

    a = 10              # bu a ile parametre değişkeni olan a farklı değişkenler
    foo(a=a)            # geçerli

Burada ``foo(a=a)`` ifadesi biraz tuhaf gözükmekle birlikte geçerlidir. Bu durumda yorumlayıcı ``'='`` atomunun
solundaki değişkenin çağrılan fonksiyonun parametre değişkeninin ismi olduğunu ona atanan ``a``'nın ise normal
değişken olduğunu düşünmektedir.

İsimli Argümanlara Duyulan Gereksinim
-------------------------------------

İsimli argümanlara iki nedenden dolayı gereksinim duyulmaktadır:

1) Çok sayıda default değer alan parametre değişkenlerinin bulunduğu bir fonksiyonda default değer almış bir parametre
   değişkenine istenilen bir değeri pratik bir biçimde aktarabilmek için. Örneğin:

.. code-block:: python

    def foo(a, b, c=10, d=20, e=30, f=60, g=70):
        pass

Bu fonksiyonda biz en azından ``a`` ve ``b`` parametreleri için argüman girmek zorundayız. Ancak ``f`` parametresi
için verilmiş default değerin dışında bir değer girmek istersek isimli argümanlar bize kolaylık sağlamaktadır:

.. code-block:: python

    foo(100, 200, f=300)

Eğer isimli argümanlar olmasaydı biz ``f``'ye kadarki parametre değişkenleri için o default değerleri argüman olarak
belirtmek zorunda kalırdık. Örneğin:

.. code-block:: python

    foo(100, 200, 10, 20, 30, 100)

2) İsimli argümanlar okunabilirliği artırmak için de kullanılabilmektedir. Örneğin:

.. code-block:: python

    val = int(s, base=16)

Burada aslında isimli argüman kullanmaya gerek yoktur. Ancak programcı buradaki 16'nın taban belirttiğini vurgulamak
için isimli argüman kullanımını tercih etmiş olabilir.

Yazım Biçimi
------------

Biz kursumuzda atama işleminde ``'='`` atomunun iki tarafında birer boşluk karakteri bırakıyoruz. Ancak Python
programcıları (PEP 8 stili de böyledir) genel olarak isimli argüman belirtirken ``'='`` atomunun iki yanına boşluk
karakteri girmemektedir. Biz de kursumuzda bu yazım biçimini tercih edeceğiz. Parametre değişkenlerine default değer
verirken bazı programcılar boşluk bırakırken bazıları bırakmamaktadır. Python yazım stilini anlatan *PEP 8*
dokümanlarında her iki durumda da ``'='`` atomunun iki yanında boşluk belirtilmemiştir. Bu durum
*Google Python Style Guide* dokümanında da aynı biçimdedir. Örneğin:

.. code-block:: python

    def disp(a, base=10):
        pass

    disp(100, base=16)

/ ve \* Parametre Belirleyicileri
=================================

\* Belirleyicisi
----------------

Fonksiyonun parametre listesinde parametre değişkeni yerine ``'*'`` atomu kullanılırsa ``'*'``'ın sağındaki tüm
parametreler çağrım sırasında isimli argümanlarla çağrılmak zorundadır. Böylece fonksiyonu yazan kişi okunabilirliği
artırmak amacıyla çağıran kişiyi isimli argüman kullanmaya zorlayabilmektedir. Örneğin:

.. code-block:: python

    def foo(a, b, *, c, d):
        pass

Parametredeki ``'*'`` gerçek bir parametre değildir. Yani yukarıdaki ``foo`` fonksiyonunun dört parametresi vardır.
Buradaki ``'*'`` bunun sağındaki parametreler için çağrım sırasında isimli argüman girilmesinin zorunlu olduğunu
belirtmektedir. Örneğin:

.. code-block:: python

    foo(100, 200, 300, 400)         # error! c ve d isimli kullanılmak zorunda
    foo(100, 200, c=300, d=400)     # geçerli
    foo(100, 200, d=400, c=300)     # geçerli

/ Belirleyicisi
---------------

Fonksiyonun parametre listesinde bir parametre yalnızca ``'/'`` biçiminde girilmişse bu durum
*onun solundaki tüm parametreler için argümanların pozisyonel olarak girilmesi gerektiği* anlamına gelmektedir.
Örneğin:

.. code-block:: python

    def foo(a, b, /, c=100, d=200):
        pass

Burada ``a`` ve ``b`` parametreleri isimli girilemez. Pozisyonel girilmek zorundadır. Yine parametre listesindeki
``'/'`` karakteri gerçek bir parametre değildir. Dolayısıyla yukarıdaki fonksiyonun 4 parametresi vardır. Bu ``'/'``
parametresi bunun solundaki parametreler için çağrım sırasında isimli argüman girilemeyeceği anlamına gelmektedir.
Örneğin:

.. code-block:: python

    foo(10, 20, 30, 40)             # geçerli
    foo(a=10, b=20)                 # error! a ve b pozisyonel girilmek zorundadır.

Örneğin:

.. code-block:: python

    def disp_pixel(x, y, /):
        pass

    disp_pixel(10, 20)          # geçerli
    disp_pixel(10, y=20)        # error!

.. code-block:: python

    def foo(a, b, /, c, d):
        print(a, b, c, d)

    foo(10, 20, c=30, d=40)     # 10 20 30 40

/ ve \* Belirleyicilerinin Birlikte Kullanılması
------------------------------------------------

``*`` ile ``/`` parametre belirleyicileri aynı anda kullanılabilir. Ancak bu durumda önce ``/`` sonra ``*`` parametre
belirleyicilerinin gelmesi gerekir. Örneğin:

.. code-block:: python

    def foo(a, b, /, c, *, d, e):
        print(a, b, c, d, e)

Bu örnekte ``/`` parametresinin solu pozisyonel biçimde, ``*`` parametresinin sağı isimli biçimde kullanılmak
zorundadır. Ancak ``/`` ile ``*`` arasındaki parametreler için isimli ya da pozisyonel argüman girilebilir. Yani bu
örnekte ``a`` ve ``b`` parametrelerinin pozisyonel argümanlarla, ``d`` ve ``e`` parametrelerinin isimli argümanlarla
kullanılması zorunludur. Ancak ``c`` parametresi pozisyonel ya da isimli kullanılabilir. Örneğin:

.. code-block:: python

    foo(10, 20, 30, d=40, e=50)     # geçerli
    foo(10, 20, c=30, d=40, e=50)   # geçerli
    foo(10, 20, 30, 40, e=50)       # error! d isimli kullanılmak zorunda

Peki programcıyı pozisyonel argüman girmeye zorlamanın bir anlamı olabilir mi? Aslında her ne kadar isimli argüman
girmek okunabilirliği artırıyorsa da bazen tam tersi de olabilmektedir. Örneğin sayının sinüsünü hesaplayan fonksiyonu
düşünelim. Bu fonksiyonun parametresinin isminin bir önemi var mıdır? Burada isim belirtilirse kodu inceleyen kişide
tam tersine bir tereddüt oluşur. Örneğin:

.. code-block:: python

    def sin(x, /):
        pass

Parametre listesinde ``/`` karakterinin kullanılması özelliği Python 3.8 ile dile eklenmiştir.

.. code-block:: python

    def foo(a, b, /, c, *, d, e):
        print(a, b, c, d, e)

    foo(10, 20, 30, d=40, e=50)     # geçerli
    foo(10, 20, c=30, d=40, e=50)   # geçerli

Fonksiyonların \*'lı ve \*\*'lı Parametreleri
=============================================

Fonksiyonların \*'lı Parametreleri
----------------------------------

Fonksiyonların ``*``'lı parametreleri olabilir. Örneğin:

.. code-block:: python

   def foo(a, b, *c):
       pass

Buradaki ``*``'lı parametreyi önceki paragraflarda görmüş olduğumuz yalnızca ``*``'dan oluşan parametre belirteciyle
karıştırmayınız:

.. code-block:: python

   def foo(a, b, *, c):
       pass

Burada ``*``'ın yanında bir değişken ismi yoktur. Dolayısıyla bu gerçek bir parametre değildir. Buradaki ``*`` bunun
sağındaki parametrelerin isimli argümanlarla çağrılacağını belirtir.

Bir fonksiyonun ``*``'lı parametresi olacaksa yalnızca bir tane olmak zorundadır. Örneğin:

.. code-block:: python

   def foo(a, b, *c, *d):      # error! *'lı parametreden yalnızca bir tane olabilir
       pass

Fonksiyonların ``*``'lı parametreleri genellikle parametre listesinin sonunda bulundurulur. Ancak böyle bir zorunluluk
yoktur.

.. code-block:: python

   def foo(a, *b, c):      # geçerli
       pass

``*``'lı parametreler sıfır tane ya da daha fazla argümanla eşleşmektedir. Yani biz bir ``*``'lı parametre için 0 tane
ya da daha fazla argüman girebiliriz. Örneğin:

.. code-block:: python

   def foo(a, b, *c):
       pass

   foo(10, 20)                 # geçerli
   foo(10, 20, 30)             # geçerli
   foo(10, 20, 30, 40, 50)     # geçerli

``*``'lı parametrelerin isimlerine bu ``*`` dahil değildir. Buradaki ``*`` yalnızca bir belirteçtir. Örneğin:

.. code-block:: python

   def foo(a, b, *c):
       pass

Burada parametre değişkeninin ismi ``c``'dir, ``*c`` değildir.

Yorumlayıcı ``*``'lı parametre için girilen argümanların hepsini bir demete yerleştirip ``*``'lı parametreye o demeti
geçirmektedir. Yani fonksiyonların ``*``'lı parametreleri her zaman demet türündendir. Örneğin:

.. code-block:: python

   def foo(a, b, *c):
       pass

   foo(10, 20, 30, 40, 50)

Burada 10 değeri ``a`` parametresine, 20 değeri ``b`` parametresine aktarılacaktır. 30, 40 ve 50 değerleri bir demet
haline getirilerek bu demet ``c`` parametresine aktarılacaktır. Örneğin:

.. code-block:: python

   foo(10, 20)

Burada yine 10 değeri ``a`` parametresine, 20 değeri ``b`` parametresine aktarılacak, ``c`` parametre değişkenine de içi
boş bir demet geçirilecektir.

.. code-block:: python

   def foo(a, b, *c):
       print(f'a = {a}, b = {b}, c = {c}')

   foo(10, 20, 30, 40, 50, 60)     # a = 10, b = 20, c = (30, 40, 50, 60)
   foo(10, 20, 30)                 # a = 10, b = 20, c = (30,)
   foo(10, 20)                     # a = 10, b = 20, c = ()

\*'lı Parametrenin Parametre Listesindeki Yeri
----------------------------------------------

``*``'lı parametre parametre listesinin sonunda olmak zorunda değildir. Ancak her parametre değişkeninin bir ve yalnızca
bir kez değer almış olması gerekir. Örneğin:

.. code-block:: python

   def foo(a, *b, c):
       pass

   foo(10, 20, 30)         # error! c değer almamış

Burada 20 ve 30 ``c`` için girilmiş gibi olmaktadır. Dolayısıyla ``c`` parametre değişkeni değer almamış durumdadır. Bu
tür durumlarda ``*``'lı parametrenin sağındaki parametre değişkenlerine mecburen isimli bir biçimde argüman
girilmelidir. Örneğin:

.. code-block:: python

   foo(10, 20, 30, 40, c=50)       # geçerli

Burada 10 argümanı ``a`` ile, (20, 30, 40) argümanları ``b`` ile eşleşmektedir. 50 argümanı ``*``'lı parametre ile
eşleşmeyecektir. Çünkü açıkça isimli bir biçimde belirtilmiştir. Dolayısıyla 50 değeri ``c`` argümanı ile eşleşecektir.
Burada her parametre değişkeni daha önce de belirttiğimiz gibi en az bir kez ve en fazla bir kez değer almış durumdadır.
Örneğin:

.. code-block:: python

   def foo(a, *b, c = 100):
       pass

   foo(10, 20, 30)         # geçerli, c de değer almış

Gördüğünüz gibi ``*``'lı parametre, parametre listesinin sonunda değilse ``*``'lı parametrenin sağındaki parametrelerin
ya default değer almış olması gerekir ya da argüman listesinde isimli bir biçimde kullanılmış olması gerekir.

.. code-block:: python

   def foo(a, *b, c, d):
        print(f'a = {a}, b = {b}, c = {c}, d = {d}')

   foo(10, 20, 30, c=100, d=200)           # geçerli, a = 10, b = (20, 30), c = 100, d = 200

\*'lı Parametrelerin Demet Olması ve Dolaşılması
------------------------------------------------

``*``'lı parametrenin her zaman demet belirttiğine dikkat ediniz. Demetler dolaşılabilir nesneler olduğuna göre biz
``*``'lı parametreyi ``for`` döngüsü içerisinde dolaşabiliriz.

.. code-block:: python

   def add(*args):
       total = 0
       for x in args:
           total += x
       return total

   result = add()
   print(result)           # 0

   result = add(10)
   print(result)           # 10

   result = add(10, 20, 30)
   print(result)           # 60

print Fonksiyonunun \*'lı Parametresi
-------------------------------------

Aslında ``print`` fonksiyonu da ``*``'lı parametre almaktadır. Biz de ``print`` fonksiyonunu ``myprint`` ismiyle
yazabiliriz. Tabii burada ekrana yazdırma için yine orijinal ``print`` fonksiyonunu kullanacağız. Aşağıdaki örnek
yalnızca ``print`` fonksiyonunun nasıl yazılmış olabileceğini göstermek amacıyla verilmektedir.

.. code-block:: python

   def myprint(*objects, sep=' ', end='\n'):
       i = 0
       while i < len(objects):
           if i != 0:
               print(end=sep)
           print(objects[i], end='')
           i += 1
       print(end=end)

   myprint(10, 20, 30)
   myprint(10, 20, 30, sep='*')
   myprint(10, 20, 30, sep='*', end='/')

Yukarıdaki ``myprint`` fonksiyonunu ``for`` döngüsüyle de yapabilirdik. Ancak ``for`` döngüsü bu tür durumlarda daha
zahmetli bir çözüm sunabilmektedir.

.. code-block:: python

   def myprint(*args, end='\n', sep=' '):
       for i in range(len(args)):
           if i != 0:
               print(end=sep)
           print(args[i], end='')
       print(end=end)

   myprint(10, 20, 30)
   myprint(10, 20, 30, sep='*')
   myprint(10, 20, 30, sep='*', end='/')

``print`` fonksiyonuna hiç argüman girilmemişse fonksiyon nasıl çalışacaktır? Örneğin:

.. code-block:: python

   print()

Burada fonksiyonun ``*``'lı parametresine boş bir demet aktarılacaktır. Dolayısıyla fonksiyon bir şey yazdırmayacaktır.
Fonksiyon bir şey yazdırmayacağına göre ``sep`` parametresi de kullanılmayacaktır. Çünkü ``sep`` parametresi ``print``
fonksiyonu birden fazla argümanı yazdırırsa onların arasına yerleştirilecek karakteri belirtmektedir. ``print``
fonksiyonu işini bitirince ``end`` parametresiyle belirtilen yazıyı ekrana (``stdout`` dosyasına) bastıracağına göre boş
``print`` yalnızca imlecin aşağı satırın başına geçmesine yol açacaktır.

\*'lı Parametreye Dolaşılabilir Nesne Geçirilmesi
-------------------------------------------------

Tabii biz ``*``'lı parametreler için listeler, demetler, kümeler ve sözlükler de girebiliriz. Örneğin:

.. code-block:: python

   def foo(*a):
       pass

Burada biz fonksiyonu şöyle çağırmış olalım:

.. code-block:: python

   foo(10, 20, 30)

10, 20 ve 30 değerleri bir demet haline getirilerek fonksiyonun ``a`` parametre değişkenine geçirilecektir. Şimdi
fonksiyonu şöyle çağırmış olalım:

.. code-block:: python

   foo([10, 20, 30])

Burada ``a`` parametre değişkenine tek elemanlı bir demet aktarılacaktır. Demetin tek elemanı da liste olacaktır.
Örneğin:

.. code-block:: python

   foo((10, 20, 30))

Burada ``a`` parametre değişkenine yine tek elemanlı bir demet aktarılacaktır. Demetin tek elemanı da (10, 20, 30)
demeti olacaktır.

.. code-block:: python

   def foo(*a):
       for x in a:
           print(x, end=' ')
       print()

   foo(10)                 # 10
   foo(10, 20, 30)         # 10 20 30
   foo([10, 20, 30])       # [10, 20, 30]
   foo((10, 20, 30))       # (10, 20, 30)

min ve max Fonksiyonları
------------------------

Anımsanacağı gibi Python'un standart kütüphanesindeki ``min`` ve ``max`` isimli built-in fonksiyonlar bir dolaşılabilir
nesneyi alıp onun en küçük ve en büyük elemanlarına geri dönüyordu. Örneğin:

.. code-block:: python

   a = [34, 56, 21, 76, 18]

   result = max(a)
   print(result)               # 76

.. code-block:: python

   a = [34, 56, 21, 76, 18]

   result = max(a)
   print(result)               # 76

   result = min(a)
   print(result)               # 21

Fakat ``min`` ve ``max`` fonksiyonlarına birden fazla argüman da girebiliyorduk. Bu durumda bu fonksiyonlar argümanların
en büyük ve en küçük değerlerini elde ediyordu. Örneğin:

.. code-block:: python

   result = max(89, 79, 34)
   print(result)           # 89

.. code-block:: python

   result = max(89, 79, 34)
   print(result)           # 89

   result = min(4, 67, 1, 68)
   print(result)           # 1

Görüldüğü gibi eğer biz ``min`` ve ``max`` fonksiyonlarına tek eleman girersek o argümanın dolaşılabilir bir nesne
olması gerekir. Ancak biz bu fonksiyonlara birden fazla argüman girersek bu fonksiyonlar o argümanların en küçük ve en
büyük değerlerini elde ederler. Peki ``min`` ve ``max`` fonksiyonları nasıl yazılmış olabilir? Bu fonksiyonlar birden
fazla argümanı kabul ettiğine göre ``*``'lı bir parametreye sahip olmalıdır. O zaman bu ``*``'lı parametreye aktarılan
argüman bir tane ise biz onu dolaşılabilir bir nesne kabul edip onun en küçük ya da en büyük elemanını bulmaya
çalışırız. Eğer bu ``*``'lı parametre için birden fazla argüman girilmişse bu durumda biz bu ``*``'lı parametreye
aktarılan demetin en küçük ya da en büyük elemanını bulmaya çalışırız. Dolaşılabilir bir nesnenin en küçük ya da en
büyük elemanını bulmak için ilk eleman en küçük ya da en büyük kabul edilip bir değişkende saklanır. Sonraki elemanlar
bu değişkendekiyle karşılaştırılıp değişkenin değeri güncellenir. Biz ileride dolaşılabilir nesnelerin elemanlarını
``for`` döngüsü olmadan da ilerletebileceğiz. Örneğin ``next`` isimli built-in fonksiyon bunun için kullanılmaktadır.
Ancak biz henüz dolaşılabilir nesnelerin ayrıntılarını bilmiyoruz. Bu nedenle gerçekleştirimi aşağıdaki gibi yapıyoruz.

.. code-block:: python

   def mymax(*args):
       iterable = args[0] if len(args) == 1 else args

       maxval = None
       for x in iterable:
           if maxval == None or x > maxval:
               maxval = x
       return maxval

   a = [1, 6, 3, 2, 5]

   result = mymax(a)
   print(result)               # 6

   result = mymax(4, 16, 2, 3)
   print(result)               # 16


   def mymin(*args):
       iterable = args[0] if len(args) == 1 else args

       minval = None
       for x in iterable:
           if minval == None or x < minval:
               minval = x
       return minval

   a = [1, 6, 3, 2, 5]

   result = mymin(a)
   print(result)               # 1

   result = mymin(4, 16, 2, 3)
   print(result)               # 2

\*'lı Parametrelere İsimli Argüman Geçirilememesi ve Default Değer Verilememesi
-------------------------------------------------------------------------------

Fonksiyonların ``*``'lı parametreleri için fonksiyon çağrılırken isimli argüman girilememektedir. Örneğin:

.. code-block:: python

   def foo(a, b, *c):
       pass

   foo(10, 20, c=30)                   # error!
   foo(10, 20, c=(30, 40, 5))          # error!

Fonksiyonun ``*``'lı parametreleri default değer de alamaz. Örneğin:

.. code-block:: python

   def foo(a, b, *c = (10, 20, 30)):           # error! *'lı parametrelere default değer veremeyiz!
       pass

Fonksiyonların \*\*'lı Parametreleri
------------------------------------

Fonksiyonların ``*``'lı parametrelerinin yanı sıra bir de ``**``'lı parametreleri bulunabilmektedir. Bir fonksiyonun
``**``'lı parametresi eğer bulundurulacaksa parametre listesinin sonunda bulundurulmak zorundadır. (Halbuki ``*``'lı
parametre parametre listesinin herhangi bir yerinde bulundurulabilmektedir.) Fonksiyonun tek bir ``**``'lı parametresi
olabilir. Geleneksel olarak pek çok programcı fonksiyonun ``*``'lı parametresine ``args`` ismini ``**``'lı parametresine
ise ``kwargs`` ya da ``kargs`` ismini vermektedir. (Buradaki *kw* *key word* arguments sözcüklerinden kısaltılmıştır.)

Bir fonksiyon aslında olmayan parametrelere ilişkin isimli argümanlarla çağrılırsa, yorumlayıcı bu isimli argümanları
bir sözlükte toplayarak sözlüğü fonksiyonun ``**``'lı parametresine geçirmektedir. Olmayan parametrelere ilişkin isimli
argümanların argüman isimleri sözlüğün anahtarları, onlara '=' ile verilen değerler de o anahtarlara karşı gelen
değerleri oluşturmaktadır. Buradaki anahtarlar her zaman ``str`` türündendir. Örneğin:

.. code-block:: python

   def foo(a, *args, **kwargs):
       print('a = {}, args = {}, kwargs = {}'.format(a, args, kwargs))

Biz bu fonksiyonu şöyle çağırmış olalım:

.. code-block:: python

   foo(10, 20, 30, 40, xx='ali', yy=100)

Bu durumda fonksiyona geçirilen argümanlar şöyle olacaktır:

.. code-block:: text

   a = 10, args = (20, 30, 40), kwargs = {'xx': 'ali', 'yy': 100}

Görüldüğü gibi aslında fonksiyonun ``xx`` ve ``yy`` isimli parametre değişkenleri yoktur. Yorumlayıcı önce ``{'xx':
'ali', 'yy': 100}`` biçiminde bir sözlük nesnesi oluşturur sonra bu sözlük nesnesini ``**``'lı parametreye aktarır.
Örneğin:

.. code-block:: python

   foo(10, 20, 30, 40)

Burada fonksiyon olmayan bir parametre ismiyle çağrılmamıştır. Bu durumda ``**``'lı parametreye boş sözlük
geçirilecektir. Tıpkı ``*``'lı parametrelerde olduğu gibi fonksiyonun ``**``'lı parametreleri de default değer alamaz ve
bunlara isimli olarak argüman geçirilemez.

Mademki ``*``'lı ve ``**``'lı parametreler için isimli argüman girilememektedir. Bu durumda eğer bu argümanlar isimli
kullanılırsa ve fonksiyonun da ``**``'lı bir parametresi varsa bu argümanlar *olmayan parametre değişkenleri gibi*
değerlendirilecek ve bir sözlük biçiminde ``**``'lı parametreye aktarılacaktır. Örneğin:

.. code-block:: python

   def foo(a, *args, **kwargs):
       print('a = {}, args = {}, kwargs = {}'.format(a, args, kwargs))

   foo(10, args=20, kwargs=30)

Buradan şöyle bir çıktı elde edilecektir:

.. code-block:: text

   a = 10, args = (), kwargs = {'args': 20, 'kwargs': 30}

Yani biz ``*``'lı ve ``**``'lı parametre değişkenlerini isimli kullandığımızda yorumlayıcı bunları olmayan parametreler
gibi ele almaktadır.

.. code-block:: python

   def foo(a, *args, **kwargs):
       print('a = {}, args = {}, kwargs = {}'.format(a, args, kwargs))

   foo(10, 20, 30, 40, xx='ali', yy=100)       # a = 10, args = (20, 30, 40), kwargs = {'xx': 'ali', 'yy': 100}
   foo(10, 20, 30, 40)                         # a = 10, args = (20, 30, 40), kwargs = {}
   foo(a=10)                                   # a = 10, args = (), kwargs = {}
   foo(10, args=(100, 200))                    # a = 10, args = (), kwargs = {'args': (100, 200)}
   foo(10, 20, 30, kwargs={})                  # a = 10, args = (20, 30), kwargs = {'kwargs': {}}

\*\*'lı Parametrelerin Kullanım Nedenleri
-----------------------------------------

Peki fonksiyonların ``**``'lı parametreleri neden kullanılmaktadır? Bunun üç nedeni vardır: Birincisi bir fonksiyon çok
fazla parametreye sahipse parametre sayısını azaltmak için ``**``'lı parametre kullanılabilmektedir. Örneğin bir
fonksiyon için 50 tane parametre söz konusu olsun. Bu 50 parametrenin parametre listesinde belirtilmesi okunabilirliği
bozar. Üstelik bu parametreler başka fonksiyonlarda da söz konusu ise hem programcının bunları yazması zorlaşır hem de
okunabilirlik düşer. İşte bu durumda ``**``'lı parametreler kolaylık sağlamaktadır. Şimdi ``foo`` fonksiyonunun ``a, b,
c, d, e, f, g, h, i, j, k, l, m`` parametrelerinin olduğunu düşünelim. Bu parametrelerin ilk ikisi dışındakiler default
değer alıyor olsun. Fonksiyonu aşağıdaki gibi tanımlamış olalım:

.. code-block:: python

   def foo(a, b, **kwargs):
       pass

Burada fonksiyonu çağıran onu aşağıdaki gibi çağırabilir:

.. code-block:: python

   foo(10, 20, c=100, f=200, k=300, j=400)
   foo(10, 20, m=200)

Görüldüğü gibi ``**kwargs`` parametresi bu çağrımlara izin vermektedir. Tabii bu durumda aşağıdaki gibi bir çağrım da
geçerli olacaktır:

.. code-block:: python

   foo(10, 20, r=20)

Halbuki fonksiyonda ``r`` biçiminde bir parametre yoktur. O halde bu tür fonksiyonları yazan kişiler aslında her isimli
argümanı kabul etmemektedir. Yalnızca daha önce belirlemiş oldukları isimli argümanları kabul etmektedir. Bu nedenle bu
tür fonksiyonlarda genellikle işin başında bir parametre kontrolü yapılmaktadır. Örneğin:

.. code-block:: python

   def foo(a, b, **kwargs):                # c, d, e, f, g, h, i, j, k, l, m
       legal_args = ['c', 'd', 'e', 'f', 'g', 'h', 'i', 'j', 'k', 'l', 'm']

       for key in kwargs:
           if key not in legal_args:
               print(f'invalid argument: {key}={kwargs[key]}')
               return
       print('Ok')

   foo(10, 20, c=10, f=20, i=30, k=40)         # Ok
   foo(10, 20, c=10, r=30)                     # invalid argument: r=30

Burada programcı işin başında isimli argümanlar için geçerlilik kontrolü yapmıştır. Yani fonksiyonun ``**``'lı
parametreye sahip olması onun istenildiği gibi olmayan bir isimli argümanla çağrılabileceği anlamına gelmemektedir.

Tabii aslında isimli argümanlar için default değerler de söz konusu olabilmektedir. Örneğin ``c=100, d=200, e=300,
f=400, g=500, h=600, i=700, j=800, k=900, l=1000, m=1100`` default değerleri söz konusu olsun. Yani fonksiyonu çağıran
bu değerleri girmezse buradaki değerler kullanılacak olsun. Bu mekanizmayı basit bir biçimde şöyle sağlayabiliriz:

.. code-block:: python

   def foo(a, b, **kwargs):
       legal_args = ['c', 'd', 'e', 'f', 'g', 'h', 'i', 'j', 'k', 'l', 'm']

       for key in kwargs:
           if key not in legal_args:
               print(f'invalid argument: {key}={kwargs[key]}')
               return

       c = kwargs.get('c', 100)
       d = kwargs.get('d', 200)
       e = kwargs.get('e', 300)
       f = kwargs.get('f', 400)
       g = kwargs.get('g', 500)
       h = kwargs.get('h', 600)
       i = kwargs.get('i', 700)
       j = kwargs.get('j', 800)
       k = kwargs.get('k', 900)
       l = kwargs.get('l', 1000)
       m = kwargs.get('m', 1100)

       print(f'c = {c}, d = {d}, e = {e}, f = {f}, g = {g}, h = {h}, i = {i}, j = {j}, k = {k}, l = {l}, m = {m}')

   foo(10, 20, c=10, f=20, i=30, k=40)
   # c = 10, d = 200, e = 300, f = 20, g = 500, h = 600, i = 30, j = 800, k = 40, l = 1000, m = 1100

   foo(10, 20)
   # c = 100, d = 200, e = 300, f = 400, g = 500, h = 600, i = 700, j = 800, k = 900, l = 1000, m = 1100

Parametre sayısı çok fazlaysa yukarıdaki yöntem biraz zahmetli olmaya başlayabilir. Bu durumda isimli argümanlar default
değerleriyle bir sözlükte toplanabilir. Sonra bu sözlükteki değerler bir döngüyle girilen isimli argümanlar için
güncellenebilir:

.. code-block:: python

   def foo(a, b, **kwargs):
       legal_args = {'c': 100, 'd': 200, 'e': 300, 'f': 400, 'g': 500, 'h': 600, 'i': 700,
                     'j': 800, 'k': 900, 'l': 1000, 'm': 1100}

       for key in kwargs:
           if key not in legal_args:
               print(f'invalid argument: {key}={kwargs[key]}')
               return

       for key, value in kwargs.items():
           legal_args[key] = value

       for key, value in legal_args.items():
           print(f'parameter: {key}, value: {value}')

   foo(10, 20, c=10, f=20, i=30, k=40)
   print()
   foo(10, 20)

Tabii yukarıdaki örnekte ilk döngü ile ikinci döngü de duruma göre aşağıdaki gibi birleştirilebilir:

.. code-block:: python

   def foo(a, b, **kwargs):
       legal_args = {'c': 100, 'd': 200, 'e': 300, 'f': 400, 'g': 500, 'h': 600, 'i': 700,
                     'j': 800, 'k': 900, 'l': 1000, 'm': 1100}

       for key, value in kwargs.items():
           if key not in legal_args:
               print(f'invalid argument: {key}={kwargs[key]}')
               return
           else:
               legal_args[key] = value

       for key, value in legal_args.items():
           print(f'parameter: {key}, value: {value}')

   foo(10, 20, c=10, f=20, i=30, k=40)
   print()
   foo(10, 20)

.. code-block:: python

   def foo(a, b, **kwargs):
       legal_args = {'c': 100, 'd': 200, 'e': 300, 'f': 400, 'g': 500, 'h': 600, 'i': 700,
                     'j': 800, 'k': 900, 'l': 1000, 'm': 1100}

       for key, value in kwargs.items():
           if key not in legal_args:
              print(f'invalid argument: {key}={kwargs[key]}')
              return
           else:
               legal_args[key] = value

       for key, value in legal_args.items():
           print(f'parameter: {key}, value: {value}')

   foo(10, 20, c=10, f=20, i=30, k=40)
   print()
   foo(10, 20)

``**``'lı parametrelerin diğer bir kullanım nedeni de parametrelerin dinamik bir biçimde oluşturulmasını sağlamaktır.
Örneğin bir fonksiyona biz belli şehirlere ve ilçelere ilişkin değerler geçmek isteyelim:

.. code-block:: python

   foo(eskisehir=150, ankara=200, izmir=900)

Burada aslında bu fonksiyona geçilecek değerler önceden belli değildir. Ancak ``**``'lı parametre sayesinde geçilen bu
değerler elde edilip fonksiyon içerisinde kullanılabilir. Örneğin:

.. code-block:: python

   def foo(**kwargs):
       for key in kwargs:
           val = kwargs[key]
       ....

Tabii bu biçimdeki fonksiyonlara biz bu tür argümanları bir yazı ya da sözlük olarak da geçirebiliriz. Örneğin:

.. code-block:: python

   foo({'eskisehir': 150, 'ankara': 200, 'izmir': 900})

Zaten ``**``'lı parametre için yorumlayıcı buradaki işlemin aynısını yapmaktadır. Örneğin ``dict`` fonksiyonunun da
``**``'lı bir parametresi vardır. Bu sayede biz sanki isimli argüman giriyormuş gibi sözlük nesnelerini yaratabiliriz.
Örneğin:

.. code-block:: python

   d = dict(eskiseşir=26, istanbul=34, izmir=35)
   print(d)            # {'eskiseşir': 26, 'istanbul': 34, 'izmir': 35}

\*\*'lı Parametre İçin Argüman İsimleri
---------------------------------------

``**``'lı parametre için girilen isimli argümanlardaki isimlerin değişken isimlendirme kurallarına uygun biçimde
belirtilmiş olması gerekmektedir. Örneğin:

.. code-block:: python

   def foo(**kwargs):
       pass

Biz aşağıdaki gibi çağrıları yapamayız:

.. code-block:: python

   foo(100='ali', 200='veli')      # geçersiz! 100 ve 200 değişken ismi belirtmez
   foo('ali': 100, 'veli': 200)    # geçersiz string'ler değişken ismi olarak kullanılmazlar

\*\*'lı Parametre Gördüğümüzde Ne Düşünmeliyiz?
-----------------------------------------------

Peki biz bir fonksiyonda ``**``'lı parametre gördüğümüzde ne düşünmeliyiz? İşte böyle bir fonksiyon karşısında bizim şu
çıkarımı yapmamız gerekir: *Bu fonksiyon pek çok parametreye sahip olabilir. Bu parametreleri fonksiyonu yazan tek tek
belirtmek istememiş. Ben geçerli parametreleri fonksiyonu çağırırken isim=değer biçiminde isimli argüman olarak
geçebilirim. Benim geçebileceğim isimli argümanların neler olduğunu anlamak için dokümantasyona bakmalıyım*.

``**``'lı parametreye örnek olarak ``matplotlib`` kütüphanesindeki ``plot``, ``title`` ve ``text`` gibi fonksiyonlar
verilebilir. ``plot`` fonksiyonu aynı uzunlukta ``x`` ve ``y`` dolaşılabilir nesnelerini alıp onların karşılıklı
elemanlarının belirttiği noktaları çizgiyle birleştirmektedir. Ancak ``plot`` grafiğinin çok sayıda özelliği vardır. Bu
özelliklerin tek tek parametrelerle ifade edilmesi çok zordur. Bu nedenle ``plot`` fonksiyonu ``**``'lı bir parametreyle
geri kalan tüm parametreleri temsil etmektedir. Benzer biçimde grafiğe başlık atmakta kullanılan ``title`` fonksiyonunda
ve yazı yazmakta kullanılan ``text`` fonksiyonunda da aynı durum geçerlidir.

``plot`` fonksiyonunun parametrik yapısı şöyledir:

.. code-block:: python

   matplotlib.pyplot.plot(*args, scalex=True, scaley=True, data=None, **kwargs)

Fonksiyonları yazanlar genellikle önemli parametreleri parametre listesinde belirtip diğerlerini ``**kwargs`` ile temsil
etmektedir. Dokümanlara bakıldığında ``kwargs`` için onlarca parametrenin girilebileceği görülmektedir.

.. code-block:: python

   import math
   import matplotlib.pyplot as plt

   xpoints = []
   ypoints = []

   x = -6.
   while x <= 6:
       xpoints.append(x)
       ypoints.append(math.sin(x))
       x += 0.01

   print(xpoints)

   plt.title('Sinüs Grafiği', fontsize=18, color='blue', pad=20, fontweight='bold')
   plt.plot(xpoints, ypoints, color='red', linewidth=6, linestyle='--', alpha=0.5)
   plt.text(2, -0.50, 'Test', fontsize=16, color='green', fontweight='bold')

   plt.show()

\*\*'lı Parametre ve Forwarding
-------------------------------

``**``'lı parametre kullanımının üçüncü nedeni *forwarding (iletme)* yapmak içindir. İzleyen paragraflarda buna ilişkin
örnekler verilecektir.

Fonksiyon Çağrılarında \*'lı ve \*\*'lı Argümanlar
==================================================

\*'lı Parametreden Sonraki Parametreler ve Default Değerler
-----------------------------------------------------------

Fonksiyonun ``*``'lı parametresinden sonraki parametreler eğer default değer almamışsa zaten isimli argüman biçiminde
kullanılabileceğine göre şöyle bir ince kural dile eklenmiştir: Bir parametre değişkeni default değer almışsa ``*``'lı
parametreye kadar onun sağındakilerin hepsinin default değer alması gerekir. ``*``'lı parametreden sonraki parametreler
karışık sırada default değer alan ve almayan biçiminde bulunabilir. Örneğin:

.. code-block:: python

   def foo(a, b = 10, c = 20, d):                      # error!
       pass

   def foo(a, b = 10, c = 20, *args, d):               # geçerli
       pass

   def foo(a, b = 10, c = 20, *args, d, e = 30, f):    # geçerli
       pass

\*'lı Argümanlar
----------------

Fonksiyonları çağırırken argümanların önüne ``'*'`` atomu getirilebilir. Bu tür argümanlara *\*'lı argümanlar*
diyeceğiz. ``*``'lı argümanlar argüman listesinde birden fazla kez bulundurulabilir ve bunlar argüman listesinde
herhangi bir yerde bulunabilirler. Örneğin:

.. code-block:: python

   foo(a, b, *c, d, *e, f)

``*``'lı argümanların *dolaşılabilir (iterable)* nesne belirtmesi gerekir. Yani ``*``'ın yanındaki nesne bir liste
olabilir, demet olabilir, sözlük olabilir, ``range`` nesnesi olabilir ya da başka dolaşılabilir nesneler olabilir. Ancak
örneğin ``int`` ve ``float`` olamaz. Çünkü ``int`` ve ``float`` dolaşılabilir değildir.

Bir argümanın önüne ``*`` getirildiği zaman derleyici bu dolaşılabilir nesneyi dolaşır ve dolaşımdan elde ettiği
değerleri sanki programcı argüman olarak girmiş gibi fonksiyona yollar. Yani örneğin:

.. code-block:: python

   x = [10, 20, 30]
   foo(*x)

çağrısı tamamen aşağıdakiyle eşdeğerdir:

.. code-block:: python

   foo(10, 20, 30)

Örneğin:

.. code-block:: python

   foo(*'ali')

çağrısı da aşağıdakiyle eşdeğerdir:

.. code-block:: python

   foo('a', 'l', 'i')

Tabii buradan da görüldüğü gibi ``*``'ın yanındaki dolaşılabilir nesnenin eleman sayısının fonksiyon ile uyumlu olması
gerekmektedir. Örneğin:

.. code-block:: python

   def foo(a, b, c):
       pass

   foo(*'ali')         # geçerli
   foo(*'ankara')      # error! fonksiyondaki parametreler yetersiz!

Ancak örneğin:

.. code-block:: python

   def foo(a, b, *args):
       pass

   x = [10, 20, 30, 40, 50]
   foo(100, *x)

Bu çağrı geçerlidir. Çünkü eşdeğeri şöyledir:

.. code-block:: python

   foo(100, 10, 20, 30, 40, 50)

Burada 100 değeri ``a`` parametresine, 10 değeri ``b`` parametresine ve diğerleri de ``args`` parametresine demet olarak
aktarılacaktır. Örneğin:

.. code-block:: python

   def foo(*args):
       pass

Aşağıdaki çağrı da geçerlidir:

.. code-block:: python

   foo(*'ankara')

Örneğin:

.. code-block:: python

   print(*'ali', 100, 200, *range(3))

Bu çağrının eşdeğeri şöyledir:

.. code-block:: python

   print('a', 'l', 'i', 100, 200, 0, 1, 2)

.. code-block:: python

   def foo(a, b, c, d, e):
       print(f'a = {a}, b = {b}, c = {c}, d = {d}, e = {e}')

   t = 10, 20, 30

   foo(1, 2, *t)                       #  a = 1, b = 2, c = 10, d = 20, e = 30

   a = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
   b = {100, 200, 300}
   print(*a, 10, *b)                   # 1 2 3 4 5 6 7 8 9 10 10 200 100 300

   print(*range(10, 20), sep=', ')     # 10, 11, 12, 13, 14, 15, 16, 17, 18, 19

   def bar(a, b, *c):
       print(f'a = {a}, b = {b}, c = {c}')

   x = [10, 20, 30, 40, 50, 60]

   bar(1, *x)                          # a = 1, b = 10, c = (20, 30, 40, 50, 60)

\*'lı Argümanlarla Liste Elemanlarını Yazdırma
----------------------------------------------

Örneğin bir liste içerisindeki değerleri aralarına ``', '`` koyarak yazdırmak isteyelim. Tabii böyle bir yazımın sonunda
``','`` karakteri olmamalıdır. Muhtemel çözüm şöyle olabilir:

.. code-block:: python

   a = [10, 20, 30, 40, 50]

   for i in range(len(a)):
       if i != 0:
           print(end=', ')
       print(a[i], end='')
   print()

Aslında ``*``'lı argüman sayesinde bu işlem tek bir ``print`` ile yapılabilmektedir:

.. code-block:: python

   print(*a, sep=', ')

\*'lı Argümanlarla İletme (Forwarding)
--------------------------------------

``*``'lı argüman sarma fonksiyon yazarken *iletme (forwarding)* amaçlı da kullanılabilmektedir. Örneğin biz ``myprint``
isimli fonksiyon yazmak isteyelim. Ancak fonksiyonumuz aldığı parametreleri birtakım şeyler yaptıktan sonra ``print``
fonksiyonuna hiç değiştirmeden yollayacak olsun (forward etsin). Bu işlem ancak argümanda ``*`` kullanılarak
yapılabilir.

.. code-block:: python

   def myprint(*args):
       # ....
       print(*args)

Burada biz ``myprint`` fonksiyonunu hangi argümanlarla çağırmışsak bu fonksiyon da ``print`` fonksiyonunu aynı
argümanlarla çağırmış gibi olacaktır.

.. code-block:: python

   myprint(10, 20, 30, 40, 50)

Örneğin:

.. code-block:: python

   def foo(a, b, *args):
       print(a, b, args)

   def bar(a, b, *args):
       print('araya giriyoruz')
       foo(*args)

   bar(10, 20, 30, 40, 50, 60)

.. code-block:: python

   def myprint(*args):
       print('araya giriyoruz')
       print(*args)

   myprint(10, 20, 30)

İletimdeki Kusur
----------------

Yukarıdaki gibi iletimde bir kusur vardır. Bu biçimdeki isimli argümanlar iletilemeyecektir. ``myprint`` fonksiyonuna
yeniden bakınız:

.. code-block:: python

   def myprint(*args):
       # ....
       print(*args)

Ya biz ``myprint`` fonksiyonunu ``sep`` ve ``end`` parametrelerini kullanarak çağırmak istersek ne olur?

.. code-block:: python

   myprint(10, 20, 30, 40, 50, sep=', ', end='*')

Bu durumda ``myprint`` fonksiyonunda ``sep`` ve ``end`` parametreleri olmadığı için error oluşacaktır. Aşağıdaki gibi
çözüm bu örnekte çalışabilse de genel bir çözüm oluşturmaz:

.. code-block:: python

   def myprint(*args, sep=' ', end='\n'):
       print(*args, sep=sep, end=end)

   myprint(10, 20, 30, 40, 50, sep=', ')

Genel çözüm için izleyen bölümde ele alacağımız ``**``'lı argümanlar kullanılmaktadır.

Sözlüklerin ve Kümelerin \*'lı Argüman Olarak Kullanılması
----------------------------------------------------------

Sözlükler de dolaşılabilir nesneler belirttiğine göre ``*``'lı argüman olarak kullanılabilirler. Örneğin:

.. code-block:: python

   d = {10: 'ali', 20: 'veli', 30: 'selami', 40: 'ayşe', 50: 'fatma'}

   print(*d)                   # 10 20 30 40 50

.. code-block:: python

   d = {10: 'ali', 20: 'veli', 30: 'selami', 40: 'ayşe', 50: 'fatma'}

   print(*d)                   # 10 20 30 40 50
   print(*d.values())          # ali veli selami ayşe fatma

Kümeler de dolaşılabilir nesneler belirttiği için ``*``'lı argüman olarak kullanılabilir. Ancak kümelerin dolaşımındaki
sıranın belirli olmadığını anımsayınız. Bu nedenle kümeler ``*``'lı argüman kullanımına genellikle uygun değildir.
Örneğin:

.. code-block:: python

   s = {'ali', 20, 'veli', 40, 5}

   print(*s)

Burada değerlerin hangi sırada yazdırılacağının bir garantisi yoktur.

\*\*'lı Argümanlar
------------------

Fonksiyonların ``**``'lı argümanları da olabilmektedir. Bu argümanlar da argüman listesinin herhangi bir yerinde ve
birden fazla kez bulundurulabilmektedir. ``**``'lı argümanlar bir sözlük nesnesi olmak zorundadır. Yani ``**`` atomunun
yanında bir sözlük nesnesi olmalıdır. Bu argümanlara ilişkin sözlük nesnelerinin anahtarlarının ``str`` türünden olması
gerekir. Ancak değerleri herhangi bir türden olabilir.

Yorumlayıcı argümanda ``**`` gördüğünde argümana ilişkin sözlük nesnesini dolaşır. Anahtarları argümanların isimleri,
değerleri de o isimli argümanlara ``'='`` ile verilmiş değerler kabul ederek fonksiyonu çağırır. Örneğin:

.. code-block:: python

   def foo(a, b, c):
       pass

   d = {'a': 10, 'b': 'ankara', 'c': 12.3}

Burada çağrı şöyle yapılmış olsun:

.. code-block:: python

   foo(**d)

Bu çağrının tamamen eşdeğeri şudur:

.. code-block:: python

   foo(a=10, b='ankara', c=12.3)

Aşağıdaki çağrıya dikkat ediniz:

.. code-block:: python

   d = {'a': 10, 'b': 20}

   foo(**d, 100)       # error!

Bu çağrı geçersizdir. Çünkü bunun eşdeğeri şöyledir:

.. code-block:: python

   foo(a=10, b=20, 100)

İsimli argümanlardan sonra isimsiz argümanlar gelemez. Örneğin:

.. code-block:: python

   def foo(a, b, c):
       pass

   foo(100, **{'b': 10, 'c': 20})

Bu çağrı geçerlidir. Çünkü eşdeğeri şöyledir:

.. code-block:: python

   foo(100, b=10, c=20)

``**``'lı argümanlar açıldıktan sonra (yani yerine yerleştirildikten sonra) yine toplamda tüm parametre değişkenlerine
bir kez ve yalnızca bir kez değer atanmış olmalıdır. Örneğin:

.. code-block:: python

   def foo(a, b, c, d, e, f):
       print(f'a = {a}, b = {b}, c = {c}, d = {d}, e = {e}, f = {f}')

   d = {'d': 100, 'c': 200, 'f': 300}

   foo(10, 20, **d, e=400)

Buradaki ``foo`` çağrısı geçerlidir. Bu çağrının eşdeğeri şöyledir:

.. code-block:: python

   foo(10, 20, d=100, c=200, f=300, e=400)

Burada tüm kurallar sağlanmıştır. Toplamda parametre değişkenlerine yalnızca bir kez değer verilmiştir. Ayrıca isimli
argümanların sağında da isimli argümanlar bulunmaktadır. Örneğin:

.. code-block:: python

   d = {'d': 100, 'f': 200}
   k = {'c': 300, 'e': 400}

   foo(10, 20, **d, **k)

``**``'lı argümanlar argüman listesinde birden fazla kez kullanılabilir. Buradaki ``foo`` çağrısının eşdeğeri şöyledir:

.. code-block:: python

   foo(10, 20, d=100, f=200, c=300, e=400)

Burada yine tüm parametre değişkenleri bir kez ve yalnızca bir kez değer almış durumdadır.

.. code-block:: python

   def foo(a, b, c, d, e, f):
       print(f'a = {a}, b = {b}, c = {c}, d = {d}, e = {e}, f = {f}')

   d = {'c': 100, 'd': 200, 'e': 300}

   foo(10, 20, **d, f=400)     # foo(10, 20, c=100, d=200, e=300, f=400)

\*\*'lı Argümanlarla İletme
---------------------------

``**``'lı argümanlar sarma fonksiyonlarda *iletme (forwarding)* amacıyla da kullanılabilmektedir. Örneğin:

.. code-block:: python

   def myprint(*args, **kwargs):
       print(*args, **kwargs)      # perfect forwarding

   myprint(10, 20, 30, sep=', ', end='*')

Burada ``myprint`` fonksiyonuna geçirilen tüm argümanlar ``print`` fonksiyonuna mükemmel biçimde iletilmektedir. Çünkü
yorumlayıcı örnek çağrıdaki ``sep`` ve ``end`` isimli argümanları ``myprint`` fonksiyonunun ``kwargs`` parametresine
sözlük nesnesi olarak geçirecektir. ``myprint`` fonksiyonu da bunu ``print`` fonksiyonuna aynı biçimde iletmiştir.

Aşağıdaki örnekte ``matplotlib`` kütüphanesindeki ``plot`` fonksiyonu ``myplot`` isimli bir fonksiyon tarafından
sarmalanmış ve parametreler ``plot`` fonksiyonuna iletilmiştir.

İsimli argümanların sağında pozisyonel argümanlar bulunabilseydi biz mükemmel bir iletim yapamazdık.

.. code-block:: python

   import math
   import matplotlib.pyplot as plt

   def myplot(*args, **kwargs):
       plt.plot(*args, **kwargs)

   xs = []
   ys = []

   x = -6.
   while x <= 6:
       xs.append(x)
       ys.append(math.sin(x))
       x += 0.01

   myplot(xs, ys, color='red', linewidth=4, linestyle='--')
   plt.show()

   plt.title('Sinüs Grafiği', fontsize=18, color='blue', pad=20, fontweight='bold')
   myplot(xpoints, ypoints, color='red', linewidth=6, linestyle='--', alpha=0.5)
   plt.text(2, -0.50, 'Test', fontsize=16, color='green', fontweight='bold')
   plt.show()

Fonksiyon Çağrısında Argümanların Girilişine İlişkin Kurallar
-------------------------------------------------------------

Fonksiyon çağırırken argümanların girilişi konusunda bazı ayrıntılar vardır. Bu ayrıntılarla birlikte nihai kuralı
aşağıda maddeler haline veriyoruz:

1) İsimli argümanlar (keyword arguments) her zaman isimsiz (pozisyonel) argümanların sağında bulunmak zorundadır. İsimli
   bir argümanın sağında isimsiz bir argüman bulunamaz. ``**``'lı argümanlar isimli argüman olarak kabul edilmektedir.

2) Ancak isimli argümanın sağında bir ya da birden fazla karışık sırada ``*``'lı ve ``**``'lı argüman bulunabilir.
   Örneğin:

   .. code-block:: python

      a = [10, 20, 30]
      print(sep=', ', *a)     # geçerli

3) Her zaman ``*``'lı argümanlar ``**``'lı argümanların solunda bulunmak zorundadır. Örneğin:

   .. code-block:: python

      a = [10, 20, 30]
      b = {'end': '*'}

      print(sep=', ', *a, **b)        # geçerli

4) Argüman parametre eşleşmesinde önce yalnızca isimsiz argümanlar (pozisyonel argümanlar) ve ``*``'lı argümanlar
   dikkate alınır. İsimli ve ``**``'lı argümanlar nerede bulunuyor olursa olsun bu aşamada dikkate alınmazlar. İsimsiz
   argümanlar ve ``*``'lı argümanlar ilk n tane parametre değişkeni ile sırasıyla eşleştirilir. Sonra isimli argümanlar
   eşleştirilir. Eğer toplamda bir parametre için birden fazla değer eşleştirilmişse ya da bir parametre için hiçbir
   değer eşleştirilmemişse bu durum error oluşturmaktadır. Örneğin aşağıdaki gibi bir fonksiyon olsun:

   .. code-block:: python

      def foo(a, b, c, d, e, f):
          print(f'a = {a}, b = {b}, c = {c}, d = {d}, e = {e}, f = {f}')

   Aşağıdaki gibi bir çağrı geçerlidir:

   .. code-block:: python

      t = (10, 20)
      foo(1, 2, f=10, *t, e=30)

   Burada önce isimsiz (pozisyonel) ve ``*``'lı argümanlar eşleştirilir. 1 --> ``a`` ile, 2 --> ``b`` ile, 10 --> ``c``
   ile ve 20 --> ``d`` ile eşleştirilecektir. Sonra isimli argümanlar da eşleştirilir. Burada toplamda her parametreye
   yalnızca bir kez ve en fazla bir kez eşleştirme yapılmıştır. Örneğin:

   .. code-block:: python

      foo(1, 2, f=10, *t, *t)

   Burada ``f``'ye iki kez eşleştirme yapıldığı için çağrı geçersizdir. Örneğin:

   .. code-block:: python

      d = {'d': 3000, 'e': 400}
      foo(1, 2, f=100, **d, c=200)

   Bu çağrı da yukarıda belirtilen kurallara tamamen uygundur. Bu nedenle geçerlidir. Örneğin:

   .. code-block:: python

      t = (10, 20)

      foo(1, 2, f=100, *t)

   Burada argüman parametre eşleştirmesinde önce isimli ve ``*``'lı argümanlar dikkate alınacaktır. Bu durumda 1 -->
   ``a`` ile, 2 --> ``b`` ile, 10 --> ``c`` ile, 20 --> ``d`` ile ve ``f`` --> 100 ile eşleştirilecektir. Ancak ``e``
   parametre değişkeni değer almadığı için bu çağrı error ile sonuçlanacaktır. Örneğin:

   .. code-block:: python

      t = (10, 20)
      d = {'f': 100, 'e': 200}

      foo(1, 2, *t, **d)

   Burada da yukarıda belirttiğimiz tüm kurallara uyulmuştur. Argüman parametre eşleştirmeleri de uygundur. O halde
   çağrı geçerlidir. Örneğin:

   .. code-block:: python

      t = (10, 20)
      d = {'f': 100, 'e': 200}

      foo(1, 2, **d, *t)

   Burada ``**``'lı argümanın ``*``'lı argümanın sağında olması gerekirdi. Bu nedenle bu durum error oluşturacaktır.

Liste, Demet ve Kümelerde \*'lı Elemanlar
-----------------------------------------

Bir listenin, demetin ya da kümenin elemanları da ``*``'lı bir dolaşılabilir nesne olabilir. Bu durumda bu dolaşılabilir
nesne dolaşılır. Sanki onların değerleri liste ya da demete eleman yapılmış gibi olur. Örneğin:

.. code-block:: python

   a = 1, 2, 3, 4, 5
   b = [10, 20, *a, 30, 40]

Burada ``a`` nesnesi dolaşılacak elde edilen elemanlar ``b`` listesinin elemanları yapılacaktır. Dolayısıyla yukarıdaki
işlem aşağıdakiyle tamamen eşdeğerdir:

.. code-block:: python

   b = [10, 20, 1, 2, 3, 4, 5, 30, 40]

Tabii listeleri demetleri ve kümeleri oluştururken istediğimiz kadar çok ``*``'lı eleman kullanabiliriz. Örneğin:

.. code-block:: python

   a = [10, *'ali', 20, *'veli']

Bu işlem aşağıdakiyle eşdeğerdir:

.. code-block:: python

   [10, 'a', 'l', 'i', 20, 'v', 'e', 'l', 'i']

.. code-block:: python

   a = [10, 20, *range(5), 30, 40]
   print(a)                            # [10, 20, 0, 1, 2, 3, 4, 30, 40]

   t = 10, 20, *'ali', 30, 40
   print(t)                            # (10, 20, 'a', 'l', 'i', 30, 40)

Sözlüklerde \*\*'lı Elemanlar
-----------------------------

Benzer biçimde bir sözlük oluşturulurken sözlüğün elemanları da ``**``'lı nesnelerden oluşturulabilir. Bu durumda
``**``'ın sağındaki sözlüğün elemanları o sözlüğün elemanlarına eklenmiş olur. Örneğin:

.. code-block:: python

   d = {'süleyman': 100, 'sacit': 200}
   k = {'ali': 10, 'veli': 20, 'selami': 30, **d, 'ayşe': 40, 'fatma': 50}

Burada ``k`` sözlüğünü oluşturmanın eşdeğeri şöyledir:

.. code-block:: python

   k = {'ali': 10, 'veli': 20, 'selami': 30, 'süleyman': 100, 'sacit': 200, 'ayşe': 40, 'fatma': 50}

Tabii burada artık ``**``'ın sağındaki sözlüğün anahtarlarının birer string olması gerekmez. Biz bu biçimde sözlük
oluştururken istediğimiz kadar çok ``**``'lı eleman kullanabiliriz.

.. code-block:: python

   d = {'süleyman': 100, 'sacit': 200}
   k = {'ali': 10, 'veli': 20, 'selami': 30, **d, 'ayşe': 40, 'fatma': 50}

   print(k)      # {'ali': 10, 'veli': 20, 'selami': 30, 'süleyman': 100, 'sacit': 200, 'ayşe': 40, 'fatma': 50}

add Fonksiyonu Örneği
---------------------

Aşağıdaki örnekte ``add`` isimli fonksiyon ``*``'lı parametresiyle aldığı değerlerin toplamına geri dönmektedir. Ancak
bu değerler eğer bir demet ya da liste ise onlar da bu toplama katılmışlardır.

.. code-block:: python

   def add(*args):
       total = 0
       for x in args:
           if isinstance(x, list|tuple):
               total += sum(x)
           else:
               total += x
       return total

   result = add(1, 2, [3, 4, 5], 6, [7, 8], 9, 10)     # 55
   print(result)

Yukarıdaki örnekte koşul operatörünü de kullanabilirdik.

.. code-block:: python

   def add(*args):
       total = 0
       for x in args:
           total += sum(x) if isinstance(x, list|tuple) else x
       return total

   result = add(1, 2, [3, 4, 5], 6, [7, 8], 9, 10)     # 55
   print(result)

Özyineleme
----------

Yukarıdaki örnekte biz ``add`` fonksiyonunu aşağıdaki gibi çağıramayız:

.. code-block:: python

   result = add(1, (2, (3, 4)), (4, 5))
   print(result)

Bu tür durumlarda *özyineleme (recursion)* uygulamak gerekir. Özyineleme *bir olgunun kendisine benzer bir olguyu
barındırması* anlamına gelmektedir. Özyineleme programlamada tipik olarak kendi kendini çağıran fonksiyonlar yoluyla
sağlanır. Biz burada özyineleme üzerinde durmayacağız. Biz kursumuzda özyineleme konusuna girmeyeceğiz. Ancak yukarıdaki
fonksiyonu çok basit bir biçimde aşağıdaki gibi özyinelemeli hale getirebiliriz.

.. code-block:: python

   def add(*args):
       total = 0
       for x in args:
           if isinstance(x, list|tuple):
               total += add(*x)
           else:
               total += x
       return total

   result = add(1, 2, [3, [4,  [5]]], 6, [7, [8]], 9, 10)     # 55
   print(result)

sum Fonksiyonu ve \*'lı Argümanlar
----------------------------------

Built-in ``sum`` fonksiyonunun dolaşılabilir bir nesnenin elemanlarının toplamına geri döndüğünü anımsayınız. Aşağıdaki
gibi bir çağrı geçerlidir:

.. code-block:: python

   result = sum([*(1, 2, 3, 4, 5), *(7, *(8, 9)), *[9, 2, *(3, 5, 6)]])
   print(result)

Buradaki ``sum`` çağrısının eşdeğeri şöyledir:

.. code-block:: python

   result = sum([1, 2, 3, 4, 5, 7, 8, 9, 9, 2, 3, 5, 6])
   print(result)

Modüller ve import İşlemi
=========================

Büyük Projelerin Birden Fazla Kaynak Dosyada Organize Edilmesi
--------------------------------------------------------------

Büyük bir projenin tek bir kaynak dosya biçiminde organize edilmesi iyi bir teknik değildir. Bunun tipik nedenlerini
şöyle açıklayabiliriz:

- Program tek bir kaynak dosyada yazılırsa dosya çok büyük olabilir. Bu da dosyanın edit edilmesini zorlaştırır.
- Programda bir değişiklik yapıldığında yeniden yorumlama işlemi gerekir.
- Programın bir proje ekibi tarafından geliştirileceği durumda tek kaynak dosya bunun için uygun değildir. Kişilerin
  farklı kaynak dosyalar üzerinde aynı zaman diliminde paralel biçimde çalışabiliyor olması gerekir.

İşte Python'da daha önce yazılmış olan ve başka dosyalarda bulunan fonksiyonların ve sınıfların kullanılabilmesi için o
dosyaların import edilmesi gerekmektedir. Bu bölümde Python'da import işlemlerini ele alacağız.

Modül Kavramı ve import Deyimi
------------------------------

Python'da ``.py`` uzantılı kaynak dosyalara *modül (module)* de denilmektedir. Örneğin biz içerisinde birtakım faydalı
fonksiyonlar olan ``utility.py`` isminde bir dosya oluşturmuş olalım. Bu dosyaya aynı zamanda modül de denilmektedir.
Eğer biz Python programcısı olarak bir modül içerisindeki fonksiyonları ve global değişkenleri kendi programımızdan
kullanmak istersek önce o modülü ``import`` etmemiz gerekir. import işlemi *bir modülün (yani Python kaynak dosyasının)*
kullanıma hazır getirilmesi işlemidir. import işlemi ``import`` deyimi ile yapılmaktadır. ``import`` deyiminin genel
biçimi şöyledir:

.. code-block:: text

   import <dosya_ismi> [as <isim>] [, <dosya ismi> [as <isim>], ...]

Burada dosya ismi uzantı içermemelidir. Örneğin biz ``utility.py`` dosyasının içerisindekileri kullanmak isteyelim.
import işlemini şöyle yapabiliriz:

.. code-block:: python

   import utility

import işlemi yapılırken ``as`` anahtar sözcüğü ile modüle bir takma isim de verilebilir. Örneğin:

.. code-block:: python

   import utility as util

Artık burada modül içerisindeki öğeleri kullanırken modülün ismini değil ``as`` ile belirttiğimiz ismi kullanırız.
``as`` cümleciği ile modül ismini başka bir isim biçiminde kullanmanın ana gerekçesi kısa bir yazım oluşturmaktadır.
Örneğin:

.. code-block:: python

   import numpy as np

Burada her defasında ``numpy`` demek yerine ``np`` demek yazımı kısaltacaktır.

Aslında Python'un standart kütüphanesindeki öğeler de ``.py`` dosyalarının içerisindedir. Onları kullanmak için bizim o
modülleri import etmemiz gerekir. Örneğin:

.. code-block:: python

   import math
   import statistics

Birden fazla modülün import edilmesi tek bir ``import`` deyimi ile de modül isimlerinin arasına ``','`` atomu
getirilerek de yapılabilir. Örneğin:

.. code-block:: python

   import math, statistics

Tabii birden fazla modülü tek bir ``import`` deyimi ile import ederken modüle ``as`` cümleciği ile takma isimler de
verebiliriz. Örneğin:

.. code-block:: python

   import math, statistics as st

Modül İçerisindeki Değişkenlerin Niteliklendirilmesi
----------------------------------------------------

Bir modül import edildikten sonra o modülün içerisindeki değişkenler modül ismiyle ya da ``as`` ile belirttiğimiz isimle
``.`` operatörü ile niteliklendirilerek kullanılabilmektedir. Örneğin:

.. code-block:: python

   import math

   result = math.sqrt(10)

Yukarıda da belirttiğimiz gibi ``import`` deyimindeki ``as`` anahtar sözcüğü niteliklendirmede belirtilecek modül ismini
değiştirmek amacıyla kullanılmaktadır. Örneğin:

.. code-block:: python

   import math as mt

   result = mt.sqrt(10)

Yukarıda da belirttiğimiz gibi ``as`` ile takma isim verme genellikle uzun isimleri kısaltmak için ``as``
kullanılmaktadır. Örneğin:

.. code-block:: python

   import numpy as np

   result = np.sqrt(10)

Tabii ``as`` ile isim değiştirildiğinde modül ismi artık kullanılamaz. Örneğin:

.. code-block:: python

   import math as mt

   result = mt.sqrt(10)            # geçerli
   result = math.sqrt(10)          # error! math ismi yerine mt isminin kullanılması gerekir.

Daha önceden belirttiğimiz gibi Python'da yorumlayıcının içine gömülmüş olan yani herhangi bir modül içerisinde olmayan
dolayısıyla da kullanmak için import işlemi gerekmeyen bir grup fonksiyona ve sınıfa *built-in* fonksiyonlar ve sınıflar
denilmektedir. ``print``, ``input``, ``max``, ``min``, ``type``, ``id`` gibi fonksiyonlar built-in fonksiyonlardır.
``list``, ``tuple``, ``dict`` sınıflar ise built-in sınıflardır.

Örneğin biz ``sample.py`` dosyası içerisinde ``utility.py`` dosyasındaki ``foo`` fonksiyonunu çağırmak isteyelim. Bunun
için önce dosyayı import etmemiz gerekir:

.. code-block:: python

   import utility

   utility.foo()

.. code-block:: python

   # utility.py

   def add(*args):
       total = 0
       for x in args:
           total += x
       return total

   def multiply(*args):
       total = 1
       for x in args:
           total *= x
       return total

   pi = 3.14156265

.. code-block:: python

   # sample.py

   import utility as util

   result = util.add(1, 2, 3, 4, 5)
   print(result)

   result = util.multiply(1, 2, 3, 4, 5)
   print(result)

   print(util.pi)

import Deyiminin Bulunabileceği Yerler
--------------------------------------

``import`` deyimi kaynak dosyanın herhangi bir yerinde bulunabilir. Bazı programcılar bütün import dosyalarını programın
tepesinde import ederler. Bazıları gerektiği zaman gerektiği yerde import ederler.

import İşleminde Modülün Çalıştırılması
---------------------------------------

Bir modül import edildiğinde o modülün içerisindeki tüm kodlar (yani deyimler) çalıştırılmaktadır. Yani import etme
aslında import edilen dosyanın aynı zamanda çalıştırılması anlamına da gelmektedir. Bu nedenle import edilen dosyada
örneğin ``print`` gibi komutlar varsa bunlar da işletilecektir.

Aşağıdaki programda ``sample.py`` çalıştırıldığında import işlemi neticesinde ekranda ``print`` fonksiyonunun yazdırdığı
yazılar da görüntülenecektir. ``sample.py`` programının çalıştırılması sonucunda ekranda şu yazıları görmelisiniz:

.. code-block:: text

   sample.py
   one
   two
   three
   15
   120
   3.14156265

.. code-block:: python

   # sample.py

   print('sample.py')

   import utility as util

   result = util.add(1, 2, 3, 4, 5)
   print(result)

   result = util.multiply(1, 2, 3, 4, 5)
   print(result)

   print(util.pi)

.. code-block:: python

   # utility.py

   print('one')

   def add(*args):
       total = 0
       for x in args:
           total += x
       return total

   print('two')

   def multiply(*args):
       total = 1
       for x in args:
           total *= x
       return total

   pi = 3.14156265

   print('three')

Modül Nesneleri
---------------

Bir modül import edildiğinde yorumlayıcı modülün içindeki kodları çalıştırır. Sonra ``module`` isimli sınıf türünden bir
nesne yaratır. Modülün içerisindeki değişkenleri bu nesneye, nesnenin adresini de ``import`` deyiminde belirtilen
değişkenin içerisine yerleştirir. Yani modül isimleri aslında ``module`` isimli sınıf türünden nesnelerin adreslerini
tutmaktadır. Örneğin:

.. code-block:: pycon

   >>> import math
   >>> type(math)
   <class 'module'>
   >>> math.sqrt(10)
   3.1622776601683795
   >>> x = math
   >>> x.sqrt(10)
   3.1622776601683795
   >>> type(x)
   <class 'module'>

Burada biz ``module`` türünden bir değişkeni başka bir değişkene atadık. Artık iki değişken de aynı ``module`` nesnesini
gösterdiğine göre fonksiyon çağrılırken hangi ismin kullanılacağının bir önemi kalmamıştır.

Tabii ``import`` komutunda ``as`` cümleciği ile ``module`` nesnesinin adresinin atanacağı değişkenin ismini
değiştirebiliriz. Örneğin:

.. code-block:: python

   import math as m

Burada ``module`` nesnesinin adresi ``m`` değişkenine atanmaktadır. Bu import işleminde ``math`` isimli bir değişken
yaratılmamaktadır.

Modülün Birden Fazla Kez import Edilmesi
----------------------------------------

Bir modül birden fazla kez import edilebilir. (Bu durum geçerli olsa da genellikle anlamlı değildir.) Bu durumda modülün
kodları yalnızca modül ilk kez import edildiğinde çalıştırılır. Daha sonraki import işlemlerinde modülün içerisindeki
kodlar çalıştırılmaz. Örneğin:

.. code-block:: python

   import utility as x
   import utility as y

Burada modül iki kez import edilmiştir. Ancak modülün içerisindeki kodlar modül ilk kez import edildiğinde yalnızca bir
kez çalıştırılacaktır.

Modülün Kendisini import Etmesi
-------------------------------

Peki bir modül yanlışlıkla kendisini import ederse ne olur? Örneğin:

.. code-block:: python

   # sample.py

   import sample

   print('sample')

Biz bu ``sample.py`` dosyasını çalıştırırsak ne olur? Burada dosya çalıştırıldığında ``import`` deyiminden dolayı yine
``sample.py`` dosyası çalıştırılacaktır. Ancak o dosya çalıştırılırken yeniden import görülse bile bu ikinci kez import
etme işlemi olarak değerlendirileceği için dosyanın içi yeniden çalıştırılmayacaktır. import işleminden dolayı ekrana
*sample* yazısı basılacaktır. ``import`` deyiminin çalışması bittikten sonra yine ``print`` deyimi çalıştırılacağına
göre yine ekrana *sample* yazısı çıkacaktır. Yani şöyle bir çıktı elde edilecektir:

.. code-block:: text

   sample
   sample

Programcıların yanlışlıkla kaynak dosyalarına standart bir modülün ismini vermeleri sık karşılaşılan bir hatadır.
Örneğin:

.. code-block:: python

   # math.py

   import math

   result = math.sqrt(10)
   print(result)

Burada programcı standart modül olan ``math`` modülü yerine yanlışlıkla kendi dosyasını import etmiş olabilir. Bu
durumda ``math.sqrt`` çağrımı error oluşturacaktır. Tabii bu durum aslında standart modüllerin ``sys.path`` listesinde
aranması sırasına da bağlıdır (bunu izleyen paragraflarda ele alacağız). Dolayısıyla burada bir sorun da ortaya
çıkmayabilir. Ancak siz kaynak dosyalarınıza Python'un standart modüllerinin ismini vermemelisiniz.

Yerel Düzeyde import
--------------------

Modül dosyası yerel düzeyde de (yani bir fonksiyonun ya da metodun içerisinde de) import edilebilir. Bu durumda bu
import ismine yalnızca o fonksiyonda erişebiliriz. (Yerel değişkenler konusu izleyen bölümlerde ele alınmaktadır.)
Aslında aynı dosya nasıl import edilmiş olursa olsun her zaman tek bir modül nesnesi yaratılmaktadır. Örneğin:

.. code-block:: python

   def foo():
       import util
       print(id(util))     # 1581194445344

   foo()

   import util
   print(id(util))     # 1581194445344

   del util
   import util

   print(id(util))     # 1581194445344

Modüllerin Aranması: sys.path ve PYTHONPATH
-------------------------------------------

Peki bir modül import edildiğinde ilgili modül dosyası (yani ``.py`` dosyası) yorumlayıcı tarafından hangi dizinlerde
aranmaktadır? İşte Python yorumlayıcısı modülleri ``sys.path`` isimli bir listede belirtilen dizinlerde sırasıyla
aramaktadır. ``sys`` modülü Python standart kütüphanesinin içerisinde bulunan standart bir modüldür. ``path`` değişkeni
de bu modülün içerisindeki global bir değişkendir. Örneğin:

.. code-block:: pycon

   >>> sys.path
   ['', 'f:\\', 'C:\\Users\\CSD\\anaconda3\\python39.zip', 'C:\\Users\\CSD\\anaconda3\\DLLs',
   'C:\\Users\\CSD\\anaconda3\\lib', 'C:\\Users\\CSD\\anaconda3',
   'C:\\Users\\CSD\\anaconda3\\lib\\site-packages', 'C:\\Users\\CSD\\anaconda3\\lib\\site-packages\\win32',
   'C:\\Users\\CSD\\anaconda3\\lib\\site-packages\\win32\\lib',
   'C:\\Users\\CSD\\anaconda3\\lib\\site-packages\\Pythonwin']

Burada boş string yani ``''`` ifadesi *çalışma dizini (current working directory)* anlamına gelmektedir. Genellikle
çalışma dizini bizim Python programını çalıştırdığımız dizindir. Ancak çalışma dizini program çalışırken de istenildiği
gibi değiştirilebilir. PyCharm IDE'si her zaman çalışma dizinini proje dizini olarak ayarlamaktadır. Spyder IDE'si ise
çalışma dizinini o anda çalıştırılan Python programının içinde bulunduğu dizin olarak ayarlamaktadır.

``sys.path`` listesi program her çalıştırıldığında yeniden oluşturulmaktadır. Programcı kendi programı çalışırken bu
listeye ekleme yapabilir ya da bu listeden bazı elemanları (yani dizinleri) silebilir. Ancak bu işlem kalıcı olmaz.
Program yeniden çalıştırıldığında bu listede yine önceki çalıştırmadaki dizinler bulunacaktır.

Aslında Python standart kütüphane dokümanlarına göre ``sys.path`` listesinin ilk elemanı boş string ya da python
yorumlayıcısını çalıştıran script dosyasının bulunduğu dizin olmak zorundadır. Ancak Python yorumlayıcıları ve birtakım
IDE'ler burada belirtilen bu kurala uymayabilmektedir.

Peki biz ``sys.path`` listesine kalıcı bir biçimde nasıl dizin ekleyebiliriz? İşte bunu yapabilmek için ``PYTHONPATH``
isimli bir *çevre değişkeni (environment variable)* eklemek gerekir. Çevre değişkenleri konusu kursumuzun kapsamı
dışındadır ve Derneğimizde *Sistem Programlama ve İleri C Uygulamaları* kursunda ele alınmaktadır. Biz burada yalnızca
bu çevre değişkeninin nasıl oluşturulacağını göreceğiz.

Windows'ta çevre değişkeni oluşturmak için *Denetim Masası/Sistem/Gelişmiş Sistem Ayarları/Ortam Değişkenleri* diyalog
penceresi kullanılmaktadır. Eğer birden fazla dizin girilecekse dizinler arasında ``';'`` bulundurulmalıdır. UNIX/Linux
ya da macOS sistemlerinde aynı bash kabuğu ile login olunduğunda bash programı *interaktive login shell* için
``~/.bash_profile`` dosyasını, *interaktif non-login shell* için ``~/.bashrc`` dosyasını çalıştırmaktadır. Bu dosyaların
içerisine şu satır eklenmelidir:

.. code-block:: bash

   export PYTHONPATH=/istenilen/dizinin/yol/ifadesi

UNIX/Linux ve macOS sistemlerinde ``PYTHONPATH`` çevre değişkenine birden fazla dizin eklemek için dizinler arasında
``':'`` karakteri bulunmalıdır.

Tabii ``sys.path`` listesi yalnızca ``PYTHONPATH`` çevre değişkenindeki öğeleri içermemektedir. Yorumlayıcının kendisi
de default olarak bu listeye bazı dizinler eklemektedir. Yorumlayıcı tipik olarak standart Python kütüphanesinin install
edildiği dizinleri de bu listeye eklemektedir. Genel olarak ``PYTHONPATH`` ile belirtilen dizinler yorumlayıcının kendi
dizinlerinden önce eklenmektedir.

Arakod Dosyaları
----------------

Bir modül import edildiğinde CPython gerçekleştirimi import edilen modülü *arakoda* dönüştürerek ``__pycache__`` isimli
bir dizinde ``.pyc`` uzantılı bir dosya içerisinde saklamaktadır. Arakodlar bir sonraki import işleminde yorumlayıcı
tarafından çok daha hızlı bir biçimde işleme sokulmaktadır. Genel olarak CPython gerçekleştirimi arakod dosyasını modül
dosyası nerede ise o modül dosyasının bulunduğu dizin içerisindeki ``__pycache__`` dizinine yerleştirmektedir. Bu
durumda örneğin biz ``math`` modülünü import ettiğimizde ``math.py`` dosyası hangi dizindeyse arakod dosyası da o
dizinin içerisindeki ``__pycache__`` dizininde oluşturulacaktır. Tabii biz bu ``__pycache__`` dizinini silersek ilk
import işleminde bu dizin yeniden yaratılacaktır.

Peki ya biz import işleminden sonra modül dosyasının kaynak kodu üzerinde değişiklik yaparsak ne olacaktır? İşte CPython
yorumlayıcısı modül dosyasında değişiklik yapıldığında artık ``__pycache__`` dizinindeki arakodu kullanmadan önce modül
dosyasını yeniden arakoda dönüştürmektedir. Böylece ``__pycache__`` dizini içerisinde her zaman modülün en güncel
halinin arakodu bulunmaktadır. (CPython yorumlayıcısı ``.py`` dosyasının tarih zaman bilgisiyle ``__pycache__`` dizini
içerisindeki arakod dosyasının tarih zaman bilgisini karşılaştırarak arakod dosya oluşturulduktan sonra ``.py``
dosyasında bir değişiklik yapılıp yapılmadığını anlayabilmektedir.)

``__pycache__`` dizini içerisindeki arakod dosyalarının uzantılarının ``.pyc`` biçiminde olduğuna dikkat ediniz. Bu
dosyalar text dosyalar değildir. Dolayısıyla bunların içini görmeye çalışırsanız rastgele karakterler görürsünüz.

Python dünyasında standart bir arakod sistemi yoktur. Yani belli bir Python yorumlayıcısı import işleminde modülü hiç
arakoda dönüştürmeyebilir. Başka Python yorumlayıcısı tamamen farklı bir arakod sistemi kullanabilir.

from import Deyimi
------------------

Bir modüldeki belli değişkenleri modül ismiyle niteliklendirmeden doğrudan kullanabilmek için ``from import`` deyiminden
faydalanılmaktadır. ``from import`` deyiminin genel biçimi şöyledir:

.. code-block:: text

   from <modül_ismi> import <değişken_ismi> [as <değişken_ismi][, <değişken ismi...]

Örneğin:

.. code-block:: python

   from utility import add, multiply

Biz burada artık ``add`` ve ``multiply`` değişkenlerini ``utility.add`` ve ``utility.multiply`` biçiminde değil doğrudan
``add`` ve ``multiply`` biçiminde kullanabiliriz. import edilen değişkenlere ``as`` ile başka isimler de
verilebilmektedir. Örneğin:

.. code-block:: python

   from utility import add as a, multiply

Burada biz artık ``utility`` içerisindeki ``add`` değişkenini ``a`` ismiyle kullanabiliriz. Örneğimizdeki ``multiply``
isminde ``as`` kullanılmadığına göre bu isim yine ``multiply`` biçiminde kullanılacaktır. Tabii ``multiply`` ismi için
de ``as`` cümleciğini bulundurabilirdik:

.. code-block:: python

   from utility import add as a, multiply as m

``from import`` ile bir değişken import edildiğinde yine modüldeki kodların tamamı çalıştırılmaktadır. Tabii bu işlem
toplamda yine bir kez yapılır. ``from import`` deyiminden sonra biz modülün ismini kullanamayız. Çünkü burada modülün
kendisi değil modülün içerisindeki bazı değişkenler import edilmiş olmaktadır.

.. code-block:: python

   from utility import add

Burada biz ``utility`` ismini kullanamayız. Eğer ``utility`` ismini kullanacaksak ayrıca import uygulamalıyız:

.. code-block:: python

   import utility

Aşağıdaki ``from import`` işlemine bakınız:

.. code-block:: python

   from utility import add

Aslında bu işlemin eşdeğeri şöyledir:

.. code-block:: python

   import utility
   add = utility.add
   del utility

Bu eşdeğerlilikten şunu anlamalıyız: Biz sanki modülü önce import etmiş sonra da modül değişken ismini silmiş
olmaktayız. Eşdeğerlilikte modül import edilmiş gibi olduğuna göre modülün içerisindeki kodlar da yine
çalıştırılacaktır.

.. code-block:: python

   from statistics import mean
   from math import sqrt

   result = mean([1, 2, 3, 4, 5, 6])
   print(result)

   result = sqrt(10)
   print(result)

from import Deyiminde Global ve Yerel Düzey
-------------------------------------------

``from import`` deyiminde verilen isim zaten varsa artık o değişkene yeni bir atama yapılacağına dikkat ediniz. Örneğin:

.. code-block:: python

   s = 10

   from math import sqrt as s

   print(s)            # <built-in function sqrt>

``import`` ya da ``from import`` deyimi global düzeyde kullanılırsa global bir değişkenin yerel düzeyde kullanılırsa
yerel bir değişkenin yaratılmasına yol açmaktadır. Örneğin:

.. code-block:: python

   def foo():
       import math

       result = math.sqrt(10)
       print(result)

   def bar():
       result = math.sqrt(10)      # error! çünkü math ismi foo'da yerel
       print(result)

   foo()
   bar()

Tabii farklı fonksiyonlarda aynı modül yerel olarak import edilmiş olsa bile toplamda modülün içerisindeki kodlar yine
yalnızca bir kez çalıştırılmaktadır. Örneğin:

.. code-block:: python

   def foo():
       import utility

       utility.foo()

   def bar():
       import utility

       result = utility.add(1, 2, 3, 4, 5)
       print(result)

   foo()
   bar()

Burada ``utility`` içerisindeki kodlar toplamda bir kez çalıştırılacaktır.

Biz global değişkenleri henüz görmedik. İzleyen paragraflarda bu konu üzerinde duracağız.

from import Deyiminin Yıldızlı Biçimi
-------------------------------------

``from import`` deyiminin özel bir biçimi de yıldızlı biçimdir. Örneğin:

.. code-block:: python

   from math import *

Bu biçimde modüldeki tüm isimler import edilir. Yani o isimlerin hepsini biz doğrudan kullanabiliriz.

.. code-block:: python

   from math import *

   result = sqrt(10)
   print(result)

   result = pow(10, 2)
   print(result)

   result = sin(0.5)
   print(result)

Dunder İsimler ve random Modülü
===============================

Dunder İsimler
--------------

Python'da başında ve sonunda iki alt tire olan bazı özel isimler çeşitli nedenlerle kullanılabilmektedir. Örneğin:

.. code-block:: python

   __init__
   __new__
   __main__
   __add__

Bu isimlerin kolay okunması için *dunder* ya da *dunderscore* sözcükleri uydurulmuştur. Yani örneğin *dunder foo*
demekle biz ``__foo__`` demiş olmaktayız. Ya da örneğin *dunder init* demekle biz ``__init__`` demiş olmaktayız.

Modülün import Edilmesiyle Çalıştırılması ve Bağımsız Çalıştırılması
--------------------------------------------------------------------

``import`` ya da ``from import`` deyiminde modülün tüm kodlarının çalıştırılması bazen istenmeyebilir. Örneğin birisi
``utility.py`` isimli bir program yazmış olsun. Bu program asal sayılar üzerinde işlemler yapan fonksiyonları
barındırsın. Ancak bu dosyanın içerisinde aynı zamanda 1'den 100'e kadar asal sayıları yazdıran bir kod da bulunuyor
olsun:

.. code-block:: python

   # utility.py

   import math

   def isprime(val):
       if val % 2 == 0:
           return val == 2
       for i in range(3, int(math.sqrt(val)) + 1, 2):
           if val % i == 0:
               return False
       return True

   for i in range(2, 100):
       if isprime(i):
           print(i, end=' ')
   print()

Başka birisi ``utility.py`` içerisindeki asal sayı fonksiyonlarını kullanan bir program yazmış olsun:

.. code-block:: python

   import utility

   if utility.isprime(109):
       print('asal')
   else:
       print('asal değil')

Buradaki sorun ``utility`` modülü import edildiğinde o dosyadaki tüm deyimler çalıştırılacağı için oradaki asal sayıları
yazdıran programın da çalıştırılmasıdır. Oysa import işlemini yapan kişinin amacı o programı çalıştırmak değildir.
Yalnızca oradaki fonksiyonları kullanmaktır. İşte bunu sağlayabilmek için bir Python dosyasının normal mi
çalıştırıldığının import deyiminden dolayı mı çalıştırıldığının tespit edilebilmesi gerekir.

Python'da ``__name__`` isimli özel bir değişken vardır. Bu değişken ``str`` türündendir. Eğer modül bağımsız bir program
gibi çalıştırılırsa ``__name__`` değişkeni ``__main__`` yazısını içerir. Eğer modül import edilerek çalıştırılırsa
``__name__`` değişkeni modül ismini içerir. Böylece biz yazdığımız programdaki fonksiyonların ve değişkenlerin import
edilerek kullanılmasını istiyorsak ve aynı zamanda da onun bağımsız bir program gibi de çalıştırılmasını istiyorsak
programı aşağıdaki gibi bir kontrol uygulayarak yazmalıyız:

.. code-block:: python

   if __name__ == '__main__':
       pass

Burada eğer dosya bağımsız bir program gibi çalıştırılıyorsa ``__name__`` değişkeninde ``__main__`` yazısı olacaktır.
Dolayısıyla ``if`` içerisindeki deyimler çalıştırılacaktır. Ancak dosya import işleminden dolayı çalıştırılıyorsa
``__name__`` içerisinde ``__main__`` yazısı değil modül ismine ilişkin yazı bulunacağı için ``if`` içerisindeki deyimler
çalıştırılmayacaktır. Python dosyalarında bu biçimdeki kontrollerle sıkça karşılaşılmaktadır. Yukarıdaki örnekte
``utility.py`` dosyası aşağıdaki yazılırsa sözünü ettiğimiz sorun artık ortaya çıkmayacaktır:

.. code-block:: python

   import math

   def isprime(val):
       if val % 2 == 0:
           return val == 2
       for i in range(3, int(math.sqrt(val)) + 1, 2):
           if val % i == 0:
               return False
       return True

   if __name__ == '__main__':
       for i in range(2, 100):
           if isprime(i):
               print(i, end=' ')
       print()

Burada asal sayıları yazdıran kod ancak dosya bağımsız bir Python programı gibi çalıştırılırsa çalıştırılacaktır.

.. code-block:: python

   # utility.py

   import math

   def isprime(val):
       if val % 2 == 0:
           return val == 2
       for i in range(3, int(math.sqrt(val)) + 1, 2):
           if val % i == 0:
               return False
       return True

   if __name__ == '__main__':
       for i in range(2, 100):
           if isprime(i):
               print(i, end=' ')
       print()

.. code-block:: python

   # sample.py

   import math

   def isprime(val):
       if val % 2 == 0:
           return val == 2
       for i in range(3, int(math.sqrt(val)) + 1, 2):
           if val % i == 0:
               return False
       return True

   if __name__ == '__main__':
       for i in range(2, 100):
           if isprime(i):
               print(i, end=' ')
       print()

Rastgele Sayı Üretimi
---------------------

Rastgele sayı üretimi (random number generation) yazılımda çeşitli amaçlarla kullanılabilmektedir. Örneğin bir oyun
programı rastgele sayılar üreterek birtakım nesnelerin rastgele hareket etmesini sağlayabilir. Benzer biçimde bir
simülasyon programı rastgele sayılarla gerçek bir ortamı simüle etmeye çalışabilir. Rastgele sayı üretimi kriptolojide
de kullanılmaktadır.

Rastgelelik (rassallık) felsefi açılımları da olan bir konudur. Doğada rastgele sayılar elde edebilmek için rastgele
olaylardan faydalanılmaktadır. Ancak bilgisayarlar tamamen deterministik biçimde çalışırlar. Yani bilgisayar
devrelerinde doğadaki gibi rassal deney oluşturmak mümkün olmamaktadır. Bilgisayarlarda rastgele sayılar tamamen sayısal
işlemlerle elde edilmektedir. Böyle elde edilmiş rastgele sayılara *sahte rastgele sayılar (pseudo random numbers)*
denilmektedir. Sahte rassal sayı üretiminde bir *tohum değerden (seed)* başlanır. Bu tohum değer bir işleme sokulur. O
işlem sonucunda bir sayı elde edilir. O sayı da aynı işlemlere sokulur oradan da bir sayı elde edilir. Böylece bir dizi
rastgele sayı elde edilmiş olur. Bu tohum değişmedikten sonra programın her çalıştırılmasında aynı rastgele sayılar elde
edilir.

Aşağıda belli bir aralıkta rastgele sayı üreten ``randint`` isimli bir fonksiyon yazılmıştır. Bu fonksiyon bir değişkene
bazı işlemler uygulayıp ondan rastgele bir değer elde etmektedir. Tohum değer ``seed`` isimli fonksiyonla
değiştirilebilmektedir.

.. code-block:: python

   next_val = 1;

   def randint(a, b):
       global next_val

       next_val = next_val * 1103515245 + 12345;
       return next_val // 65536 % (b - a + 1) + a;

   def seed(seed_val):
       global next_val

       next_val = seed_val

   if __name__ == '__main__':
       for _ in range(10):
           val = randint(0, 1)
           print(val, end=' ')

random Modülü ve Düzgün Dağılmış Rastgele Sayılar
-------------------------------------------------

Python'da rastgele (rassal) sayılar ``random`` isimli standart modülündeki fonksiyonlarla elde edilmektedir. ``random``
modülündeki ``random`` isimli fonksiyon parametresizdir. Her çağrıldığında ``[0,1)`` aralığında rastgele ``float`` bir
sayı üretir. Eğer bir aralıkta rastgele sayı üretilirken her sayının elde edilme olasılığı diğerleri ile aynıysa böyle
rassal sayılara *düzgün dağılmış rassal sayılar* denilmektedir. ``random`` modülündeki ``random`` fonksiyonu
istatistiksel terminolojide *düzgün dağılmış rastgele sayı* üretmektedir. Halk arasında *rastgele sayı* denildiğinde
genellikle *düzgün dağılmış rastgele* sayılar anlaşılmaktadır.

.. code-block:: python

   import random

   for _ in range(10):
       result = random.random()
       print(result)

Normal Dağılım ve gauss Fonksiyonu
----------------------------------

Doğadaki pek çok olgu ismine *normal dağılım* ya da *Gauss dağılımı* denilen dağılıma uymaktadır. Bu dağılımda değerler
ortalama etrafında toplanma eğilimindedir. Ortalamadan uzaklaştıkça o değerlerin görülme sıklığı yani olasılıkları
azalır.

``random`` modülündeki ``gauss`` fonksiyonu normal dağılıma uygun rastgele sayılar üretmek için kullanılmaktadır.
Fonksiyonun ilk parametresi ortalamayı, ikinci parametresi standart sapmayı belirtir:

.. code-block:: python

   random.gauss(mu=0.0, sigma=1.0)

Fonksiyonda ortalamanın default değerinin 0, standart sapmanın default değerinin 1 olduğunu görüyorsunuz. Bu biçimdeki
normal dağılıma istatistikte *standart normal dağılım* da denilmektedir. Örneğin IQ testleri ortalaması 100, standart
sapması 15 olan normal dağılıma uyacak biçimde oluşturulmuştur. Yani rastgele bir kişinin zekası bu testlerle
ölçüldüğünde 100'e yakın değerlerin elde edilme olasılığı uç değerlerin elde edilme olasılığından çok daha yüksektir.
Aşağıda böyle bir ortamda rastgele seçilen 10 kişinin IQ puanlarına ilişkin bir örnek verilmiştir:

.. code-block:: python

   import random

   for _ in range(10):
       val = random.gauss(100, 15)
       print(val, end=' ')

Aşağıda normal dağılmış rastgele sayılar bir listede toplanıp daha sonra ``matplotlib`` kütüphanesi ile bunların
histogramı çizilmiştir. Çizilen histogramın çan eğrisine benzediğine dikkat ediniz.

.. code-block:: python

   import random

   vals = []

   for _ in range(1000000):
       val = random.gauss(100, 15)
       vals.append(val)

   import matplotlib.pyplot as plt

   plt.hist(vals, bins=200)
   plt.show()

randint Fonksiyonu
------------------

``random`` modülündeki ``randint`` isimli fonksiyon ``[a, b]`` aralığında rastgele bir tamsayı (``int`` türden sayı)
üretir. Yani ``randint`` fonksiyonu yalnızca tamsayı değerlerinden oluşan *kesikli düzgün (discrete uniform) dağılıma*
uygun rastgele sayılar üretmektedir. Fonksiyonda aralığın her iki değerinin de üretime dahil olduğuna dikkat ediniz.

.. code-block:: python

   import random

   for i in range(10):
       result = random.randint(10, 20)
       print(result)

Yazı-Tura Denemesi ve Büyük Sayılar Yasası
------------------------------------------

Biz ``randint`` fonksiyonu ile yazı-tura denemesi yapabiliriz. Yazı tura işlemini belli miktarda yapıp oranlara bakarsak
gitgide sonucun 0.5'e yakınsadığını görürüz. Buna istatistikte *büyük sayılar yasası (law of large numbers)*
denilmektedir.

.. code-block:: python

   import random

   def head_tail(n):
       head = 0
       tail = 0

       for _ in range(n):
           result = random.randint(0, 1)
           if result == 0:
               head += 1
           else:
               tail += 1
       return head / n, tail / n

   head, tail = head_tail(10)
   print(head, tail)

   head, tail = head_tail(1000)
   print(head, tail)

   head, tail = head_tail(1000000)
   print(head, tail)

   head, tail = head_tail(100000000)
   print(head, tail)

choice Fonksiyonu
-----------------

``random`` modülündeki ``choice`` isimli fonksiyon bir *sequence container'ı* yani ``[...]`` ile indekslenebilen bir
nesneyi parametre olarak alır. O nesnedeki rastgele bir elemanı geri dönüş değeri olarak verir.

.. code-block:: python

   import random

   a = ['ali', 'veli', 'selami', 'ayşe', 'fatma']

   result = random.choice(a)
   print(result)

sample Fonksiyonu
-----------------

``random`` modülündeki ``sample`` isimli fonksiyon indekslenebilir (yani ``[]`` ile kullanılabilen) bir nesneyi ve bir
de eleman sayısını parametre olarak alır. O nesneden o miktarda elemanı rastgele seçer. (Buna istatistikte *rassal
örnekleme (random sampling)* denilmektedir.) Fonksiyon bize rastgele değerlerden oluşan bir liste vermektedir.
Fonksiyonun geri döndürdüğü listede aynı elemanlardan bulunmayacağına dikkat ediniz. ``sample`` fonksiyonunun geri
döndürdüğü listedeki eleman sıralaması rastgeledir. ``sample`` fonksiyonunun parametrik yapısı şöyledir:

.. code-block:: python

   random.sample(population, k, *, counts=None)

.. code-block:: python

   import random

   a = ['ali', 'veli', 'selami', 'ayşe', 'fatma', 'sacit', 'süleyman']

   result = random.sample(a, 3)
   print(result)

Sayısal Lotoda Kolon Üretimi
----------------------------

Sayısal lotoda rastgele bir kolon oynamak için bu fonksiyondan faydalanabiliriz. Örneğin:

.. code-block:: python

   column = random.sample(range(1, 50), 6)

Burada fonksiyon bize 1 ile 50 arasında (50 dahil değil) 6 değerden oluşan bir liste verecektir. Bu 6 değerden hiçbiri
diğeri ile aynı olmayacaktır.

.. code-block:: python

   import random

   column = random.sample(range(1, 50), 6)
   print(column)

Peki sayısal lotoda bir kolon oynayan kodu ``randint`` fonksiyonunu kullanarak yazabilir miydik? İlk akla gelecek yöntem
genellikle aşağıdaki gibi olmaktadır:

.. code-block:: python

   import random

   column = []
   for i in range(6):
       while True:
           val = random.randint(1, 49)
           if val not in column:
               column.append(val)
               break

   print(column)

Buradaki yöntem iyi bir yöntem değildir. Burada rastgele üretilen değer daha önceden listede varsa yeniden değer
üretilmiştir. Böylece listede aynı değerden birden fazla kez olması engellenmiştir. Tabii aynı işlemi küme kullanarak da
yapabilirdik:

.. code-block:: python

   import random

   s = set()

   while len(s) != 6:
       val = random.randint(1, 49)
       s.add(val)

   column = list(s)
   print(column)

Aklınıza şöyle bir çözüm de gelebilir: Biz sayıları ``numbers`` isminde listede toplayalım. Sonra listeden ``choice``
fonksiyonuyla rastgele bir sayı seçelim. Sonra o sayıyı ``column`` listesine ekleyip, ``numbers`` listesinden silelim:

.. code-block:: python

   import random

   column = []
   numbers = list(range(1, 50))
   for i in range(6):
       val = random.choice(numbers)
       column.append(val)
       numbers.remove(val)

   print(column)

Bu yöntem de aslında etkin değildir. Çünkü ``numbers`` listesinden ``remove`` metoduyla silme yapılırken aslında listede
içsel olarak bir kaydırma yapılmaktadır. Bu da her ne kadar biz görmüyor olsak da bir zaman kaybı oluşturacaktır. Bu tür
durumlarda bir kaydırmayı engellemek için mantıksal olarak liste küçültme yöntemi uygulanmaktadır. Aşağıdaki kodda
``numbers`` listesinden çekilen rastgele eleman ``column`` listesine eklenmiştir. Ancak o eleman son eleman ile yer
değiştirilerek liste küçültülmüştür. Bu daha iyi bir çözümdür.

.. code-block:: python

   import random

   numbers = list(range(1, 50))
   column = []

   for i in range(6):
       val = random.randint(1, 50 - i)
       column.append(numbers[val])
       numbers[val] = numbers[49 - i - 1]

   print(column)

random Modülü, enumerate Fonksiyonu ve Faaliyet Alanları
========================================================

sample Fonksiyonunda counts Parametresi
---------------------------------------

``sample`` fonksiyonundaki ``counts`` parametresi birinci parametredeki nesnenin eleman sayısı kadar olmalıdır. Bu
parametre aslında ağırlıklandırmak için kullanılmaktadır. Yani örneğin:

.. code-block:: python

   result = random.sample(['ali', 'veli', 'selami'], 5, counts=[3, 2, 1])

çağrısı aşağıdakiyle eşdeğerdir:

.. code-block:: python

   result = random.sample(['ali', 'ali', 'ali', 'veli', 'veli', 'selami'], 5)

``counts`` parametresine belli bir değer girildiğinde artık ``sample`` fonksiyonunun geri döndürdüğü liste aynı
elemanlardan oluşabilmektedir.

``counts`` parametresinin isimli kullanılmak zorunda olduğuna dikkat ediniz.

.. code-block:: python

   import random

   a = ['ali', 'veli', 'selami']

   result = random.sample(a, 4, counts=[10, 5, 2])
   print(result)

choices Fonksiyonu
------------------

``random`` modülündeki ``choices`` fonksiyonu ``sample`` fonksiyonuna benzemektedir. ``sample`` fonksiyonu iadesiz
(without replacement) çekim yaparken ``choices`` fonksiyonu iadeli (with replacement) çekim yapmaktadır. Fonksiyonun
parametrik yapısı şöyledir:

.. code-block:: python

   random.choices(population, weights=None, *, cum_weights=None, k=1)

İsimli kullanılmak zorunda olan ``k`` parametresi kaç elemanlık çekim yapılacağını belirtmektedir. Buradaki ``weights``
parametresi ``sample`` fonksiyonundaki ``counts`` parametresi gibidir.

.. code-block:: python

   import random

   names = ['ali', 'veli', 'selami', 'ayşe', 'fatma']

   result = random.choices(names, k=3)
   print(result)

   result = random.sample(names, k=7)
   print(result)

randrange Fonksiyonu
--------------------

``random`` modülündeki ``randrange`` fonksiyonu parametrik kullanım bakımından ``range`` fonksiyonuna benzemektedir.
Fonksiyon parametreleriyle belirtilen ``range`` arasında rastgele bir sayı verir. Tamsayı üretmektedir. Örneğin:

.. code-block:: python

   result = random.randrange(0, 10, 2)

Burada aslında biz 0, 2, 4, 6, 8 sayıları arasında rastgele bir sayı üretmiş oluruz. Fonksiyon aşağıdaki gibi
yazılabilir:

.. code-block:: python

   def myrandrange(start, stop, step):
       return random.choice(range(start, stop, step))

.. code-block:: python

   import random

   for i in range(10):
       result = random.randrange(0, 10, 2)
       print(result)

shuffle Fonksiyonu
------------------

``random`` modülündeki ``shuffle`` isimli fonksiyon karıştırma işlemini yapar. Fonksiyonun parametresinin bir liste
olması gerekir. Karıştırma *in-place* biçimde yapılmaktadır. (Örneğin demetler değiştirilebilir olmadıkları için
``shuffle`` fonksiyonu ile karıştırılamazlar.)

.. code-block:: python

   import random

   a = ['ali', 'veli', 'selami', 'ayşe', 'fatma']

   print(a)
   random.shuffle(a)
   print(a)

Karıştırma Algoritması
----------------------

Aslında karıştırma algoritması çok kolaydır. Genellikle izlenen yol dizinin tüm elemanlarını sırasıyla rastgele elemanla
yer değiştirme yöntemidir. Aşağıda bu yöntem uygulanmıştır.

.. code-block:: python

   import random

   def myshuffle(a):
       for i in range(len(a)):
           k = random.randrange(len(a))
           a[k], a[i] = a[i], a[k]

   names = ['ali', 'veli', 'selami', 'ayşe', 'fatma']
   myshuffle(names)
   print(names)

Demetin Karıştırılması
----------------------

Bir demeti karıştırmak istersek bunu nasıl yapabiliriz? Tabii yöntemlerden biri *önce demet elemanlarından bir liste
elde etmek, sonra listeyi karıştırmak, sonra da yeniden demet oluşturmak* olabilir:

.. code-block:: python

   import random

   names = ('ali', 'veli', 'selami', 'ayşe', 'fatma')

   result = list(names)
   random.shuffle(result)
   result = tuple(result)

   print(result)

Aslında ``sample`` fonksiyonu da kendi içerisinde rastgele bir dizilim vermektedir. ``sample`` fonksiyonunun in-place
işlem yapmadığını anımsayınız. Bu durumda ``sample`` fonksiyonunda uzunluk parametresini nesnenin uzunluğu kadar
girersek bir karıştırma işlemi yapmış oluruz:

.. code-block:: python

   import random

   names = ('ali', 'veli', 'selami', 'ayşe', 'fatma')

   result = tuple(random.sample(names, len(names)))

   print(result)

Kart Destesi Örneği
-------------------

Aşağıdaki örnekte bir oyun kartı destesi oluşturulmuş sonra da bu deste dört oyuncuya dağıtılmıştır. Ancak oyunculara
dağıtılan kartlar sıraya da dizilmiştir. Bu örnekte önce kartları bir demet listesi biçiminde oluşturuyorduk:

.. code-block:: python

   colors = {'Sinek': 0, 'Maça': 1, 'Karo': 2 , 'Kupa': 3}
   ctypes = {'2': 0, '3': 1, '4': 2, '5': 3, '6': 4, '7': 5, '8': 6, '9': 7,
           '10': 8, 'Vale': 9, 'Kız': 10, 'Papaz': 11, 'As': 12}

   def build_deck():
       deck = []
       for ctype in ctypes:
           for color in colors:
               deck.append((color, ctype))
       return deck

Sonra kartları belli bir pozisyondan kesen fonksiyon yazdık:

.. code-block:: python

   def cut_deck(deck, pos):
       deck[:pos], deck[pos:] = deck[pos:], deck[:pos]

Kartların dağıtılması için aşağıdaki gibi bir fonksiyon yazdık:

.. code-block:: python

   def deal_deck(deck):
       return deck[0:NCARDS:4], deck[1:NCARDS:4], deck[2:NCARDS:4], deck[3:NCARDS:4]

Burada dağıtım tıpkı kart oyunlarındaki gibi yapılmıştır. Burada kağıtların soldan (yani saat yönünde) dağıtıldığını
varsayıyoruz. ``player1`` dağıtan kişinin solundaki kişiyi temsil etmektedir. Kağıtlar dağıtıldıktan sonra genellikle
oyuncular onları sıraya dizer. Burada oyuncuların elindeki kartlar bir demet listesi biçimindedir. Bu listenin doğrudan
sort edilmesi işimizi görmez. ``sort`` fonksiyonunun ``key`` parametresi bir fonksiyon almaktadır. Listenin iki
elemanını bu fonksiyona sokup fonksiyon sonucundaki değeri referans alarak sıraya dizme yapmaktadır. O halde bizim bir
kartı sayıya dönüştüren bir fonksiyona ihtiyacımız olacaktır. Bu fonksiyonu aşağıdaki gibi yazdık:

.. code-block:: python

   def comparer(card):
       return ctypes[card[1]] * 4 + colors[card[0]]

Programın ana kısmı da şöyledir:

.. code-block:: python

   def main():
       deck = build_deck()
       random.shuffle(deck)
       cut_deck(deck, 25)

       player1, player2, player3, player4 = deal_deck(deck)
       sort_deck(player1)
       sort_deck(player2)
       sort_deck(player3)
       sort_deck(player4)

       print(player1)
       print('-' * 20)
       print(player2)
       print('-' * 20)
       print(player3)
       print('-' * 20)
       print(player4)

   main()

.. code-block:: python

   import random

   NCARDS = 52

   colors = {'Sinek': 0, 'Maça': 1, 'Karo': 2 , 'Kupa': 3}
   ctypes = {'2': 0, '3': 1, '4': 2, '5': 3, '6': 4, '7': 5, '8': 6, '9': 7,
             '10': 8, 'Vale': 9, 'Kız': 10, 'Papaz': 11, 'As': 12}

   def build_deck():
       deck = []
       for ctype in ctypes:
           for color in colors:
               deck.append((color, ctype))
       return deck

   def cut_deck(deck, pos):
       deck[:pos], deck[pos:] = deck[pos:], deck[:pos]

   def deal_deck(deck):
       return deck[0:NCARDS:4], deck[1:NCARDS:4], deck[2:NCARDS:4], deck[3:NCARDS:4]

   def comparer(card):
       return ctypes[card[1]] * 4 + colors[card[0]]

   def sort_deck(deck):
       deck.sort(key=comparer, reverse=True)

   deck = build_deck()
   random.shuffle(deck)
   cut_deck(deck, 25)

   player1, player2, player3, player4 = deal_deck(deck)
   sort_deck(player1)
   sort_deck(player2)
   sort_deck(player3)
   sort_deck(player4)

   print(player1)
   print('-' * 20)
   print(player2)
   print('-' * 20)
   print(player3)
   print('-' * 20)
   print(player4)

Rastgele Sayılarla pi Sayısının Elde Edilmesi
---------------------------------------------

Şimdi rastgele sayılar üreterek komik bir biçimde pi sayısını elde edelim. Bunun için bir birim çemberdeki dörtte birlik
daire dilimini dikkate alırız. Bu dörtte birlik daire dilimi aslında 1x1'lik bir karenin içerisindedir. ``[0, 1]``
aralığında ``x`` ve ``y`` için iki rastgele sayı üreterek bu kare içerisinde rastgele noktalar elde ederiz. Kare
içerisinde elde ettiğimiz noktaların bazıları aynı zamanda bu daire diliminin de içerisinde olacaktır. Toplam nokta
sayısı ``n`` tane olsun. Bu ``n`` tane noktanın ``k`` tanesi aynı zamanda daire diliminin de içerisinde olsun. Buradaki
1x1'lik karenin daire dilimine oranı ``n`` değerinin ``k`` değerine oranına eşit olmalıdır:

.. code-block:: text

   n / k = 1 / (pi / 4)

Burada içler dışlar çarpımı ile pi değeri çekilirse şu sonuç bulunur:

.. code-block:: text

   pi = 4 * k / n

Tabii buradaki ``n`` değerini ne kadar artırırsak pi'ye o kadar daha çok yaklaşırız.

Aşağıda bu örnek verilmiştir.

.. code-block:: python

   import random
   import math

   def getpi(n):
       k = 0
       for _ in range(n):
           x = random.random()
           y = random.random()
           distance = math.sqrt(x ** 2 + y ** 2)
           if distance < 1:
               k += 1
       return 4 * k / n

   pi = getpi(1000)
   print(pi)

   pi = getpi(10000)
   print(pi)

   pi = getpi(100000)
   print(pi)

   pi = getpi(1000000)
   print(pi)

   pi = getpi(10000000)
   print(pi)

enumerate Fonksiyonu
--------------------

``enumerate`` isimli built-in fonksiyon bizden dolaşılabilir bir nesne alır, bize dolaşılabilir bir nesne verir.
``enumerate`` fonksiyonunun verdiği dolaşılabilir nesne dolaşıldığında iki elemanlı demetler elde edilecektir. Öyle ki
bu demetlerin ilk elemanları 0'dan başlayan indeks numarasından ikinci elemanları da bizim verdiğimiz dolaşılabilir
nesnedeki elemanlardan oluşur. Örneğin:

.. code-block:: python

   names = ['ali', 'veli', 'selami', 'ayşe', 'fatma']

   for t in enumerate(names):
       print(t)

Buradan sırasıyla ``(0, 'ali'), (1, 'veli'), (2, 'selami'), (3, 'ayşe'), (4, 'fatma')`` biçiminde demetler elde
edilecektir. Tabii biz genellikle unpack yaparak demet elemanlarını elde ederiz:

.. code-block:: python

   for index, x in enumerate(names):
       print(index, x)

.. code-block:: python

   names = ['ali', 'veli', 'selami', 'ayşe', 'fatma']

   iterator = enumerate(names)
   for t in iterator:
       print(t)

   iterator = enumerate(names)
   for index, x in iterator:
       print(index, x)

   for index, x in enumerate(names):
       print(index, x)

``enumerate`` fonksiyonu dolaşılabilir bir nesneyi ``for`` döngüsü ile dolaşırken hem elemanların index numaralarını hem
de elemanların değerlerini elde etmek için kullanılmaktadır. ``enumerate`` fonksiyonunun bir parametresi daha vardır. Bu
ikinci parametreye default olarak 0 değeri verilmiştir. Bu parametre indeksin nereden başlatılacağını belirtir. Örneğin:

.. code-block:: python

   names = ['ali', 'veli', 'selami', 'ayşe', 'fatma']

   for t in enumerate(names, 10):
       print(t)

Burada artık şu demetler elde edilecektir: ``(10, 'ali'), (11, 'veli'), (12, 'selami'), (13, 'ayşe'), (14, 'fatma')``

.. code-block:: python

   names = ['ali', 'veli', 'selami', 'ayşe', 'fatma']

   for t in enumerate(names, 10):
       print(t)

Değişkenlerin Faaliyet Alanları
-------------------------------

Python'da biz bir değişkene ilk kez değer atadığımızda o değişkeni yaratmış oluruz. Ancak her değişken programın her
yerinde kullanılamaz. Bir değişkenin kullanılabildiği program aralığına *faaliyet alanı (scope)* denilmektedir.
Python'da değişkenler faaliyet alanları bakımından üç gruba ayrılmaktadır:

1) Yerel Değişkenler (Local Variables)
2) Global Değişkenler (Global Variables)
3) Sınıf Değişkenleri (Class Variables)

Biz sınıf değişkenlerini *sınıflar* konusunda ele alacağız.

Python'da *değişken (variable)* ile *nesne (object)* kavramları farklı anlamlara gelmektedir. Değişkenler isimli olan
varlıklardır. Değişkenler adres tutarlar. Değişkenlerin içerisindeki adresteki varlıklara *nesne (object)*
denilmektedir. Örneğin:

.. code-block:: python

   a = 10
   b = a

Burada ``a`` ve ``b`` iki ayrı değişkendir. Ancak aynı nesnenin adresini tutmaktadır. Yani bu kod parçasında iki
değişken fakat tek bir nesne vardır.

Yukarıda da belirttiğimiz gibi değişkenler onlara ilk kez değer atandığında yaratılmaktadır. Fonksiyon içerisinde
yaratılan değişkenlere *yerel değişkenler (local variables)* denilmektedir. Yerel değişkenler yaratıldıkları noktadan
yaratıldıkları fonksiyonun sonuna kadarki bölgede faaliyet gösterirler. Başka yerden kullanılamazlar. Örneğin:

.. code-block:: python

   def foo():
       x = 10;     # x bir yerel değişken
       print(x)    # geçerli, x burada faaliyet gösteriyor

   print(x)        # error! x burada kullanılamaz, burada faaliyet göstermiyor.

Farklı fonksiyonlarda aynı isimli yerel değişkenler farklı değişkenlerdir. Bunlar birbirlerine karışmazlar. Örneğin:

.. code-block:: python

   def foo():
       x = 10
       print(x)

   def bar():
       x = 20
       print(x)

Burada ``foo`` fonksiyonundaki ``x`` ile ``bar`` fonksiyonundaki ``x`` farklı değişkenlerdir.

Fonksiyonların parametre değişkenleri de yerel değişkenler gibi yalnızca ilişkin oldukları fonksiyona kullanılabilirler.
Farklı fonksiyonların aynı isimli parametre değişkenleri farklı değişkenlerdir, birbirine karışmazlar. Örneğin:

.. code-block:: python

   def foo(x):         # bu x foo'ya özgü bir x
       print(x)

   def bar(x):         # bu x bar'a özgü bir x
       print(x)

Bir değişken fonksiyonların dışında yaratılmışsa böyle değişkenlere global değişkenler denilmektedir. Global değişkenler
yaratıldıkları yerden dosyanın sonuna kadar her yerde (fonksiyonların içerisinde de) kullanılabilmektedir. Örneğin:

.. code-block:: python

   a = 10

   def foo():
       print(a)            # global olan a

   def bar():
       print(a)            # global olan a

   foo()
   bar()

Tabii global fonksiyonların isimleri de birer global değişkendir.

Bir fonksiyon içerisinde global değişkenle aynı isimli bir değişkene atama yapılırsa bu durum global değişkene atama
yapıldığı anlamına gelmez. Aynı isimli yeni bir yerel değişken yaratılır. Atama ona yapılmış olur. Örneğin:

.. code-block:: python

   x = 10

   def foo():
       x = 20              # x yeni bir yerel değişken, global olan değil
       print(x)            # buradaki x yerel olan x

   foo()
   print(x)                # buradaki x global x, zaten yerel x burada faaliyet göstermiyor, 10 çıkacak

Fonksiyonların parametre değişkenleri de o fonksiyonda yaratılmış yerel değişkenler gibi ele alınmaktadır. Yani bir
fonksiyonun global bir değişkenle aynı isimli bir parametre değişkeni olabilir. Fonksiyon içerisinde bu değişken
kullanıldığında global olan değil parametre değişkeni olan kullanılmış olur. Örneğin:

.. code-block:: python

   x = 10
   def foo(x):
       print(x)            # burada global değişken değil parametre değişkeni yazdırılıyor
       x = 20              # burada global değişkene değil parametre değişkenine değer atanıyor

   foo(100)

global Bildirimi
----------------

Bazen bir fonksiyonun global bir değişkeni değiştirmesi istenebilir. Bu durumda yorumlayıcıya bunun açıkça belirtilmesi
gerekir. Bu işlem ``global`` bildirimi ile yapılmaktadır. ``global`` bildiriminin genel biçimi şöyledir:

.. code-block:: text

   global <değişken listesi>

Örneğin:

.. code-block:: python

   global x
   global y, z, k

``global`` bildirimi Python'da aslında bir deyim statüsündedir. Bir fonksiyonun herhangi bir yerine yerleştirilebilir.
Program akışının o noktaya gelmesiyle etki gösterir. Örneğin:

.. code-block:: python

   a = 10

   def foo():
       global a
       a = 20      # global olan a
       print(a)    # global olan a

   foo()
   print(a)        # 20

Burada artık ``foo``'nun içerisindeki ``a`` global olan ``a``'dır. Dolayısıyla ``foo``'nun içerisinde global olan
``a``'ya 20 atanmıştır. ``global`` bildirimi fonksiyon içerisinde bir global değişkenin değerini değiştirmek için
kullanılır. Yoksa global değişkenin değeri değiştirilmeyecekse zaten global değişkenler doğrudan fonksiyonlar içerisinde
kullanılabildiği için bu bildirimi yapmanın bir anlamı kalmamaktadır. Örneğin:

.. code-block:: python

   a = 10

   def foo():
       global a    # geçerli, ancak burada global bildirimine gerek yok

       print(a)    # global olan a

   foo()

Bir fonksiyon içerisinde önce bir global değişken kullanılmışsa artık aynı isimli bir yerel değişken yaratılamaz. Eğer
yaratılmak istenirse bu durum error oluşturur. Örneğin:

.. code-block:: python

   a = 10

   def foo():
       print(a)
       a = 20          # geçersiz! çünkü daha önce aynı isimli global değişken fonksiyonda kullanılmış
       print(a)

   foo()

Fonksiyon içerisinde önce bir global değişken kullanılıp sonra aynı değişkene ilişkin ``global`` bildirimi de yapamayız.
Örneğin:

.. code-block:: python

   a = 10

   def foo():
       print(a)        # global olan a
       global a        # error önce bir global değişken kullanılıp sonra o değişkene ilişkin global bildirimi yapılamaz!
       a = 20
       print(a)

   foo()

C/C++, Java, C# gibi dillerde fonksiyonlar ve metotlar içerisinde ayrıca bloklarla yeni faaliyet alanları
oluşturulabilmektedir. Python'da böyle bir durum söz konusu değildir. Python'da biz ``for`` döngüsü, ``if`` deyimi vs.
içinde bir değişken yarattığımızda o değişkeni bu deyimlerin dışında da kullanabiliriz. Yani Python'da fonksiyonun
içerisindeki bloklar ayrı bir faaliyet alanı belirtmemektedir. Örneğin:

.. code-block:: python

   def foo():
       for i in range(10):
           print(i)
           x = 10

       print(x)        # geçerli
       print(i)        # geçerli

global Bildiriminde Henüz Yaratılmamış Değişken
-----------------------------------------------

``global`` bildiriminde henüz ilgili global değişken yaratılmamış olabilir. Bu durum geçerlidir. Eğer ``global``
bildirimi görüldüğünde global değişken yaratılmadıysa yine de bu bildirim global bir değişkeni belirtir. Ancak bu
bildirim bu değişkenin yaratılmasına yol açmamaktadır.

.. code-block:: python

   def foo():
       global a

       print(a)            # error! henüz global değişken yaratılmadı

   foo()
   print(a)                # error! henüz global değişken yaratılmadı

Eğer ``global`` bildiriminden sonra ilgili değişkene fonksiyonda değer atanırsa gerçekten global değişken de yaratılmış
olmaktadır. Yani ``global`` bildirimi global değişkenin yaratılmasına yol açmaz, ancak ``global`` bildiriminden sonra
fonksiyon içerisinde bu değişkene değer atanırsa global değişken yaratılmış olur. Örneğin:

.. code-block:: python

   def foo():
       global a

       a = 10          # geçerli, global değişken daha önce yaratılmamış olsa bile şimdi yaratılıyor

   foo()
   print(a)            # geçerli 10 değeri ekrana yazdırılacak

Değişken Ömrü, map ve zip Fonksiyonları, İç İçe Fonksiyonlar
============================================================

Değişkenlerin Ömrü
------------------

Bir değişken (nesneyi kastetmiyoruz) programın belli bir aşamasında yaratılır, bir süre faaliyet gösterdikten sonra yok
edilir. Değişkenin bellekte kaldığı zaman aralığına *ömür (duration)* denilmektedir.

- Python'da bir yerel değişken fonksiyon çağrıldıktan sonra akış o değişkene ilk kez değer atandığı noktaya geldiğinde
  yaratılır, akış o fonksiyon bittiğinde değişken otomatik olarak yok edilir. Yani yerel değişkenler fonksiyon
  çağrılmadan bellekte yer kaplamazlar. Fonksiyon bittiğinde de yok edilmiş olurlar. Zaten bir yerel değişkenin
  fonksiyon dışında kullanılamamasının temel nedeni de budur. Örneğin:

  .. code-block:: python

     def foo():
         x = 10
         # ...

     print(x)        # error!

  Burada ``x`` henüz fonksiyon çağrılmadığına göre ya da çağrılıp sonlandığına göre aslında yaşamamaktadır. Bu nedenle
  biz ``x``'i fonksiyonun dışında kullanamayız.

- Fonksiyonların parametre değişkenleri de fonksiyon çağrıldığında yaratılır, fonksiyon sonlandığında otomatik olarak
  yok edilir. Bir fonksiyon çağrıldığında önce parametre değişkenleri yaratılır, sonra argümanlardan parametre
  değişkenlerine atama yapılır, ondan sonra akış fonksiyona aktarılır. Örneğin:

  .. code-block:: python

     def foo(a, b):
         pass

     foo(10, 20)

  Burada fonksiyon çağrıldığında önce ``a`` ve ``b`` yaratılır. Sonra ``a = 10``, ``b = 20`` atamaları yapılır. Sonra da
  programın akışı fonksiyona aktarılır. Fonksiyon sonlandığında da ``a`` ve ``b`` yok edilir.

- Bir global değişken o değişkene ilk kez değer atandığında yaratılır, program sonuna kadar yaşamaya devam eder. Bu
  nedenle global değişkenler her yerden yani fonksiyonlardan da kullanılabilmektedir. Örneğin:

  .. code-block:: python

     x = 10

     def foo():
         print(x)

     print(x)
     foo()

Nesnelerin Ömrü ve Çöp Toplayıcı
--------------------------------

Bir değişkenin ne zaman yaratılıp ne zaman yok edildiğini yukarıda açıkladık. Peki değişkenlerin gösterdikleri nesneler
ne zaman yaratılıp yok edilmektedir? Örneğin:

.. code-block:: python

   x = 10
   x = 20

Burada ``x`` değişkeni yaratılırken aynı zamanda ``int`` bir nesne de yaratılır. Daha sonra ``int`` türü *değiştirilemez
(immutable)* olduğu için yeni bir ``int`` nesnesi yaratılıp ``x`` değişkeni artık o yeni yaratılan ``int`` nesnesini
gösterecektir. Peki eski nesneye ne olacaktır? İşte Python'da *çöp toplayıcı (garbage collector)* denilen mekanizma bir
nesneyi hiçbir değişken göstermiyorsa artık o nesneyi arka planda bellekten silmektedir. Çöp toplama tamamen yorumlayıcı
sistem tarafından yönetilir. Dolayısıyla programcı bu konuda bir şey yapmaz. Örneğin:

.. code-block:: python

   def foo(a):             # bu noktada int nesneyi x ve a gösteriyor
       pass                # fonksiyon bittiğinde a yok edilecek, böylece int nesneyi yalnızca x gösterir
                           # durumda olacaktır.

   def bar():
       x = 10              # bu noktada int nesneyi yalnızca x gösteriyor
       foo(x)
       print(x)            # bu noktada yine int nesnesi yalnızca x gösteriyor

   bar()

Buradaki kod parçasında önce ``bar`` fonksiyonu çağrılmıştır. ``bar`` fonksiyonunun içerisinde yerel ``x`` değişkeni
yaratılmıştır. Bu yerel ``x`` değişkeni içerisinde 10 değeri olan bir ``int`` nesneyi göstermektedir. Sonra ``foo``
fonksiyonu çağrılmış ve bu ``x`` değişkeninin içerisindeki adres ``foo`` fonksiyonunun ``a`` parametre değişkenine
atanmıştır. Artık içerisinde 10 olan ``int`` nesnesini iki değişken gösteriyor durumdadır. ``foo`` bitince ``a``
parametre değişkeni yok edilecektir. Akış ``bar`` fonksiyonuna geri döndüğünde artık yine nesneyi yalnızca ``x``
değişkeni gösteriyor durumdadır. Nihayet ``bar`` da bitince artık ``x`` de yok edilecek ve nesneyi hiçbir değişken
göstermiyor durumda olacaktır. İşte bu durumda yorumlayıcının çöp toplayıcı mekanizması devreye girecek ve çöp haline
gelmiş içerisinde 10 olan nesneyi silecektir.

Aşağıdaki örnekte döngünün her yinelenmesinde yeni bir ``int`` nesne yaratılır, ancak öncekiler çöp toplayıcı tarafından
yok edilir.

.. code-block:: python

   i = 0
   for _ in range(100):
       print(id(i))            # her defasında değişik bir adres yazdırılacaktır
       i += 1

Python standart dokümanlarında çöp toplayıcının kullandığı yöntem ve algoritma açıklanmamıştır. Bu nedenle çöp
toplayıcılar arasında işleyiş bakımından farklılıklar olabilmektedir. CPython gerçekleştirimi *referans sayacı
(reference counting)* temelinde bir çöp toplama mekanizması kullanmaktadır.

map Fonksiyonu
--------------

Python'da çokça kullanılan *built-in* bir fonksiyon da ``map`` isimli fonksiyondur. Bu fonksiyon bizden bir fonksiyonu
ve dolaşılabilir bir nesneyi parametre olarak alır. Bize bir dolaşım (iterator) nesnesi verir. ``map`` fonksiyonunun
verdiği dolaşım nesnesi dolaşıldığında bizim verdiğimiz dolaşılabilir nesnenin elemanları verdiğimiz fonksiyona argüman
yapılıp fonksiyonun geri dönüş değerleri elde edilecektir. Bizim ``map`` fonksiyonuna verdiğimiz fonksiyonun bir
parametresi olmak zorundadır. Örneğin:

.. code-block:: python

   a = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

   def foo(x):
       return x * x

   m = map(foo, a)

   for val in m:
       print(val, end=' ')

Burada biz ``map`` fonksiyonunun verdiği dolaşım nesnesini dolaştığımızda aslında liste içerisindeki sayıların
karelerini elde ederiz. Dolaşım nesnelerinin bir kere dolaşıldığında bittiğini anımsayınız. Programcılar genellikle ara
bir değişken kullanmadan ``map`` fonksiyonunun verdiği nesneyi doğrudan dolaşırlar. Örneğin:

.. code-block:: python

   for val in map(foo, a):
       print(val, end=' ')

.. code-block:: python

   a = [1, 2, 3, 4, 5]

   def square(x):
       return x * x

   iterable = map(square, a)

   x = list(iterable)
   print(x)

   for x in map(square, a):
       print(x, end=' ')

Aşağıdaki örnekte isimlerin karakter uzunlukları elde edilmektedir.

.. code-block:: python

   names = ['ali', 'veli', 'selami', 'ayşe', 'fatma']

   for x in map(len, names):
       print(x, end=' ')

Aşağıdaki örnekte yazı içerisindeki sayılar toplanmaktadır.

.. code-block:: python

   s = '1 2 3 4 5'

   total = 0
   for x in map(int, s.split()):
       total += x

   print(total)

Built-in ``sum`` fonksiyonu dolaşılabilir bir nesne alıp onun tüm elemanlarının toplamına geri dönmektedir. O halde
yukarıdaki örneği daha kompakt bir biçimde aşağıdaki gibi oluşturabiliriz.

.. code-block:: python

   s = '1 2 3 4 5'

   total = sum(map(int, s.split()))
   print(total)

Built-in ``max`` ve ``min`` fonksiyonları bizden dolaşılabilir bir nesne alıp onların en büyük ve en küçük elemanlarını
verir. Aşağıdaki örnekte en uzun ismin karakter uzunluğu elde edilmiştir.

.. code-block:: python

   names = ['ali', 'veli', 'selami', 'ayşe', 'fatma']

   result = max(map(len, names))
   print(result)

Tabii ``map`` fonksiyonunun birinci parametresi bir metot da olabilir. Ancak metotlar tek başına kullanılamazlar.
Metotlar ancak ilişkin oldukları sınıf türünden bir değişkenle ``.`` operatörü ile kullanılabilirler. Bu durumda ``map``
fonksiyonunun birinci parametresine metot vereceksek metodu isimle değil ``<değişken>.<metot>`` biçiminde vermeliyiz.
Örneğin:

.. code-block:: python

   d = {'ali': 1, 'veli': 2, 'selami': 3, 'ayşe': 4, 'fatma': 5}

   names = ['ali', 'selami', 'ayşe', 'güray', 'fatma', 'veli', 'can']

   for x in map(d.get, names):
       print(x, end=' ')

Burada ``names`` listesi içerisindeki her bir isim ``d.get`` metoduna sokulacak ve oradan elde edilen değerler dolaşım
sırasında elde edilecektir. Örneğin:

.. code-block:: python

   s = 'ankara'

   result = list(map(s.count, s))
   print(result)

Burada yazının her karakterinin yazıda kaç tane olduğuna ilişkin bir liste elde edilmektedir.

.. code-block:: python

   d = {'ali': 1, 'veli': 2, 'selami': 3, 'ayşe': 4, 'fatma': 5}

   names = ['ali', 'selami', 'ayşe', 'güray', 'fatma', 'veli', 'can']

   for x in map(d.get, names):
       print(x, end=' ')

map Fonksiyonuna Birden Fazla Dolaşılabilir Nesne Verilmesi
-----------------------------------------------------------

Aslında ``map`` fonksiyonu birden fazla dolaşılabilir nesne alabilmektedir. Bu durumda bu dolaşılabilir nesnelerin
karşılıklı elemanları birinci parametresiyle verilen fonksiyona parametre olarak aktarılır. Yani ``map`` fonksiyonuna
biz kaç tane dolaşılabilir nesne verirsek birinci parametre ile geçirdiğimiz fonksiyonun o kadar parametresi olmak
zorundadır. Yine ``map`` fonksiyonu bize fonksiyonun geri dönüş değerine ilişkin dolaşım nesnesi vermektedir.

.. code-block:: python

   a = [1, 2, 3, 4, 5]
   b = [10, 20, 30, 40, 50]
   c = [100, 200, 300, 400, 500]

   def foo(a, b, c):
       return a + b + c

   iterable = map(foo, a, b, c)
   for x in iterable:
       print(x)

``map`` fonksiyonuna birden fazla dolaşılabilir nesne geçirdiğimizde bunların eleman sayısı aynı olmak zorunda değildir.
Bunlardan herhangi birinde sona gelindiğinde tüm dolaşım sonlandırılır. Aşağıdaki örnekte yalnızca iki dolaşım
yapılacaktır.

.. code-block:: python

   a = [1, 2, 3, 4, 5]
   b = [10, 20]
   c = [100, 200, 300, 400, 500]

   def foo(a, b, c):
       return a + b + c

   iterable = map(foo, a, b, c)
   for x in iterable:
       print(x)

Tabii burada ``map`` fonksiyonuna geçirdiğimiz fonksiyonun da parametresi ``*``'lı olabilir.

.. code-block:: python

   def foo(*a):
       return sum(a)

   a = [2, 4, 6, 8]
   b = [1, 3, 9, 5]
   c = [3, 6, 9, 12]

   result = list(map(foo, a, b, c))
   print(result)           # [6, 13, 24, 25]

zip Fonksiyonu
--------------

Çok kullanılan built-in fonksiyonlardan biri de ``zip`` isimli fonksiyondur. Fonksiyonun parametrik yapısı şöyledir:

.. code-block:: python

   def zip(*iterables):
       pass

Yani fonksiyon istenildiği kadar çok dolaşılabilir nesneyi parametre olarak alabilmektedir. Başka bir deyişle ``zip``
fonksiyonu birden fazla argümanla kullanılabilir. Ancak argümanların hepsinin dolaşılabilir nesneler olması gerekir.

``zip`` fonksiyonu bizden dolaşılabilir nesneleri alır ve bize geri dönüş değeri olarak bir dolaşım nesnesi verir.
``zip`` fonksiyonunun geri döndürdüğü dolaşım nesnesini dolaştığımızda demetler elde ederiz. Öyle demetler elde ederiz
ki bu demetin elemanları bizim ``zip`` fonksiyonuna verdiğimiz dolaşılabilir nesnenin karşılıklı elemanlarıdır. Örneğin:

.. code-block:: python

   a = ['ali', 'veli', 'selami']
   b = [10, 20, 30]
   c = [5.2, 3.8, 4.6]

   z = zip(a, b, c)

   for t in z:
       print(t)

Burada ``z`` nesnesi her dolaşıldığında üç elemanlı aşağıdaki demetler elde edilecektir:

.. code-block:: text

   ('ali', 10, 5.2)
   ('veli', 20, 3.8)
   ('selami', 30, 4.6)

Tabii yine genellikle programcılar ara değişken kullanmadan doğrudan ``zip`` fonksiyonunu çağırırlar. Örneğin:

.. code-block:: python

   for t in zip(a, b, c):
       print(t)

.. code-block:: python

   a = ['ali', 'veli', 'selami']
   b = [10, 20, 30]
   c = [5.2, 3.8, 4.6]

   z = zip(a, b, c)

   for t in z:
       print(t)

``zip`` fonksiyonuna verdiğimiz dolaşılabilir nesnelerin uzunlukları aynı olmak zorunda değildir. En kısa nesne
bittiğinde dolaşım biter. Aşağıdaki örnekte en kısa nesne 3 eleman uzunlukta olduğuna göre dolaşım üç kere devam
edecektir.

.. code-block:: python

   a = ['ali', 'veli', 'selami', 'ayşe', 'fatma']
   b = [10, 20, 30]
   c = [5.2, 3.8, 4.6, 5.8, 9.6]

   for t in zip(a, b, c):
       print(t)

Tabii biz ``zip`` fonksiyonunun bize verdiği dolaşılabilir nesneyi dolaşırken açım işlemi (unpacking) de yapabiliriz.

Örneğin:

.. code-block:: python

   for x, y, z in zip(a, b, c):
       pass

.. code-block:: python

   a = ['ali', 'veli', 'selami', 'ayşe', 'fatma']
   b = [10, 20, 30, 40, 50]
   c = [5.2, 3.8, 4.6, 5.8, 9.6, 3.4, 10.2]

   for x, y, z in zip(a, b, c):
       print(x, y, z)

zip ile Sözlük Oluşturma
------------------------

Sözlük yaratırken kullandığımız ``dict`` fonksiyonuna biz iki elemanlı dolaşılabilir nesnelerden oluşan dolaşılabilir
nesne verebiliyorduk. Bu durumda ``dict`` fonksiyonu ilk elemanı anahtar ikinci elemanı değer olan bir sözlük
oluşturuyordu. O halde biz ``zip`` fonksiyonundan faydalanarak paralel iki listenin karşılıklı elemanlarından sözlük
yapabiliriz. Örneğin:

.. code-block:: python

   students = ['Ahmet', 'Ayşe', 'Mehmet', 'Fatma']
   grades = [85, 90, 78, 92]

   d = dict(zip(students, grades))
   print(d)        # {'Ahmet': 85, 'Ayşe': 90, 'Mehmet': 78, 'Fatma': 92}

.. code-block:: python

   students = ['Ahmet', 'Ayşe', 'Mehmet', 'Fatma']
   grades = [85, 90, 78, 92]

   d = dict(zip(students, grades))
   print(d)        # {'Ahmet': 85, 'Ayşe': 90, 'Mehmet': 78, 'Fatma': 92}

unzip İşlemi
------------

``zip`` yapılmış bir nesneyi unzip yapabiliriz. Aslında bunun için de yine ``zip`` fonksiyonunun kendisi
kullanılmaktadır. Şöyle ki, ``zip`` fonksiyonu bize ``z`` isimli bir dolaşım nesnesi vermiş olsun. Şimdi biz bu dolaşım
nesnesini her dolaştığımızda aslında demetler elde ederiz. O zaman biz ``zip(*z)`` çağrısını yaptığımızda bu demetleri
sanki ``zip`` fonksiyonunun argümanları yapmış gibi oluruz. Buradan bize verilen dolaşım nesnesi dolaşıldığında eski
değerler elde edilecektir. Örneğin:

.. code-block:: python

   a = [1, 2, 3, 4, 5]
   b = ['ali', 'veli', 'selami', 'ayşe', 'fatma']
   c = [1.1, 2.2, 3.3, 4.4, 5.5]

   z = zip(a, b, c)
   x, y, z = zip(*z)
   print(x, y, z)

Burada aslında ikinci fonksiyonu şöyle çağrılmış gibi olacaktır:

.. code-block:: python

   x, y, z = zip((1, 'ali', 1.1), (2, 'veli', 2.2), (3, 'selami', 3.3), (4, 'ayşe', 4.4), (5, 'fatma', 5.5))

Bu durumda ``zip`` fonksiyonu aslında birinci elemanlardan, ikinci elemanlardan ve üçüncü elemanlardan oluşan demetleri
veren bir dolaşım nesnesi verecektir. Açım işleminde dolaşılabilir nesnelerin kullanıldığını anımsayınız. Bu durumda
``x``, ``y`` ve ``z`` başlangıçtaki elemanlardan oluşan demet haline gelecektir.

.. code-block:: python

   a = [1, 2, 3, 4, 5]
   b = ['ali', 'veli', 'selami', 'ayşe', 'fatma']
   c = [1.1, 2.2, 3.3, 4.4, 5.5]

   z = zip(a, b, c)
   x, y, z = zip(*z)
   print(x, y, z)

Yukarıdaki unzip işleminin daha iyi anlaşılması için aşağıdaki örneği inceleyiniz.

.. code-block:: python

   a = [(10, 'ali'), (20, 'veli'), (30, 'selami')]

   result = zip(*a)
   for t in result:
       print(t)

   # yukarıdakinin eşdeğeri

   result = zip((10, 'ali'), (20, 'veli'), (30, 'selami'))
   for t in result:
       print(t)

Tabii biz ``zip`` fonksiyonu ile unzip yaparak elde ettiğimiz demetleri de açabiliriz. Örneğin:

.. code-block:: python

   a = [(10, 'ali'), (20, 'veli'), (30, 'selami'), (40, 'ayşe'), (50, 'fatma')]

   x, y = zip(*a)

Burada biz ``zip(*a)`` işleminde iki elemanlı dolaşılabilir bir nesne elde etmiş olduk. Her türlü dolaşılabilir nesneyi
açabildiğimizi (unpacking) anımsayınız. O halde bu işlemden ayrıştırılmış iki ayrı demet elde edilecektir.

.. code-block:: python

   a = [(10, 'ali'), (20, 'veli'), (30, 'selami'), (40, 'ayşe'), (50, 'fatma')]

   x, y = zip(*a)
   print(x)                # (10, 20, 30, 40, 50)
   print(y)                # ('ali', 'veli', 'selami', 'ayşe', 'fatma')

Aşağıdaki örnekte önce liste ``enumerate`` fonksiyonuna sokulmuş sonra oradan elde edilen dolaşılabilir nesne ``zip``
fonksiyonuna ``*``'lı argüman olarak verilmiştir. Nasıl bir sonuç elde edildiğine dikkat ediniz.

.. code-block:: python

   a = ['ali', 'veli', 'selami', 'ayşe', 'fatma']

   for t in zip(*enumerate(a)):
       print(t)

Sözlük Sözlüğü Örneği
---------------------

Aşağıdaki gibi bir soruyu geldiğimiz noktaya kadarki konuları kullanarak çözmeye çalışalım.

Elimizde aşağıdaki gibi üç liste olsun:

.. code-block:: python

   products = ['Elma', 'Portakal', 'Armut', 'Muz', 'Kiraz']
   prices = [15, 10, 12, 20, 30]
   stocks = [50, 30, 20, 60, 40]

Amacımız da şöyle bir sözlük sözlüğü oluşturmak olsun:

.. code-block:: text

   {'Elma': {'fiyat': 15, 'stok': 50}, 'Portakal': {'fiyat': 10, 'stok': 30}, 'Armut': {'fiyat': 12, 'stok': 20},
   'Muz': {'fiyat': 20, 'stok': 60}, 'Kiraz': {'fiyat': 30, 'stok': 40}}

Soru aşağıdaki gibi çözülebilir.

.. code-block:: python

   products = ['Elma', 'Portakal', 'Armut', 'Muz', 'Kiraz']
   prices = [15, 10, 12, 20, 30]
   stocks = [50, 30, 20, 60, 40]

   ps = []
   for f, s in zip(prices, stocks):
        ps.append(dict(fiyat=f, stok=s))

   result = dict(zip(products, ps))
   print(result)

İç İçe (Nested) Fonksiyonlar
----------------------------

Python'da iç içe (nested) fonksiyon tanımlamaları yapılabilmektedir. Örneğin:

.. code-block:: python

   def foo():
       ...
       def bar():
          ...
       ...

Tabii iç fonksiyonun içerisinde de başka bir fonksiyon tanımlanabilir. Bu tür durumlarda iç fonksiyon ismi yerel bir
değişken olmaktadır. Dolayısıyla iç fonksiyon ancak dıştaki fonksiyonun içerisinden çağrılabilir.

Aşağıdaki örnekte biz ``bar`` fonksiyonunu ancak ``foo`` fonksiyonunun içerisinde ve ``bar`` tanımlandıktan sonra
çağırabiliriz. ``bar`` fonksiyonunu dışarıdan çağıramayız:

.. code-block:: python

   def foo():
       print('foo')
       def bar():
           print('bar')
       bar()

Burada ``bar`` ismi ``foo`` fonksiyonunun bir yerel değişkeni gibidir. Yani ``bar`` ismini ancak biz ``foo`` içerisinde
kullanabiliriz.

.. code-block:: python

   def foo():
       print('foo')
       def bar():
           print('bar')
       bar()

   foo()

Eğer bir fonksiyon genel değil de yalnızca başka bir fonksiyonun yazımı için oluşturuluyorsa bu fonksiyonu asıl
fonksiyonun iç fonksiyonu olarak tanımlamak iyi bir tekniktir. Çünkü dışarıdaki fonksiyonlar herkesin ilgisini çeker.
Halbuki iç fonksiyonlar dışarıdan kullanılamayacağından dolayı zaten kişilerin ilgisini çekmez. Dolayısıyla onların
kafalarını karıştırmaz. Örneğin 2'den parametresiyle belirtilen sayıya kadar asal sayıları bir listede toplayan bir
fonksiyon yazmak isteyelim. Bu fonksiyon sayının asal olup olmadığını test eden ``isprime`` gibi bir fonksiyonu
kullanıyor olsun. Bu ``isprime`` fonksiyonu dışarıyı ilgilendiren bir fonksiyon değilse bir iç fonksiyon olarak
yazılabilir. İşte bir fonksiyon yalnızca başka bir fonksiyonun yazımında kullanılmak için oluşturuluyor ise onu iç
fonksiyon yapmak iyi bir tekniktir. Tabii iç bir fonksiyonu onun dışındaki fonksiyon içerisinde kullanmadıktan sonra onu
tanımlamanın da bir anlamı yoktur.

.. code-block:: python

   import math

   def getprimes(n):
       def isprime(val):
           if val % 2 == 0:
               return val == 2
           for i in range(3, int(math.sqrt(val)) + 1, 2):
               if val % i == 0:
                   return False
           return True

       result = []
       for i in range(2, n):
           if isprime(i):
               result.append(i)
       return result

   a = getprimes(100)
   print(a)

İç bir fonksiyon dış fonksiyonun o ana kadar yaratılmış olan yerel değişkenlerini kullanabilir. Ancak dış fonksiyon iç
fonksiyonun yerel değişkenlerini kullanamaz. Örneğin:

.. code-block:: python

   def foo():
       a = 10
       def bar():
           print(a)            # 10
           b = 20
           print(b)            # 20
       bar()

   foo()

Burada ``bar`` fonksiyonu ``foo`` fonksiyonunun ``a`` yerel değişkenini kullanmıştır.

.. code-block:: python

   def foo():
       a = 10
       def bar():
           print(a)            # 10
           b = 20
           print(b)            # 20
       bar()

   foo()

Tabii Python'da isim araması fonksiyon çağrılıp akış ilgili noktaya geldiğinde yapıldığına göre dış fonksiyonun yerel
değişkeni iç fonksiyondan sonra da oluşturulmuş olsa eğer çağrılma sırasında bu yerel değişken yaratılmışsa iç fonksiyon
içerisinden kullanılabilir. Örneğin:

.. code-block:: python

   def foo():
       a = 10
       def bar():
           print(a)            # 10
           print(b)            # 20
       b = 20
       bar()

Burada ``bar`` fonksiyonu çağrıldığında ``foo`` fonksiyonunun ``b`` yerel değişkeni de yaratılmış durumda olacaktır.
Dolayısıyla ``bar`` çağrımında bir sorun oluşmayacaktır.

.. code-block:: python

   def foo():
       a = 10
       def bar():
           print(a)            # 10
           print(b)            # 20
       b = 20
       bar()

İç bir fonksiyon içerisinde dış fonksiyonun yerel değişkeni ile aynı isimli bir değişkene atama yaptığımızda biz dış
fonksiyonun yerel değişkenini değiştirmiş olmayız. İç fonksiyonda yeni bir yerel değişken yaratmış oluruz. Örneğin:

.. code-block:: python

   def foo():
       a = 10
       def bar():
           a = 20          # bar'a ilişkin yeni bir yerel a oluşturulmaktadır
           print(a)        # 20
       bar()
       print(a)            # foo'nun yerel a'sı, 10

Burada ``bar`` içerisindeki ``a`` değişkenine atama yapıldığında üst fonksiyon olan ``foo`` fonksiyonunun yerel ``a``
değişkenine atama yapılmamaktadır. ``bar`` içerisinde yeni bir yerel ``a`` değişkeni yaratılıp ona atama yapılmaktadır.

.. code-block:: python

   def foo():
       a = 10
       def bar():
           a = 20          # bar'a ilişkin yeni bir yerel a oluşturulmaktadır
           print(a)        # 20
       bar()
       print(a)            # foo'nun yerel a'sı, 10

   foo()

İç fonksiyonun da iç fonksiyonu olabilir. Bu durumda iç fonksiyon tüm dış fonksiyonların yerel değişkenlerini
kullanabilir. Örneğin:

.. code-block:: python

   def foo():
       a = 10
       def bar():
           b = 20
           def tar():
               print(a, b)     # 10, 20
           tar()
       bar()

   foo()

Burada ``foo`` fonksiyonu ``bar`` fonksiyonunu, ``bar`` fonksiyonu da ``tar`` fonksiyonunu çağırmıştır.

nonlocal Bildirimi
------------------

İç fonksiyonun dış fonksiyonun yerel değişkenini değiştirebilmesi için ``nonlocal`` bildiriminin yapılması gerekir.
``nonlocal`` bildiriminin genel biçimi şöyledir:

.. code-block:: text

   nonlocal <değişken listesi>;

Örneğin:

.. code-block:: python

   def foo():
       a = 10
       def bar():
           nonlocal a
           a = 20          # buradaki a foo'nun a'sı
           print(a)        # foo'nun a'sı, 20
       bar()
       print(a)            # foo'nun a'sı, 20

   foo()

.. code-block:: python

   def foo():
       a = 10
       def bar():
           nonlocal a

           a = 20          # buradaki a foo'nun a'sı
           print(a)        # foo'nun a'sı, 20
       bar()
       print(a)            # foo'nun a'sı, 20

   foo()

Tabii iç fonksiyonun da iç fonksiyonu olabilir. Bu durumda ``nonlocal`` bildirimi benzer biçimde etki gösterir.

.. code-block:: python

   def foo():
       a = 10
       def bar():
           nonlocal a
           def tar():
               nonlocal a

               a = 20      # foo'nun a'sı
               print(a)    # foo'nun a'sı yazdırılıyor, 20
           tar()
           print(a)        # foo'nun a'sı yazdırılıyor, 20
       bar()
       print(a)            # foo'nun a'sı yazdırılıyor, 20

   foo()

``nonlocal`` bildirimi ile belirtilen ismin aranması içten dışa doğru yapılmaktadır. Dolayısıyla ``nonlocal`` bildirimi
için bildirilen değişkenin hemen dış fonksiyonda bulunuyor olması gerekmez. Daha dış bir fonksiyonda da bulunabilir.
Tabii global değişkenler ``nonlocal`` ile bildirilemezler.

.. code-block:: python

   def foo():
       a = 10
       def bar():
           def tar():
               nonlocal a    # bar'da a olmadığı için foo'nun a'sı

               a = 20
           tar()
       bar()
       print(a)                # foo'nun a'sı yazdırılıyor, 20

   foo()

Anımsanacağı gibi ``global`` bildirimi fonksiyon içerisinde henüz global değişken yaratılmamış olsa bile
yapılabiliyordu. Ancak ``nonlocal`` bildirimi için durum böyle değildir. ``nonlocal`` bildirimi ile bildirilen değişken
dıştaki herhangi bir fonksiyonda bulunamazsa bu durum iç fonksiyon çağrıldığında error oluşturur. Örneğin:

.. code-block:: python

   def foo():
       def bar():
           nonlocal a          # error! dış fonksiyonda a yok!

           a = 10
       bar()

   foo()

``nonlocal`` bildiriminde bildirilen değişken dış fonksiyonların yerel değişkeni olarak aranır. Bu aramada global
değişkenlere bakılmaz. Örneğin:

.. code-block:: python

   a = 10
   def foo():
       def bar():
           nonlocal a          # error! dış fonksiyonda yerel a yok! global bir a'nın olması önemli değil

           a = 10
       bar()
   foo()

Dış fonksiyonda aynı isimli değişken ``global`` bildirimi ile bildirilmiş olsa bile ``nonlocal`` bildirimi bu değişkeni
görmez. Çünkü ``global`` bildirimi de hiçbir zaman yerel bir değişkene ilişkin değildir.

.. code-block:: python

   a = 10
   def foo():
       global a
       def bar():
           nonlocal a          # error! dış fonksiyonda yerel a yok! global bir a'nın olması önemli değil

           a = 10
       bar()
   foo()

Modüllerde Global Değişkenler, globals ve locals Fonksiyonları, İçlemler
========================================================================

Modüllerin İsim Alanları
------------------------

Tabii her modülün global değişkenleri o modüle özgüdür. Yani her modül kendi içerisinde farklı bir isim alanı (name
space) oluşturmaktadır. Bu nedenle farklı modüllerdeki aynı isimli global değişkenler (fonksiyon isimleri de birer
global değişkendir) birbirlerine karışmazlar. Aşağıdaki örnekte ``sample.py`` modülünde, ``a.py`` modülünde ve ``b.py``
modülünde aynı isimli ``x`` global değişkeni oluşturulmuştur. ``a.py`` ve ``b.py`` modülü ``sample.py`` modülünden
import edilerek bu global değişkenler kullanılmıştır. Bu örnekten de görüleceği gibi ``a.py`` modülündeki ``x``
değişkeni ile ``b.py`` modülündeki ``x`` değişkeni ve ``sample.py`` modülündeki ``x`` değişkeni aynı isimli olmalarına
karşın farklı değişkenlerdir. Ayrıca bu örnekte ``a.py`` modülünde ve ``b.py`` modülünde ``foo`` isminde iki ayrı
fonksiyon da bulundurulmuştur. Bu fonksiyonlar kendi modüllerindeki ``x`` global değişkenlerini kullanmaktadır.

.. code-block:: python

   # sample.py

   import a
   import b

   x = 10

   print(x)                # 10
   print(a.x)              # 20
   print(b.x)              # 30

   a.foo()                 # 20
   b.foo()                 # 30

   x = 100
   a.x = 200
   b.x = 300

   print(x)                # 100
   print(a.x)              # 200
   print(b.x)              # 300

   a.foo()                 # 200
   b.foo()                 # 300

.. code-block:: python

   # a.py

   x = 20

   def foo():
       print(x)

.. code-block:: python

   # b.py

   x = 30

   def foo():
       print(x)

from import ile Değişken Import Edilmesi
----------------------------------------

``util`` modülünde ``int`` türden bir ``x`` değişkeni olduğunu varsayalım. Onu aşağıdaki gibi ``from import`` deyimiyle
import etmiş olalım:

.. code-block:: python

   from util import x

Bu işlemin tamamen eşdeğeri şöyledir:

.. code-block:: python

   import util
   x = util.x
   del util

Bu durumda:

.. code-block:: python

   from util import x

deyiminde ``x`` bu modüldeki bir değişkendir. Ancak bu modüldeki ``x`` değişkeni ``util`` modülündeki ``x`` değişkeni
ile aynı ``int`` nesneyi göstermektedir. Biz bu işlemden sonra bu modüldeki ``x``'i değiştirirsek ``int`` türü
değiştirilemez bir tür olduğu için ``util`` modülündeki ``x`` değişkeni eski nesneyi göstermeye devam edecektir.
Örneğin:

.. code-block:: python

   from util import x

   print(x)        # util modülündeki x'in gösterdiği yerdeki nesnenin değerini yazdırıyor

   x = 100

   print(x)        # x artık util modülündeki x'in gösterdiği nesneyi göstermiyor

   import util

   print(util.x)   # util modülündeki x

Tabii ``from import`` deyimi ile import ettiğimiz değişken değiştirilebilir bir nesneye ilişkin ise bu durumda gerçekten
o nesne üzerinde yapılan değişiklik o modüldeki nesneyi etkileyecektir. Örneğin:

.. code-block:: python

   # util.py

   x = [1, 2, 3, 4, 5]

   # sample.py

   from util import x

   print(x)         #  [1, 2, 3, 4, 5]

   x[0] = 100

   import util

   print(util.x)      # [100, 2, 3, 4, 5]

Yerel Düzeyde import
--------------------

Bir modül yerel düzeyde import edildiğinde her ne kadar modül değişkenini yalnızca o fonksiyonda kullanabiliyor olsa da
import işlemi kalıcı bir biçimde yapılmaktadır. Yani biz bu fonksiyonu birden fazla kez çağırdığımızda da toplamda
aslında bir kez import işlemi yapılmaktadır. Zaten modül nesnesi de toplamda yalnızca bir kez ve bir tane
oluşturulmaktadır.

Aşağıdaki örnekte ``sample.py`` modülü içerisindeki ``foo`` fonksiyonunda ``util.py`` modülü import edilmiştir. Bu
``foo`` fonksiyonu içerisinde modül değişkeninin ``id``'si yazdırıldığında hep aynı değer görülecektir. Modül dışardan
import edildiğinde de modül değişkeninin ``id``'si aynı değere sahip olacaktır. Buradaki ``util`` modülünün içindeki
deyimlerin toplamda yalnızca bir kez çalıştırıldığına da dikkat ediniz.

.. code-block:: python

   # sample.py

   def foo():
       import util

       util.x = 200
       print(id(util))

   foo()
   foo()

   import util

   print(id(util))

   # util.py

   print('utility')

   x = 10

globals Fonksiyonu
------------------

Python'da ``globals`` isimli built-in fonksiyon o andaki o modüldeki tüm global değişkenleri bir sözlük nesnesi
biçiminde bize verir. Sözlüğün anahtarları global değişkenlerin isimlerinden değerleri ise onların değerlerinden oluşur.
``globals`` fonksiyonu ile global değişkenleri elde ettiğinizde sizin yaratmadığınız başka değişkenleri de görürseniz
şaşırmayınız. Örneğin biz daha önce ``__name__`` isimli global değişkenin yorumlayıcı tarafından oluşturulduğunu
görmüştük. Benzer biçimde bütün built-in değişkenler ``__builtins__`` isimli bir global sözlük nesnesi içerisinde
bulunmaktadır.

.. code-block:: python

   a = 10
   name = 'ali'

   def foo():
       pass

   g = globals()
   print(g)
   print(list(g))      # ['__name__', '__file__', '__nonzero__', '__builtins__', 'a', 'name', 'foo', 'g']

``globals`` fonksiyonuyla elde etmiş olduğumuz sözlüğe eleman ekleyerek yeni global değişkenleri bu yolla
oluşturabiliriz. Yorumlayıcı da zaten bütün global değişkenleri aslında kendi içerisinde bir sözlükte tutmaktadır. Zaten
``globals`` fonksiyonu da yorumlayıcının global değişkenleri tutmak için kullandığı sözlüğü bize vermektedir.

.. code-block:: python

   a = 10
   g = globals()
   g['b'] = 20
   print(b)        # 20
   print(a)        # 10

locals Fonksiyonu
-----------------

``globals`` fonksiyonuna benzeyen ``locals`` isimli bir built-in fonksiyon daha vardır. ``locals`` fonksiyonu hangi
fonksiyon içerisinde çağrılmışsa o fonksiyonun çağrılma noktasına kadar yaratılmış olan yerel değişkenlerini bir sözlük
olarak vermektedir. ``locals`` fonksiyonu global düzeyde çağrılırsa tamamen ``globals`` fonksiyonu çağrılmış gibi etki
göstermektedir.

.. code-block:: python

   a = 10

   def foo():
       b = 20
       d = locals()
       print(d)            # {'b': 20}
       print(list(d))      # ['b']

   foo()

İçteki fonksiyonun dıştaki fonksiyonun yerel değişkenlerini kullanabildiğini anımsayınız. Ancak ``locals`` fonksiyonu iç
bir fonksiyonda çağrıldığında yalnızca kendi fonksiyonunun yerel değişkenlerini verir.

.. code-block:: python

   def foo():
       a = 10
       def bar():
            b = 20
            d = locals()
            print(d)           # {'b': 20}

       bar()

   foo()

``locals`` fonksiyonu ile elde edilen sözlüğe bir ekleme yapıldığında gerçekten de sözlüğe ekleme yapılmış olur. Ancak
eklenen isim yerel değişken olarak kullanılamaz. Bu durum ``globals`` fonksiyonundaki duruma bu bakımdan
benzememektedir.

.. code-block:: python

   def foo():
       a = 10
       d = locals()
       print(d)            # {'a': 10}
       d['b'] = 20
       print(d)            # {'a': 10, 'b': 20}
       print(b)            # error! b eklenmiş olsa da bu biçimde kullanılamaz!

   foo()

İçlemler (Comprehensions)
-------------------------

Daha önceden de belirttiğimiz gibi *fonksiyonel programlama modeli (functional programming paradigm)* bir fonksiyonun
çıktısının başka bir fonksiyona girdi yapılması, onun çıktısının başka bir fonksiyona girdi yapılması biçiminde formül
yazar gibi tek bir satırda pek çok şeyin yapılabildiği programlama modelidir. Artık klasik programlama dillerine de
çeşitli yoğunlukta fonksiyonel modeli destekleyebilecek özellikler eklenmiştir. İşte Python'da *içlemler
(comprehensions)* konusu da fonksiyonel programlama modelini desteklemek amacıyla dile eklenmiş olan bir özelliktir.
Python'daki içlemlere benzer öğeler bazı programlama dillerinde değişik biçimlerde bulunabilmektedir. Ancak C, C++, Java
ve C# gibi yaygın kullanılan programlama dillerinin çoğunda içlemlere benzer öğeler yoktur. Biz bu bölümde Python'da
içlemler konusunu ele alacağız. (*Comprehension* sözcüğü İngilizce çeşitli anlamlara gelmektedir. Matematikte buna
Türkçe *içlem* de denildiği için biz bu terimin Türkçe karşılığı olarak *içlem* sözcüğünü tercih ediyoruz.)

İçlem Türleri
-------------

İçlemler üçe ayrılmaktadır:

1) Liste içlemleri (list comprehensions)
2) Küme içlemleri (set comprehensions)
3) Sözlük içlemleri (dictionary comprehensions)

Eğer içlemden bir liste elde ediliyorsa buna *liste içlemi*, küme elde ediliyorsa buna *küme içlemi*, sözlük elde
ediliyorsa buna da *sözlük içlemi* denilmektedir. Demet içlemi biçiminde bir özellik yoktur. Ancak diğer içlemlere
benzer sentaks demetlerde kullanılırsa bu tamamen farklı bir anlama gelmektedir. Buna *üretici ifadeler (generator
expressions)* denilmektedir.

Liste İçlemleri
---------------

İçlemlerin genel biçimleri birbirine çok benzemektedir. Liste içlemlerinin genel biçimi şöyledir:

.. code-block:: text

   [<ifade> for <değişken> in <dolaşılabilir nesne> [if koşul] ]

Burada en dışta bulunan köşeli parantezler liste oluştururken kullanılan köşeli parantezlerdir. Yani sentaksa dahildir.
En çok karşılaşılan biçim köşeli parantez içerisinde bir ifade ve onun yanında bir ``for`` döngüsünün bulunduğu
biçimdir.

Örneğin:

.. code-block:: python

   x = [i * i for i in range(10)]

İçlemin çalışma mekanizması oldukça basittir. ``for`` döngüsünün her yinelenmesinden sonra ``for`` döngüsünün solundaki
ifade çalıştırılır. Bu ifadenin değeri bir listeye eklenir. Böylece ``for`` döngüsü her çalıştırıldığında listeye yeni
bir eleman eklenmiş olacaktır. İçlemden de sonuç olarak bu liste elde edilmektedir. Örneğin:

.. code-block:: python

   a = [i * i for i in range(10)]
   print(a)

Burada ``for`` döngüsünden sırasıyla 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 değerleri ``i`` olarak elde edilir. Her değer elde
edildiğinde soldaki ``i * i`` ifadesi çalıştırılıp bu değerler bir listede biriktirilirse sonuçta ``[0, 1, 4, 9, 16, 25,
36, 49, 64, 81]`` biçiminde bir liste oluşturulacaktır. Aşağıdaki içleme dikkat ediniz:

.. code-block:: python

   x = [ifade for i in iterable]

Bunun eşdeğeri şöyledir:

.. code-block:: python

   temp = []
   for i in iterable:
       temp.append(ifade)

Örneğin:

.. code-block:: python

   a = [i * i for i in range(10)]
   print(a)

Bu işlemin eşdeğeri şöyledir:

.. code-block:: python

   temp = []
   for i in range(10):
       temp.append(i * i)
   a = temp
   print(a)

Her ne kadar yukarıdaki iki ifade eşdeğer gibi gözükse de içlemler genel olarak daha hızlı olma eğilimindedir. Çünkü
içlemler genellikle daha temel düzeyde ve tek bir operasyon biçiminde yapılmaktadır.

Tabii içlemler aslında hızdan ziyade kompakt bir görünüm sağladıkları için kullanılmaktadır. İçlemler bir ifade
(expression) durumundadır. Dolayısıyla başka ifadelerin içerisinde kullanılabilirler. Örneğin:

.. code-block:: python

   total = sum([i * i for i in range(10)])
   print(total)

Burada 10'a kadar sayıların karelerinin toplamı bulunmuştur. Eğer içlemler olmasaydı bu ifadeyi bu kadar kompakt
yazamazdık.

Tabii aslında ``for`` döngüsünün solundaki ifadenin döngü değişkeni ile ilgili olması zorunluluk değildir. Örneğin:

.. code-block:: python

   a = [100 for i in range(10)]
   print(a)                            # [100, 100, 100, 100, 100, 100, 100, 100, 100, 100]

Örneğin:

.. code-block:: python

   names = ['ali', 'veli', 'selami', 'ayşe', 'fatma']
   names_len = [len(name) for name in names]
   print(names_len)

Burada biz isimlerin karakter uzunluklarından oluşan bir liste elde etmiş olduk. Örneğin:

.. code-block:: python

   names = ['ali', 'veli', 'selami', 'ayşe', 'fatma']
   print(*[len(name) for name in names])

Burada biz tek hamlede isimlerin uzunluklarını ekrana yazdırdık.

.. code-block:: python

   names = ['ali', 'veli', 'selami', 'ayşe', 'fatma']

   names_len = [len(name) for name in names]
   print(names_len)

   print(*[len(name) for name in names])

Liste içlemleriyle yapılmak istenen şeylerin bir bölümü ``map`` fonksiyonuyla da yapılabilir. Liste içlemleri bize ürün
olarak liste vermektedir. Halbuki ``map`` fonksiyonu bize ürün olarak dolaşılabilir bir nesne verir. Tabii biz ``map``
fonksiyonunun çıktısını ``list`` fonksiyonuna sokarak bir liste elde edebiliriz. Örneğin:

.. code-block:: python

   names = ['ali', 'veli', 'selami', 'ayşe', 'fatma']
   x = list(map(len, ['ali', 'veli', 'selami', 'ayşe', 'fatma']))
   print(x)

.. code-block:: python

   names = ['ali', 'veli', 'selami', 'ayşe', 'fatma']

   names_len = [len(name) for name in names]
   print(names_len)

   names_len = list(map(len, names))
   print(names_len)

Liste İçlemlerinde Koşul
------------------------

İçlemlerde istenirse ``for`` cümlesinin sağına ``if`` anahtar sözcüğü ile bir koşul ifadesi de eklenebilir. Bu durumda
``for`` döngüsü her işletildiğinde sağdaki koşula bakılır. Eğer koşul doğruysa soldaki ifade işletilir. Koşul yanlışsa
soldaki ifade işletilmez ve bu ifadenin sonucu listeye eklenmez. Örneğin:

.. code-block:: python

   a = [i for i in range(10) if i % 2 == 0]
   print(a)          # [0, 2, 4, 6, 8]

Burada koşul ``i`` çift ise koşul sağlanmaktadır. Dolayısıyla listede yalnızca çift sayılar bulunacaktır. O halde
örneğin:

.. code-block:: python

   [ifade for i in iterable if koşul]

içleminin işlevsel eşdeğeri şöyledir:

.. code-block:: python

   temp = []

   for i in iterable:
       if koşul:
           temp.append(ifade)

Örneğin:

.. code-block:: python

   total = sum([i for i in range(10) if i % 2 == 1])
   print(total)

Burada 10'a kadar tek sayıların toplamı bulunmaktadır. Örneğin:

.. code-block:: python

   names = ['ali', 'veli', 'selami', 'ayşe', 'fatma']

   a = [name for name in names if 'a' in name]
   print(a)

Burada içinde ``'a'`` harfi geçen isimler bir liste biçiminde elde edilmektedir.

Liste İçlemi Örnekleri
----------------------

Aşağıdaki örnekte başı ``'a'`` ya da ``'A'`` harfi ile başlayan isimler liste içlemi yoluyla elde edilmektedir.

.. code-block:: python

   names = ['ali', 'veli', 'selami', 'ayşe', 'fatma']

   a = [name for name in names if name[0] == 'a' or name[0] == 'A']
   print(a)

Aşağıdaki örnekte küçük harf olan şehir isimleri büyük harfe dönüştürülerek bir liste biçiminde elde edilmiştir.

.. code-block:: python

   cities = ['ankara', 'izmir', 'eskişehir', 'muğla', 'kastamonu']

   upper_cities = [city.upper() for city in cities]
   print(upper_cities)

Aşağıdaki liste içlemi tam palindrom olan cümleleri elde etmektedir.

.. code-block:: python

   sentences = ['anastas mum satsana', 'izmir', 'ey edip adanada pide ye', 'eskişehir', 'adamla çeneç almada']

   palindromes = [sentence for sentence in sentences if sentence.lower() == sentence[::-1].lower()]
   print(palindromes)

Aşağıdaki örnekte tam palindrom olmayan cümleler de elde edilmektedir.

.. code-block:: python

   sentences = ['anastas mum satsana', 'izmir', 'ey edip adanada pide ye', 'eskişehir', 'adamla çene çalmada',
                'Arazi küçük iz arA']

   palindromes = [sentence for sentence in sentences if ''.join(sentence.split()) == ''.join(sentence.split())[::-1]]
   print(palindromes)

Aşağıdaki örnekte palindrom sayılar liste içlemi yoluyla elde edilmektedir.

.. code-block:: python

   numbers = [12, 1221, 13431, 12345, 197262]

   palindrome_numbers = [number for number in numbers if str(number) == str(number)[::-1]]
   print(palindrome_numbers )

Aşağıdaki örnekte ``(şehir_ismi, plaka_numarası)`` biçimindeki demet listesinde *şehir_ismi-plaka_numarası* biçiminde
bir string listesi elde edilmiştir.

.. code-block:: python

   cities = [('ankara', 6), ('izmir', 35), ('eskişehir', 26), ('muğla', 48), ('kastamonu', 37)]

   result = [city + '-' + str(plate) for city, plate in cities]
   print(result)

Yukarıdaki örnek aşağıdaki gibi de yapılabilirdi.

.. code-block:: python

   cities = [('ankara', 6), ('izmir', 35), ('eskişehir', 26), ('muğla', 48), ('kastamonu', 37)]

   result = [f'{city}-{plate}' for city, plate in cities]
   print(result)

Örneğin biz belli bir sayıya kadar olan asal sayıları bir liste biçiminde liste içlemi yoluyla elde edebiliriz.

.. code-block:: python

   import math

   def isprime(val):
       if val % 2 == 0:
           return val == 2
       root_val = int(math.sqrt(val))
       for i in range(3, root_val + 1, 2):
           if val % i == 0:
               return False
       return True

   result = [i for i in range(2, 1000) if isprime(i)]
   print(result)

Elimizde öğrencilere ilişkin bilgilerin bulunduğu aşağıdaki gibi bir liste olsun:

.. code-block:: python

   students = [
       {'name': 'Alice', 'scores': [85, 92, 78], 'passed': True},
       {'name': 'Bob', 'scores': [55, 60, 48], 'passed': False},
       {'name': 'Charlie', 'scores': [95, 88, 91], 'passed': True},
       {'name': 'David', 'scores': [44, 53, 50], 'passed': False},
       {'name': 'Eve', 'scores': [91, 93, 87], 'passed': True},
       {'name': 'Frank', 'scores': [72, 80, 79], 'passed': True}
   ]

Buradaki listenin sözlük nesnelerinden oluştuğuna dikkat ediniz. Şimdi bu sözlük listesi üzerinde bazı işlemleri yapan
liste içlemleri oluşturalım:

- Geçen öğrencilerin isimlerini içeren bir liste şöyle elde edilebilir:

  .. code-block:: python

     passed_name = [student['name'] for student in students if student['passed']]
     print(passed_name)

- Sadece dersten geçen (``passed`` ``True`` olan) öğrencilerin ortalama puanlarını içeren bir listeyi şöyle
  oluşturabiliriz:

  .. code-block:: python

     passed_mean = [statistics.mean(student['scores']) for student in students if student['passed']]
     print(passed_mean)

- Geçen öğrencilerin en yüksek puanlarından bir listeyi şöyle oluşturabiliriz:

  .. code-block:: python

     passed_max = [max(student['scores']) for student in students if student['passed']]
     print(passed_max)

- Geçen öğrencilerin isimlerinden ve ortalamalarından oluşan bir sözlük şöyle elde edilebilir (sözlüğün anahtarları
  isimlerden değerleri ise ortalamalardan oluşacak):

  .. code-block:: python

     d = dict([(student['name'], statistics.mean(student['scores'])) for student in students if student['passed']] )
     print(d)

- Herhangi bir öğrencinin en düşük puanı (``scores`` listesinde) 50'nin altındaysa, o öğrenciyi *Risk altında* olarak,
  değilse *Güvende* olarak işaretleyen bir liste oluşturmak isteyelim. Liste demetlerden oluşsun. Demetlerin birinci
  elemanı öğrencinin ismi, ikinci elemanı bu yazıdan oluşsun:

  .. code-block:: python

     result = [(student['name'], 'Risk altında' if student['scores'][0] < 50 or student['scores'][1] < 50 or
             student['scores'][2] < 50 else 'Güvende')  for student in students]
     print(result)

İç İçe for Döngüleri İçeren İçlemler
------------------------------------

Aslında içlemlerin içerisinde birden fazla ``for`` döngüsü de olabilir. Yani aşağıdaki gibi içlemler de söz konusu
olabilir:

.. code-block:: python

   result = [ifade for x in iterable1 for y in iterable2 if koşul]

İç içe ``for`` döngüleri nasıl çalışıyorsa buradaki çalışma da benzer biçimdedir. Dıştaki döngünün her bir yinelemesinde
içteki döngü baştan sona çalıştırılır. Yukarıdaki içlemin kod karşılığı şöyle ifade edilebilir:

.. code-block:: python

   temp = []
   for x in iterable1:
       for y in iterable2:
           if koşul:
               temp.append(ifade)
   result = temp

Örneğin:

.. code-block:: python

   names = ['ali', 'veli', 'selami', 'ayşe', 'fatma']

   names_chars = [char for name in names for char in name]
   print(names_chars)

.. code-block:: python

   names = ['ali', 'veli', 'selami', 'ayşe', 'fatma']

   names_chars = [char for name in names for char in name ]
   print(names_chars)

Aşağıdaki örnekte iki kümenin kartezyen çarpımları bir demet listesi biçiminde elde edilmiştir. İçlemlerde demet
oluştururken parantezler gerekmektedir. Örneğin:

.. code-block:: python

   a = ['a', 'b', 'b']
   b = [1, 2, 3]

   a = [(x, y) for x in a for y in b]
   print(a)

Eğer burada içlemdeki ifadeyi oluşturan demeti parantezsiz biçimde aşağıdaki gibi oluşturmaya çalışsaydık error
oluşurdu:

.. code-block:: python

   cp = [i, k for i in a for k in b]           # error!

Çünkü Python'da bu anlamda virgül operatörü düşük önceliklidir. Örneğin:

.. code-block:: python

   t = 1, 2 + 3

Burada ``(1, 5)`` demeti elde edilecektir.

.. code-block:: python

   names = ['ali', 'veli', 'selami', 'ayşe', 'fatma']
   cities = ['ankara', 'izmir', 'adana', 'iskenderun', 'fatsa']

   cartesian_product = [(name, city) for name in names for city in cities]
   print(cartesian_product)

İçlem İçinde İçlem
------------------

Bir içlemdeki ifade başka bir içlem olabilir. Örneğin bu yöntemle biz liste listeleri elde edebiliriz. Aşağıdaki içleme
dikkat ediniz:

.. code-block:: python

   [[ifade for y in x] for x in a]

Burada ``for`` döngüsü her işletildiğinde ifade olarak soldaki içlem yapılacaktır. Soldaki içlem de bize bir liste
vereceğine göre burada listelerden oluşan bir liste elde edilecektir.

Aşağıdaki örnekte listelerden oluşan bir listedeki sayılar string'e dönüştürülmüştür.

.. code-block:: python

   a = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]

   b = [[str(y) for y in x] for x in a]
   print(b)

Aşağıdaki örnekte liste içerisindeki listelerdeki çift elemanlar elde edilmiştir.

.. code-block:: python

   a = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]

   b = [[y for y in x if y % 2 == 0] for x in a]
   print(b)            # [[2], [4, 6], [8]]

Liste Listesi Oluşturma
-----------------------

Amacımız her biri 5 elemandan oluşan 10 elemanlı tüm elemanları 0 olan bir liste listesi oluşturmak olsun. Bu işlemi
*yineleme (repetition)* ile yaparsak arzu etmediğimiz bazı durumlar oluşabilir. Örneğin:

.. code-block:: pycon

   >>> a = [[0, 0, 0, 0, 0]] * 10
   >>> a
   [[0, 0, 0, 0, 0], [0, 0, 0, 0, 0], [0, 0, 0, 0, 0], [0, 0, 0, 0, 0], [0, 0, 0, 0, 0],
   [0, 0, 0, 0, 0], [0, 0, 0, 0, 0], [0, 0, 0, 0, 0], [0, 0, 0, 0, 0], [0, 0, 0, 0, 0]]

Burada yineleme işlemi kopya yoluyla yapıldığı için aslında oluşturulan listedeki elemanların hepsi aynı listeyi
göstermektedir:

.. code-block:: pycon

   >>> for i in range(10):
   ...     print(id(a[i]))
   ...
   2071195472448
   2071195472448
   2071195472448
   2071195472448
   2071195472448
   2071195472448
   2071195472448
   2071195472448
   2071195472448
   2071195472448

Yani burada aslında 5 elemanlı farklı 10 liste yoktur. Bir tane 5 elemanlı liste vardır. 10 elemanlı listenin her
elemanı aslında aynı listeyi göstermektedir. İşte bu durumda iç listenin bir elemanı değiştirildiğinde sanki tüm
listelerin ilgili elemanları değiştirilmiş gibi bir durum oluşacaktır. Örneğin biz bu liste listesindeki ilk listenin
ilk elemanını değiştirecek olalım:

.. code-block:: pycon

   >>> a[0][0] = 100

Biz aslında listedeki tüm listelerin ilk elemanlarını değiştirmiş olduk:

.. code-block:: pycon

   >>> a
   [[100, 0, 0, 0, 0], [100, 0, 0, 0, 0], [100, 0, 0, 0, 0], [100, 0, 0, 0, 0], [100, 0, 0, 0, 0],
   [100, 0, 0, 0, 0], [100, 0, 0, 0, 0], [100, 0, 0, 0, 0], [100, 0, 0, 0, 0], [100, 0, 0, 0, 0]]

Gördüğünüz gibi yukarıda açıkladığımız nedenden dolayı tüm listelerin ilk elemanları değişmiş oldu.

Peki biz 10 elemanlı listenin her elemanın farklı bir 5 elemanlı listeyi göstermesini nasıl sağlarız? Bunun bir yolu tek
tek ``append`` işlemi yapmaktır.

.. code-block:: pycon

   >>> a = []
   >>> for _ in range(10):
   ...     a.append([0, 0, 0, 0, 0])
   ...
   >>> a
   [[0, 0, 0, 0, 0], [0, 0, 0, 0, 0], [0, 0, 0, 0, 0], [0, 0, 0, 0, 0], [0, 0, 0, 0, 0],
   [0, 0, 0, 0, 0], [0, 0, 0, 0, 0], [0, 0, 0, 0, 0], [0, 0, 0, 0, 0], [0, 0, 0, 0, 0]]
   >>> a[0][0] = 100
   >>> a
   [[100, 0, 0, 0, 0], [0, 0, 0, 0, 0], [0, 0, 0, 0, 0], [0, 0, 0, 0, 0], [0, 0, 0, 0, 0],
    [0, 0, 0, 0, 0], [0, 0, 0, 0, 0], [0, 0, 0, 0, 0], [0, 0, 0, 0, 0], [0, 0, 0, 0, 0]]

Python yorumlayıcısı programın akışı sırasında her köşeli parantez ifadesini gördüğünde yeni bir liste nesnesi
yaratmaktadır. Yani bir döngü içerisinde bir köşeli parantez ifadesi varsa döngünün her yinelenmesinde farklı bir liste
nesnesi yaratılacaktır. Tabii demetler değiştirilemez olduğu için bir döngü içerisinde parantezlerle demet oluşturma
ifadesi varsa yorumlayıcı optimizasyon yaparak her defasında gereksiz bir biçimde farklı demet nesnelerini
oluşturmayabilir. Örneğin:

.. code-block:: pycon

   >>> for _ in range(10):
   ...     a.append((0, 0, 0, 0, 0))
   ...
   >>> for i in range(10):
   ...     print(id(a[i]))
   ...
   2071198317552
   2071198317552
   2071198317552
   2071198317552
   2071198317552
   2071198317552
   2071198317552
   2071198317552
   2071198317552
   2071198317552

Tabii aynı durum string'ler ve diğer değiştirilemez temel türler için de geçerlidir.

Biz bir listenin içerisine her defasında farklı bir liste yerleştirmek istiyorsak bunun en pratik yolu liste içlemlerini
kullanmaktır. Çünkü liste içlemlerinin sentaks ifadesinde köşeli parantezler kullanılırsa içlem döngüsü her
yinelendiğinde yeni bir liste nesnesi yaratılacaktır. Örneğin:

.. code-block:: pycon

   >>> a = [[0, 0, 0, 0, 0] for _ in range(10)]

Burada içlem döngüsü her yinelendiğinde içi 0'larla dolu yeni bir 5 elemanlı liste nesnesi oluşturulacak ve bu
listelerden liste oluşturulacaktır. Böylece biz ana listenin içerisindeki bir listenin bir elemanını değiştirdiğimizde
diğer ana listenin içerisindeki diğer listeler bu işlemden etkilenmeyecektir. Örneğin:

.. code-block:: pycon

   >>> a[0][0] = 100
   >>> a
   [[100, 0, 0, 0, 0], [0, 0, 0, 0, 0], [0, 0, 0, 0, 0], [0, 0, 0, 0, 0], [0, 0, 0, 0, 0],
    [0, 0, 0, 0, 0], [0, 0, 0, 0, 0], [0, 0, 0, 0, 0], [0, 0, 0, 0, 0], [0, 0, 0, 0, 0]]

Tabii bu örnekte aslında içlem ifadesindeki listeyi yineleme (repetition) yoluyla da oluşturabiliriz. İçlem döngüsü her
çalıştığında yeni bir yineleme yapılıp yeni bir liste elde edilecektir. Örneğin:

.. code-block:: pycon

   >>> a = [[0] * 5 for _ in range(10)]
   >>> a[0][0] = 100
   >>> a
   [[100, 0, 0, 0, 0], [0, 0, 0, 0, 0], [0, 0, 0, 0, 0], [0, 0, 0, 0, 0], [0, 0, 0, 0, 0],
   [0, 0, 0, 0, 0], [0, 0, 0, 0, 0], [0, 0, 0, 0, 0], [0, 0, 0, 0, 0], [0, 0, 0, 0, 0]]

Yorumlayıcının değiştirilemez nesneler için bizim lehimize optimizasyon yaptığına (bunu yapması zorunlu değil) dikkat
ediniz. Örneğin:

.. code-block:: python

   a = [0, 0, 0, 0, 0]

Burada yorumlayıcı listenin her elemanına gereksiz bir biçimde içinde sıfır olan farklı ``int`` nesnenin adresini
yerleştirmez. Çünkü yapmasının bizim için hiçbir faydası yoktur. Örneğin:

.. code-block:: pycon

   >>> a = [0, 0, 0, 0, 0]
   >>> for i in range(5):
   ...     print(id(a[i]))
   ...
   140723586529688
   140723586529688
   140723586529688
   140723586529688
   140723586529688

Tabii ``int`` türü değiştirilemez olduğu için biz bu listenin bir elemanını değiştirdiğimizde diğerleri zaten bu
değişiklikten etkilenmeyecektir. Örneğin:

.. code-block:: pycon

   >>> a[0] = 100
   >>> a
   [100, 0, 0, 0, 0]

for Cümleciğinin in Kısmında İçlem Kullanımı
--------------------------------------------

Bir liste içleminde ``for`` cümleciğinin ``in`` kısmında da içlem kullanılabilir. Örneğin:

.. code-block:: python

   [ifade for x in [for y in z]]

Burada aslında içlemle elde edilen liste dolaşılmaktadır.

Aşağıdaki örnekte bir yazı sözcüklere ayrılıp sözcükler ters çevrilmiştir. Ters çevrilen sözcüklerin ilk karakteri
``'n'`` olanlar bir liste olarak elde edilmiştir:

.. code-block:: python

   text = 'bugün hava çok güzel, sen de parka gittin mi?'
   a = [revword for revword in [word[::-1] for word in text.split()] if revword[0] == 'n']

Bu içlem ifadesi iki parça olarak aşağıdaki gibi de yazılabilirdi:

.. code-block:: python

   temp = [word[::-1] for word in text.split()]
   a = [revword for revword in  temp if revword[0] == 'n']

O halde burada önce yazı sözcüklere ayrılıp ters çevrilmiştir. Böylece sözcükleri ters çevrilmiş bir liste elde
edilmiştir. Sonra da bu listenin (Yani ters çevrilmiş sözcüklerin) ilk elemanı ``'n'`` olan ters çevrilmiş sözcükler
elde edilmiştir. ``a`` listesi şöyle olacaktır:

.. code-block:: text

   ['nügub', 'nes', 'nittig']

.. code-block:: python

   text = 'bugün hava çok güzel, sen de parka gittin mi?'
   a = [revword for revword in [word[::-1] for word in text.split()] if revword[0] == 'n']
   print(a)

İçlemlerin Hızı
---------------

Daha önceden de belirttiğimiz gibi içlemler alternatiflerine göre daha hızlı liste oluşturmaktadır. Tabii bu durum
yorumlayıcıdan yorumlayıcıya değişebilmektedir. Bu nedenle eğer hesaplamalar sonucunda elde edilmesini istediğiniz
listeyi içlemle elde edebiliyorsanız içlemi tercih edebilirsiniz.

Aşağıdaki örnekte bir listenin manuel yolla ve içlem yoluyla oluşturulması örneği verilmiştir. Her ikisinin de zamanı
ölçülmüştür.

.. code-block:: python

   import time

   start = time.time()

   a = []

   for i in range(10_000_000):
       a.append(str(i))

   stop = time.time()

   print(stop - start)             # 3.7108449935913086

   start = time.time()

   a = [str(i) for i in range(10_000_000)]
   stop = time.time()

   print(stop - start)             # 2.890331983566284

Küme İçlemleri
--------------

Küme içlemleri (set comprehension) aslında sentaktik biçim olarak tamamen liste içlemleri ile aynıdır. Yalnızca dıştaki
köşeli parantezler yerine küme parantezleri kullanılmaktadır. Örneğin:

.. code-block:: python

   s = {ch for ch in 'ankara'}

Bu işlemden artık bir liste değil bir küme elde edilecektir. Küme parantezlerinin içi tamamen liste içlemlerindeki
gibidir.

.. code-block:: python

   s = {ch for ch in 'ankara'}
   print(s)

Aşağıdaki örnekte listenin elemanlarının ikili toplamları bir küme olarak elde edilmiştir. Burada yinelenen toplamların
alınmadığına dikkat ediniz:

.. code-block:: python

   a = [1, 2, 3, 4, 5]

   s = {i + k for i in a for k in a}
   print(s)

.. code-block:: python

   a = [1, 2, 3, 4, 5]

   s = {i + k for i in a for k in a}
   print(s)

Tabii küme içlemi kullanmak yerine liste içlemi oluşturup elde edilen liste kümeye de dönüştürülebilir. Ancak bu işlem
küme içlemine göre daha yavaş bir çalışmaya neden olmaktadır. Yani örneğin:

.. code-block:: python

   a = [1, 2, 3, 4, 5]

   s = {i + k for i in a for k in a}

bu kümeyi biz aşağıdaki gibi de elde edebilirdik:

.. code-block:: python

   s = set([i + k for i in a for k in a])

Ancak burada gereksiz bir biçimde önce liste nesnesi sonra küme nesnesi oluşturulmaktadır. Oysa küme içlemleri tek
hamlede küme nesnesi oluşturmaktadır.

.. code-block:: python

   a = [1, 2, 3, 4, 5]

   s = set([i + k for i in a for k in a])
   print(s)

Sözlük İçlemleri
----------------

Sözlük içlemleri (dictionary comprehensions) tamamen küme içlemleri gibidir. Yani yine küme parantezleriyle oluşturulur.
Ancak içlemin ifade kısmının ``anahtar:değer`` biçiminde bir sentaks içermesi gerekir. Tabii anahtar ve değer birer yine
ifade olabilir. Örneğin:

.. code-block:: python

   {key: value  for x in iterable}

Burada ``for`` döngüsünün her çalışmasında sözlüğe yeni bir anahtar-değer çifti eklenecektir. Örneğin:

.. code-block:: python

   d = {x: str(x) for x in iterable}

.. code-block:: python

   a = [1, 2, 3, 4, 5]

   d = {x: str(x) for x in a}
   print(d)

Yukarıdaki işlemi biz manuel olarak bir ``for`` döngüsüyle de yapabilirdik. Ancak içlemler hem kompakt bir ifade
oluşturmak hem de daha hızlı olma eğilimindedir.

.. code-block:: python

   a = [1, 2, 3, 4, 5]
   d = {}

   for x in a:
       d[x] = str(x)

   print(d)

Yine aslında biz bir liste içlemi oluşturup oradan sözlük elde edebiliriz. Ancak bu yöntem dolaylı ve yavaş bir
yöntemdir.

.. code-block:: python

   a = [1, 2, 3, 4, 5]

   d = dict([(x, str(x)) for x in a])
   print(d)

Bir sözlükteki anahtarları değer, değerleri anahtar yapan kod parçasını daha önce aşağıdaki gibi oluşturmuştuk:

.. code-block:: python

   d = {'ali': 10, 'veli': 20, 'selami': 30, 'ayşe': 40, 'fatma': 50}

   result = {}

   for key, value in d.items():
       result[value] = key

   print(result)

Aslında bu işlem aşağıdaki gibi sözlük içlemiyle kompakt bir biçimde de yapılabilir.:

.. code-block:: python

   result = {d[key]: key for key in d}

ya da örneğin:

.. code-block:: python

   result = {value: key for key, value in d.items()}

.. code-block:: python

   d = {'ali': 10, 'veli': 20, 'selami': 30, 'ayşe': 40, 'fatma': 50}

   result = {value: key for key, value in d.items()}
   print(result)

   result = {d[key]: key for key in d}
   print(result)

İçlemler bir nesne oluşturduğuna göre onları ara bir değişkende saklamadan doğrudan işleme de sokabiliriz. Daha önce de
bunun çeşitli örneklerini yapmıştık. Örneğin:

.. code-block:: python

   a = [1, 2, 3, 4, 5]

   for t in {x: str(x) for x in a}.items():
       print(t)

Biz burada sözlük içlemi ile sözlük nesnesi elde ettikten sonra hemen nokta operatörü ile onun metodunu çağırdık.

Üretici İfadeler
----------------

Daha önceden de çeşitli defalar belirttiğimiz gibi Python'da liste içlemleri, küme içlemleri ve sözlük içlemleri vardır.
Ancak demet içlemleri diye bir içlem türü yoktur. Aslında sentaks olarak demet içlemi gibi bir sentaks vardır. Ancak bu
sentaks tamamen farklı bir anlama gelmektedir. Örneğin:

.. code-block:: python

   (ifade for x in iterable)

Bu sentaks Python'da geçerlidir ama *üretici ifade (generator expression)* anlamına gelmektedir. Üreticiler (generators)
ileride ayrı bir konu olarak ele alınacaktır.

.. code-block:: python

   ge = (str(i) for i in range(100))       # dikkat! bu bir demet içlemi değildir! Üretici ifadedir!
   for s in ge:
       print(s)

Permütasyon ve Kombinasyon
--------------------------

``n`` elemanlı kümenin ``k`` elemanlı farklı dizilimlerine permütasyon denilmektedir. ``n`` elemanlı kümenin ``k``'lı
alt kümelerine ise kombinasyon denilmektedir. ``n`` elemanlı kümenin ``k``'lı permütasyonlarının sayısı şöyle
hesaplanmaktadır:

.. code-block:: text

   P(n, k) = n! / (n - k)!

Benzer biçimde ``n`` elemanlı kümenin ``k``'lı kombinasyonlarının sayısı da şöyle hesaplanmaktadır:

.. code-block:: text

   C(n, k) = n! / ((n - k)! * k!)

Eskiden bu değerleri veren Python'da standart fonksiyonlar yoktu. Ancak Python 3.8 ile birlikte ``math`` modülüne
``perm`` ve ``comb`` fonksiyonları eklenmiştir. Örneğin:

.. code-block:: pycon

   >>> import math
   >>> math.perm(6, 3)
   120
   >>> math.comb(6, 3)
   20

itertools.permutations Fonksiyonu
---------------------------------

``itertools`` modülündeki ``permutations`` isimli fonksiyon bizden dolaşılabilir bir nesneyi ve bir sayıyı parametre
olarak alır ve bize bir dolaşım nesnesi verir. İşte ``permutations`` fonksiyonunun bize verdiği dolaşım nesnesini
dolaştığımızda bizim birinci parametreyle verdiğimiz kümenin ikinci parametreyle belirtilen permütasyonlarını demetler
halinde elde ederiz. Örneğin:

.. code-block:: python

   import itertools

   names = ['ali', 'veli', 'selami', 'ayşe', 'fatma']

   for t in itertools.permutations(names, 3):
       print(t)

Burada ``itertools.permutations`` fonksiyonunun geri döndürdüğü nesne her dolaşıldığında permütasyonlar birer demet
biçiminde elde edilecektir.

``permutations`` fonksiyonunun ikinci parametresi girilmezse sanki dolaşılabilir nesnenin uzunluğu girilmiş gibi bir
etki söz konusu olur.

.. code-block:: python

   import itertools

   names = ['ali', 'veli', 'selami', 'ayşe', 'fatma']

   for t in itertools.permutations(names, 3):
       print(t)

itertools, bytes ve bytearray Türleri, Sınıflara Giriş
======================================================

permutations Fonksiyonu ve enumerate
------------------------------------

Şimdi de ``permutations`` fonksiyonunun bize verdiği dolaşılabilir nesneyi ``enumerate`` fonksiyonuna sokarak dolaşalım.

.. code-block:: python

   import itertools

   a = ['a', 'b', 'c', 'd', 'e']

   result = itertools.permutations(a, 3)

   for index, t in enumerate(result):
       print(index, '--->', t)

Aşağıdaki örnekte yazdırma işlemi yan yana yapılmıştır.

.. code-block:: python

   import itertools

   a = ['a', 'b', 'c', 'd', 'e']

   for t in itertools.permutations(a, 5):
       print(*t, sep='')

combinations Fonksiyonu
-----------------------

``itertools`` modülündeki ``combinations`` isimli fonksiyon ``permutations`` isimli fonksiyonla aynı parametrik yapıya
sahiptir. Ancak bu fonksiyon kombinasyonları bize vermektedir.

.. code-block:: python

   import itertools

   a = ['a', 'b', 'c', 'd', 'e']

   for t in itertools.combinations(a, 3):
       print(*t, sep='')

Bir grup oyuncu bir karşılaşmada birbirleriyle eşlendirilerek oynayacak olsunlar. Her oyuncu her oyuncuyla oynasın.
Oyuncuların ``players`` isimli bir dolaşılabilir nesnede bulunduğunu düşünelim. O halde her oyuncunun sırasıyla kimlerle
oynayacağı aşağıdaki gibi belirlenebilir:

.. code-block:: python

   import itertools

   players = ['ali', 'veli', 'selami', 'ayşe', 'fatma', 'nuri']

   for player1, player2 in itertools.combinations(players, 2):
       print(player1, '<--->', player2)

.. code-block:: python

   import itertools

   players = ['ali', 'veli', 'selami', 'ayşe', 'fatma', 'nuri']

   for player1, player2 in itertools.combinations(players, 2):
       print(player1, '<--->', player2)

Döner Turnuva Örneği
--------------------

Bir grup oyuncunun ya da takımın hepsinin birbirleriyle oynayarak puanlandığı sisteme *döner turnuva* ya da *lig usulü
turnuva* denilmektedir. Tabii bu tür turnuvalarda aslında kişiler ya da takımlar genellikle iki kez karşılaşırlar.
Örneğin böyle bir satranç turnuvasında iki oyuncu iki kez karşılaşmaktadır. Birinci karşılaşmada biri beyazla oynarken
ikinci karşılaşmada diğeri beyazla oynamaktadır. Futbolda da benzer biçimde ilk karşılaşmada bir takım kendi sahasında
oynarken ikinci karşılaşmada deplasmanda oynamaktadır. Ayrıca bu tür turnuvalarda karşılaşmalar seri bir biçimde
yapılmaz aynı oturumda tüm kişiler ya da takımlar aynı zamanda oynarlar. Örneğin *ali*, *veli*, *selami*, *ayşe*,
*fatma* ve *nuri*'nin katıldığı satranç turnuvasında birinci gün maçları şöyle olabilir:

.. code-block:: text

   ali <-> veli
   selami <-> ayşe
   fatma <-> nuri

``C(6, 2) = 15`` olduğuna ya da her oyuncu diğer 5 oyuncuyla oynayacağına göre toplam 5 oturumda turnuvanın ilk yarısı
tamamlanacaktır. Kimin hangi oturumda kimle oynayacağının tablosuna futbolda *fikstür* de denilmektedir.

bytes Türü
----------

Bilindiği gibi temel bellek birimi byte'tır. Bugünkü bilgisayar sistemlerinde adresleme byte esasına göre yapılmaktadır.
Programcılar çeşitli biçimlerde bir grup byte'ı saklamak durumunda kalabilirler. Bu nedenle programlama dillerinde byte
kavramını temsil eden türler bulundurulmuştur. İşte Python'da da byte kavramını temsil etmek için ``bytes`` isimli bir
tür bulunmaktadır.

Aslında byte kavramı 8 bitten oluşur. 8 bit de ``[0, 255]`` arasında bir sayı belirtir. Yani bir byte'lık bilgi aslında
0 ile 255 arasında bir sayı ile temsil edilebilmektedir. Ancak byte kavramını ``int`` türüyle temsil etmek verimsizdir.
Çünkü ``int`` türü sınırsız uzunlukta tamsayıları temsil etmek için düşünülmüştür.

Bugün kullandığımız dijital bilgisayarlarda RAM'deki ve diskteki tüm bilgiler byte yığınları biçimindedir. Örneğin
çalıştırılabilen bir program artık byte yığınlarından ibarettir. Tabii en küçük bellek birimi aslında bittir. Bit 1 ya
da 0 olabilen 2'lik sistemdeki basamaklara denilmektedir. 1 byte 8 bitten oluşmaktadır.

Byte temel bellek birimi olarak kullanıldığından programlama dillerinde byte kavramını temsil eden türler
bulundurulmaktadır. Python'da byte kavramı ``bytes`` isimli türle temsil edilmektedir. 1 byte sayısal olarak ``[0,
255]`` arasında bir tamsayı belirtir. Bir programdaki her şey (komutlar, yazılar, sayılar) hep byte yığınlarından
oluşmaktadır.

bytes Nesnelerinin Oluşturulması
--------------------------------

Bir ``bytes`` nesnesini pratik bir biçimde oluşturabilmek için tek tırnağa, iki tırnağa ya da üç tırnağa yapışık ``'b'``
ya da ``'B'`` harfi kullanmak gerekir. Örneğin:

.. code-block:: pycon

   >>> b = b'ankara'
   >>> type(b)
   <class 'bytes'>
   >>> b = B'izmir'
   >>> type(b)
   <class 'bytes'>

``bytes`` türü her ne kadar byte kavramı için düşünülmüşse de Python'da sanki bir string gibi yaratılmaktadır. Ancak
``bytes`` türü ile ``str`` türü tamamen farklı türlerdir. ``bytes`` türünden nesneleri sanki birer string'miş gibi
yaratmak kişilerin kafasını karıştırmaktadır. Biz ``bytes`` nesnesi oluştururken tırnak içerisindeki karakterlerin ASCII
tablosundaki sıra numaralarından bu nesnenin sayısal değerini oluşturmuş oluruz. Örneğin:

.. code-block:: python

   b = b'a'

Biz aslında burada ``'a'`` karakterinin ASCII tablosundaki sıra numarası olan 97 sayısına ilişkin bir ``bytes`` nesnesi
oluşturmuş oluruz. Ancak bir ``bytes`` nesnesini bu biçimde oluştururken tırnak içerisindeki karakterlerin ASCII
tablosunun ilk 128 karakterlerinden oluşturulmuş olması gerekir. Örneğin:

.. code-block:: pycon

   >>> b = b'ağrı'
   File "<stdin>", line 1
       b = b'ağrı'
               ^
   SyntaxError: bytes can only contain ASCII literal characters.

Byte kavramı ``[0, 255]`` arasında bir sayı belirttiğine göre biz de ancak ASCII tablosunun ilk 128 karakterini bu
biçimde kullanabildiğimize göre o zaman geri kalan byte değerlerini nasıl temsil ederiz? İşte tırnak içerisinde ``\x``
ve yanına iki hex digit (yani ``\xhh`` biçiminde) sentaksı ``hh`` numaralı hex sayıya karşılık gelen byte'ı temsil
etmektedir. İki hex digit ``[0, 255]`` arası tüm sayıları ifade edebildiği için bir byte'ın her değerini ifade
edebilmektedir. Aslında 2'lik sistemde 4 bit bir hex sayı ile temsil edilir. Böylece 8 bit iki hex sayı ile temsil
edilebilmektedir. Örneğin 0000 0000 biçimindeki byte'ın hex karşılığı 00 biçimindedir. 1111 1111 biçiminde byte'ın da
hex karşılığı FF biçimindedir. Örneğin 1100 0101 biçimindeki byte'ın hex karşılığı C5'tir. Örneğin:

.. code-block:: pycon

   >>> b = b'\xFC\x17\x56'
   >>> b
   b'\xfc\x17V'

Buradaki ``bytes`` nesnesinde 3 byte vardır. Birinci byte hex FC byte'ı, ikinci byte hex 17 byte'tı, üçüncü byte ise hex
56 byte'tıdır. Bir ``bytes`` nesnesi yazdırılırken sanki bir string gibi yazdırılmaktadır. Eğer byte değeri ``[0, 127]``
arasında ise ve ilk 32 karakterin arasında değilse ona karşı gelen karakter yazdırılmakta diğer durumlarda ``\xhh``
biçiminde yazdırılmaktadır. (ASCII tablosunun ilk 32 karakterinin görüntülenemeyen (nonprintable) karakterlerden
oluştuğunu anımsayınız.) Örneğin:

.. code-block:: pycon

   >>> b = b'\xFC\x17\x56'
   >>> b
   b'\xfc\x17V'

Burada ``b`` nesnesi yazdırıldığında çıkan yazıya dikkat ediniz. ``\xfc`` yazısı FC byte'ını belirtmektedir. ``\x17``
yazısı hex 17 byte'ını belirtmektedir. ``\x56`` byte'ı ``[0, 127]`` arasında olduğu için onun sayısal değeri değil ASCII
karakter karşılığı olan ``'V'`` karakteri yazdırılmıştır:

.. code-block:: pycon

   >>> ord('V')
   86
   >>> hex(86)
   '0x56'

Örneğin:

.. code-block:: pycon

   >>> b = b'\x168\x41\xFF'

burada aslında 4 byte'lık bir bilgi vardır. İlk byte hex 16 byte'ıdır. İkinci byte ``'8'`` karakterinin ASCII sıra
numarasından oluşan byte'tır. Üçüncü byte hex 41 numaralı byte'tır bunun ASCII tablosundaki karakter karşılığı
``'A'``'dır. Son byte ise hex FF numaralı byte'tır. Böylece biz ``b`` nesnesini yazdırmak istediğimizde aşağıdaki gibi
bir yazı görürüz:

.. code-block:: pycon

   >>> b
   b'\x168A\xff'
   >>> len(b)
   4

bytes Fonksiyonu
----------------

Bir ``bytes`` nesnesini oluşturmanın diğer bir yolu ``bytes`` fonksiyonunu kullanmaktadır. Bu fonksiyonu biz argümansız
kullanırsak boş bir ``bytes`` nesnesi elde ederiz. Eğer bu fonksiyona biz ``int`` değerlerden oluşan dolaşılabilir bir
nesneyi argüman olarak verirsek bu durumda o dolaşılabilir nesnenin içerisindeki sayılardan ``bytes`` nesnesi
oluşturulur. Tabii bu durumda bizim dolaşılabilir nesne içerisinde ``[0, 255]`` arası sayıları bulundurmamız gerekir.
Örneğin:

.. code-block:: pycon

   >>> a = [34, 56, 129, 227, 78]
   >>> b = bytes(a)
   >>> len(b)
   5
   >>> b
   b'"8\x81\xe3N'

Örneğin:

.. code-block:: pycon

   >>> a = [34, 556, 129, 227, 78]
   >>> b = bytes(a)
   Traceback (most recent call last):
   File "<stdin>", line 1, in <module>
   ValueError: bytes must be in range(0, 256)

Dolaşılabilir nesnenin tüm elemanlarının ``int`` türden olması gerekmektedir. Örneğin:

.. code-block:: pycon

   >>> a = [34, 12., 129, 227, 78]
   >>> b = bytes(a)
   Traceback (most recent call last):
   File "<stdin>", line 1, in <module>
   TypeError: 'float' object cannot be interpreted as an integer

string ve bytes Arasında Dönüşüm
--------------------------------

Bir string nesnesinden de bir ``bytes`` nesnesi oluşturulabilir. Ancak bu durumda işin içine *encoding* kavramı
girmektedir. Bir yazı farklı karakter tablolarının farklı encoding'lerine göre farklı biçimlerde byte'lara
dönüştürülebilmektedir. Encoding konusu nispeten karmaşık bir konudur ve bu konu ileride daha ayrıntılı biçimde ele
alınacaktır. UNICODE tablonun ``utf-8``, ``utf-16``, ``utf-32`` gibi değişik encoding'leri vardır. Tabii bir string eğer
mümkünse ASCII tablosuna göre ya da ASCII tablosunun çeşitli code page'lerine göre de ``bytes`` nesnesine
dönüştürülebilir.

Python'da bir string'ten ``bytes`` nesnesi oluşturabilmek için iki yol vardır. Birinci yol ``bytes`` fonksiyonu
kullanmaktır. Eğer ``bytes`` fonksiyonunun birinci parametresi string girilirse ``bytes`` fonksiyonu bu string'ten
byte'lar oluşturarak onu ``bytes`` nesnesine dönüştürmektedir. Bu durumda ``bytes`` fonksiyonuna encoding belirten
ikinci bir argümanın girilmesi gerekir. Örneğin:

.. code-block:: pycon

   >>> s = 'ağrı dağı'
   >>> b = bytes(s, 'utf-8')
   >>> b
   b'a\xc4\x9fr\xc4\xb1 da\xc4\x9f\xc4\xb1'

Bir yazıyı byte'larına ayrıştırarak ``bytes`` nesnesi elde etmenin diğer bir yolu da ``str`` sınıfının ``encode``
metodunu kullanmaktır. Bu metot da ``encoding`` parametresi almaktadır. Ancak bu parametre girilmezse default durumda
``'utf-8'`` encoding'i kullanılır. Örneğin:

.. code-block:: pycon

   >>> s = 'ağrı dağı'
   >>> s.encode('utf-8')
   b'a\xc4\x9fr\xc4\xb1 da\xc4\x9f\xc4\xb1'
   >>> s.encode()
   b'a\xc4\x9fr\xc4\xb1 da\xc4\x9f\xc4\xb1'

Encoding belirten parametrenin ismi ``encoding`` biçimindedir. Bazı programcılar okunabilirliği artırmak için
parametrenin ismini açıkça yazmaktadır. Örneğin:

.. code-block:: pycon

   >>> b = bytes('ankara', encoding='utf-8')
   >>> b
   b'ankara'
   >>> s = 'ankara'
   >>> b = s.encode(encoding='utf-8')
   >>> b
   b'ankara'

``bytes`` fonksiyonunun birinci parametresine ``str`` nesnesi girildiğinde encoding belirtmenin zorunlu olduğuna dikkat
ediniz. Ancak ``str`` sınıfının ``encode`` metodunda encoding belirtilmezse default olarak ``'utf-8'`` encoding
kullanılmaktadır.

Bazen yukarıdaki işlemin tersini yapmak da gerekebilir. Yani elimizde bir ``bytes`` nesnesi vardır. Bu nesnenin
içerisinde belli bir encoding'e göre bir yazıyı belirten byte'lar bulunmaktadır. Biz de bu ``bytes`` nesnesinden bir
``str`` nesnesi elde etmek isteyebiliriz. Bunun için ``str`` fonksiyonu kullanılabilir. ``str`` fonksiyonunun birinci
parametresi bir ``bytes`` nesnesi olarak girilirse ikinci parametrede encoding'in belirtilmesi gerekir. Fonksiyon bize
``str`` nesnesi verecektir. Örneğin:

.. code-block:: pycon

   >>> b = b'\x61\x62\x63'
   >>> s = str(b, encoding='ascii')
   >>> s
   'abc'

Örneğin:

.. code-block:: pycon

   >>> s = 'ağrı dağı'
   >>> b = s.encode()
   >>> b
   b'a\xc4\x9fr\xc4\xb1 da\xc4\x9f\xc4\xb1'
   >>> k = str(b, encoding='utf-8')
   >>> k
   'ağrı dağı'

Bir ``bytes`` nesnesinin içerisindeki byte'lardan bir string elde etmenin ikinci yolu da ``bytes`` sınıfının ``decode``
metodunu kullanmaktır. Yine metot parametre olarak encoding bilgisini alır. Ancak encoding belirtilmeyebilir. Bu durumda
default ``utf-8`` anlaşılmaktadır. Örneğin:

.. code-block:: pycon

   >>> b = b'\x61\x62\x63'
   >>> s = b.decode(encoding='ascii')
   >>> s
   'abc'

Örneğin:

.. code-block:: pycon

   >>> s = 'ağrı dağı'
   >>> b = s.encode()
   >>> k = b.decode()
   >>> k
   'ağrı dağı'

Özetle string'ten bytes'a dönüştürme için ``bytes`` fonksiyonu ve ``str`` sınıfının ``encode`` metodu kullanılırken,
bytes'tan string'e dönüştürme için ``str`` fonksiyonu ve ``bytes`` sınıfının ``decode`` metodu kullanılmaktadır.

bytes Nesneleri Üzerinde İşlemler
---------------------------------

``bytes`` nesnelerinin herhangi bir byte'ına yine ``[]`` operatörü ile erişilir. Ancak bu operatör bize ``int`` bir
değer vermektedir. Tabii bu ``int`` değer 0 ile 255 arasında bir sayı olabilir. Örneğin:

.. code-block:: pycon

   >>> b = b'ankara'
   >>> val = b[0]
   >>> type(val)
   <class 'int'>
   >>> val
   97

``bytes`` türü de *değiştirilemez (immutable)* bir türdür. Dolayısıyla biz bir ``bytes`` nesnesinin içerisindeki yazıyı
değiştiremeyiz. Bu bakımdan ``bytes`` nesneleri ``str`` nesnelerine çok benzemektedir.

Örneğin:

.. code-block:: pycon

   >>> b = b'ankara'
   >>> b
   b'ankara'
   >>> b[0] = 110
   Traceback (most recent call last):
   File "<stdin>", line 1, in <module>
   TypeError: 'bytes' object does not support item assignment

``bytes`` sınıfının ``str`` sınıfında olan pek çok metodu bulunmaktadır. Örneğin: ``center``, ``split``, ``strip``,
``count``, ``index``, ``find`` gibi. Tabii bu metotlar aslında seyrek kullanılmaktadır. Çünkü ``bytes`` nesnesinden amaç
yazısal işlem yapmak değil byte kavramını oluşturmaktadır.

``bytes`` nesneleri tamamen ``str`` nesneleri gibi dilimlenebilmektedir. Tabii ``bytes`` nesnelerinin dilimlenmesinden
``bytes`` nesneleri elde edilmektedir. Örneğin:

.. code-block:: pycon

   >>> b = b'ankara'
   >>> b
   b'ankara'
   >>> b[2:4]
   b'ka'
   >>> b[:-2]
   b'anka'

``bytes`` sınıfının başka pek çok faydalı metodu da vardır. Bu metotların çoğu ``str`` sınıfının metotlarına
benzemektedir. Ancak ``bytes`` sınıfının metotları tıpkı ``str`` sınıfında olduğu gibi asıl nesne üzerinde değişiklik
yapmaz bize değiştirilmiş yeni bir ``bytes`` nesnesi verir. Örneğin:

.. code-block:: pycon

   >>> b = b'ali veli selami'
   >>> result = b.split()
   >>> result
   [b'ali', b'veli', b'selami']
   >>> result = b.upper()
   >>> result
   b'ALI VELI SELAMI'

bytearray Türü
--------------

Python'da built-in ``bytearray`` isimli bir tür de vardır. Aslında ``bytes`` türü ile ``bytearray`` türü birbirlerine
çok benzemektedir. Aralarındaki tek fark ``bytes`` türünün *değiştirilemez (immutable)*, ``bytearray`` türünün ise
*değiştirilebilir (mutable)* olmasıdır. Bir ``bytearray`` nesnesi ancak ``bytearray`` fonksiyonu ile yaratılabilir.
String gibi başına önekler getirilerek yaratılmaz.

``bytearray`` fonksiyonunda biz parametre olarak ``int`` değerlerden dolaşılabilir bir nesne verirsek bu dolaşılabilir
nesnenin elemanlarından ``bytearray`` nesnesi oluşturulur. Tabii bu durumda yine dolaşılabilir nesnenin elemanlarının
``[0, 255]`` arasında ``int`` değerler belirtmesi gerekir. Örneğin:

.. code-block:: pycon

   >>> ba = bytearray([1, 2, 3, 4, 5])
   >>> ba
   bytearray(b'\x01\x02\x03\x04\x05')

``bytearray`` nesnesi benzer biçimde ``bytes`` nesnesinden de yaratılabilir. Örneğin:

.. code-block:: pycon

   >>> ba = bytearray(b'ankara')
   >>> ba
   bytearray(b'ankara')

``bytearray`` nesnesi string nesnesinden de yaratılabilir. Bu durumda encoding belirtmek gerekir. Örneğin:

.. code-block:: pycon

   >>> ba = bytearray('ankara', encoding='utf-16')
   >>> ba
   bytearray(b'\xff\xfea\x00n\x00k\x00a\x00r\x00a\x00')

``bytearray`` türü değiştirilebilir olduğu için biz bir ``bytearray`` nesnesinin içerisindeki byte'ları
değiştirebiliriz. Zaten ``bytearray`` türünün ``bytes`` türünden tek farkı budur. Örneğin:

.. code-block:: pycon

   >>> ba = bytearray([1, 2, 3, 4, 5])
   >>> ba
   bytearray(b'\x01\x02\x03\x04\x05')
   >>> ba[0] = 200
   >>> ba
   bytearray(b'\xc8\x02\x03\x04\x05')

``bytearray`` türü üzerinde de dilimler yapılabilmektedir. Tabii bu dilimlemelerden ``bytearray`` nesneleri elde edilir.

``bytearray`` türü de ``bytes`` türü gibi ``str`` sınıfında olan pek çok metodu içermektedir: Örneğin ``count``,
``index``, ``strip``, ``split`` gibi.

``bytes`` ve ``bytearray`` türleri ``len`` fonksiyonuna sokulabilir. Bu durumda nesne içerisindeki byte'ların sayısı
elde edilmektedir. Örneğin:

.. code-block:: pycon

   >>> b = bytes([1, 2, 3, 4, 5])
   >>> len(b)
   5
   >>> ba = bytearray([1, 2, 3, 4, 5])
   >>> len(ba)
   5

``bytes`` türü değiştirilemez olduğu için yorumlayıcı bu türle işlemlerde bazı optimizasyonlar yapabilmektedir. Aynı
zamanda ``bytes`` türü yine değiştirilemez olduğu için toplamda bellekte daha az yer kaplamaktadır. Bu nedenle eğer byte
dizisinin elemanlarını değiştirmeyecekseniz ``bytes`` türünü, değiştirecekseniz ``bytearray`` türünü tercih etmelisiniz.
Yine değiştirilemez türlerin hash'lenebilir olduğunu ama değiştirilebilir türlerin hash'lenebilir olmadığını
anımsayınız. Bu nedenle örneğin ``bytes`` türü bir sözlüğe anahtar yapılabilir ancak ``bytearray`` türü yapılamaz.
Örneğin:

.. code-block:: pycon

   >>> d = {b'ali': 100}
   >>> d
   {b'ali': 100}
   >>> d = {bytearray(b'ali'): 100}
   Traceback (most recent call last):
   File "<stdin>", line 1, in <module>
   TypeError: unhashable type: 'bytearray'

``bytearray`` sınıfının da ``upper`` gibi ``lower`` gibi ``strip`` gibi ``bytes`` ve ``str`` sınıflarında bulunan
metotları vardır. Bu metotların bazıları in-place işlem yapmazlar tıpkı ``str`` ve ``bytes`` sınıflarına olduğu gibi
yeni bir nesne verirler. Ancak ``bytearray`` sınıfının ``append``, ``remove``, ``pop`` gibi metotları in-place işlem
yapmaktadır. Ancak ``append`` gibi, ``remove`` gibi metotlar ``bytearray`` elemanını bizden ``int`` bir değer gibi
istemektedir. Örneğin:

.. code-block:: pycon

   >>> ba = bytearray(b'ankara')
   >>> ba
   bytearray(b'ankara')
   >>> ba.append(97)
   >>> ba
   bytearray(b'ankaraa')
   >>> result = ba.pop()
   >>> result
   97
   >>> ba
   bytearray(b'ankara')
   >>> ba.remove(ord('k'))
   >>> ba
   bytearray(b'anara')

Python'da Nesne Yönelimli Programlama Modeline İlişkin Özellikler
-----------------------------------------------------------------

Biz şimdiye kadar hep fonksiyonları kullanarak kodlar oluşturduk. Bir programın fonksiyonlar yoluyla oluşturulmasına
*prosedürel programlama tekniği* denilmektedir. Sınıflar (classes) *Nesne Yönelimli Programlama Tekniğini (NYPT)*
uygulamak için gereken yapı taşlarıdır. NYPT'nin tek cümleyle tanımını yapmak oldukça zordur. Ancak NYPT'yi *sınıflar
kullanarak program yazma tekniği* biçiminde tanımlayabiliriz. Sınıflar (classes) NYPT'nin yapı taşlarıdır. Bu nedenle bu
tekniği öğrenebilmek için öncelikle sınıf kavramını, sınıfların oluşturulması ve kullanımını öğrenmek gerekir.

Sınıf Tanımlama
---------------

Sınıf tanımlamanın (sınıf oluşturmanın) genel biçimi şöyledir:

.. code-block:: text

   class <isim>: <suite>

Örneğin:

.. code-block:: python

   class Sample:
       pass

Sınıf isimleri Python programcıları tarafından genellikle *Pascal harflendirmesiyle (Pascal casting)* yazılmaktadır.
Yani isim tek bir sözcükten oluşuyorsa sözcüğün ilk harfi büyük olur. Birden fazla sözcükten oluşuyorsa her sözcüğün ilk
harfi büyük olur. Biz de kursumuzda sınıf isimlerini genel olarak Pascal casting biçiminde oluşturacağız. Python
standart kütüphanesinde built-in sınıflar (``list`` gibi, ``tuple`` gibi, ``dict`` gibi) küçük harflerle genellikle C
tarzı harflendirmeyle oluşturulmuştur. Ancak standart kütüphanenin çeşitli modüllerinde C tarzı harflendirmeyle Pascal
tarzı harflendirmeye rastlanmaktadır. Yukarıda da belirttiğimiz gibi biz kursumuzda kendi oluşturacağımız sınıfları
Pascal tarzı harflendirmeyle ifade edeceğiz.

Python'da şimdiye kadar gördüğümüz ``int``, ``float``, ``bool`` gibi temel türlerin hepsi birer sınıf kabul
edilmektedir. Benzer biçimde ``list``, ``tuple``, ``dict`` gibi türler de birer sınıftır. Kısacası Python'da her tür
aslında bir sınıf belirtmektedir. Python referans dokümanlarında hiç import etmeden kullanabildiğimiz ``int``,
``float``, ``str``, ``list``, ``set``, ``dict`` gibi sınıflara *built-in türler (built-in types)* denilmektedir.

Sınıf Türünden Nesne Yaratma
----------------------------

Sınıflar aynı zamanda birer tür de belirtmektedir. Bu durumda biz oluşturduğumuz bir sınıf türünden nesneler
yaratabiliriz. Bir sınıf türünden nesne yaratmanın genel biçimi şöyledir:

.. code-block:: text

   sınıf_ismi([argüman_listesi])

Örneğin:

.. code-block:: python

   s = Sample()

Burada ``Sample`` türünden bir nesne yaratılmıştır, bu nesnenin adresi de ``s`` değişkenine atanmıştır. ``s`` de artık
``Sample`` türünden bir nesnenin adresini tutmaktadır.

Bir sınıf türünden nesnenin yaratılmasının adeta bir fonksiyon çağrısına benzediğine dikkat ediniz. Aslında ``list``,
``tuple``, ``str`` gibi sınıflar türünden de nesneleri biz aynı sentaksla yaratabiliyorduk. Örneğin:

.. code-block:: python

   s = str()
   t = tuple()
   a = list()

Java ve C# gibi bazı programlama dillerinde sınıf türünden nesneler ``new`` anahtar sözcüğü (operatörü) kullanılarak
yaratılmaktadır. Örneğin:

.. code-block:: java

   Sample s = new Sample();        // Java ve C#'ta sınıf türünden nesne yaratımı böyle yapılıyor

.. code-block:: python

   class Sample:
       pass

   s = Sample()
   print(type(s))      # <class '__main__.Sample'>

Öznitelikler
------------

NYPT'de bir sınıf türünden nesneye o sınıf türünden bir *örnek (instance)* da denilmektedir. Yani *örnek (instance)*
sözcüğü sınıf türünden nesneler için kullanılmaktadır. Sınıflar elemanlara sahip olabilirler. Sınıf nesneleri (yani
örnekler) bileşik nesnelerdir. Yani parçalara sahiptir.

Python'da bir sınıf nesnesinin elemanlarına yani parçalarına *öznitelik (attribute)* denilmektedir. (Halbuki sınıf
nesnelerinin parçalarına C++'ta *veri elemanı (data member)*, Java ve C#'ta *alan (field)* denilmektedir.) Eğer
öznitelik bir nesnenin parçası durumunda ise buna *örnek özniteliği (instance attribute)* de denilmektedir. Özetle sınıf
nesneleri parçalardan oluşur. Nesnenin bu parçalarına *örnek özniteliği (instance attribute)* denilmektedir. Biz
anlatımlarda bazen *örnek özniteliği* bazen de *nesnenin özniteliği* diyeceğiz.

Bir nesne yaratıldığında henüz nesnenin içi boştur. Örneğin:

.. code-block:: python

   class Sample:
       pass

   s = Sample()

Burada ``s`` değişkeninin gösterdiği yerdeki nesnenin içi henüz boştur. Yani ``s``'in henüz bir özniteliği yoktur.

Bir sınıf türünden birden fazla nesne (yani örnek) yaratabiliriz. Her yarattığımız nesne aslında farklı bir nesnedir.
Dolayısıyla bu nesnelerin ``id``'leri de farklıdır. Örneğin:

.. code-block:: python

   class Sample:
       pass

   s = Sample()
   k = Sample()

Burada ``s`` değişkeni başka bir nesneyi ``k`` değişkeni de başka bir nesneyi göstermektedir. Örneğin:

.. code-block:: pycon

   >>> s = Sample()
   >>> k = Sample()
   >>> id(s)
   3104147128816
   >>> id(k)
   3104147434752

Bir sınıf nesnesi yaratıldığında içi boştur demiştik. İşte bir nesnenin *öznitelikleri (attributes)* aşağıdaki sentaksla
yaratılmaktadır:

.. code-block:: text

   <değişken_ismi>.<öznitelik_ismi> = değer

Örneğin:

.. code-block:: python

   s = Sample()
   s.a = 10
   s.b = 20
   s.c = 'ankara'

Burada biz ``s`` nesnesinin içerisinde üç tane öznitelik (örnek özniteliği) oluşturduk. Yani artık ``s``'nin üç parçası
bulunmaktadır. Tabii Python'da her zaman değişkenler adres tutarlar. ``s`` nesnesinin içerisindeki ``a``, ``b``, ve
``c`` de aslında sırasıyla ``int``, ``int`` ve ``str`` nesnelerinin adreslerini tutmaktadır. Başka bir deyişle ``s``
nesnesinin ``a``, ``b`` ve ``c`` parçaları içerisinde adresler vardır. Bu adreslerde de sırasıyla ``int`` bir nesne,
``int`` bir nesne ve ``str`` türünden bir nesne bulunmaktadır.

.. image:: _static/sinif-nesnesi-oznitelikleri.png
   :alt: s değişkeni, Sample nesnesi ve a, b, c özniteliklerinin gösterdiği nesneler
   :align: center

Python terminolojisine göre ``s`` ``Sample`` sınıfı türünden bir değişkendir. Bu ``s`` değişkeni bir ``Sample``
nesnesinin adresini tutmaktadır. Bu nesne üç parçadan oluşmaktadır. Nesnenin parçalarına *örnek öznitelikleri (instance
attribute)* denilmektedir.

Burada bir noktaya daha dikkatinizi çekmek istiyoruz. Bir nesnenin bir özniteliğini oluşturduğumuzda bu öznitelik
değerin kendisini tutmamaktadır, onun adresini tutmaktadır. Örneğin:

.. code-block:: pycon

   >>> class Sample:
   ...     pass
   ...
   >>> s = Sample()
   >>> s.a = 10
   >>> s.b = 20
   >>> s.c = 'ankara'
   >>> id(s)
   4304122256
   >>> id(s.a)
   4298523152
   >>> id(s.b)
   4298523472
   >>> id(s.c)
   4304260336

Sınıfların Öznitelikleri, Metotları ve Initializer Metodu
=========================================================

Sınıf Özniteliği ve Örnek Özniteliği
------------------------------------

Python'da *öznitelik (attribute)* sınıfa ilişkin ya da nesneye ilişkin olabilmektedir. Eğer öznitelik sınıfa ilişkinse
buna *sınıf özniteliği (class attribute)* denilmektedir. Eğer öznitelik nesneye ilişkinse buna da *örnek özniteliği
(instance attribute)* denilmektedir. Biz *nesnenin özniteliği* dediğimizde *örnek özniteliği*, *sınıfın özniteliği*
dediğimizde *sınıf özniteliği* anlaşılmalıdır.

Nesnelerin Özniteliklerinin Farklı Olabilmesi
---------------------------------------------

C++, Java ve C# gibi dillerde bir sınıf türünden farklı nesnelerin elemanları hep aynı isimli ve aynı türden olur. Ancak
Python'da böyle olmak zorunda değildir. Örneğin ``Sample`` türünden iki sınıf nesnesi olsun. Bunların elemanları yani
öznitelikleri farklı olabilir:

.. code-block:: python

   class Sample:
       pass

   s = Sample()
   k = Sample()

   s.a = 10
   s.b = 20

   k.x = 'ali'
   k.y = 12.3

Tabii NYPT'de aslında aynı sınıf türünden nesnelerin özniteliklerinin isim ve tür bakımından aynı fakat içerik
bakımından farklı olması beklenir. Yani aynı sınıf türünden nesnelerin farklı özniteliklere sahip olması NYPT bakımından
uygun değildir. Ancak Python'da istenirse böyle bir durum da oluşturulabilmektedir.

Özniteliklerin Kullanılması
---------------------------

Bir sınıf nesnesi için öznitelikler yaratıldıktan sonra bu öznitelikler istenildiği zaman
``<değişken_ismi>.<öznitelik_ismi>`` sentaksıyla kullanılabilmektedir. Nesnenin özniteliklerini *nesnenin içerisindeki
değişkenler* gibi düşünebilirsiniz. Yukarıda belirttiğimiz gibi nesnenin öznitelikleri tüm değişkenler gibi aslında
birer adres tutmaktadır. Asıl nesneler o adreslerde bulunmaktadır. Örneğin:

.. code-block:: python

   class Sample:
       pass

   s = Sample()
   s.a = 10
   s.b = 'ankara'

Burada ``s`` nesnesinin içerisinde ``a`` ve ``b`` değişkenleri yaratılmıştır. Bu değişkenler sırasıyla ``int`` türünden
nesnenin ve ``str`` türünden nesnenin adreslerini tutmaktadır:

.. image:: _static/sample-nesnesi-a-b-adresleri.png
   :alt: s değişkeni, Sample nesnesi ve a, b özniteliklerinin gösterdiği nesneler
   :align: center

.. code-block:: pycon

   >>> class Sample:
   ...     pass
   ...
   >>> s = Sample()
   >>> s.a = 10
   >>> s.b = 'ankara'
   >>> s.a
   10
   >>> s.b
   'ankara'
   >>> id(s)
   1565042138544
   >>> id(s.a)
   1565005316624
   >>> id(s.b)
   1565042285808

.. code-block:: python

   class Sample:
       pass

   s = Sample()

   s.a = 10
   s.b = 'ankara'

   print(s.a)      # 10
   print(s.b)      # ankara

Metotlar
--------

Kursumuzun ilk bölümlerinde de belirttiğimiz gibi Python'da sınıfların içerisinde fonksiyonlar olabilir. Sınıfların
içerisindeki fonksiyonlara *metot (method)* denilmektedir. Eğer bir fonksiyon sınıfların dışındaysa ona *fonksiyon
(function)*, bir sınıfın içerisindeyse ona *metot (method)* denilmektedir.

Python'da metotların en azından bir parametresi olur. Metotların ilk parametreleri özel bir anlama sahiptir.
Programcılar genel olarak metotların bu ilk parametrelerini ``self`` biçiminde isimlendirirler. Ancak bu ilk
parametrenin ``self`` biçiminde isimlendirilmesi zorunlu değildir. Örneğin:

.. code-block:: python

   class Sample:
       def foo(self):
           pass

       def bar(self, a):
           pass

       def tar(self, a, b):
           pass

   def zar():
       pass

Burada ``foo``, ``bar`` ve ``tar`` ``Sample`` sınıfının metotlarıdır. ``zar`` ise sınıf içerisinde olmadığı için bir
metot değil fonksiyondur. ``zar`` fonksiyonunun ``Sample`` sınıfı ile aynı girinti düzeyine sahip olduğuna dikkat
ediniz.

Metot Çağrısı
-------------

Bir metodun çağrılması için o metodun içinde bulunduğu sınıf türünden bir değişkenin olması gerekir. Metot çağırma
işleminin genel biçimi şöyledir:

.. code-block:: text

   <değişken_ismi>.<metot_ismi>([argüman listesi])

Yani biz önce ilgili sınıf türünden bir nesne yaratırız. Nesnenin adresi sınıf türünden değişkende tutulur. Sonra o
değişkenle *nokta* operatörünü kullanarak sınıfın metotlarını çağırırız. Örneğin:

.. code-block:: python

   s = Sample()

   s.foo()
   s.bar(10)
   s.tar(10, 20)

Metot bu biçimde çağrılırken birinci ``self`` parametresi için argüman girilmez. Metoda girilen argümanlar ``self``
parametresinden sonraki parametrelere ilişkindir. Örneğin:

.. code-block:: python

   s = Sample()

   s.foo()

Burada ``foo`` metodunun ``self`` parametresinden başka parametresi olmadığı için bir argüman girilmemiştir. Örneğin:

.. code-block:: python

   s.bar(10)

Burada 10 değeri ``bar`` metodunun ``a`` parametre değişkeni için girilmiştir. Örneğin:

.. code-block:: python

   s.tar(10, 20)

Burada 10 değeri ``tar`` metodunun ``a`` parametresi için, 20 değeri ise ``b`` parametresi için girilmiştir.

Yukarıda da belirttiğimiz gibi aslında metotların birinci parametrelerinin isminin ``self`` olması zorunlu değildir.
Python yorumlayıcısı ``self`` ismine değil birinci parametreye izleyen paragraflarda açıklanacak olan işlevi
yüklemektedir.

.. code-block:: python

   class Sample:
       def foo(self):
           print('foo')

       def bar(self, a):
           print(f'bar: {a}')

       def tar(self, a, b):
           print(f'tar: {a}, {b}')

   def zar():
       print('zar')

   s = Sample()

   s.foo()
   s.bar(10)
   s.tar(10, 20)

   zar()

Aslında biz şimdiye kadar zaten metot çağrımının nasıl yapıldığını görmüştük. Örneğin ``list`` sınıfının ``append``
metodunu ``list`` sınıfı türünden bir değişkenle çağırıyorduk:

.. code-block:: python

   a = [1, 2, 3, 4, 5]
   a.append(100)

Ya da örneğin ``dict`` sınıfının ``pop`` metodunu yine ``dict`` sınıfı türünden bir değişkenle çağırıyorduk:

.. code-block:: python

   d = {'ali': 10, 'veli': 20, 'selami': 30}

   d.pop('veli')

Sınıf Türünden Değişkenlerin Atanması
-------------------------------------

Anımsanacağı gibi Python'da her atama aslında bir adres atamasıdır. O halde bir sınıf türünden değişkeni başka bir
değişkene atarsak o değişken de asıl değişkenle aynı nesneyi gösteriyor olur. Örneğin:

.. code-block:: python

   class Sample:
       pass

   s = Sample()
   s.a = 10
   s.b = 20

   k = s

   print(k.a)      # 10
   print(k.b)      # 20

Burada ``s`` ya da ``k`` değişkeninin kullanmanın hiçbir farkı yoktur. Çünkü bunlar aynı ``Sample`` nesnesini gösteriyor
durumdadır.

self Parametresi
----------------

Metotların en azından bir parametresi olmak zorunda olduğunu belirtmiştik. Bu parametrenin de genellikle ``self``
biçiminde isimlendirildiğini söylemiştik. Peki bu ``self`` parametresinin anlamı nedir? İşte metotlar ilgili sınıf
türünden değişkenlerle çağrılırlar. Her zaman ``self`` parametresine metodun çağrılmasında kullanılan değişken (yani
onun içindeki adres) atanmaktadır. Başka bir deyişle ``self`` parametresi metodun çağrılmasında kullanılan nesneyi
gösteren bir değişkendir. Örneğin:

.. code-block:: python

   class Sample:
       def foo(self, a, b):
           pass

   s = Sample()
   s.foo(10, 20)

Burada ``s`` değişkeni (yani onun içindeki adres) ``self`` parametresine, 10 değeri (yani 10 değerinin bulunduğu
nesnenin adresi) ``a`` parametre değişkenine ve 20 değeri de (yani 20 değerinin bulunduğu nesnenin adresi) ``b``
parametre değişkenine atanmaktadır. Burada ``self`` tamamen ``s`` ile aynı nesneyi gösterir duruma gelmektedir.

Yukarıda da belirttiğimiz gibi bir sınıf türünden değişken başka bir değişkene atanabilir. Bu durumda iki değişken de
aynı nesneyi gösteriyor durumda olur. Nesneye hangi değişkenle erişildiğinin bir önemi yoktur. Örneğin:

.. code-block:: python

   s = Sample()

   s.a = 10
   k = s

Python'da bütün atamalar adres ataması olduğuna göre ``k = s`` işleminde ``s``'in içerisindeki adres ``k``'ya
atanmıştır. Bu durumda ``s`` ve ``k`` aynı nesneyi göstermektedir. O halde ``s.a`` ile ``k.a`` arasında hiçbir farklılık
yoktur. Çünkü ``s.a`` *s değişkeninin içerisindeki adresteki nesnenin a özniteliği* anlamına gelmektedir. ``k.a`` da *k
değişkeninin içerisindeki adresteki, nesnenin a özniteliği* anlamına gelir. O halde iki ifade arasında hiçbir farklılık
yoktur.

.. code-block:: python

   class Sample:
       pass

   s = Sample()
   s.a = 10

   k = s

   print(s.a)
   print(k.a)

   print(id(s))        # 1781626597584
   print(id(k))        # 1781626597584

   print(id(s.a))      # 1781443422800
   print(id(k.a))      # 1781443422800

NYPT'te aslında bir sınıf ortak veriler (data'lar) üzerinde işlem yapan fonksiyonların oluşturduğu bir veri yapısıdır.
Sınıfın metotları aynı nesne üzerinde işlem yapmaktadır. Örneğin:

.. code-block:: python

   s = Sample()
   ...

   s.foo()
   s.bar()
   s.tar()

Burada ``foo``, ``bar`` ve ``tar`` metotlarının ``self`` parametrelerine aynı ``s`` nesnesi geçirilmiştir. O halde bu
metotlar aslında ``s`` üzerinde işlem yapma potansiyeline sahiptir. Başka bir deyişle bir sınıfın metotları aynı
nesnenin öznitelikleri üzerinde işlem yapan fonksiyonlar gibidir.

Yukarıda da belirttiğimiz gibi bir metot çağrılırken her zaman metodun çağrılmasında kullanılan değişken (yani onun
içerisindeki adres) metodun birinci parametresi olan ``self`` parametresine atanmaktadır. Bu durumda ``self``
parametresi metodun çağrılmasında kullanılan değişken ile aynı nesneyi gösterir durumda olur. Metotlar ilgili sınıf
türünden bir değişkenle çağrıldığına göre o değişkenin atanacağı metotta bir ``self`` parametresinin bulunması
gerekmektedir.

Aşağıdaki örnekte ``self`` parametresi ile ``s`` aynı nesneyi gösteriyor durumdadır. Dolayısıyla nesnenin ``a``
özniteliğine ``self`` parametresiyle de erişilebilmiştir:

.. code-block:: python

   class Sample:
       def foo(self):
           print(self.a)       # 10

   s = Sample()
   s.a = 10

   s.foo()

Burada ``s`` ile ``self`` aslında aynı nesneyi göstermektedir. Dolayısıyla biz ``self.a`` ifadesi ile nesnenin ``a``
örnek özniteliğine erişebilmekteyiz.

.. code-block:: python

   class Sample:
       def foo(self):
           print(self.a)       # 10

   s = Sample()
   s.a = 10

   s.foo()

Yukarıdaki işlemin tersini de yapabiliriz. Yani metodun içerisinde nesnenin özniteliklerini yaratabiliriz. Yaratılan bu
öznitelikleri daha sonra kullanabiliriz:

.. code-block:: python

   class Sample:
       def set(self):
           self.a = 10
           self.b = 20

   s = Sample()
   s.set()

   print(s.a, s.b)         # 10 20

Burada ``set`` metodu içerisinde ``self.a = 10`` ve ``self.b = 20`` ile ``self`` değişkeninin gösterdiği yerdeki
nesnenin ``a`` ve ``b`` öznitelikleri oluşturulmuştur. ``self`` ile ``s`` aynı nesneyi gösterdiğine göre biz bu ``a`` ve
``b`` özniteliklerine ``s`` yoluyla da erişebiliriz.

.. code-block:: python

   class Sample:
       def set(self):
           self.a = 10
           self.b = 20

   s = Sample()
   s.set()

   print(s.a, s.b)         # 10 20

Dunder İsimler
--------------

Modüller konusunda da belirtmiştik, Python'da başında ve sonunda iki alt tire olan özel bazı isimler kullanılmaktadır.
Örneğin ``__init__``, ``__add__`` gibi. ``__xxx__`` biçimindeki isimleri *dunderscore xxx* ya da *dunder xxx* biçiminde
ifade ettiğimizi söylemiştik. Yani örneğin biz *dunder init* demekle ``__init__`` ismini, *dunder add* demekle
``__add__`` ismini kastediyor olmaktayız.

Initializer Metodu
------------------

Python'da sınıfların ``__init__`` isimli özel bir metotları vardır. Bu metotlara *initializer* ya da bazen *constructor*
da denilmektedir. ``__init__`` metodu bir sınıf türünden nesne yaratıldığında otomatik olarak çağrılan bir metottur.
Örneğin:

.. code-block:: python

   class Sample:
       def __init__(self):
           pass

   s = Sample()

Burada ``Sample`` nesnesi ``Sample()`` ifadesi ile yaratılmak istendiğinde Python yorumlayıcısı önce nesneyi yaratır.
Sonra yaratılan nesnenin adresini ``self`` parametresine geçirerek ``__init__`` metodunu çağırır, ondan sonra ``s``
değişkenine atamayı yapar. Yani önce ``__init__`` metodu çağrılıp sonra nesnenin adresi ``s`` değişkenine atanmaktadır.

Aşağıdaki örnekte ``Sample`` sınıfı türünden her nesne yaratıldığında yorumlayıcı tarafından sınıfın ``__init__`` metodu
otomatik bir biçimde çağrılacaktır.

.. code-block:: python

   class Sample:
       def __init__(self):
           print('__init__ called')

   s = Sample()
   print('Ok')
   k = Sample()

Yukarıda da belirttiğimiz gibi bir sınıf türünden nesne yaratılmak istendiğinde önce nesne yaratılır. Sonra sınıfın
otomatik bir biçimde ``__init__`` metodu çağrılır. Ondan sonra nesnenin adresi değişkene atanır. Örneğin:

.. code-block:: python

   s = Sample()

Burada ``__init__`` çağrıldıktan sonra ``s``'e atama yapılacaktır. ``__init__`` metodunun ``self`` parametresi henüz
(yani yeni) yaratılmış olan nesneyi belirtmektedir. İşte programcı tipik olarak yarattığı nesnenin özniteliklerini
``__init__`` metodu içerisinde oluşturmaktadır. Böylece yaratılan her nesne aynı elemanlara yani özniteliklere sahip
olur. Örneğin:

.. code-block:: python

   class Sample:
       def __init__(self):
           self.a = 10
           self.b = 20

   s = Sample()
   k = Sample()

   print(s.a, s.b)
   print(k.a, k.b)

Burada ``s`` ve ``k`` değişkenlerinin gösterdiği yerdeki nesnelerin öznitelikleri ``__init__`` tarafından yaratılmıştır.
Böylece ``s``'in gösterdiği nesnenin içerisinde de ``k``'nın gösterdiği nesnenin içerisinde de ``a`` ve ``b``
öznitelikleri oluşturulmuştur.

.. code-block:: python

   class Sample:
       def __init__(self):
           self.a = 10
           self.b = 20

   s = Sample()
   k = Sample()

   print(s.a, s.b)
   print(k.a, k.b)

C++, Java ve C# gibi diğer nesne yönelimli programlama dillerinde de bir nesne yaratıldığında sınıfın bir metodu
otomatik olarak çağrılmaktadır. Bu dillerde bu otomatik çağrılan metoda *constructor (yapıcı fonksiyon ya da metot)*
denilmektedir. Python'daki ``__init__`` metodu bu dillerdeki *constructor* metotlarına benzemektedir. Ancak Python'da
``__init__`` metoduna *constructor* değil *initializer* denilmektedir.

Initializer Metoduna Parametre Geçirilmesi
------------------------------------------

``__init__`` metodunun ``self`` dışında başka parametreleri de olabilir. Bu durumda nesne yaratılırken bu parametreler
için de argüman girilmelidir. Örneğin:

.. code-block:: python

   class Sample:
       def __init__(self, a, b):
           self.a = a
           self.b = b

Burada nesneyi yaratırken parantezlerin içerisinde ``a`` ve ``b`` için iki argüman girmeliyiz. Örneğin:

.. code-block:: python

   s = Sample(10, 20)

Burada ``Sample(10, 20)`` ifadesi ile yeni yaratılan nesnenin adresi ``self`` parametresine, 10 nesnesinin adresi ``a``
parametresine, 20 nesnesinin adresi de ``b`` parametresine aktarılır. Bu parametreler de nesnenin özniteliklerine
atanmıştır.

Python programcıları genellikle (ama her zaman değil) diğer metotlarda da kullanabilmek için ``__init__`` metoduna
geçirilen parametreleri kullanarak nesnede öznitelikler oluşturmaktadır.

.. code-block:: python

   class Sample:
       def __init__(self, a, b):
           self.a = a
           self.b = b

   s = Sample(10, 20)
   print(s.a, s.b)         # 10 20

   k = Sample(30, 40)
   print(k.a, k.b)         # 30 40

Aşağıdaki örnekte sınıfın ``__init__`` metodunda ``a`` ve ``b`` isimli iki örnek özniteliği yaratılmıştır. ``disp``
metodunda da bunlar ekrana yazdırılmıştır.

.. code-block:: python

   class Sample:
       def __init__(self, a, b):
           self.a = a
           self.b = b

       def disp(self):
           print(self.a, self.b)

   s = Sample(10, 20)
   k = Sample(30, 40)

   s.disp()        # 10 20
   k.disp()        # 30 40

Tabii biz nesnenin özniteliklerini başka bir metotlarda da yaratabiliriz. ``__init__`` metodunun diğer metotlardan tek
farkı yorumlayıcı tarafından otomatik biçimde çağrılmasıdır. Aşağıdaki örnekte nesnenin ``a`` ve ``b`` öznitelikleri
``__init__`` metodunda değil ``set`` metodunda yaratılmıştır. Ancak bu ``set`` metodu yorumlayıcı tarafından otomatik
çağrılmadığı için programcı tarafından çağrılmıştır.

.. code-block:: python

   class Sample:
       def set(self, a, b):
           self.a = a
           self.b = b

       def disp(self):
           print(self.a, self.b)

   s = Sample()
   k = Sample()

   s.set(10, 20)
   k.set(30, 40)

   s.disp()
   k.disp()

Sınıf Kavramı ve NYPT
---------------------

İnsanları hayvanlardan ayıran en önemli özellik nedir? Pek çok kişi böyle bir soru sorulduğunda *düşünmek* biçiminde
yanıt vermektedir ve insanın *düşünen bir hayvan* olduğunu belirtmektedir. Aslında böyle bir tanımlama yanlıştır. Her ne
kadar tam insanlar gibi olmasa da hayvanlar da düşünebilmektedir. İnsanı hayvandan ayıran asıl önemli özellik insanların
kavram oluşturabilmesidir. İnsanlar birbirine benzeyen nesneleri bir isimle sınıflandırmış ve bu isimleri kullanarak
daha üst düzey bir düşünce biçimi oluşturmuştur. Örneğin aslında doğada *ağaç* diye bir nesne yoktur. Biz birbirine
benzer birtakım nesnelere *ağaç* demekteyiz. Ağaç bir kavramdır, gerçek bir nesne değildir. Sokağımızdaki ağaçlar bu
ağaç kavramının örnekleridir. İşte insanlar evrim süreci içerisinde dış dünyadaki birbirine benzeyen nesnelere ilişkin
kavramlar oluşturmuş ve onların sembolik görüntülerini zihinlerinde oluşturabilmiştir. Bunun bir sonucu olarak da diller
ortaya çıkmıştır. Bir kedi için bir köpek için ağaç diye bir kavram yoktur. Onların dünyasında somut ağaçlar vardır. Bir
kedi ya da köpek ağacı görünce onunla ilgili işlemler yapabilir ancak bu ağaç algı planının dışına çıktığında artık onun
için yok olmuştur. Onun zihinsel temsilini yapamamaktadır.

Kavramlar gerçek dünyada yoktur. Gerçek dünyada bu kavramlara uygun örnekler (instances) vardır. Ağaç bizim kafamızda
uydurduğumuz bir şeydir. Gerçek dünyada ağaç diye bir şey yoktur. Somut birbirine benzer ama hepsi farklı olan nesneler
vardır. Biz bir mağazadaki aynı renkte iki sandalyenin aynı olduğunu varsayarız. Aslında onlar birbirlerinin aynısı
değildir. Tabii eğer insanlar bu biçimde kavram oluşturmasaydı karmaşık dış dünyayı zihinlerinde temsil edemezlerdi.
Aslında kavramlar kısıtlı donanıma sahip insan beyninin gerçek dünyayı basit bir biçimde modellemek için oluşturdukları
mantıksal imgelemlerdir.

Peki bir sınıf nedir? Aslında sınıf örnek özniteliklerinden ve metotlardan oluşan bir veri yapısıdır. Sınıflar belli bir
konuda işlemleri yapan metotlara sahiptirler. Bu metotlar da nesnenin özniteliklerini ortak bir biçimde kullanmaktadır.

Bir proje NYPT'de modellenirken önce projedeki tüm kavramlar sınıflarla temsil edilir. Sonra bu sınıflar türünden gerçek
nesneler oluşturulur. Program bu nesneleri kullanarak yazılmaktadır. Örneğin biz hastane otomasyonunu NYPT'de modellemek
istersek önce hastane kavramını, doktor kavramını, hemşire kavramını bir sınıfla temsil ederiz. Sonra bu örneğin
hastanemizde 5 tane doktor varsa 5 tane ``Doktor`` sınıfı türünden nesne yaratırız. Artık doktoru bir kavram olmaktan
çıkartıp gerçek doktor nesnelerini oluşturmuş oluruz. Benzer biçimde hemşireler için ``Hemşire`` sınıfı türünden
nesneler oluştururuz. Her hasta için ``Hasta`` sınıfı türünden nesneler yaratırız. Programımızı bu nesneleri kullanarak
ilgili sınıfların metotlarını çağırarak yazarız.

Yukarıda da belirttiğimiz gibi NYPT'de bizim ilgilendiğimiz her kavram bir sınıfla temsil edilmelidir. Örneğin tarih bir
kavramdır. İçerisinde gün, ay ve yıl bilgilerini içeren zamanda belli bir yer belirten bir kavramdır. Biz de örneğin
tarih bilgilerini ``Date`` isimli bir sınıfla temsil edebiliriz:

.. code-block:: python

   class Date:
       def __init__(self, day, month, year):
           self.day = day
           self.month = month
           self.year = year

       def disp(self):
           print(f'{self.day:02d}/{self.month:02d}/{self.year:04d}')

.. code-block:: python

   class Date:
       def __init__(self, day, month, year):
           self.day = day
           self.month = month
           self.year = year

       def disp(self):
           print(f'{self.day:02d}/{self.month:02d}/{self.year:04d}')

   d = Date(19, 9, 2023)           # 19/09/2023
   d.disp()

Date, Complex ve Point Sınıfları
--------------------------------

Aşağıdaki örnekte ``Complex`` sınıfı bir karmaşık sayıyı temsil etmektedir. ``Complex`` nesnesinin tutacağı karmaşık
sayının gerçek ve sanal kısımları ``__init__`` metodunda nesnenin özniteliklerinde saklanmış ``disp`` metodunda bunlar
ekrana yazdırılmıştır.

.. code-block:: python

   class Complex:
       def __init__(self, real, imag):
           self.real = real
           self.imag = imag

       def disp(self):
           print(f'{self.real}+{self.imag}i')

   z = Complex(3, 2)
   z.disp()

Aşağıdaki örnekte de bir nokta ``Point`` isimli bir sınıfla temsil edilmiştir. Sınıfın ``__init__`` metodunda noktanın
``x`` ve ``y`` bileşenleri nesnenin ``x`` ve ``y`` özniteliklerine atanmıştır. ``disp`` metodu da nesne içerisindeki bu
``x`` ve ``y`` özniteliklerini yazdırmaktadır.

.. code-block:: python

   class Point:
       def __init__(self, x, y):
           self.x = x
           self.y = y

       def disp(self):
           print(f'({self.x},{self.y})')

   pt = Point(3, 2)
   pt.disp()

Point Sınıfına Başka Metotlar Eklenmesi
---------------------------------------

Bir sınıf bir konuyla ilgili belli işlemleri yapmak amacıyla yazılır. Tipik olarak biz bir sınıf nesnesini yaratırken
``__init__`` metoduna argümanlar geçeriz. ``__init__`` metodu bunları nesnenin özniteliklerinde saklar. Diğer metotlar
da ``self`` yoluyla bunlara erişerek faydalı işlemler yaparlar. Yukarıda verdiğimiz ``Date``, ``Complex``, ``Point``
gibi sınıflarda biz yalnızca birkaç bilgiyi nesnenin özniteliklerinde tutup ``disp`` metodunda onları ekrana yazdırdık.
Oysa ``Date`` gibi bir sınıfın tarihler üzerinde faydalı işlemler yapan pek çok metodu olabilir. Örneğin ``Date`` sınıfı
bir tarihten belli gün sonranın ya da öncenin tarihini veren, iki tarih arasındaki gün farkının elde edilmesini sağlayan
metotlara sahip olabilir. Örneğin biz yukarıdaki ``Point`` sınıfına başka faydalı metotlar da ekleyebiliriz. Sınıfın
``shift`` metodu nesnenin tuttuğu noktayı öteleyebilir, ``distance`` metodu iki nokta arasındaki uzaklığa geri
dönebilir:

.. code-block:: python

   import math

   class Point:
       def __init__(self, x, y):
           self.x = x
           self.y = y

       def shift(self, deltax, deltay):
           self.x += deltax
           self.y += deltay

       def distance(self, pt):
           return math.sqrt((self.x - pt.x) ** 2 + (self.y - pt.y) ** 2)

       def disp(self):
           print(f'({self.x}, {self.y})')

Burada ``distance`` metoduna dikkat ediniz. Biz bu metodu şöyle çağırabiliriz:

.. code-block:: python

   pt1 = Point(3, 2)
   pt2 = Point(1, 4)

   dist = pt1.distance(pt2)

Burada ``pt1`` metodun ``self`` parametresine, ``pt2`` de metodun ``pt`` parametresine aktarılacaktır. Dolayısıyla metot
da ``pt1`` ile ``pt2`` arasındaki uzaklığa geri dönecektir.

.. code-block:: python

   import math

   class Point:
       def __init__(self, x, y):
           self.x = x
           self.y = y

       def shift(self, deltax, deltay):
           self.x += deltax
           self.y += deltay

       def distance(self, pt):
           return math.sqrt((self.x - pt.x) ** 2 + (self.y - pt.y) ** 2)

       def disp(self):
           print(f'({self.x}, {self.y})')

   pt1 = Point(3, 2)
   pt1.disp()
   pt1.shift(1, -1)
   pt1.disp()

   pt2 = Point(3, 5)

   dist = pt1.distance(pt2)
   print(dist)

=======================================
Sınıflar ve Nesne Yönelimli Programlama
=======================================

Standart Kütüphanedeki Sınıflar
===============================

Python'un standart kütüphanesindeki modüller içerisinde hem fonksiyonlar hem de sınıflar vardır. Örneğin ``datetime``
modülünün içerisindeki ``date`` sınıfı tarih bilgisini temsil etmektedir. Biz bir ``date`` nesnesini yıl, ay, gün
değerlerini vererek yaratırız. Sonra da bu tarih bilgisi üzerinde çeşitli işlemler yaparız. Örneğin sınıfın ``weekday``
isimli metodu bizim verdiğimiz tarihin hangi gün olduğunu bize bir sayı olarak verir (0 = Pazartesi, 1 = Salı, 2 =
Çarşamba, ...). Örneğin:

.. code-block:: python

    import datetime

    d = datetime.date(1920, 4, 23)
    days = ['Pazartesi', 'Salı', 'Çarşamba', 'Perşembe', 'Cuma', 'Cumartesi', 'Pazar']
    print(days[d.weekday()])        # Cuma

Biz ``date`` nesnesinin içerisindeki tarih bileşenlerini nesnenin ``day``, ``month`` ve ``year`` özniteliklerinden
istersek geri alabiliriz. Örneğin:

.. code-block:: python

    d = datetime.date(1920, 4, 23)

    print(d.day, d.month, d.year)

.. code-block:: python

    import datetime

    d = datetime.date(2022, 9, 14)

    print(d)
    print(d.day, d.month, d.year)

    days = ['Pazartesi', 'Salı', 'Çarşamba', 'Perşembe', 'Cuma', 'Cumartesi', 'Pazar']
    print(days[d.weekday()])

Complex Sınıfına add, sub ve multiply Metotlarının Eklenmesi
============================================================

Şimdi karmaşık sayıyı temsil eden ``Complex`` sınıfına ``add``, ``sub`` ve ``multiply`` metotlarını ekleyelim. İki
karmaşık sayı toplanırken ve çıkartılırken gerçek kısımlar kendi aralarında, sanal kısımlar da kendi aralarında toplanıp
çıkartılmaktadır. Çarpma işleminde de iki gerçek sayının bileşenleri birbirleriyle çarpılmaktadır.

.. code-block:: python

    class Complex:
        def __init__(self, real, imag):
            self.real = real
            self.imag = imag

        def disp(self):
            print(f'{self.real}+{self.imag}i')

        def add(self, z):
            result = Complex(0, 0)
            result.real = self.real + z.real
            result.imag = self.imag + z.imag
            return result

        def sub(self, z):
            result = Complex(0, 0)
            result.real = self.real - z.real
            result.imag = self.imag - z.imag
            return result

        def multiply(self, z):
            result = Complex(0, 0)
            result.real = self.real * z.real - self.imag * z.imag
            result.imag = self.real * z.imag + self.imag * z.real
            return result

    x = Complex(3, 2)
    y = Complex(2, 1)

    z = x.add(y)
    z.disp()

    z = x.sub(y)
    z.disp()

    z = x.multiply(y)
    z.disp()

list, tuple, set ve dict Sınıfları
==================================

Yukarıda da belirttiğimiz gibi aslında daha önce görmüş olduğumuz ``list``, ``tuple``, ``set``, ``dict`` birer sınıftır.
Zaten biz daha önce bu sınıflar türünden nesneler yaratıp onların metotlarını çağırarak faydalı işlemler yapmıştık.
Örneğin ``sort`` metodu ``list`` sınıfının içerisindedir. Biz de bir listeyi sıraya dizmek için ``sort`` metodunu
``list`` türünden bir değişkenle çağırırız. Örneğin:

.. code-block:: python

    a = [19, 12, 8, 40, 43]
    a.sort()
    print(a)

.. code-block:: python

    a = [1, 2, 3, 4, 5]

    print(a)

    a.pop(2)
    print(a)

    a.append(100)
    print(a)

Bir Metodun Bir Nesneyle Çağrılmasının Anlamı
=============================================

Peki bir metodun ilgili sınıf türünden bir değişkenle çağrılmasının anlamı nedir? İşte örneğin ``x.foo()`` gibi bir
çağrı ``foo`` metodunun ``x`` değişkeninin gösterdiği yerdeki nesne üzerinde (kısaca buna ``x`` nesnesi üzerinde
diyebiliriz) işlem yapacağı anlamına gelir. Yani metotlar spesifik bir nesne üzerinde işlem yaparlar. Bu nedenle bir
nesne ile çağrılırlar. Biz bir metodu hangi nesneyle çağırırsak o metot aslında o nesnenin elemanları yani öznitelikleri
üzerinde işlem yapar. Örneğin:

.. code-block:: python

    a.append(10)

Burada ``append`` metodu ``a`` listesine eleman eklemektedir. Fakat örneğin:

.. code-block:: python

    b.append(10)

Burada ``append`` metodu ``b`` listesine eleman eklemektedir. Örneğin:

.. code-block:: python

    val = d.get(10)

Burada ``get`` metodu ``d`` isimli sözlük nesnesinin içerisindeki 10 anahtarına karşı gelen değeri bize vermektedir.
Halbuki örneğin:

.. code-block:: python

    val = k.get(10)

Burada ``get`` metodu ``k`` sözlüğünün içerisindeki 10 anahtarına karşı gelen değeri vermektedir.

O halde metotlar *bir kavrama ilişkin bir nesne (örnek) üzerinde* belli işlemleri yapan fonksiyonlardır.

Method Overloading ve Default Argümanlar
========================================

Daha önceden de fonksiyonlar konusunda belirttiğimiz gibi Python'da diğer bazı nesne yönelimli dillerde bulunan
*function overloading* ya da *method overloading* denilen özellik yoktur. Yani Python'da aynı isimli tek bir fonksiyon
ya da metot bulunabilir. Fakat istersek metotlarımızın parametre değişkenlerine default değerler verebiliriz. Bu sayede
diğer dillerdeki *method overloading* benzeri bir durumu oluşturmuş oluruz. Örneğin C++, Java ve C# gibi dillerde
sınıfın *yapıcı fonksiyonu (constructor)* overload edilebilmektedir. Böylece nesne farklı biçimlerde
yaratılabilmektedir. Halbuki Python'da sınıf içerisinde yalnızca bir tane ``__init__`` metodu bulunabilir. Farklı
parametrelerle nesnenin yaratılması ancak default argümanlarla yapılabilmektedir. Örneğin:

.. code-block:: python

    class Complex:
        def __init__(self, real = 0, imag = 0):
            self.real = real
            self.imag = imag

Burada biz ``Complex`` nesnesini aşağıdaki gibi farklı parametrelerle yaratabiliriz:

.. code-block:: python

    x = Complex()
    y = Complex(10)
    z = Complex(10, 20)

.. code-block:: python

    class Complex:
        def __init__(self, real = 0, imag = 0):
            self.real = real
            self.imag = imag

        def disp(self):
            print(f'{self.real}', end='')
            if self.imag != 0:
                print(f' + {self.imag}i')
            else:
                print()

    x = Complex(6, 5)
    y = Complex(6)
    z = Complex()

    x.disp()            # 6+5i
    y.disp()            # 6
    z.disp()            # 0

Sınıfların Değiştirilebilir (Mutable) Olması
============================================

Sınıflar *değiştirilebilir (mutable)* türlerdir. Yani bir sınıfın örnek özniteliklerini biz değiştirebiliriz. Örneğin:

.. code-block:: python

    class Sample:
        def __init__(self, a, b):
            self.a = a
            self.b = b

    s = Sample(10, 20)

Burada ``s`` değişkeni ``Sample`` nesnesinin adresini tutmaktadır. Tabii nesnenin ``a`` ve ``b`` öznitelikleri de
aslında adres tutar. Yani nesne yaratıldığında bellekte şöyle bir durum oluşacaktır:

.. image:: _static/sinif-nesnesi-1.png
   :align: center
   :alt: s değişkeni, a özniteliği 10 ve b özniteliği 20 olan Sample nesnesini göstermektedir

Sınıf nesnelerinin değiştirilebilir olması demek nesnenin özniteliklerine başka nesnelerin adreslerinin atanabilmesi
demektir. Örneğin:

.. code-block:: python

    s = Sample(10, 20)
    s.a = 30

Burada artık nesnenin ``a`` özniteliği 30 değerinin adresini göstermektedir:

.. image:: _static/sinif-nesnesi-2.png
   :align: center
   :alt: s değişkeni, a özniteliği 30 ve b özniteliği 20 olan Sample nesnesini göstermektedir

Metotların Sınıf İsmiyle Çağrılması
===================================

Sınıfların metotları alternatif biçimde sınıf ismi ile de çağrılabilmektedir:

.. code-block:: text

    <sınıf_ismi>.<metot_ismi>(değişken, ...)

Ancak bu çağrı biçiminde ``self`` parametresini açıkça argüman olarak geçirmek gerekir. Örneğin:

.. code-block:: python

    class Sample:
        def foo(self):
            pass

        def bar(self, a):
            pass

    s = Sample()

    s.foo()
    s.bar(10)

    Sample.foo(s)
    Sample.bar(s, 10)

Burada örneğin ``s.foo()`` çağrısı ile ``Sample.foo(s)`` çağrısı tamamen eşdeğerdir. Ancak birinci çağrı yani
``s.foo()`` çağrısı tercih edilmelidir.

.. code-block:: python

    class Sample:
        def foo(self):
            print('foo')

        def bar(self, a):
            print(f'bar: {a}')

    s = Sample()

    s.foo()
    s.bar(10)

    Sample.foo(s)
    Sample.bar(s, 10)

Tabii alternatif sentaksı biz diğer built-in sınıflarda da kullanabiliriz.

.. code-block:: python

    a = [1, 2, 3, 4, 5]
    print(a)

    list.append(a, 10)      # a.append(10)
    list.append(a, 20)      # a.append(20)

    print(a)

Sınıf Tanımlamasının Deyim Statüsünde Olması
============================================

Aslında sınıflar da Python'da deyim statüsündedir. Yorumlayıcı bir sınıf tanımlaması ile karşılaştığında onun
içerisindeki deyimleri de çalıştırmaktadır. Örneğin:

.. code-block:: python

    class Sample:
        print('one')

        def foo(self):
            pass

        print('two')

        def bar(self):
            pass

        print('three')

Biz bu sınıf türünden hiçbir nesne yaratmasak bile yorumlayıcı yine de sınıfın içerisindeki kodları çalıştırmaktadır.
Biz bu programı çalıştırdığımızda aşağıdaki yazıları ekranda göreceğiz:

.. code-block:: text

    one
    two
    three

Sınıf Öznitelikleri (Sınıf Değişkenleri)
========================================

Biz *bir nesnenin özniteliği* demekle nesnenin elemanlarını kastetmekteyiz. *Nesnenin özniteliği* ile *sınıfın örnek
özniteliği* aynı anlamdadır. Nesnenin özniteliklerine İngilizce *instance attributes* denilmektedir. Ancak Python'da bir
de *sınıf öznitelikleri (class attribute)* denilen bir kavram vardır. Biz *sınıf özniteliği* yerine bazen *sınıf
değişkenleri* de diyeceğiz. Peki sınıf öznitelikleri nasıl yaratılmaktadır ve nasıl kullanılmaktadır?

Anımsanacağı gibi bir değişken tüm fonksiyonların dışında yaratılmışsa ona *global değişken* diyorduk. Bir fonksiyonun
ya da metodun içerisinde yaratılmışsa ona *yerel değişken* diyorduk. Fonksiyonların parametre parantezleri içerisindeki
değişkenlere de *parametreler* ya da *parametre değişkenleri* diyorduk. İşte bir değişken bir sınıfın içerisinde de
yaratılabilir. Bunlara da *sınıfın öznitelikleri ya da sınıf değişkenleri* denilmektedir. Örneğin:

.. code-block:: python

    x = 10                  # x global bir değişken

    def foo():
        y = 20              # y yerel bir değişken

    class Sample:
        z = 30              # sınıfın özniteliği (sınıf değişkeni)

        def bar(self):
            k = 40          # k yerel değişken

    s = Sample()
    s.a = 10            # a örnek özniteliği

Yukarıdaki örnekte ``z`` değişkeninin sınıf içerisinde yaratıldığını görüyorsunuz. Bu değişken sınıfın bir
özniteliğidir.

Sınıf Özniteliklerinin Kullanımı
================================

Bir sınıfın öznitelikleri sınıfın içerisinde doğrudan ismiyle kullanılabilir. Ancak sınıfın dışından ve sınıfın
metotları içerisinden sınıf ismi ve nokta operatörü ile niteliklendirilerek kullanılabilmektedir. Örneğin:

.. code-block:: python

    class Sample:
        x = 10

        def foo():
            print(Sample.x)     # metot içerisinden x'i doğrudan kullanamayız, sınıf ismiyle kullanmalıyız

        print(x)                # doğrudan kullanılabilir

    print(Sample.x)             # dışarıdan x'i doğrudan kullanamayız sınıf ismiyle kullanmalıyız

Fonksiyon Tanımlamasının Deyim Statüsünde Olması
================================================

Anımsanacağı gibi fonksiyon tanımlama işlemi de aslında Python'da bir deyim statüsündeydi. Yorumlayıcı bir fonksiyonun
tanımlandığını gördüğünde bir fonksiyon nesnesi yaratıyordu, fonksiyonun iç kodlarını o nesnenin içerisine
yerleştiriyordu. Sonra da bu nesnenin adresini fonksiyon ismi olan değişkene atıyordu. Örneğin:

.. code-block:: python

    def foo():
        pass

Burada aslında ``foo`` sıradan bir değişkendir. İçerisinde bir fonksiyon nesnesinin adresi vardır. Python'da ``(...)``
operatörü *operand olan değişkenin içerisindeki adresteki fonksiyon nesnesinin içerisinde kodu çalıştır* anlamına
gelmektedir. Örneğin:

.. code-block:: python

    foo()

Bu işlem aslında *foo değişkeninin içerisindeki adreste bulunan fonksiyon nesnesinin içerisindeki kodun çalıştırılacağı*
anlamına gelmektedir. Dolayısıyla anımsanacağı gibi Python'da *fonksiyonlar birinci sınıf vatandaştır*. Örneğin:

.. code-block:: python

    bar = foo
    bar()

Metotların Deyim Statüsünde Olması
==================================

Aslında sınıfın metotları da deyim statüsündedir. Bir fonksiyon için yapılanların aynısı metotlar için de yapılır. Bu
durumda metot isimleri aslında sınıf değişkenleri gibidir. Başka bir deyişle sınıfın özniteliği durumundadır. Örneğin:

.. code-block:: python

    class Sample:
        x = 10

        def foo(self):
            pass

Burada teknik olarak ``x`` de ``foo`` da bu sınıfın birer değişkenidir. Biz sınıf değişkenlerini dışarıdan sınıf ismi
ile kullanabiliyorduk. İşte zaten metodun alternatif çağrımı bu yüzden geçerlidir. Örneğin:

.. code-block:: python

    Sample.x = 20           # geçerli

    s = Sample()
    Sample.foo(s)           # geçerli

.. code-block:: python

    class Sample:
        x = 10

        def foo(self):
            pass

    print(type(Sample.x))       # <class 'int'>
    print(type(Sample.foo))     # <class 'function'>

Metot İsimlerinin Başka Bir Sınıf Değişkenine Atanması
======================================================

Mademki metot isimleri aslında fonksiyon nesnelerini gösteren birer sınıf değişkenidir. O halde bir metot ismini biz
başka bir sınıf değişkenine atayabiliriz. Bu durumda her iki sınıf değişkeni de aslında aynı fonksiyon nesnesini
gösterir durumda olur. Örneğin:

.. code-block:: python

    class Sample:
        def foo(self):
            print('foo')

        x = foo

Burada ``foo`` da ``x`` de aslında ``Sample`` sınıfının bir değişkeni yani özniteliğidir. Dolayısıyla ``foo`` ismiyle
yapabileceğimiz her şeyi ``x`` ismiyle de yapabiliriz. Örneğin:

.. code-block:: python

    s = Sample()

    s.foo()
    s.x()               # foo çağrılacak

    Sample.foo(s)
    Sample.x(s)         # foo çağrılacak

Sınıf Özniteliklerinin Sınıf Türünden Değişkenlerle Kullanılması
================================================================

Aslında Python'da sınıfın öznitelikleri (yani sınıf değişkenleri) dışarıdan sınıf ismiyle kullanılabildiği gibi o sınıf
türünden bir değişkenle de kullanılabilmektedir. Ancak sınıf değişkenlerinin sınıf türünden değişkenlerle kullanılması
yanlış anlaşılmalara yol açtığı için pek tavsiye edilmemektedir. Örneğin:

.. code-block:: python

    class Sample:
        x = 10

        def foo(self):
            pass

    s = Sample()

    print(s.x)              # geçerli ama yanlış anlaşılabilir!
    print(Sample.x)         # tavsiye edilen biçim

Nesnenin ve Sınıfın Aynı İsimli Öznitelikleri
=============================================

Hem nesnenin hem de sınıfın aynı isimli öznitelikleri olabilir. Bu durumda sınıf türünden değişkenlerle nokta operatörü
kullanılarak bu değişkene erişildiğinde nesnenin özniteliği anlaşılır. (Tabii nesnenin özniteliği olmasaydı sınıfın
özniteliği anlaşılacaktı.) Örneğin:

.. code-block:: python

    class Sample:
        def __init__(self):
            self.x = 100

        x = 10

    s = Sample()

    print(s.x)              # 100
    print(Sample.x)         # 10

Sınıfın öznitelikleri C++, Java ve C# gibi dillerdeki sınıfın static elemanlarına benzemektedir. Ancak o dillerde
sınıfın metotları içerisinde sınıfın static elemanları doğrudan kullanılabilir. Oysa Python'da sınıf öznitelikleri bir
metot içerisinde doğrudan kullanılamaz. Sınıf öznitelikleri ya sınıf ismiyle ya da ``self`` parametresi yoluyla
kullanılmak zorundadır.

Metotların Sınıfın Öznitelikleri Olması
=======================================

Metotlar aslında sınıfın öznitelikleridir. Örneğin:

.. code-block:: python

    class Sample:
        def foo(self):
            pass

        def bar(self):
            pass

Burada aslında yorumlayıcı ``foo`` ve ``bar`` metotlarını gördüğünde birer fonksiyon nesnesi yaratır, bu fonksiyon
nesnelerinin adreslerini ``foo`` ve ``bar`` değişkenlerine yerleştirir. ``foo`` ve ``bar`` değişkenleri sınıfın
içerisinde olduğu için birer sınıf özniteliğidir. Örneğin:

.. code-block:: python

    s = Sample()

    s.foo()
    Sample.foo(s)

Biz sınıf özniteliklerini ilgili sınıf türünden değişkenlerle kullanabiliyorduk. İşte ``s.foo`` yapabilmemizin nedeni
budur. Tabii metot ile aynı isimli nesnede bir öznitelik oluşturulursa bu durumda artık biz metodu sınıf türünden
değişken ile çağıramayız. Örneğin:

.. code-block:: python

    s = Sample()

    s.foo = 100
    s.foo()             # error! foo int türden, çağırma işlemi yapılamaz
    Sample.foo(s)       # geçerli

Bir Metodun Başka Bir Metodu Çağırması
======================================

Sınıfın bir metodu başka bir metodunu çağırabilir. Bu tür durumlarla sık karşılaşılmaktadır. Metotlar sınıf değişkeni
olduğuna göre ve sınıf değişkenleri metotlar içerisinde doğrudan kullanılamadığına göre bu çağrı ya sınıf ismiyle ya da
``self`` parametresi yoluyla yapılabilir. Örneğin ``Sample`` sınıfının ``foo`` metodunun ``bar`` metodunu çağırmak
istediğini düşünelim. Bunu ``foo`` metodu içerisinde iki biçimde yapabiliriz:

.. code-block:: python

    self.bar()
    Sample.bar(self)

Örneğin:

.. code-block:: python

    class Sample:
        def foo(self):
            self.bar()
            Sample.bar(self)

        def bar(self):
            print('bar')

    s = Sample()
    s.foo()

Burada sınıfın ``foo`` metodu aynı sınıfın ``bar`` metodunu iki biçimde de çağırmıştır.

Yukarıda da belirttiğimiz gibi C++, Java ve C# gibi dillerde sınıfın bir metodu (C++'ta sınıfın içerisindeki
fonksiyonlara *metot* değil *üye fonksiyon* denilmektedir) diğer metodunu doğrudan çağırabilmektedir.

.. code-block:: python

    class Sample:
        def setval(self, x):
            self.x = x
            Sample.dispval(self)        # geçerli
            self.dispval()              # geçerli

        def dispval(self):
            print(self.x)

    s = Sample()
    s.setval(10)

Sınıf Türünden Nesne Yaratma İfadesi
====================================

Bir sınıf türünden bir nesnenin yaratılma ifadesi bir fonksiyon çağrısına benzemektedir. Örneğin:

.. code-block:: python

    class foo:
        def __init__(self):
            pass

    x = foo()

Burada aslında ``foo`` fonksiyonu çağrılmamıştır, ``foo`` sınıfı türünden bir nesne yaratılmıştır. Örneğin:

.. code-block:: python

    a = list('ankara')

Burada aslında ``list`` fonksiyonu çağrılmamıştır. ``list`` sınıfı türünden bir nesne yaratılmıştır. Python'da bazen
anlatımı kolaylaştırmak için ``(...)`` operatörü ile kullanılabilen ifadelerin hepsine *fonksiyon* da denilebilmektedir.
Yani örneğin bir kaynakta ``list(...)`` gibi bir ifade için *list fonksiyonu* denebilmektedir. Gerçekten de Python'un
Standart Kütüphanesindeki *Built-in Functions* başlığı altında pek çok sınıf sanki bir fonksiyon gibi ele alınmıştır.

Bir Metodun Adresinin Bir Değişkene Atanması
============================================

Python'da fonksiyonlar birinci sınıf vatandaş olduğuna göre ve metotlar da aslında birer fonksiyon olduğuna göre biz bir
metodun adresini bir değişkene nasıl atayabiliriz? Örneğin:

.. code-block:: python

    class Sample:
        def foo(self):
            pass

Burada ``foo`` değişkeninin adresini ``bar`` değişkenine atamak isteyelim. Bunu aşağıdaki gibi yapamayız:

.. code-block:: python

    bar = foo

Çünkü ``foo`` ``Sample`` sınıfının bir özniteliğidir (yani ``Sample`` sınıfının bir sınıf değişkenidir). Mademki ``foo``
``Sample`` sınıfının bir özniteliğidir o halde ona sınıf ismiyle erişmemiz gerekir:

.. code-block:: python

    f = Sample.foo

Şimdi biz ``f`` değişkeni ile çağrı yaptığımızda ``foo`` metodu çağrılacaktır. Tabii bu durumda ``self`` parametresi
için artık bizim argüman girmemiz gerekir. Örneğin:

.. code-block:: python

    s = Sample()
    f(s)

Tabii biz ``foo`` metodunu ``s.f()`` biçiminde çağıramayız. Çünkü ``s.bar()`` ifadesinde ``bar`` ismi önce ``s``
nesnesinin özniteliği olarak sonra da sınıfın özniteliği olarak aranmaktadır. Başka da bir yerde aranmamaktadır.

.. code-block:: python

    class Sample:
        def foo(self):
            print('foo')

    f = Sample.foo

    s = Sample()
    f(s)

Sınıf İçerisinde Metot Adresinin Başka Bir Değişkene Atanması
=============================================================

Metotlar sınıfın özniteliği durumunda olduğuna göre biz bir metodun adresini sınıf içerisinde sınıfın başka bir
değişkenine atayabiliriz. Örneğin:

.. code-block:: python

    class Sample:
        def foo(self):
            print('foo')

        f = foo

Burada artık ``foo`` da ``f`` de sınıfın bir özniteliğidir. Biz ``f`` değişkenini ``foo`` gibi de kullanabiliriz.
Örneğin:

.. code-block:: python

    s = Sample()

    s.foo()                 # geçerli
    s.f()                   # geçerli

    Sample.foo(s)           # geçerli
    Sample.f(s)             # geçerli

.. code-block:: python

    class Sample:
        def foo(self):
            print('foo')

        f = foo

    s = Sample()

    s.foo()                 # geçerli
    s.f()                   # geçerli

    Sample.foo(s)           # geçerli
    Sample.f(s)             # geçerli

Nesne ile Metodun Birlikte Tutulması (Metot Nesnesi)
====================================================

Bir metodun adresinin bir değişkene atanmasının alternatif bir biçimi de vardır. Bir sınıf türünden değişken ile nokta
operatörü kullanılarak bir ifade oluşturulursa bunun için yorumlayıcı *içerisinde nesneyi ve fonksiyonu tutan (yani
nesnenin ve fonksiyonun adresini tutan)* bir metot nesnesi oluşturmaktadır. Bu nesne doğrudan ``(...)`` operatörü ile
kullanıldığında saklanmış olan sınıf nesnesi ile metot çağrılmaktadır. Örneğin:

.. code-block:: python

    class Sample:
        def foo(self):
            print('foo')

    s = Sample()
    f = s.foo
    f()

Burada ``f`` değişkeni bir metot nesnesini gösterir. Onun içerisinde de ``s`` ve ``foo`` birlikte bulunmaktadır.
Dolayısıyla ``f`` çağrıldığında sanki ``s.foo`` çağrılmış gibi olmaktadır.

.. code-block:: python

    class Sample:
        def foo(self):
            print('foo')

    s = Sample()
    f = s.foo
    f()

list Sınıfının append Metodunun Adresinin Tutulması
===================================================

Aşağıdaki örnekte ``list`` sınıfının ``append`` metodunun adresi ``f`` değişkeninde tutulup metot çağrılmıştır. Daha
sonra da aynı işlem ``list`` nesnesi ile metot birlikte tutularak yapılmıştır:

.. code-block:: python

    a = [1, 2, 3, 4, 5]

    f = list.append

    f(a, 10)
    print(a)

    f = a.append
    f(20)
    print(a)

.. code-block:: python

    a = [1, 2, 3, 4, 5]

    f = list.append

    f(a, 10)
    print(a)

    f = a.append
    f(20)
    print(a)

Sınıfların type Türünden Nesneler Olarak Temsil Edilmesi
========================================================

Sınıfların birer deyim statüsünde olduğunu daha önce belirtmiştik. Python yorumlayıcısı bir sınıf ile karşılaştığında
``type`` isimli bir sınıf türünden nesne yaratır. Sınıfın bilgilerini bu nesnenin içerisine yerleştirir. Bu nesnenin
adresini de sınıf ismi ile belirtilen değişkene atar. Yani sınıf isimleri aslında sıradan birer değişkendir. Sınıf
isimleri ``type`` türünden bir nesneyi gösterirler. Bu nesnenin içerisinde de sınıfın bilgileri vardır. Ancak sınıflar
türünden de nesneler yaratılabilmektedir. Sınıflar türünden yaratılan nesneler o sınıf türünden olur. Örneğin:

.. code-block:: python

    class Sample:
        pass

    print(type(Sample))     # <class 'type'>

    s = Sample()
    print(type(s))          # <class '__main__.Sample'>

Burada ``Sample`` değişkeninin türü ``type``, ``s`` değişkeninin türü ise ``Sample`` biçimindedir.

.. code-block:: python

    class Sample:
        pass

    print(type(Sample))     # <class 'type'>

    s = Sample()
    print(type(s))          # <class '__main__.Sample'>

Meta Kavramı ve Meta Sınıflar
=============================

Meta sözcüğü (Türkçeye *üst* biçiminde de çevrilmektedir) *bir kavramın kendisine yönelik onu tanımlayan kavramlar için
kullanılan* bir sözcüktür. Örneğin bir byte yığını bir veridir. Ancak o byte yığınının neresinin ne anlam ifade ettiğine
yönelik bir byte yığını varsa bu byte yığını meta veridir. Örneğin bir dili betimleyen dile *meta dil (meta language)*
denilmektedir. İşte Python'da da ``type`` sınıfı gibi sınıfların bilgilerini tutan sınıflara da *meta sınıflar (meta
classes)* denilmektedir. ``type`` bir meta sınıftır. Aslında Python'da bir sınıfın meta sınıfı da
değiştirilebilmektedir. Bu konu kursumuzun son bölümlerinde ele alınacaktır.

type Fonksiyonunun Ne Verdiği
=============================

Biz bir değişkenin türünü ``type`` isimli built-in fonksiyon ile ekrana yazdırmıştık. Örneğin:

.. code-block:: pycon

    >>> a = 10
    >>> type(a)
    <class 'int'>

Peki ``type`` fonksiyonu aslında bize ne vermektedir? ``type`` fonksiyonu aslında bize değişkenin gösterdiği yerdeki
nesneye ilişkin sınıfın bilgilerinin bulunduğu ``type`` türünden nesneyi (yani onun adresini) vermektedir. Örneğin:

.. code-block:: pycon

    >>> type(a)
    <class 'int'>

Burada biz aslında *int* isimli sınıfın bilgilerinin bulunduğu ``type`` nesnesini elde etmekteyiz. Yani burada aslında
``type(a)`` ile ``int`` tamamen aynı anlamdadır:

.. code-block:: pycon

    >>> a = 10
    >>> type(a) is int
    True
    >>> id(type(a))
    140722824288272
    >>> id(int)
    140722824288272

``type`` türünden bir nesneyi ``print`` fonksiyonu ile yazdırdığımızda ya da komut satırında ismini yazıp ENTER tuşuna
bastığımızda o ``type`` nesnesinin içerisinde hangi sınıf türünden bilgiler bulunuyorsa o sınıfın ismi ekrana
yazdırılır. Örneğin:

.. code-block:: pycon

    >>> a = 10
    >>> t = type(a)
    >>> print(t)
    <class 'int'>

Burada ``t`` aslında ``int`` sınıfının bilgilerini tutan ``type`` nesnesini göstermektedir. Biz bu ``t`` değişkenini
yazdırmak istediğimizde ``t`` değişkeninin gösterdiği yerdeki ``type`` nesnesi ``int`` isimli sınıfın bilgilerini
tuttuğu için ekranda ``int`` yazısını görürüz. Örneğin:

.. code-block:: pycon

    >>> class Sample:
    ...     pass
    ...
    >>> s = Sample()
    >>> t = type(s)
    >>> Sample is t
    True

Peki ``type`` bir sınıf olduğuna göre onu betimleyen de bir nesne yok mu? İşte ``type`` sınıfının kendi bilgileri de
``type`` sınıfı türünden bir nesnenin içerisinde saklanmaktadır. Örneğin:

.. code-block:: pycon

    >>> a = 10
    >>> t = type(a)
    >>> k = type(int)
    >>> t
    <class 'int'>
    >>> k
    <class 'type'>

Burada biz ``type(a)`` işlemi yaptığımızda aslında ``int`` sınıfının bilgilerinin bulunduğu ``type`` nesnesinin adresini
elde ederiz. ``type(int)`` işlemini yaptığımızda ``type`` sınıfının bilgilerinin bulunduğu ``type`` nesnesinin adresini
elde etmiş oluruz. Bu nedenle biz ``t``'yi yazdırdığımızda *<class 'int'>* yazısını ``k``'yı yazdırdığımızda *<class
'type'>* görmekteyiz. Burada ``k`` değişkeni ile ``type`` değişkeni aynı nesneyi göstermektedir:

.. code-block:: pycon

    >>> k is type
    True

type Nesnesi Kullanılarak Nesne Yaratılması
===========================================

Mademki ``type`` fonksiyonu aslında bize değişkenin göstermiş olduğu nesnenin ilişkin olduğu sınıfın ``type`` nesnesini
vermektedir, o halde biz bu ``type`` nesnesini kullanarak aynı sınıf türünden nesneler yaratabiliriz. Örneğin:

.. code-block:: python

    class Sample:
        pass

    s = Sample()
    t = type(s)

    k = t()

Biz burada ``t()`` işlemi ile aslında ``Sample`` sınıfı türünden nesne yaratmış olduk. Tabii ``Sample`` bir değişken
olduğuna göre ``Sample`` değişkenini başka bir değişkene de atayabiliriz:

.. code-block:: python

    class Sample:
        pass

    Mample = Sample

Şimdi artık biz ``Mample()`` yaptığımızda ``Sample`` nesnesi yaratılacaktır.

class Bildirimi Yapmadan Sınıf Yaratılması
==========================================

Mademki sınıfların tüm bilgileri aslında ``type`` sınıfı türünden nesnelerin içerisinde bulunuyor o halde biz hiç
``class`` bildirimi yapmadan da doğrudan ``type`` türünden nesne yaratarak bir sınıf oluşturabiliriz. Örneğin:

.. code-block:: python

    class Sample:
        pass

Bu işlemin tamamen eşdeğeri şöyledir:

.. code-block:: python

    Sample = type('Sample', (), {})

``type`` sınıfının ``__init__`` metodunun birinci parametresi yaratılacak sınıfın ismini belirtir. İkinci parametresi
sınıfın taban sınıflarının ``type`` nesnelerini belirtmektedir. Buraya boş bir demet geçebiliriz. Üçüncü parametresi ise
sınıfın içerisindeki değişkenler yani sınıfın özniteliklerini belirtmektedir. Örneğin:

.. code-block:: python

    def foo(self):
        print('foo')

    Sample = type('Sample', (), {'x': 100, 'foo': foo})

    s = Sample()
    s.foo()
    print(Sample.x)

Burada biz hiç ``class`` bildirimi yapmadan ``type`` sınıfı türünden nesne yaratarak bir sınıf oluşturmuş olduk.
Sınıfımız içerisinde bir tane ``x`` isimli öznitelik bir tane de ``foo`` isimli öznitelik vardır.

Bu örnekten de gördüğünüz gibi aslında metotlar sıradan bir fonksiyondur. Ancak bunların isimleri sınıf özniteliği
biçiminde oluşturulduğundan bunlara metot demekteyiz.

Aslında bir değişkenin türünü elde etmek için kullandığımız ``type`` fonksiyonu da aynı fonksiyondur. ``type``
fonksiyonunun tek parametreli özel kullanımı yeni bir ``type`` nesnesi yaratmaz bize değişkenin ilişkin olduğu sınıfın
``type`` nesnesini verir.

Sınıf Türünden Nesnenin Yaratılması ve Çağrı Metodu
===================================================

Aslında bir sınıf türünden nesne ``type`` sınıfının ``__call__`` metodu yoluyla yaratılmaktadır. Şöyle ki:

.. code-block:: python

    class Sample:
        pass

Burada ``Sample`` değişkeni bu sınıfın bilgilerinin tutulduğu ``type`` türünden bir nesnenin adresini göstermektedir.
Biz ``Sample(...)`` yaptığımızda aslında ``type`` sınıfının ``__call__`` metodu çağrılmaktadır. ``Sample`` nesnesini bu
metot yaratıp bize vermektedir. Tabii bu durumu anlayabilmek için *operatör metotları konusunun* biliniyor olması
gerekir. Biz operatör metotlarını ileride başka bir bölümde ele alacağız.

Meta Sınıflar Kavramına Genel Bakış
===================================

Meta sınıflar (meta classes) kavramı Python'da biraz zor anlaşılan bir kavramdır. İleride bu konuya yeniden döneceğiz.
Ancak konu şöyle özetlenebilir: Biz bir sınıf tanımladığımızda aslında başka bir sınıf türünden (``type`` sınıfı
türünden) bir nesne yaratmış oluruz. Buradaki ``type`` sınıfına *meta sınıf* denilmektedir. Python'da default meta sınıf
olan ``type`` sınıfı değiştirilerek de nesneler yaratılabilir. Bu durumda ilginç sonuçlar oluşabilmektedir. Yani
Python'da bir sınıf tanımlanması demek aslında ``type`` türünden bir sınıf nesnesi oluşturulup o sınıfın bilgilerinin bu
nesnenin içerisine yerleştirilmesi demektir. İşte biz bir sınıf tanımladığımızda ``type`` sınıfı yerine başka bir sınıf
türünden de nesne yaratılmasını sağlayabiliriz. Burada ilginç birtakım sonuçlar ortaya çıkmaktadır.

Sınıf Nedir?
============

O halde bir sınıf nedir? Bir sınıf *belli bir konuda işlemler yapan metotlardan ve bu metotların ortak kullandığı
verilerden (bu veriler nesnenin öznitelikleridir) oluşan bir veri yapısıdır.* Sınıflar sayesinde birbirlerinden kopuk
izlenim veren fonksiyonlar mantıksal bir bağ içerisinde bir araya getirilmiş ve algısal kolaylıklar sağlanmıştır.
Prosedürel teknikte her şey fonksiyonlarla yapılmaktadır. Bu teknikte elimizde sanki birbirlerinden bağımsız olan pek
çok fonksiyon var gibidir. Nesne yönelimli teknikte ise bir konuya ilişkin fonksiyonlar metot adı altında bir sınıfın
içerisine yerleştirilir. Böylece *çok fazla fonksiyon var* algısı yerine *şu sınıf bunu yapar, bu sınıf şunu yapar*
biçiminde bir algısal kolaylık sağlanmış olur. Örneğin bir kitaplıkta yüzlerce farklı kitap karışık bir biçimde
bulunuyor olsun. Biz bu kitapları konulara ilişkin raflara yerleştirirsek artık durum bize daha az karmaşık gözükür.
Çünkü kitaplar birbirleriyle ilişkili biçimde birbirlerinin yakınlarında bulunmaktadır.

Tabii Python *multiparadigm* bir programlama dilidir. Programcı isterse Python'un sınıf özelliklerini hiç kullanmadan
prosedürel teknikle program yazabilir. Ya da isterse sınıflar oluşturarak programını sınıflar kullanarak yazabilir. Ya
da her iki tekniği bir arada da kullanabilir. Daha önceden de belirttiğimiz gibi Python'un standart kütüphanesinde hem
fonksiyonlar hem de sınıflar bulunmaktadır.

Java ve C# gibi bazı diller *pure object oriented* biçimdedir. Bu diller prosedürel tekniğin kullanılmasına izin
vermemektedir. Çünkü bu dillerde dışarıda fonksiyon yazılamamaktadır. Tüm fonksiyonlar sınıfların içerisinde bulunmak
zorundadır. Bu diller adeta nesne yönelimli tekniğin kullanılması yönünde programcıyı zorlamaktadır.

Python'da Sınıfların Minimalist Tasarımı
========================================

Aslında Python'da sınıflar minimalist biçimde tasarlanmıştır. Yani C++, Java ve C# gibi dillere kıyasla Python'daki
sınıflar konusunda çok detay ve ayrıntı yoktur. Bu nedenle Python'daki sınıfsal özellikleri C++, Java ve C# gibi
dillerle karşılaştırmamak gerekir.

dir Fonksiyonu
==============

Built-in ``dir`` isimli fonksiyon bir sınıfın ya da bir nesnenin özniteliklerini elde etmek için kullanılmaktadır.
``dir`` fonksiyonu parametre olarak bir sınıf ismini (yani ``type`` türünden bir değişkeni) ya da bir sınıf türünden
değişkeni alabilmektedir. ``dir`` fonksiyonu o sınıf ismi ile ya da o sınıf türünden değişken ile kullanılabilecek bütün
isimleri string'lerden oluşan bir liste biçiminde bize vermektedir. Python programcıları bir sınıfın elemanlarını
hatırlamak istediklerinde bu fonksiyonu sıkça kullanmaktadır. Örneğin:

.. code-block:: pycon

    >>> class Sample:
    ...     x = 10
    ...
    >>> s = Sample()
    >>> s.y = 20
    >>> dir(Sample)
    ['__class__', '__delattr__', '__dict__', '__dir__', '__doc__', '__eq__', '__format__', '__ge__',
    '__getattribute__', '__gt__', '__hash__', '__init__', '__init_subclass__', '__le__', '__lt__', '__module__',
    '__ne__', '__new__', '__reduce__', '__reduce_ex__', '__repr__', '__setattr__', '__sizeof__', '__str__',
    '__subclasshook__', '__weakref__', 'x']
    >>> dir(s)
    ['__class__', '__delattr__', '__dict__', '__dir__', '__doc__', '__eq__', '__format__', '__ge__',
    '__getattribute__', '__gt__', '__hash__', '__init__', '__init_subclass__', '__le__', '__lt__', '__module__',
    '__ne__', '__new__', '__reduce__', '__reduce_ex__', '__repr__', '__setattr__', '__sizeof__', '__str__',
    '__subclasshook__', '__weakref__', 'x', 'y']

Burada ``Sample`` sınıfının ve ``s`` nesnesinin öznitelikleri olmayan çeşitli isimler görüyorsunuz. Bu isimler aslında
``object`` sınıfından gelmektedir. ``object`` sınıfı ileride ele alınacaktır.

Bir modül ``import`` edildiğinde modüle ilişkin bütün bilgilerin ``module`` isimli bir sınıf türünden nesnenin
içerisinde tutulduğunu modül isminin de bu nesneyi gösterdiğini anımsayınız. İşte ``dir`` fonksiyonuna bir modül
türünden değişkeni verirsek fonksiyon bize o modülün içerisindeki elemanları bir liste biçiminde verir. Örneğin:

.. code-block:: pycon

    >>> import math
    >>> dir(math)
    ['__doc__', '__loader__', '__name__', '__package__', '__spec__', 'acos', 'acosh', 'asin', 'asinh', 'atan',
    'atan2', 'atanh', 'cbrt', 'ceil', 'comb', 'copysign', 'cos', 'cosh', 'degrees', 'dist', 'e', 'erf', 'erfc',
    'exp', 'exp2', 'expm1', 'fabs', 'factorial', 'floor', 'fmod', 'frexp', 'fsum', 'gamma', 'gcd', 'hypot',
    'inf', 'isclose', 'isfinite', 'isinf', 'isnan', 'isqrt', 'lcm', 'ldexp', 'lgamma', 'log', 'log10', 'log1p',
    'log2', 'modf', 'nan', 'nextafter', 'perm', 'pi', 'pow', 'prod', 'radians', 'remainder', 'sin', 'sinh',
    'sqrt', 'sumprod', 'tan', 'tanh', 'tau', 'trunc', 'ulp']

Sınıflar Arasındaki İlişkiler
=============================

Bir proje NYPT bağlamında modellenirken proje içerisinde tüm kavramların sınıflarla temsil edildiğini ve projedeki
gerçek nesneler için bu sınıflar türünden nesneler yaratıldığını belirtmiştik. Ancak projedeki kavramlar birbirleriyle
ilişkili olabilmektedir. Örneğin bir hastane otomasyonunda Hastane ile Doktor arasında, Doktor ile Hasta arasında
kavramsal bir ilişki vardır. Bu kavramlar sınıflarla temsil edildiğine göre bu kavramları temsil eden sınıflar arasında
da bir ilişki olacaktır. Şimdi biz sınıflar arasındaki bu kavramsal ilişkiler üzerinde duracağız.

NYPT'de sınıflar arasındaki ilişkiler dört başlıkta ele alınmaktadır:

1) İçerme İlişkisi (Composition)
2) Birleşme İlişkisi (Aggregation)
3) Kalıtım İlişkisi (Inheritance)
4) Çağrışım İlişkisi (Association)

Tabii iki sınıf arasında hiçbir ilişki de olmayabilir. Eğer ilişki olmamasını da bir ilişki biçimi olarak ele alırsak o
zaman beşinci maddeyi *ilişki yok* biçiminde de oluşturabiliriz.

İçerme İlişkisi (Composition)
=============================

Bir sınıf türünden bir nesne başka bir sınıf türünden bir nesnenin bir parçasını oluşturuyorsa bu iki sınıf arasında
*içerme (composition)* ilişkisi vardır. Örneğin *insan* ile *karaciğer* sınıfları arasında, *araba* ile *motor*
sınıfları arasında bu biçimde içerme ilişkisi vardır. İki sınıf arasında içerme ilişkisi olması için aşağıdaki iki
özelliğin ikisinin de sağlanması gerekir:

1) İçeren nesneyle içerilen nesnenin ömürleri aynı olmalıdır.
2) İçerilen nesne tek bir nesne tarafından içerilmelidir.

Bu durumda örneğin *hastane* sınıfı ile *doktor* sınıfı arasında içerme ilişkisi yoktur. Çünkü bunların ömürleri aynı
değildir. Ayrıca bir doktor aynı anda birden fazla hastanede de çalışabilmektedir. Ancak insan ile karaciğer arasında,
arabayla motor arasında, *saat* ile *akrep* arasında, *dünya* ile *kıtalar* arasında, *cep telefonu* ile *işlemcisi*
arasında içerme ilişkisi vardır. *Oda* ile *duvar* arasında içerme ilişkisi yoktur. Her ne kadar oda ile duvar aynı ömre
sahipse de duvar aynı zamanda yan odanın da duvarıdır. Tabii yukarıda belirttiğimiz iki özellik *tipik durumlar* dikkate
alınarak değerlendirilmelidir. İnsan öldükten sonra karaciğeri organ nakli yoluyla yaşayabilir. Yapışık ikizler bazı
organları ortak kullanıyor da olabilir. Ancak bu durumlar tipik değil istisnai durumlardır.

UML (Unified Modeling Language) bir projeyi nesne yönelimli olarak modellemek için kullanılan diyagramlardan oluşan bir
dildir. UML diyagramlarından biri de *sınıf diyagramları (class diagrams)* denilen diyagramlardır. Burada projedeki
sınıflar ve onların arasındaki ilişkiler betimlenmektedir. UML sınıf diyagramlarında içerme ilişkisi *içeren sınıf
tarafında içi dolu bir baklavacık (diamond)* ile temsil edilmektedir.

İçerme ilişkisine İngilizce *has a* ilişkisi de denilmektedir. İçerme ilişkisi 1'e 1 olabileceği gibi 1'e N de olabilir.
Örneğin *insan* sınıfı ile *böbrek* sınıfı arasında içerme ilişkisi vardır. Ancak bu ilişki 1'e 2'dir. Yani bir insan
iki böbreğe sahiptir. UML sınıf diyagramlarında bu durum da belirtilmektedir. Satranç tahtası ile tahtanın kareleri
arasında 1'e 64 olan bir içerme ilişkisi vardır.

Python'da İçerme İlişkisi
=========================

Python'da içerme ilişkisi tipik olarak içeren sınıfın ``__init__`` metodunda içerilen nesnenin yaratılarak içeren
nesnenin özniteliğinde tutulması yoluyla sağlanmaktadır. Örneğin:

.. code-block:: python

    class Motor:
        pass

    class Araba:
        def __init__(self):
            self.motor = Motor()

    a = Araba()

Burada ``Araba`` sınıfı türünden nesne yaratıldığında ``Araba`` sınıfının ``__init__`` metodu çağrılacak ve ``Motor``
nesnesi de yaratılmış olacaktır. Böylece araba nesnesi motor nesnesine sahip olmaktadır (has a ilişkisi). Henüz görmemiş
olsak da *çöp toplayıcı (garbage collector)* mekanizması ``Araba`` nesnesini yok ettiğinde motor nesnesi de yok
olacaktır.

Bir satranç tahtasının kendisi ``Board`` isimli bir sınıfla temsil edilmiş olsun. Satranç tahtasında 64 tane kare
vardır. (Tahta 8x8'lik karelerden oluşan bir matris gibidir.) Satranç tahtası ile bu kareler arasındaki ilişki *içerme*
ilişkisidir. Bu içerme ilişkisi şöyle oluşturulabilir:

.. code-block:: python

    class Square:
        pass

    class Board:
        def __init__(self):
            self.squares = [[Square() for _ in range(8)] for _ in range(8)]

    board = Board()

Burada ``Board`` sınıfı ``Square`` sınıfını içermektedir. Ancak 1 ``Board`` nesnesi 64 tane (8x8) ``Square`` nesnesini
içerir.

Birleşme İlişkisi (Aggregation)
===============================

Birleşme ilişkisinde (aggregation) bir sınıf türünden nesne başka bir sınıf türünden nesneyi bünyesine katarak
kullanmaktadır. Ancak kullanılan nesne tek bir nesne tarafından kullanılmak zorunda değildir. Kullanan nesneyle
kullanılan nesnenin ömürleri de aynı olmak zorunda değildir. İşte bu durumda bu nesnelerin sınıfları arasında *birleşme*
ilişkisi vardır. Aslında çoğu zaman *içerme* ilişkisine benzeyen ancak içerme ilişkisi olmayan ilişkiler *birleşme*
ilişkisidir. Örneğin *hastane* ile *doktor* sınıfları arasında, *bilgisayar* ile *fare* sınıfları arasında *oda* ile
*duvar* sınıfları arasında içerme ilişkisi yoktur, birleşme ilişkisi vardır.

UML sınıf diyagramlarında birleşme ilişkisi *kullanan sınıf tarafında içi boş bir baklavacık (diamond)* ile temsil
edilmektedir. Yine birleşme ilişkisi 1'e 1 olabileceği gibi 1'e N olabilmektedir. Birleşme ilişkisine İngilizce *holds
a* ilişkisi de denilmektedir.

Python'da Birleşme İlişkisi
===========================

Python'da birleşme ilişkisi kullanan sınıfta kullanılan nesneyi geçici olarak tutma yoluyla sağlanabilir. Yani birleşme
ilişkisinde kullanılacak nesnenin kullanan nesneye dahil edilmesi ve çıkartılması gibi işlemler söz konusu olmaktadır.
Örneğin ``Hospital`` sınıfı ``Doctor`` nesneleri tutan bir liste özniteliğine sahip olabilir. ``Hospital`` nesnesine
``Doctor`` eklemek için ve bu nesneden ``Doctor`` silebilmek için ``add_doctor`` ve ``remove_doctor`` gibi metotlar
bulunabilir:

.. code-block:: python

    class Doctor:
        def __init__(self, name, specialty):
            self.name = name
            self.specialty = specialty

    class Hospital:
        def __init__(self, name):
            self.name = name
            self.doctors = []

        def add_doctor(self, doctor):
            self.doctors.append(doctor)

        def remove_doctor(self, name):
            self.doctors.remove(name)

        def another_methods(self):
            print('self.doctors is using...')

    hospital1 = Hospital('Yaşam')
    doctor1 = Doctor('Ali Serçe', 'Kalp Damar')
    hospital1.add_doctor(doctor1)
    doctor2 = Doctor('Mehmet Güneş', 'Kulak Burun Boğaz')
    hospital1.add_doctor(doctor2)

    hospital2 = Hospital('Gelecek')
    hospital2.add_doctor(doctor1)

Burada bir ``Hospital`` nesnesi birden fazla ``Doctor`` nesnesini kullanabildiği gibi bir ``Doctor`` nesnesi de birden
fazla ``Hospital`` nesnesi tarafından kullanılabilmektedir. ``Hospital`` nesnesinin ve ``Doctor`` nesnelerinin
ömürlerinin farklı olabildiğine dikkat ediniz.

Satranç Tahtası Örneği
======================

Bir satranç tahtası uygulamasında tahtanın kendisi ``Board`` isimli sınıfla, kareler ``Square`` isimli sınıfla ve taşlar
da ``Figure`` isimli sınıfla temsil edilebilir. ``Board`` sınıfı ile ``Square`` sınıfı arasında içerme ilişkisi,
``Square`` sınıfı ile ``Figure`` sınıfı arasında birleşme ilişkisi vardır.

Bir satranç taşının iki önemli özniteliği bulunmaktadır: Taşın cinsi ve taşın rengi. Bu durumda ``Figure`` sınıfı
aşağıdaki gibi olabilir:

.. code-block:: python

    class Figure:
        def __init__(self, ftype, fcolor):
            self.ftype = ftype
            self.fcolor = fcolor
        #...

Bir satranç karesinin de rengi vardır. Bir karede 0 tane ya da 1 tane taş olabilir. Bu durumda ``Square`` sınıfını şöyle
temsil edebiliriz:

.. code-block:: python

    class Square:
        def __init__(self, scolor, figure=None):
            self.scolor = scolor
            self.figure = figure

        def attach_figure(self, figure):
            self.figure = figure

        def detach_figure(self):
            figure = self.figure
            self.figure = None
            return figure
        #...

Tahtada 64 tane 8x8'lik kare bulunmaktadır:

.. code-block:: python

    class Board:
        def __init__(self):
            self.squares = [[Square('Black' if (col + row) % 2 == 0 else 'White') for col in range(8)]
                            for row in range(8)]
            # ....

==============================
Kalıtım, Türetme ve Kapsülleme
==============================

Kalıtım (Türetme) İlişkisi
==========================

Sınıflar arasındaki diğer bir ilişki biçimi de *kalıtım (inheritance)* ilişkisidir. Buna türetme ilişkisi de
denilmektedir. Kalıtım ilişkisi türetme yoluyla sağlanmaktadır. Türetme mevcut bir sınıfa dokunmadan onu genişletme
anlamına gelmektedir. Burada asıl sınıfa (yani mevcut sınıfa) *taban sınıf (base class)*, genişletilmiş olan sınıfa da
*türemiş sınıf (derived class)* denilmektedir. Türetmede türemiş sınıf tamamen taban sınıf gibi de işlem görür ancak
fazlalıkları da vardır. Yani biz türemiş sınıfı taban sınıf gibi de kullanabiliriz. Ancak türemiş sınıfın
fazlalıklarından da faydalanabiliriz.

UML sınıf diyagramlarında türetme ilişkisi türemiş sınıftan taban sınıfa doğru çekilen içi boş bir okla
gösterilmektedir. Biz text ekranda ok çizemediğimiz için yalnızca sınıfların isimlerini alt alta yazacağız. Örneğin:

.. image:: _static/turetme-b-a.png
   :align: center
   :alt: B sınıfı A sınıfından türetilmiştir

Burada ``B`` sınıfı ``A`` sınıfından türetilmiştir. Yani ``B`` sınıfı türünden bir nesne ile hem ``B`` sınıfının
elemanlarını hem de ``A`` sınıfının elemanlarını kullanabiliriz.

Türemiş sınıftan yeniden türetme yapılabilir. Böylece bir dizi türetme söz konusu olabilir. Örneğin:

.. image:: _static/turetme-zinciri-3.png
   :align: center
   :alt: C sınıfı B sınıfından, B sınıfı A sınıfından türetilmiştir

Burada ``C`` sınıfı ``B`` sınıfından, ``B`` sınıfı da ``A`` sınıfından türetilmiştir. ``C`` sınıfı türünden bir nesneyle
biz hem ``C``'nin hem ``B``'nin hem de ``A``'nın elemanlarını kullanabiliriz.

Bir Sınıfın Birden Fazla Sınıfın Taban Sınıfı Olması
====================================================

Bir sınıf birden fazla sınıfın taban sınıfı durumunda olabilir. Bu gayet normal bir durumdur. Örneğin:

.. image:: _static/turetme-iki-kol.png
   :align: center
   :alt: B ve C sınıfları A sınıfından türetilmiştir

Burada ``B`` de ``C`` de ``A`` sınıfından türetilmiştir. ``B`` ile ``C`` arasında bir ilişki yoktur. Ancak ``A``
ikisinin de taban sınıfıdır.

Türetmenin Faydası: Tekrarın Engellenmesi
=========================================

Türetme işleminin en önemli faydası tekrarı engellemektir. Prosedürel teknikte tekrarın engellenmesi için tekrar eden
kodun fonksiyon biçiminde ifade edilmesi gerekir. Ancak nesne yönelimli teknikte tekrar eden metotlar ortak taban
sınıflarda bulundurularak tekrar engellenmektedir. Örneğin ``B`` sınıfında ``foo``, ``bar`` ve ``tar`` metotları
bulunuyor olsun. ``C`` sınıfında da ``foo``, ``bar`` ve ``zar`` metotlarının bulunduğunu kabul edelim. Burada ``foo`` ve
``bar`` ortak metotlardır ve tekrar etmektedir. İşte biz ``foo`` ve ``bar`` metotlarını ``A`` gibi bir taban sınıfta
toplayıp ``B``'yi ve ``C``'yi ``A``'dan türetebiliriz. Böylece ``B``'de yalnızca ``tar``, ``C``'de de yalnızca ``zar``
bulunmuş olur.

.. image:: _static/turetme-ortak-metot.png
   :align: center
   :alt: A sınıfında foo ve bar, B sınıfında tar, C sınıfında zar metotları bulunmaktadır

Sınıf kütüphanelerinde bir dizi türetmelerle bir türetme şeması oluşabilir. Bu tür türetme şemalarında türemiş sınıflar
taban sınıfların işlevlerine de sahip olurlar.

Türetme Zincirleri ve Genelleşme-Özelleşme
==========================================

Türemiş sınıftan yeniden türetme yapılabilir. Bu durumda türemiş sınıf onun tüm taban sınıflarının işlevselliklerine
sahip olur. Örneğin:

.. image:: _static/turetme-zinciri-3-metot.png
   :align: center
   :alt: A (foo, bar), B (tar) ve C (zar) sınıflarından oluşan türetme zinciri

Burada ``A`` sınıfında ``foo`` ve ``bar`` metotlarının, ``B`` sınıfında ``tar`` metodunun ve ``C`` sınıfında da ``zar``
metodunun bulunduğunu varsayalım. ``A`` sınıfı türünden bir nesne yaratmış olalım:

.. code-block:: python

    a = A()

Biz bu ``a`` nesnesi ile yalnızca ``foo`` ve ``bar`` metotlarını çağırabiliriz. Şimdi ``B`` sınıfı türünden bir nesne
yaratalım:

.. code-block:: python

    b = B()

Biz bu ``b`` sınıfı türünden nesne ile ``foo``, ``bar`` ve ``tar`` metotlarını çağırabiliriz. Şimdi de ``C`` sınıfı
türünden bir nesne yaratmış olalım:

.. code-block:: python

    c = C()

Burada biz ``c`` nesnesi ile artık ``foo``, ``bar``, ``tar`` ve ``zar`` metotlarını çağırabiliriz.

Bir türetme şemasında yukarıya çıktıkça genelleşme, aşağıya indikçe özelleşme olur. Yani yukarıdaki sınıflar diğer
sınıflarda olan ortak özellikleri barındırır. NYPT'de türetme ilişkisine İngilizce *is a* ilişkisi de denilmektedir.
Örneğin *işçi bir çalışandır*. O zaman İşçi sınıfı Çalışan sınıfından türetilebilir. Ya da örneğin *kamyon bir
taşıttır*, *otomobil bir taşıttır*, *motosiklet bir taşıttır*. O halde Kamyon sınıfı, Otomobil sınıfı ve Motosiklet
sınıfı Taşıt sınıfından türetilebilir:

.. image:: _static/turetme-tasit.png
   :align: center
   :alt: Kamyon, Otomobil ve Motosiklet sınıfları Taşıt sınıfından türetilmiştir

Burada tüm taşıtların ortak özellikleri Taşıt sınıfında bulundurulabilir. Kamyon bir taşıttır. Taşıtların olması gereken
özelliklerine sahiptir. Ancak kamyonun kamyon olmasından kaynaklanan ek özellikleri de vardır. Benzer biçimde Otomobil
de bir taşıttır, Motosiklet de bir taşıttır. Bunlar diğer taşıtların özelliklerini barındırırlar ancak kendilerine özgü
başka özelliklere de sahiptirler.

Çoklu Türetme (Multiple Inheritance)
====================================

Bir sınıfın birden fazla sınıfa taban sınıflık yapması tamamen normal bir durumdur. Örneğin:

.. image:: _static/turetme-iki-kol.png
   :align: center
   :alt: A sınıfı hem B hem de C sınıfının taban sınıfıdır

Burada ``A`` hem ``B``'nin hem de ``C``'nin taban sınıfı durumundadır. Ancak bir sınıfın birden fazla taban sınıfa sahip
olması durumu özel bir durumdur. Buna NYPT'de *çoklu türetme (multiple inheritance)* denilmektedir. Doğada çoklu türetme
az olmasına karşın karşılaşılmaktadır. Örneğin:

.. image:: _static/coklu-turetme-iki-taban.png
   :align: center
   :alt: C sınıfı A ve B sınıflarından çoklu türetilmiştir

Burada ``C``'nin iki taban sınıfı vardır. ``C`` sınıfı ``A`` ve ``B`` sınıflarından çoklu türetilmiştir. Örneğin hava
taşıtlarının ortak özellikleri bir sınıfla, deniz taşıtlarının ortak özellikleri başka bir sınıfla temsil edilmiş olsun.
Hem havada hem de denizde giden bir taşıt bu iki sınıftan çoklu türetme yapılarak oluşturulabilir. Örneğin ``istream``
sınıfı bir dosyadan okuma yapmak için, ``ostream`` sınıfı ise bir dosyaya yazma yapmak için oluşturulmuş olsun. Dosyadan
hem okuma hem de yazma yapan bir sınıf bu iki sınıftan çoklu türetilerek oluşturulabilir.

Bazı programlama dillerinde çoklu türetme yoktur. Örneğin Java ve C# dillerinde bir sınıf yalnızca tek bir sınıftan
türetilebilir. Ancak C++, Python gibi bazı dillerde çoklu türetme bulunmaktadır.

Türetme Örnekleri
=================

Şimdi türetme işlemlerine bazı örnekler vermek istiyoruz:

- Bir personel takip programında iş yerinde çalışanlar görevlerine göre sınıflarla temsil ediliyor olsun. Tüm
  çalışanların ortak birtakım özellikleri vardır. Örneğin çalışan hangi görevde olursa olsun onun bir ismi, telefon
  numarası, sigorta bilgileri, departmanı gibi bilgileri vardır. İşte tüm bu ortak bilgiler tepedeki ``Employee`` isimli
  bir taban sınıfta toplanabilir:

  .. image:: _static/turetme-employee.png
     :align: center
     :alt: Employee sınıfından türeyen Worker, SalesPerson ve Manager; Manager sınıfından türeyen Executive

  Burada işçi de, satış elemanı da yönetici de bir çalışandır. Öte yandan üst düzey yönetici (``Executive``) de bir
  çeşit yöneticidir.

- Bir satranç programında satranç taşları farklı sınıflarla temsil edilebilir. Ancak her taşın rengi gibi üzerine
  oluşturduğu kare gibi diğerleriyle ortak özellikleri de vardır. İşte biz bu ortak özellikleri ``Figure`` isimli bir
  sınıfta toplayabiliriz. Taş sınıflarını da bu ``Figure`` sınıfından türetebiliriz. Örneğin:

  .. image:: _static/turetme-figure.png
     :align: center
     :alt: Pawn, Knight, Bishop, Rook, Queen ve King sınıfları Figure sınıfından türetilmiştir

- Power Point benzeri bir program yazacak olalım. Bu programda birtakım şekiller oluşturulup sonra seçilerek işlem
  yapılıyor olsun. Programda çeşitli şekiller kullanılıyor olabilir. Tüm bu şekillerin ortak birtakım özellikleri
  vardır. Örneğin tüm şekillerin sınır çizgi renkleri, tüm şekillerin zemin renkleri, tüm şekillerin çizgi kalınlıkları
  vardır. İşte bu şekillerin ortak özellikleri ``Shape`` isimli bir sınıfta toplanmış olabilir. Biz de diğer şekil
  sınıflarını bu sınıftan türeterek oluşturabiliriz.

  .. image:: _static/turetme-shape.png
     :align: center
     :alt: RectangleShape, EllipseShape ve LineShape sınıfları Shape sınıfından türetilmiştir

- Pencereli programlar (GUI uygulamaları) yazmak için GUI kütüphaneleri (ya da framework'leri) kullanılmaktadır. GUI
  uygulamalarında ekrandaki bağımsız kontrol edilebilen öğelere *pencere (window)* ya da *widget* denilmektedir. Her GUI
  eleman bir penceredir. Dolayısıyla onların pencere olmasından kaynaklanan ortak özellikleri vardır. Örneğin pencere
  hangi türden olursa olsun her pencerenin bir konuma, büyüklüğe, zemin rengine, bir yazıya ve başka çeşitli bilgilere
  sahiptir. İşte GUI kütüphanelerinde çeşitli GUI elemanlar sınıflarla temsil edilmiştir. Ancak bu GUI elemanların ortak
  özellikleri taban sınıflarda toplanmıştır. Örneğin .NET Forms isimli GUI kütüphanesinde tüm pencerelerin ortak
  özellikleri ``Control`` isimli bir sınıfta toplanmıştır. Bazı GUI elemanları da birbirine benzemektedir. Yani onların
  da ortak birtakım özellikleri ortaktır. İşte GUI kütüphanelerinde tipik olarak GUI elemanlara ilişkin sınıflar bir
  türetme şeması biçiminde oluşturulurlar. Örneğin:

  .. image:: _static/turetme-control.png
     :align: center
     :alt: Control, ButtonBase, ListControl ve alt sınıflarından oluşan GUI türetme şeması

  Görüldüğü gibi ``Button`` (push button), ``CheckBox`` ve ``RadioButton`` GUI elemanlarının ortak özellikleri
  ``ButtonBase`` sınıfında, ``ListBox`` ve ``ComboBox`` sınıflarının ortak özellikleri ise ``ListControl`` sınıfında
  toplanmıştır. Tüm GUI elemanlarının ortak özellikleri ise en tepedeki ``Control`` sınıfında tutulmuştur. Tabii aslında
  bu kütüphanede yukarıdakinden çok daha fazla sayıda GUI eleman ve dolayısıyla sınıf bulunmaktadır. Biz yalnızca
  yukarıda bir fikir versin diye kütüphanenin küçük bir bölümünün temsilini verdik.

Türetme Şemalarının Öğrenilmesi
===============================

Peki bir türetme şeması ile karşılaştığımızda oradaki sınıfları nereden başlayarak öğrenmeliyiz? En makul başlangıç yeri
en tepedeki taban sınıf olabilir. Bu sınıf ne de olsa tüm türemiş sınıflardaki ortak özellikleri yansıtmaktadır.
Genelden özele giderek kütüphaneyi öğrenmek daha uygun olabilmektedir.

Çağrışım İlişkisi (Association)
===============================

Sınıflararası son ilişki biçimine *çağrışım ilişkisi (association)* denilmektedir. Çağrışım ilişkisinde bir sınıf
nesnesi başka bir nesneyi kullanır. Ancak bu kullanma yüzeyseldir. Bünyesine katarak bir kullanma değildir. Örneğin
Taksi sınıfı Müşteri sınıfını kullanır. Ancak Taksi ile Şoför arasındaki ilişki birleşme ilişkisiyken Taksi ile Müşteri
arasındaki ilişki çağrışım ilişkisidir. Çağrışım ilişkisi yüzeysel bir ilişkidir. Örneğin bir sınıf diğer sınıfı
yalnızca bir metodunda kullanıyorsa, bünyesine katarak kullanmıyorsa burada bir çağrışım ilişkisinden bahsedilebilir.
Örneğin Hastane sınıfı reklam yapılacağı zaman ReklamŞirketi sınıfını kullanıyor olabilir.

Çağrışım ilişkisi UML sınıf diyagramlarında kullanan sınıftan kullanılan sınıfa çekilen ince bir ok ile temsil
edilmektedir.

Türetme İlişkisinin Python'da Oluşturulması
===========================================

İçerme ilişkisi, birleşme ilişkisi ve çağrışım ilişkisi şimdiye kadar görmüş olduğumuz bilgilerle oluşturulabilmektedir.
Ancak türetme ilişkisi ayrı bir sentaks ile oluşturulmaktadır. Biz de şimdi Python'da türetme ilişkisinin oluşturulması
ve kullanılması üzerinde duracağız.

Python'da Türetme Sentaksı
==========================

Python'da türetme sentaksının genel biçimi şöyledir:

.. code-block:: text

    class <türemiş_sınıf_ismi>(<taban_sınıf_listesi>):
        pass

Genel biçimden de görüldüğü gibi sınıf tanımlamasında sınıf isminden sonra parantezler içerisinde taban sınıflar
belirtilmektedir. Örneğin:

.. code-block:: python

    class A:
        pass

    class B(A):
        pass

Burada ``B`` sınıfı ``A`` sınıfından türetilmiş durumdadır. Python çoklu türetmeyi desteklediği için bir sınıf birden
fazla sınıftan türetilebilir. Örneğin:

.. code-block:: python

    class A:
        pass

    class B:
        pass

    class C(A, B):
        pass

Burada ``C`` sınıfı hem ``A`` sınıfından hem de ``B`` sınıfından türetilmiştir.

.. code-block:: python

    class A:
        def foo(self):
            print('A.foo')

        def bar(self):
            print('A.bar')

    class B(A):
        def tar(self):
            print('B.tar')

    b = B()

    b.foo()
    b.bar()
    b.tar()

Türetmede Kod Tekrarının Elimine Edilmesi
=========================================

Türetme ilişkisinde türemiş sınıf taban sınıfı kullanmaktadır. Taban sınıf türemiş sınıfı kullanmamaktadır. Aşağıdaki
örnekte ``B`` ve ``C`` sınıflarının ortak elemanları ``A`` taban sınıfında toplanmış ve kod tekrarı bu sayede elimine
edilmiştir. Bu türetmeyi şöyle gösterebiliriz:

.. image:: _static/turetme-iki-kol.png
   :align: center
   :alt: B ve C sınıfları A sınıfından türetilmiştir

.. code-block:: python

    class A:
        def foo(self):
            print('foo')

    class B(A):
        def bar(self):
            print('tar')

    class C(A):
        def tar(self):
            print('tar')

Burada biz ``B`` sınıfı türünden bir nesneyle ``A``'nın ve ``B``'nin metotlarını çağırabiliriz. ``C`` sınıfı türünden
bir nesneyle de ``C``'nin ve ``A``'nın metotlarını çağırabiliriz. Örneğin:

.. code-block:: python

    b = B()

    b.foo()
    b.bar()

    c = C()

    c.foo()
    c.tar()

.. code-block:: python

    class A:
        def foo(self):
            print('foo')

    class B(A):
        def bar(self):
            print('tar')

    class C(A):
        def tar(self):
            print('tar')

    b = B()

    b.foo()
    b.bar()

    c = C()

    c.foo()
    c.tar()

Türetmede init Metodunun Çağrılması
===================================

Anımsanacağı gibi nesnelerin öznitelikleri tipik olarak ``__init__`` metotlarında yaratılmaktadır. Türemiş sınıf
türünden bir nesne yaratıldığında eğer türemiş sınıfın ``__init__`` metodu yazılmışsa türemiş sınıfın ``__init__``
metodu otomatik çağrılır. Ancak türemiş sınıfın ``__init__`` metodu yazılmamışsa bu durumda taban sınıfın ``__init__``
metodu çağrılmaktadır. Türemiş sınıfın ``__init__`` metodunun türetmeyi yapan programcı tarafından yazılmış olduğunu
varsayalım. Bu durumda türemiş sınıf türünden bir nesne yaratıldığında türemiş sınıfın ``__init__`` metodu
çağrılacaktır. Taban sınıfın ``__init__`` metodu çağrılmayacaktır. Oysa taban sınıfın ``__init__`` metodunun içerisinde
taban sınıf için gerekebilecek birtakım şeyler yapılmış olabilir. İşte türemiş sınıf türünden nesne yaratıldığında
türemiş sınıfın ``__init__`` metodunun çağrılması ancak taban sınıfın ``__init__`` metodunun çağrılmaması önemli
sorunlara yol açabilmektedir. Örneğin:

.. code-block:: python

    class A:
        def __init__(self):
            self.x = 10

        def dispA(self):
            print(self.x)

    class B(A):
        def __init__(self):
            self.y = 20

        def dispB(self):
            print(self.y)


    a = A()
    a.dispA()           # sorun yok! nesnenin x özniteliği yaratılmış durumda

    b = B()
    b.dispA()           # dikkat! nesnenin bir x örnek özniteliği yaratılmamış!
    b.dispB()

Burada ``A`` sınıfı türünden nesne yaratıldığında ``A`` sınıfının ``__init__`` metodu çağrılmaktadır. Bu metotta nesne
içerisinde ``x`` isimli bir özniteliğin yaratıldığını görüyorsunuz. ``dispA`` metodu da bu özniteliği kullanmaktadır.
Ancak ``B`` nesnesi yaratıldığında yalnızca ``B`` sınıfının ``__init__`` metodu çağrılır. Ancak türemiş sınıf nesnesi
taban sınıf gibi de kullanılabildiğine göre bu ``B`` nesnesi ile ``A`` sınıfının ``dispA`` metodu çağrıldığında sorun
ortaya çıkacaktır. Çünkü ``A`` sınıfının ``__init__`` metodu çağrılmadığı için ``x`` özniteliği nesnede yaratılmamıştır.

Yukarıdaki sorun tam olarak neden kaynaklanmaktadır? Eğer türemiş sınıfın ``__init__`` metodu taban sınıfın ``__init__``
metodunu çağırsaydı böyle bir sorun oluşmayacaktı. Çünkü bu durumda yorumlayıcı türemiş sınıfın ``__init__`` metodunu
otomatik çağıracaktı. Türemiş sınıfın ``__init__`` metodu da taban sınıfın ``__init__`` metodunu çağırdığı için sorun
oluşmayacaktı. Daha önceden de belirttiğimiz gibi Python'daki ``__init__`` metodu C++, Java ve C# gibi dillerdeki
*constructor* metotlarına karşılık gelmektedir. Ancak bu dillerde türemiş sınıfların *constructor* metotları taban
sınıfın *constructor* metotlarını zaten otomatik çağırmaktadır. Böylece bu dillerde yukarıdaki sorun ortaya
çıkmamaktadır. Ancak Python'da böyle bir otomatik çağırma yoktur. Yani Python'da programcı türemiş sınıfın ``__init__``
metodu içerisinde taban sınıfın ``__init__`` metodunu kendisi açıkça çağırmalıdır. Peki bu nasıl yapılacaktır? Çağrı
aşağıdaki gibi yapılamaz:

.. code-block:: python

    class A:
        def __init__(self):
            self.a = 10

        def dispA(self):
            print(self.a)

    class B(A):
        def __init__(self):
            self.__init__()         # dikkat metot kendi kendisini çağırıyor!
            self.b = 20

    b = B()
    b.dispA()

Burada ``B`` sınıfının ``__init__`` metodu yine kendisini çağırmaktadır. Bir fonksiyonun ya da metodun kendisi
çağırmasına *özyineleme (recursion)* denilmektedir. Çağırmanın açıkça taban sınıf ismi belirtilerek alternatif yöntemle
yapılması gerekir:

.. code-block:: python

    class A:
        def __init__(self):
            self.a = 10

        def dispA(self):
            print(self.a)

    class B(A):
        def __init__(self):
            A.__init__(self)        # açıkça A'nın __init__ metodunun çağrıldığı anlaşılıyor
            self.b = 20

    b = B()
    b.dispA()       # geçerli, sorun yok

Peki türemiş sınıfın ``__init__`` metodu taban sınıfın ``__init__`` metodunu nerede çağırmalıdır? İşte en normal olan ve
uygun durum türemiş sınıfın ``__init__`` metodunun taban sınıfın ``__init__`` metodunu hemen türemiş sınıfın
``__init__`` metodunun başında çağırmasıdır. Çünkü önce nesnenin taban sınıf kısmının ilkdeğer alması normal olan
durumdur. Ne de olsa türemiş sınıf taban sınıfı kullanabilmektedir.

.. code-block:: python

    class A:
        def __init__(self):
            self.a = 10

        def dispA(self):
            print(self.a)

    class B(A):
        def __init__(self):
            A.__init__(self)
            self.b = 20

        def dispB(self):
            print(self.b)

    b = B()
    b.dispA()
    b.dispB()

Doğrudan ve Dolaylı Taban Sınıflar
==================================

Bir sınıfın *taban sınıfları (base classes)* denildiğinde onun yukarıya doğru tüm taban sınıfları anlaşılmalıdır. Ancak
sınıfın *doğrudan taban sınıfları (direct base classes)* denildiğinde sınıfın hemen bir yukarısındaki taban sınıflar
anlaşılmalıdır. Sınıfın *dolaylı taban sınıfları (indirect base classes)* ise sınıfın doğrudan taban sınıflarının taban
sınıflarıdır. Örneğin aşağıdaki gibi bir türetme şeması olsun:

.. image:: _static/turetme-zinciri-4.png
   :align: center
   :alt: D sınıfı C sınıfından, C sınıfı B sınıfından, B sınıfı A sınıfından türetilmiştir

Burada ``D``'nin taban sınıfları ``C``, ``B`` ve ``A``'dır. ``D``'nin doğrudan taban sınıfı ``C``'dir. ``D``'nin dolaylı
taban sınıfları ``A`` ve ``B``'dir.

Yalnızca Doğrudan Taban Sınıfların init Metotlarının Çağrılması
===============================================================

Python'da türemiş sınıfın taban sınıfın ``__init__`` metodunu çağırması gerektiğini belirtmiştik. İşte türemiş sınıflar
tüm taban sınıfların ``__init__`` metotlarını çağırmamalıdır. Yalnızca doğrudan taban sınıflarının ``__init__``
metotlarını çağırmalıdır. Zaten her sınıf kendi doğrudan taban sınıflarının ``__init__`` metotlarını çağırınca tüm taban
sınıfların ``__init__`` metotları çağrılmış olur. Örneğin:

.. code-block:: python

    class A:
        def __init__(self):
            pass

    class B(A):
        def __init__(self):
            A.__init__(self)
            pass

    class C(B):
        def __init__(self):
            B.__init__(self)
            pass

    c = C()

Burada ``C`` sınıfı türünden bir nesne yaratıldığında aslında ``A``, ``B``, ``C`` sırasına göre sınıfların ``__init__``
metotları çağrılacaktır. Ancak çoklu türetmeler söz konusu olduğunda dikkat edilmesi gereken başka noktalar da vardır.
İzleyen paragraflarda MRO (Member Resolution Order) sırası hakkında bilgiler vereceğiz.

Taban Sınıfla Türemiş Sınıfın Aynı İsimli Metotları
===================================================

Taban sınıfla türemiş sınıf aynı isimli metotlara sahip olabilir. Bu durumda bu metotlar hangi sınıf türünden nesneyle
çağrılmışsa o sınıfın aynı isimli metodu çağrılmış olur. Örneğin:

.. code-block:: python

    class A:
        def foo(self):
            print('A.foo')

    class B(A):
        def foo(self):
            print('B.foo')

Burada hem ``A`` sınıfının hem de ``B`` sınıfının ``foo`` isimli metotları vardır. Biz ``B`` sınıfı türünden bir
nesneyle ``foo`` metodunu çağırırsak ``B`` sınıfının ``foo`` metodu, ``A`` sınıfı türünden bir nesneyle ``foo`` metodunu
çağırırsak ``A`` sınıfının ``foo`` metodu çağrılacaktır. Taban sınıfın türemiş sınıfı kullanamadığına, türemiş sınıfın
taban sınıfı kullanabildiğine dikkat ediniz.

.. code-block:: python

    b = B()
    b.foo()     # b nesnesi B sınıfı türünden olduğu için B.foo çağrılır

    a = A()
    a.foo()     # A.foo çağrılır, zaten taban sınıf türemiş sınıfa erişemez!

Eğer biz türemiş sınıf türünden bir değişkenle türemiş sınıfın değil de taban sınıfın aynı isimli metodunu çağırmak
istersek alternatif çağırma biçimini kullanmalıyız. Örneğin:

.. code-block:: python

    class A:
        def foo(self):
            print('A.foo')

    class B(A):
        def foo(self):
            print('B.foo')

    b = B()

    b.foo()     # türemiş sınıftaki foo metodu çağrılır
    A.foo(b)    # taban sınıftaki foo metodu çağrılır

Override ve Augmentation
========================

Taban sınıftaki bir metodun türemiş sınıfta aynı isimle yeniden yazılmasına NYPT'de *taban sınıftaki metodun override
edilmesi* denilmektedir. Override terimi pek çok dilde *çokbiçimli (polymorphic)* mekanizma için kullanılmaktadır.

Bazen programcı kasten taban sınıftaki metot ile aynı isimli metodu türemiş sınıfta yazmak isteyebilir. Böylece türemiş
sınıf türünden bir değişkenle bu metot çağrıldığında türemiş sınıfın metodu çağrılır. İşte türemiş sınıfın metodu
içerisinde de programcı taban sınıfın aynı isimli metodunu çağırabilmektedir. Böylece asıl işlevselliği taban sınıftaki
metot yapar. Ancak programcı bunu türemiş sınıfta genişletilmiş olur. Buna NYPT'te de *augmentation (artırma)*
denilmektedir. Örneğin:

.. code-block:: python

    class A:
        def foo(self):
            print('A.foo')

    class B(A):
        def foo(self):
            print("B.foo araya girerek A.foo'ya eklemeler yapıyor")
            A.foo(self)

    b = B()

    b.foo()

Python'da Çoklu Türetme
=======================

Yukarıda da belirtildiği gibi Python'da çoklu türetme vardır. Ancak Java ve C# gibi bazı dillerde çoklu türetme
yapılamamaktadır. Fakat örneğin C++'ta ve Object Pascal'da da çoklu türetme bulunmaktadır. Çoklu türetmede türemiş sınıf
türünden bir değişkenle hem türemiş sınıf metotları hem de onun tüm taban sınıf metotları çağrılabilmektedir. Örneğin:

.. code-block:: python

    class A:
        def foo(self):
            print('A.foo')

    class B:
        def bar(self):
            print('B.bar')

    class C(A, B):
        def tar(self):
            print('C.tar')

    c = C()

    c.tar()
    c.bar()
    c.foo()

Burada ``C`` sınıfı türünden bir değişkenle hem ``C``'nin hem ``A``'nın hem de ``B``'nin metotları çağrılabilmektedir.

.. code-block:: python

    class A:
        def foo(self):
            print('A.foo')

    class B:
        def bar(self):
            print('B.bar')

    class C(A, B):
        def tar(self):
            print('C.tar')

    c = C()

    c.foo()
    c.bar()
    c.tar()

Çoklu Türetmede init Metotlarının Çağrılması
============================================

Anımsanacağı gibi türemiş sınıfın ``__init__`` metodunun kendi doğrudan taban sınıflarının ``__init__`` metotlarını
çağırması gerekiyordu. İşte çoklu türetmede türemiş sınıf bütün doğrudan taban sınıflarının ``__init__`` metotlarını
çağırmalıdır. Örneğin aşağıdaki gibi bir türetme söz konusu olsun:

.. image:: _static/coklu-turetme-iki-taban.png
   :align: center
   :alt: C sınıfı A ve B sınıflarından çoklu türetilmiştir

Burada ``C`` sınıfının ``__init__`` metodunun hem ``A`` sınıfının hem de ``B`` sınıfının ``__init__`` metotlarını
çağırması gerekir. Örneğin:

.. code-block:: python

    class A:
        def __init__(self):
            self.x = 10
            print('A.__init__')

        def dispA(self):
            print(self.x)

    class B:
        def __init__(self):
            self.y = 20
            print('B.__init__')

        def dispB(self):
            print(self.y)

    class C(A, B):
        def __init__(self):
            A.__init__(self)
            B.__init__(self)
            self.c = 30
            print('C.__init__')

        def dispC(self):
            print(self.c)

    c = C()

    c.dispA()
    c.dispB()
    c.dispC()

Çoklu Türetmede İsim Araması
============================

Peki çoklu türetmede isim araması hangi sıraya göre yapılmaktadır? Örneğin aşağıdaki gibi bir türetme söz konusu olsun:

.. image:: _static/coklu-turetme-iki-taban.png
   :align: center
   :alt: C sınıfı A ve B sınıflarından çoklu türetilmiştir

Burada ``C`` sınıfı ``A`` ve ``B``'den çoklu türetilmiştir. Şimdi ``A`` ve ``B`` sınıflarında ``foo`` metodunun
bulunduğunu ancak ``C`` sınıfında ``foo`` metodunun bulunmadığını varsayalım. Bu durumda ``C`` sınıfı türünden bir
değişkenle ``foo`` metodu çağrıldığında hangi ``foo`` metodu çağrılacaktır? Örneğin:

.. code-block:: python

    class A:
        def foo(self):
            print('A.foo')

    class B:
        def foo(self):
            print('B.foo')

    class C(A, B):
        pass

    c = C()

    c.foo()     # hangi foo metodu çağrılır?

Python'da genel olarak bu tür durumlarda çoklu türetmede belirtilen sıra önemli olmaktadır. Yani yorumlayıcı türetme
parantezinde belirtilen sırada taban sınıflarda arama yapar. Yukarıdaki örnekte ``A`` sınıfının ``foo`` metodu
çağrılacaktır. Ancak bu konunun bazı ayrıntıları vardır. İzleyen paragraflarda bu ayrıntılar üzerinde duracağız.

Baklava Tarzı Türetme ve MRO
============================

Türetme şemaları bazen oldukça karışık olabilmektedir. Özellikle baklava (diamond) tarzı türetmeler kişilerin kafalarını
karıştırabilmektedir. Baklava tarzı türetme iki koldan ilerlenip birleşerek devam eden türetme şemalarına denilmektedir.
Örneğin:

.. image:: _static/baklava-turetme.png
   :align: center
   :alt: Baklava biçiminde türetme şeması: B ve C sınıfları A sınıfından, D sınıfı B ve C sınıflarından türetilmiştir

Bu tür karmaşık türetme şemalarında metotların aranma sırasına Python'da MRO (Member Resolution Order) denilmektedir.

MRO Sırasına Bir Örnek
======================

Aşağıdaki gibi bir türetme şeması söz konusu olsun. Bu şemadaki bazı sınıflarda ``foo`` isimli metotların bulunuyor
olduğunu varsayalım:

.. image:: _static/karmasik-turetme.png
   :align: center
   :alt: A ve B kollarından E sınıfına inen türetme şeması; A, B ve D sınıflarında foo metodu bulunmaktadır

Burada ``E`` sınıfı türünden bir değişkenle ``foo`` metodunun çağrıldığını düşünelim:

.. code-block:: python

    e = E()

    e.foo()

Hangi sınıfın ``foo`` metodu çağrılacaktır? İşte kaba kural taban sınıf kollarından sırasıyla aşağıdan yukarıya doğru
arama yapılmasıdır. Yani arama ``E``, ``C``, ``A``, ``D``, ``B`` sırasına göre yapılacaktır. Başka bir deyişle ``E``
sınıfı için MRO sırası bu biçimdedir. Örneğimizde ``foo`` metodunun ilk bulunduğu sınıf ``A``'dır. Bu nedenle ``A``
sınıfının ``foo`` metodu çağrılacaktır. Bu örnekte ``E`` sınıfında taban sınıflar önce ``E`` sonra ``C`` biçiminde
belirtilmiş olsaydı ``E`` sınıfının ``foo`` metodu çağrılırdı.

.. code-block:: python

    class A:
        def foo(self):
            print('A.foo')

    class B:
        def foo(self):
            print('B.foo')

    class C(A):
        pass

    class E(B):
        def foo(self):
            print('E.foo')

    class D(C, E):
        pass

    d = D()
    d.foo()

Baklava Biçiminde Türetmede init Sorunu
=======================================

Baklava (diamond) biçimindeki çoklu türetme şemasında her sınıfın kendi doğrudan taban sınıflarının ``__init__``
metotlarını çağırması önemli bir soruna yol açmaktadır. Aşağıda baklava biçiminde bir türetme şeması görüyorsunuz:

.. image:: _static/baklava-turetme.png
   :align: center
   :alt: Baklava biçiminde türetme şeması: B ve C sınıfları A sınıfından, D sınıfı B ve C sınıflarından türetilmiştir

Burada her sınıfın ``__init__`` metodu kendi doğrudan taban sınıfının ``__init__`` metodunu çağırdığında ``A`` sınıfının
``__init__`` metodu iki kez çağrılmış olur. Bir sınıfın ``__init__`` metodunun iki kez çağrılması bazen sorunlara yol
açmayabilir ancak bazen sorunlara yol açabilir. Bunun bir biçimde engellenmesi gerekir. C++'ta bu problem *virtual base
class* denilen bir kavramla çözülmeye çalışılmıştır. Python'da bu problemin nasıl çözüldüğü izleyen paragraflarda ele
alınmaktadır.

Buradaki belirttiğimiz soruna ilişkin örnek aşağıda verilmiştir. Bu programı çalıştırarak ``A`` sınıfının ``__init__``
metodunun iki kez çağrıldığını gözlemleyiniz.

.. code-block:: python

    class A:
        def __init__(self):
            print('A.__init__')

    class B(A):
        def __init__(self):
            A.__init__(self)
            print('B.__init__')

    class C(A):
        def __init__(self):
            A.__init__(self)
            print('C.__init__')

    class D(B, C):
        def __init__(self):
            B.__init__(self)
            C.__init__(self)
            print('D.__init__')

    d = D()

MRO Sırasının Belirlenmesi
==========================

Yukarıda da belirttiğimiz gibi türetme durumlarında taban sınıflarda aynı isimli metotlar varsa isim araması kabaca
aşağıdan yukarıya doğru yapılmaktadır. Ancak çoklu türetme söz konusu olduğunda taban sınıfların belirtilme sırasına
göre kollarda aşağıdan yukarıya doğru arama yapılır. Örneğin:

.. image:: _static/turetme-mro-d-c.png
   :align: center
   :alt: C sınıfı A ve B sınıflarından, D sınıfı C sınıfından türetilmiştir

Böyle bir türetme şemasında aşağıdaki gibi bir ``foo`` metodu çağrılmış olsun:

.. code-block:: python

    d = D()

    d.foo()

Burada önce ``D`` sınıfına bakılacaktır. Çünkü metot çağrılmasında kullanılan nesne ``D`` sınıfı türündendir. Peki
``D``'de ``foo`` yoksa ne olacaktır? Bu durumda ``C``'ye bakılacaktır. Peki ya ``C``'de yoksa ne olacaktır? Önce sol
koldan yukarıya doğru sonra sağ koldan yukarıya doğru arama yapılacaktır. Yani ``D`` sınıfı için buradaki MRO sırası
``D``, ``C``, ``A``, ``B`` biçimindedir. Örneğin:

.. image:: _static/turetme-mro-e.png
   :align: center
   :alt: B sınıfı A sınıfından, D sınıfı B ve C sınıflarından, E sınıfı D sınıfından türetilmiştir

``E`` sınıfı için buradaki MRO sırası ``E``, ``D``, ``B``, ``A``, ``C``, ``object`` biçimindedir. (``object`` sınıfı
izleyen paragraflarda ele alınacaktır.)

Bir sınıfın MRO sırası ``type`` sınıfının ``__mro__`` örnek özniteliği ile elde edilmektedir. (Sınıf isimlerinin aslında
``type`` sınıfı türünden birer nesne belirttiğine dikkat ediniz.) Örneğin yukarıdaki şemada ``E`` sınıfının MRO sırası
``E.__mro__`` ifadesiyle elde edilebilmektedir. ``type`` sınıfının ``__mro__`` örnek özniteliği aramaların yapılacağı
sınıflara ilişkin ``type`` nesnelerinden oluşan bir demet vermektedir. Karmaşık türetmelerde isimlerin arama sırası için
``__mro__`` özniteliğine başvurabilirsiniz.

Ayrıca ``type`` sınıfının ``mro`` isimli bir örnek metodu da vardır. Aslında ``type`` nesnesi yaratılırken bu metot
çağrılıp buradan elde edilen değer ``__mro__`` değişkenine atanmaktadır. Bu durumda örneğin biz ``E.__mro__`` yerine
``E.mro()`` çağrısını da uygulayabiliriz.

.. code-block:: python

    class A:
        pass

    class B(A):
        pass

    class C:
        pass

    class D(B, C):
        pass

    class E(D):
        pass

    print(E.__mro__)

Ayrıca MRO sırası ``inspect`` modülündeki ``getmro`` fonksiyonuyla da elde edilebilmektedir. Bu fonksiyona biz bir sınıf
ismini (yani ``type`` nesnesini) veririz. Fonksiyon da bize yine MRO sırasını bir demet biçiminde verir. Örneğin:

.. code-block:: python

    import inspect

    t = inspect.getmro(E)
    print(t)

Tabii ``getmro`` fonksiyonu şöyle yazılmıştır:

.. code-block:: python

    def getmro(cls):
        return cls.__mro__

Genel MRO Kuralı
================

Genel olarak MRO sırası şu biçimdedir:

- Eğer çoklu türetme yoksa aşağıdan yukarıya doğrudur.

- Eğer çoklu türetme varsa soldan sağa taban sınıflarda aşağıdan yukarıya doğru bir kol bitirildikten sonra diğerine
  geçilecek biçimdedir. Örneğin:

  .. image:: _static/turetme-mro-g.png
     :align: center
     :alt: F sınıfı C ve E sınıflarından, G sınıfı F sınıfından türetilmiştir

Burada ``G``'nin MRO sırası şöyle olacaktır: ``G``, ``F``, ``C``, ``B``, ``A``, ``E``, ``D``, ``object`` (``object``
sınıfı izleyen paragraflarda ele alınacaktır.)

MRO Sırası ve İsim Araması
==========================

Yukarıda da belirttiğimiz gibi MRO sırası isim aramasında etkili olmaktadır. Bir sınıf türünden değişkenle ya da sınıf
ismi kullanılarak nokta operatörü ile bir isim belirtildiğinde bu isim sırasıyla hangi sınıflarda aranacağına MRO sırası
denilmektedir. Tabii isim bulunursa arama devam etmez. Örneğin:

.. image:: _static/turetme-mro-e.png
   :align: center
   :alt: B sınıfı A sınıfından, D sınıfı B ve C sınıflarından, E sınıfı D sınıfından türetilmiştir

.. code-block:: python

    e = E()

    e.foo()

Burada ``foo``'nun yalnızca ``A`` ve ``C`` sınıflarında bulunduğunu varsayalım. Çağrılan ``foo`` hangi ``foo``'dur? İşte
bu durum ``E``'nin MRO sırası ile ilgilidir. ``E``'nin MRO sırası ise şöyledir: ``E``, ``D``, ``B``, ``A``, ``C``,
``object``. (``object`` sınıfı izleyen paragraflarda ele alınacaktır.) Bu MRO sırası ise şu anlama gelmektedir: *İsim
önce E'de aranır, bulamazsa D'de aranır, bulamazsa B'de aranır, bulunamazsa A'da aranır, orada da bulunamazsa C'de
aranır.*

Baklava Biçimindeki Türetmede MRO Sırası
========================================

Baklava biçimindeki türetme şemalarında tepedeki taban sınıf ortak olduğu için durum biraz ilginç hale gelmektedir.
Örneğin:

.. image:: _static/baklava-turetme.png
   :align: center
   :alt: Baklava biçiminde türetme şeması: B ve C sınıfları A sınıfından, D sınıfı B ve C sınıflarından türetilmiştir

Normal olarak buradaki ``D`` sınıfının MRO sırasının sanki ``D``, ``B``, ``A``, ``C``, ``A`` gibi olması gerektiğini
düşünebilirsiniz. Ancak MRO sırasında her zaman bir sınıftan bir tane bulunmaktadır. Burada ``D`` sınıfının MRO sırası
şöyledir: ``D``, ``B``, ``C``, ``A``, ``object``.

.. code-block:: python

    class A:
        pass

    class B(A):
        pass

    class C(A):
        pass

    class D(B, C):
        pass

    print(D.__mro__)

Peki yukarıdaki türetme şemasında ``A`` da ``X`` sınıfından türetilseydi ``D`` sınıfının MRO sırası nasıl olurdu?

.. image:: _static/baklava-turetme-x.png
   :align: center
   :alt: A sınıfı X sınıfından türetilmiş baklava biçiminde türetme şeması

İşte bu durumda ``D`` sınıfının MRO sırası ``D``, ``B``, ``C``, ``A``, ``X``, ``object`` biçiminde olacaktır.

Biz burada MRO sırasına ilişkin sezgisel açıklamalar yaptık. Eğer tereddütte kalırsanız program içerisinde MRO sırasını
yukarıda bizim yaptığımız gibi kontrol edebilirsiniz.

object Sınıfı
=============

*Her şey bir çeşit nesne* olduğuna göre Python'da tüm sınıflar aslında doğrudan ya da dolaylı olarak ``object`` isimli
bir sınıftan türetilmiş durumdadır. Biz bir sınıfta taban sınıf belirtmezsek Python yorumlayıcısı onun ``object``
sınıftan türetildiğini varsaymaktadır. Örneğin:

.. code-block:: python

    class Sample:
        pass

Burada ``Sample`` sınıfı ``object`` sınıfından türetilmiştir. Tabii biz bunu açıkça da belirtebilirdik:

.. code-block:: python

    class Sample(object):
        pass

Örneğin:

.. code-block:: python

    class A:
        pass

    class B(A):
        pass

Burada ``B`` sınıfı ``A`` sınıfından ``A`` sınıfı da ``object`` sınıfından türetilmiştir. İşte böyle yukarıya
çıktığımızda her zaman tepede ``object`` sınıfıyla karşılaşırız. Yani *her sınıf doğrudan ya da dolaylı olarak object
sınıfından türetilmiş* durumdadır.

Peki ``object`` sınıfının içerisinde neler vardır? İşte ``object`` sınıfının içerisinde her nesne için geçerli
olabilecek metotlar bulunmaktadır.

Biz çizimlerde ve gösterimlerde kolaylık sağlamak amacıyla türetme durumlarında en tepedeki ``object`` sınıfını
göstermedik ve göstermeyeceğiz. Ancak aslında türetme şemasının en tepesinde bu ``object`` sınıfı bulunmaktadır.

Doğrudan Taban Sınıfların Elde Edilmesi
=======================================

Bir sınıfın doğrudan taban sınıfları bir demet halinde ``type`` sınıfının ``__bases__`` örnek özniteliği ile elde
edilebilir. Yani biz bir sınıf ismi ile ``__bases__`` özniteliğini kullanırsak o sınıfın doğrudan taban sınıflarını elde
ederiz. Örneğin:

.. code-block:: pycon

    >>> class A:
    ...     pass
    ...
    >>> class B(A):
    ...     pass
    ...
    >>> B.__bases__
    (<class '__main__.A'>,)
    >>> class C:
    ...     pass
    ...
    >>> class D(C, B):
    ...     pass
    ...
    >>> D.__bases__
    (<class '__main__.C'>, <class '__main__.B'>)

Override Etme ve Taban Sınıf Metodunun Çağrılması
=================================================

Daha önceden de belirttiğimiz gibi NYPT'de taban sınıftaki bir metodun türemiş sınıfta aynı isimle yeniden yazılmasına
*taban sınıftaki metodun türemiş sınıfta override edilmesi* denilmektedir. Override etme durumunda MRO sırasına göre
türemiş sınıf türünden bir değişken ile aynı isimli metot çağrıldığında türemiş sınıfın metodu çağrılır. Örneğin:

.. code-block:: python

    class A:
        def foo(self):
            print('A.foo')

    class B(A):
        def foo(self):
            print('B.foo')

    b = B()
    b.foo()     # B.foo çağrılır

Bu örnekte biz ``b`` değişkeni ile ``A``'daki ``foo`` metodunu çağırmak istersek alternatif çağrım sentaksını
kullanabiliriz. Örneğin:

.. code-block:: python

    A.foo(b)

NYPT'de taban sınıftaki metodu override eden programcı o metoda birtakım eklemeler yapmak isteyebilir. Bu nedenle bazı
eklemeler sonrasında taban sınıftaki metodu da çağırmak isteyebilir. Daha önceden de bunun ``self`` parametresi ile
yapılamayacağını görmüştük:

.. code-block:: python

    class A:
        def foo(self):
            print('A.foo')

    class B(A):
        def foo(self):
            print('B.foo')
            self.foo()          # dikkat! özyineleme

Burada ``B``'deki ``foo`` metodu ``self.foo()`` çağrısı ile ``A``'daki ``foo`` metodunu çağırmamaktadır. Kendi kendini
çağırmaktadır. O halde burada da alternatif çağrının kullanılması gerekir:

.. code-block:: python

    class A:
        def foo(self):
            print('A.foo')

    class B(A):
        def foo(self):
            print('B.foo')
            A.foo(self)

Biz bu durumu daha önce incelemiştik. Türemiş sınıfın ``__init__`` metodunun taban sınıfın ``__init__`` metodunu
çağırmak zorunda olduğunu anımsayınız. Örneğin:

.. code-block:: python

    class A:
        def __init__(self):
            self.x = 10

    class B(A):
        def __init__(self):
            A.__init__(self)
            self.y = 20

    b = B()
    print(b.x, b.y)

Baklava tarzı türetmelerdeki önemli problemden de bahsetmiştik:

.. image:: _static/baklava-turetme.png
   :align: center
   :alt: Baklava biçiminde türetme şeması: B ve C sınıfları A sınıfından, D sınıfı B ve C sınıflarından türetilmiştir

Burada ``B`` sınıfını yazan kişi mecburen ``B`` sınıfının ``__init__`` metodu içerisinde ``A`` sınıfının ``__init__``
metodunu çağıracaktır. Aynı durum ``C`` sınıfını yazan kişi için de geçerlidir. ``D`` sınıfını yazan kişi de mecburen
``B`` ve ``C`` sınıflarının ``__init__`` metodunu çağıracaktır. Bu durumda ``A`` sınıfının ``__init__`` metodu iki kere
çağrılmış olur bu da programın çökmesine ya da yanlış çalışmasına yol açabilir. Aşağıdaki örnekle bunu yeniden test
ediniz:

.. code-block:: python

    class A:
        def __init__(self):
            print('A.__init__')

    class B(A):
        def __init__(self):
            A.__init__(self)
            print('B.__init__')

    class C(A):
        def __init__(self):
            A.__init__(self)
            print('C.__init__')

    class D(B, C):
        def __init__(self):
            B.__init__(self)
            C.__init__(self)

    d = D()

Burada ekrana şunlar çıkacaktır:

.. code-block:: text

    A.__init__
    B.__init__
    A.__init__
    C.__init__

İşte bu tür baklava biçiminde yapılan türetmelerde tepedeki taban sınıfın ``__init__`` metodunun iki kere çağrılmasını
engellemek için ``super`` isimli bir fonksiyon bulundurulmuştur.

super Fonksiyonu
================

``super`` fonksiyonu built-in bir fonksiyondur. İki kullanım biçimi vardır:

.. code-block:: text

    super(sınıf_ismi, değişken_ismi)
    super()

Yani ``super`` fonksiyonunu biz iki argümanla ya da argümansız çağırabiliriz. İki argümanla çağrım daha genel bir
kullanım sunmaktadır. ``super`` fonksiyonunun birinci parametresi bir sınıf ismini (yani ``type`` sınıfı türünden bir
değişkeni), ikinci parametresi ise bir sınıf türünden değişkeni alır. ``super`` fonksiyonu bir *proxy* nesne geri
döndürmektedir. ``super`` fonksiyonu aramayı ikinci argümanda verdiğimiz değişkeninin ilişkin olduğu sınıfın MRO sırası
dikkate alındığında birinci argümanda verdiğimiz sınıftan sonra gelen sınıftan başlatır. Örneğin:

.. code-block:: python

    d = D()
    super(D, d).foo()

Burada aslında oluşan etki ``d.foo()`` gibi bir etkidir. Ancak bu etki oluşturulurken isim araması ``d`` değişkeninin
ilişkin olduğu sınıfın MRO sırasında ``D`` sınıfından sonraki sınıftan başlatılmaktadır. Örneğin aşağıdaki gibi bir
türetme şeması söz konusu olsun:

.. image:: _static/turetme-zinciri-4.png
   :align: center
   :alt: D sınıfı C sınıfından, C sınıfı B sınıfından, B sınıfı A sınıfından türetilmiştir

``D`` sınıfı türünden bir nesne yaratalım:

.. code-block:: python

    d = D()

Burada ``d`` değişkeninin ilişkin olduğu sınıfın MRO sırası şöyledir: ``D``, ``C``, ``B``, ``A``, ``object``. Şimdi
şöyle bir çağrı yapmış olalım:

.. code-block:: python

    super(C, d).foo()

Burada aslında ``d.foo()`` çağrısı yapılmış gibidir. Ancak ``foo`` metodunun aranması ``B`` sınıfından başlatılacaktır.
Çünkü ``d`` değişkeninin ilişkin olduğu sınıf ``D`` sınıfıdır. ``D``'nin MRO sırası ``D``, ``C``, ``B``, ``A``
biçimindedir. Bu sırada ``C``'den sonraki sınıf ``B`` sınıfıdır. Yani eğer ``B``'nin ``foo`` metodu varsa ``B``'nin
``foo`` metodu yoksa ``A``'nın ``foo`` metodu çağrılacaktır. ``A``'da da ``foo`` metodu yoksa exception oluşacaktır.

Aşağıdaki örnekte ``B`` sınıfında ``foo`` olmadığı için ``A`` sınıfındaki ``foo`` çağrılacaktır.

.. code-block:: python

    class A:
        def foo(self):
            print('A.foo')

    class B(A):
        pass

    class C(B):
        def foo(self):
            print('C.foo')

    class D(C):
        def foo(self):
            print('D.foo')

    d = D()

    super(B, d).foo()           # A.foo çağrılır

super Fonksiyonunun Kullanım Amacı
==================================

Peki ``super`` fonksiyonu ne işe yaramaktadır? Kabaca elimizde bir sınıf türünden bir değişken varsa biz de bu
değişkenle kendi sınıfımızın değil taban sınıfın metodunu çağırmak istiyorsak ``super`` fonksiyonundan faydalanabiliriz.
Örneğin:

.. code-block:: python

    class A:
        def foo(self):
            print('A.foo')

    class B(A):
        def foo(self):
            print('B.foo')

    b = B()

Şimdi biz ``b.foo()`` biçiminde bir çağrı yaparsak ``B`` sınıfının ``foo`` metodu çağrılır. Peki biz ``B`` sınıfını
bypass ederek ``A`` sınıfının ``foo`` metodunu nasıl çağırmalıyız. Anımsanacağı gibi yöntemlerden biri şöyle olabilir:

.. code-block:: python

    A.foo(b)

Burada açıkça ``A`` sınıfının ``foo`` metodu ``b`` ile çağrılmıştır. Aynı şeyi ``super`` fonksiyonu ile de yapabilirdik:

.. code-block:: python

    super(B, b).foo()

``super`` fonksiyonunun birinci parametresi isim aramasının başlatılacağı sınıf üzerinde etkili olmaktadır. Şöyle ki:
İsim araması ``b`` değişkeninin ilişkin olduğu sınıfın MRO sırasında ``B`` sınıfından sonraki sınıftan yapılır.
``super`` fonksiyonunun ikinci parametresinin çağrılacak metotta kullanılacak nesneyi ve aynı zamanda da söz konusu MRO
sırasına ilişkin olduğu sınıfı belirttiğine dikkat ediniz. Şimdi ``C`` sınıfı ``B``'den, ``B`` sınıfı da ``A``'dan
türetilmiş olsun:

.. image:: _static/turetme-zinciri-3.png
   :align: center
   :alt: C sınıfı B sınıfından, B sınıfı A sınıfından türetilmiştir

Bu sınıfların ``foo`` metotlarının olduğunu varsayalım:

.. code-block:: python

    class A:
        def foo(self):
            print('A.foo')

    class B(A):
        def foo(self):
            print('B.foo')

    class C(B):
        def foo(self):
            print('C.foo')

    c = C()

Burada ``c`` değişkeni ile ``A``'nın ``foo``'su şöyle çağrılabilir:

.. code-block:: python

    super(B, c).foo()

Burada ``c`` değişkeni ``C`` sınıfı türündendir. ``C``'nin MRO sırası ``C``, ``B``, ``A`` biçimindedir. Bu durumda
``super(B, c).foo()`` çağrısında ``C``'nin MRO sırasında ``B``'den sonraki sınıfı ``A``'dır.

.. code-block:: python

    class A:
        def foo(self):
            print('A.foo')

    class B(A):
        def foo(self):
            print('B.foo')

    class C(B):
        def foo(self):
            print('C.foo')

    c = C()
    c.foo()                 # C.foo
    super(C, c).foo()       # B.foo
    super(B, c).foo()       # A.foo

super Fonksiyonu ile Taban Sınıf Metodunun Zincirleme Çağrılması
================================================================

``super`` fonksiyonu özellikle türemiş sınıf metodunda taban sınıfın aynı isimli metodunu çağırmak için
kullanılmaktadır. Örneğin aşağıdaki gibi bir türetme şeması olsun:

.. image:: _static/turetme-zinciri-4.png
   :align: center
   :alt: D sınıfı C sınıfından, C sınıfı B sınıfından, B sınıfı A sınıfından türetilmiştir

Bu sınıfların şöyle yazıldığını varsayalım:

.. code-block:: python

    class A:
        def foo(self):
            print('A.foo')

    class B(A):
        def foo(self):
            print('B.foo')
            super(B, self).foo()

    class C(B):
        def foo(self):
            print('C.foo')
            super(C, self).foo()

    class D(C):
        def foo(self):
            print('D.foo')
            super(D, self).foo()

Burada her ``foo`` metodu bir üst sınıftaki ``foo`` metodunu çağırmaktadır. Çağrının şöyle başlatıldığını varsayalım:

.. code-block:: python

    d = D()
    d.foo()

Burada ``D`` sınıfının ``foo`` metodu çağrılacaktır. ``D`` sınıfındaki ``foo`` metodunda ``super(D, self).foo()``
çağrısı yapılmıştır. Buradaki ``self`` ``D`` sınıfı türündendir. ``D`` sınıfının MRO sırası ``D``, ``C``, ``B``, ``A``
biçimindedir. ``D`` sınıfının MRO sırasında ``D`` sınıfından sonraki sınıf ``C``'dir. Bu durumda sanki ``d`` nesnesi ile
``C``'nin ``foo`` metodu çağrılıyor gibi bir etki oluşturmuştur. Aynı durum diğer ``foo`` metotları için de benzer
biçimdedir. Ekranda şunlar görülecektir:

.. code-block:: text

    D.foo
    C.foo
    B.foo
    A.foo

.. code-block:: python

    class A:
        def foo(self):
            print('A.foo')

    class B(A):
        def foo(self):
            print('B.foo')
            super(B, self).foo()

    class C(B):
        def foo(self):
            print('C.foo')
            super(C, self).foo()

    class D(C):
        def foo(self):
            print('D.foo')
            super(D, self).foo()

    d = D()
    d.foo()

super Fonksiyonuna Neden Gerek Vardır?
======================================

Peki mademki aslında taban sınıf ismini belirterek taban sınıfın metodunu çağırabiliyoruz bu durumda ``super``
fonksiyonuna ne gerek vardır? Yani yukarıdaki örneği ``super`` fonksiyonunu çağırmadan da aşağıdaki gibi yazabilirdik:

.. code-block:: python

    class A:
        def foo(self):
            print('A.foo')

    class B(A):
        def foo(self):
            print('B.foo')
            A.foo(self)

    class C(B):
        def foo(self):
            print('C.foo')
            B.foo(self)

    class D(C):
        def foo(self):
            print('D.foo')
            C.foo(self)

    d = D()
    d.foo()

İşte bu biçimde taban sınıf ismi ile çağrı yapıldığında MRO sırası dikkate alınmamaktadır. ``super`` fonksiyonu MRO
sırasını dikkate aldığı için önemli bir işleve sahiptir. Özellikle baklava tarzı çoklu türetmelerde mecburen ``super``
fonksiyonundan faydalanılmaktadır.

super Fonksiyonu ile init Metodunun Çağrılması
==============================================

Yukarıda da belirttiğimiz gibi aslında ``super`` fonksiyonunun en önemli işlevi baklava şeklindeki çoklu türetme
durumunda baklavanın tepesindeki taban sınıfın ``__init__`` metodunun birden fazla kez çağrılmasını engellemek içindir.
Anımsanacağı gibi ``super(X, r).foo()`` gibi bir çağırmada ``foo`` metodunun aranması ``r`` değişkeninin ilişkin olduğu
sınıfın MRO sırasında ``X`` sınıfından sonraki sınıftan başlatılmaktadır. O halde örneğin:

.. code-block:: python

    class X(Y):
        def __init__(self):
            super(X, self).__init__()

Burada ``self``'in ilişkin olduğu sınıfın MRO sırasında ``X``'ten sonraki sınıftan başlanarak ``__init__`` metodu
aranacaktır.

O halde baklava biçimindeki türetme şemasında *eğer her sınıfın* ``__init__`` *metodunda* ``super`` *fonksiyonunun
birinci parametresi kendi sınıf ismi, ikinci parametresi* ``self`` *olacak biçimde* ``__init__`` *metodu çağrılırsa bu
durumda baklava biçiminde türetme olsa bile her sınıfın* ``__init__`` *metodu toplamda bir kez çağrılmış olacaktır.*
Örneğin:

.. code-block:: python

    class A:
        def __init__(self):
            super(A, self).__init__()
            print('A.__init__')

    class B(A):
        def __init__(self):
            super(B, self).__init__()
            print('B.__init__')

    class C(A):
        def __init__(self):
            super(C, self).__init__()
            print('C.__init__')

    class D(B, C):
        def __init__(self):
            super(D, self).__init__()
            print('D.__init__')

    d = D()

Burada ``D``'nin MRO sırası ``D``, ``B``, ``C``, ``A`` biçimindedir. O halde ``D()`` biçiminde nesne yaratıldığında
``D``'nin ``__init__`` metodundaki ``self`` ``D`` sınıfı türündendir:

.. code-block:: python

    class D(B, C):
        def __init__(self):
            # D'nin MRO sırasında D'den sonraki sınıf B'dir, o halde B sınıfının __init__ metodu çağrılır
            super(D, self).__init__()
            print('D.__init__')

Burada ``super(D, self).__init__()`` çağrısı yapıldığında ``self`` ``D`` sınıfı türündendir. ``D``'nin MRO sırasında
``D``'den sonra gelen sınıf ``B`` olduğu için ``B``'nin ``__init__`` metodu çağrılacaktır. ``B``'nin ``__init__`` metodu
ise şöyledir:

.. code-block:: python

    class B(A):
        def __init__(self):
            # self hala D sınıfı türünden D'nin MRO sırasına göre B'den sonraki sınıf C'dir
            super(B, self).__init__()
            print('B.__init__')

Burada da ``self`` yine ``D`` sınıfı türündendir. ``D``'nin MRO sırasına göre ``B``'den sonraki sınıf ``C`` olduğuna
göre aslında ``super(B, self).__init__`` çağrısı ile ``C`` sınıfının ``__init__`` metodu çağrılır. ``C`` sınıfının
``__init__`` metodu şöyledir:

.. code-block:: python

    class C(A):
        def __init__(self):
            super(C, self).__init__()   # self hala D türünden, D'nin MRO sırasına göre C'den sonraki sınıf A'dır
            print('C.__init__')

Burada da ``self`` hala ``D`` türündendir. ``D``'nin MRO sırasına göre ``C``'den sonraki sınıf ``A`` olduğu için aslında
``A``'nın ``__init__`` metodu çağrılacaktır. Dolayısıyla ekranda şunlar görülecektir:

.. code-block:: text

    A.__init__
    C.__init__
    B.__init__
    D.__init__

Biz bir sınıf yazarken bizden çoklu türetme yapılıp yapılmayacağını bilmediğimize göre taban sınıf ismi ile değil
``super`` fonksiyonu ile sıradaki sınıfın ``__init__`` metodunu çağırmalıyız. İyi teknik ``__init__`` metodu çağrılırken
taban sınıf isminin değil ``super`` fonksiyonunun kullanılmasıdır.

Taban Sınıfın init Metodunun super ile Çağrılması
=================================================

Yukarıda da belirttiğimiz gibi biz her zaman taban sınıfın ``__init__`` metodunu taban sınıf ismiyle değil ``super``
fonksiyonuyla çağırmalıyız. Bu durumda baklava biçiminde bir çoklu türetme olsa bile her zaman taban sınıfların
``__init__`` metotları bir kez çağrılmış olur. Her sınıfın ``__init__`` metodunda taban sınıfın ``__init__`` metodunu
``super`` fonksiyonu ile şöyle çağırmalıyız:

.. code-block:: text

    super(kendi_sınıfımızın_ismi, self).__init__(...)

object Sınıfının init Metodunun Çağrılması
==========================================

Peki türetme şemasının en yukarısında her zaman ``object`` sınıfı olduğuna göre biz ``object`` sınıfının da ``__init__``
metodunu çağırmalı mıyız? Örneğin:

.. code-block:: python

    class Sample:
        def __init__(self):
            super(Sample, self).__init__()
            # ...

``object`` sınıfının ``__init__`` metodunun içinin boş olduğunu varsayabilirsiniz. Bu durumda programcının ``object``
sınıfının ``__init__`` metodunu çağırması gerekmez. Ancak çağırmasında da bir sakınca yoktur.

Anımsanacağı gibi biz bir sınıfı başka bir sınıftan türetmiş olmasak bile onun ``object`` sınıfından türetilmiş olduğu
varsayılıyordu. Bu durumda eğer biz sınıfımız için ``__init__`` metodunu yazmamışsak ``object`` sınıfındaki ``__init__``
metodu çalıştırılacaktır. Örneğin:

.. code-block:: python

    class Sample:
        pass

    s = Sample()

Burada ``Sample`` sınıfında ``__init__`` metodu olmadığına göre ``object`` sınıfının ``__init__`` metodu çağrılacaktır.
``object`` sınıfının ``__init__`` metodunun hiçbir şey yapmadığını varsayabilirsiniz.

Çoklu Türetme ve object Sınıfının init Metodu
=============================================

Biz yukarıda genel olarak türemiş sınıfın ``__init__`` metodunun taban sınıfın ``__init__`` metodunu ``super``
fonksiyonuyla çağırması gerektiğini belirtmiştik. Sonra da taban ``object`` sınıfı için ``__init__`` metodunun
çağrılmasına gerek olmadığını da ifade etmiştik. Peki bu durumda aşağıdaki gibi bir çoklu türetmede ne olacaktır:

.. image:: _static/coklu-turetme-iki-taban.png
   :align: center
   :alt: C sınıfı A ve B sınıflarından çoklu türetilmiştir

Burada ``C``'nin MRO sırası ``C``, ``A``, ``B`` biçimindedir. Eğer ``A``'nın ``object`` sınıfından türetilmiş olduğu
fikriyle ``A``'nın ``__init__`` metodunda ``super`` çağrısı yapılmazsa ``B``'nin ``__init__`` metodu çağrılmayacaktır. O
zaman ``A`` sınıfını oluşturan kişi ``object`` sınıfının ``__init__`` metodunu ``super`` fonksiyonu ile çağırmalı mıdır?
Örneğin:

.. code-block:: python

    class A:
        def __init__(self):
            print('A.__init__')

    class B:
        def __init__(self):
            print('B.__init__')

    class C(A, B):
        def __init__(self):
            super(C, self).__init__()
            print('C.__init__')

    c = C()

Burada ``C``'nin MRO sırası ``C``, ``A``, ``B`` olduğu için ``C`` ve ``A``'nın ``__init__`` metotları çağrılacaktır
ancak ``B``'ninki çağrılmayacaktır. Genellikle ``object`` sınıfından türetme yapıldığında (default durum) programcılar
``super`` çağrısıyla ``__init__`` metotlarını çağırmazlar. Bu durumda da çoklu türetmede sorunlar çıkabilir. Peki çözüm
nedir?

- Aslında bir sınıfı yazan kişi o sınıfın çoklu türetmede kullanılıp kullanılmayacağını belirleyip bunu dokümantasyonda
  belirtmelidir. Yani sınıfı yazan kişinin sınıfın çoklu türetmede kullanılıp kullanılmayacağını baştan öngörebilmesi
  gerekir. Eğer programcının sınıfı çoklu türetmeyi destekleyecekse sınıf ``object`` sınıfından türetilmiş olsa bile
  ``super`` çağrısıyla MRO sırasına göre sıradaki sınıfın ``__init__`` metodunu çağırmalıdır. Eğer sınıfı çoklu
  türetmeyi desteklemiyorsa bu durumda böyle bir çağrı yapmasına gerek yoktur. Örneğin:

  .. code-block:: python

      class A:
          def __init__(self):
              super(A, self).__init__()
              print('A.__init__')

      class B:
          def __init__(self):
              super(B, self).__init__()
              print('B.__init__')

      class C(A, B):
          def __init__(self):
              super(C, self).__init__()
              print('C.__init__')

      c = C()

- Çoklu türetme yapacak kişi taban sınıflarının çoklu türetmeyi destekleyip desteklemediğine dikkat etmelidir. Eğer
  taban sınıfları çoklu türetmeyi desteklemiyorsa taban sınıfın ``__init__`` metodunu ``super`` çağrısıyla değil isimsel
  olarak yapabilir. Tabii bu durumda baklava biçiminde türetme yapılmışsa yine sorun oluşabilecektir. Örneğin:

  .. code-block:: python

      class A:
          def __init__(self):
              print('A.__init__')

      class B:
          def __init__(self):
              print('B.__init__')

      class C(A, B):
          def __init__(self):
              A.__init__(self)
              B.__init__(self)
              print('C.__init__')

      c = C()

Eğer sınıfın dokümantasyonunda özellikle çoklu türetme desteği için bir şey söylenmemişse sınıfın çoklu türetmeyi
desteklemediği sonucu çıkartılmalıdır.

Çoklu Türetmede Parametrelerin Aktarılması
==========================================

Çoklu türetmede diğer bir sorun da çoklu türetilmiş sınıfın ``__init__`` metodunun parametrelerini MRO sırasına göre
diğer sınıfların ``__init__`` metotlarına iletmesi durumunda ortaya çıkmaktadır. Burada genel uygulama çoklu türetmeyi
destekleyen sınıfların ``__init__`` metotlarının ``*args`` ve ``**kwargs`` parametrelerini bulundurmaları ve bu
parametreleri ``*``'lı bir biçimde ``super`` fonksiyonunda kullanmalarıdır. Böylece aktarım başarıyla yapılabilmektedir.

Aşağıdaki örnekte ``C`` sınıfı ``A`` ve ``B``'den çoklu türetilmiştir. ``C`` sınıfının ``__init__`` metodu kendisi için
değeri alıp MRO sırasına göre sonraki sınıfın ``__init__`` metodunu çağırmıştır. Buradaki ``*`` ve ``**`` parametreleri
ve argümanları pass etme (forwarding) amacıyla kullanılmıştır.

.. code-block:: python

    class A:
        def __init__(self, a, *args, **kwargs):
            super(A, self).__init__(*args, **kwargs)
            self.a = a
            print('A.__init__')

    class B:
        def __init__(self, b, *args, **kwargs):
            super(B, self).__init__(*args, **kwargs)
            self.b = b
            print('B.__init__')

    class C(A, B):
        def __init__(self, a, b, c):
            super(C, self).__init__(a, b)
            self.c = c

    c = C(10, 20, 30)

    print(c.a, c.b, c.c)

Parametresiz super Çağrısı
==========================

``super`` fonksiyonu parametresiz de kullanılabilir. Bu durumda fonksiyonun birinci parametresi içinde bulunulan sınıfın
ismi olarak, ikinci parametresi ise ``self`` olarak geçilmiş kabul edilir. Tabii bu kullanım yalnızca metotlar
içerisinde yapılabilir. Örneğin ``A`` sınıfının ``__init__`` metodunda şöyle bir çağırma yapılmış olsun:

.. code-block:: python

    super().__init__()

Bu çağrı aslında şununla eşdeğerdir:

.. code-block:: python

    super(A, self).__init__()

.. code-block:: python

    class A:
        def __init__(self):
            print('A.__init__')

    class B(A):
        def __init__(self):
            super().__init__()      # super(B, self).__init__()
            print('B.__init__')

    class C(B):
        def __init__(self):
            super().__init__()      # super(C, self).__init__()
            print('C.__init__')

    c = C()

Kapsülleme (Encapsulation)
==========================

NYPT'nin önemli bir prensibi *kapsülleme (encapsulation)* denilen prensiptir. Kapsülleme bir kavramın bir sınıfla temsil
edilmesi ve sınıfın dışarıyı ilgilendirmeyen, iç işleyişe ilişkin olan öğelerinin dış dünyadan gizlenmesi anlamına
gelmektedir. Bu gizleme hem algısal bir açıklık sağlamakta hem de yanlış kullanımları engellemektedir. Aslında
kapsülleme dış dünyada da sıklıkla karşılaştığımız bir olgudur. Örneğin bir otomobilin pek çok aksamı kaput içerisinde
gizlenmiştir. Yalnızca kullanıcıyı ilgilendiren kısımları görünür hale getirilmiştir. Bir televizyon için de aynı durum
söz konusudur. Televizyonu kullanabilmemiz için onun karmaşık yapısını bilmemize gerek yoktur.

C++, Java ve C# gibi dillerde kapsülleme için sınıfların *public*, *private*, *protected* gibi bölümleri vardır. Sınıfı
yazan kişi birtakım elemanları private bölüme yerleştirirse o öğelere dışarıdan erişilemez. Sınıfın veri elemanlarının
(örnek özniteliklerinin) dış dünyadan gizlenmesine ise *veri elemanlarının gizlenmesi (data hiding)* prensibi
denilmektedir. Sınıfın veri elemanları iç işleyişe ilişkindir. Programcılar da C++, Java ve C# gibi dillerde veri
elemanlarını sınıfın private bölümüne yerleştirerek dış dünyadan gizlerler.

Ancak Python'da bu anlamda bir gizleme mekanizması yoktur. Yani C++, Java ve C# gibi dillerdeki *public*, *protected*,
*private* gibi erişim belirten kavramlar Python'da bulunmamaktadır.

================================
Erişim Denetimi ve Çokbiçimlilik
================================

Tek Alt Tire ile Başlayan İsimler
=================================

Python'da her ne kadar C++, Java ve C# gibi dillerde bulunan *public*, *private*, *protected* gibi bölümler olmasa da
bir sınıfın bir metodunun ya da nesnenin bir özniteliğinin dış dünyadan gizlenmesi isimsel biçimde sağlanmaya
çalışılmıştır. Öyle ki eğer bir sınıfın ya da nesnenin özniteliğinin ismi ``_`` ile başlatılırsa bu durum diğer
dillerdeki private etkisi yaratmaktadır. Ancak bu etki yalnızca bir tavsiye oluşturmaktadır. Başı ``_`` ile başlayan
isimler için yorumlayıcı tarafından erişimde bir denetleme yapılmamaktadır. Başka bir deyişle biz Python'da sınıfın ya
da nesnenin özniteliğinin ``_`` ile başladığını gördüğümüzde *bu özniteliklere dışarıdan (sınıfın dışından)
erişilmesinin istenmediği* anlamını çıkartmalıyız. Ancak yine de biz istersek bu özniteliklere dışarıdan erişebiliriz.
Burada bir zorlayıcılığın olmadığına yalnızca yazım biçimiyle sınıfı kullananlara bir tavsiyede bulunulduğuna dikkat
ediniz. Örneğin:

.. code-block:: python

    class Sample:
        def do_something_important(self):
            # ....
            self._foo()
            # ....
            self._bar()
            # ....
            self._tar()
            #....

        def _foo(self):
            pass

        def _bar(self):
            pass

        def _tar(self):
            pass

    s = Sample()

    s.do_something_important()

Burada sınıfın ``_foo``, ``_bar`` ve ``_tar`` metotlarının dışarıdan çağrılması istenmemektedir. Bu metotlar yalnızca
sınıf içerisindeki diğer metotlardan çağrılmaktadır. Tabii biz istersek gerçekten yine de onları dışarıdan
çağırtabiliriz. Bunun için yorumlayıcı tarafından zorlayıcı bir denetim uygulanmamaktadır. Örneğin:

.. code-block:: python

    s._foo()

Aynı durum nesnenin öznitelikleri için de geçerlidir. Örneğin:

.. code-block:: python

    import math

    class Circle:
        def __init__(self, radius):
            self.radius = radius
            self._area = radius * radius * math.pi

        # ...

    c = Circle(10)

    print(c.radius)

Burada sınıfın ``radius`` örnek özniteliğine dışarıdan erişebiliriz ancak ``_area`` örnek özniteliğine dışarıdan
erişmemiz istenmemektedir. Tabii yine dışarıdan erişim için gerçek bir engel yoktur.

İki Alt Tire ile Başlayan İsimler
=================================

Sınıfın ve nesnenin özniteliklerinin dış dünyadan gizlenmesi için diğer bir yöntem de isimlerin başına ``__`` (iki alt
tire) getirmektir. Bir isim iki alt tire ile başlanarak isimlendirilmişse bu durum bu ismin *dışarıdan kullanımının daha
katı bir biçimde istenmediği* anlamına gelmektedir. İki alt tire ile verilen isimlere gerçekten dışarıdan erişilemez.
Ancak ``_sınıfismi__`` öneki ile erişilebilir. Yani başka bir deyişle ``Sample`` sınıfının ``__xxx`` elemanına biz
``s.__xxx`` gibi bir ifadeyle erişemeyiz. Ancak ``s._Sample__xxx`` ismiyle erişebiliriz. Bunun amacı kişilerin ilgili
özniteliğe yanlışlıkla erişmelerinin engellenmesidir. Mutlak anlamda erişmelerinin engellenmesi değildir. Tabii başı iki
alt tire ile başlayan isimlere sınıf içerisinden yine iki alt tire ile erişebiliriz.

Örneğin:

.. code-block:: python

    class Sample:
        def do_something_important(self):
            # ....
            self.__foo()
            # ....
            self.__bar()
            # ....
            self.__tar()
            #....

        def __foo(self):
            pass

        def __bar(self):
            pass

        def __tar(self):
            pass

    s = Sample()

    s.do_something_important()
    s.__foo()               # error!
    s._Sample__foo()        # geçerli, ama kötü teknik

Nesne Özniteliklerinde İki Alt Tire
===================================

Nesnenin özniteliğini iki alt tire ile başlatarak isimlendirirsek yine bu özniteliklere dışarıdan erişemeyiz. Bunlara
dışarıdan erişim yine ``_sınıfismi__`` önekiyle yapılır. Örneğin:

.. code-block:: python

    import math

    class Circle:
        def __init__(self, radius):
            self.radius = radius
            self.__area = math.pi * radius * radius

        def disp(self):
            print(self.radius, self.__area)
        #...

    c = Circle(1)

    print(c._Circle__area)      # geçerli
    print(c.__area)             # error!

Başka bir deyişle biz sınıf içerisinde bir özniteliği ya da bir metodu iki alt tire ile isimlendirirsek aslında
yorumlayıcı bu özniteliği ya da metodu ``_sınıfismi__`` öneki ile isimlendirmektedir. Biz sınıf içerisinde iki alt
tireli isimlere iki alt tire ile erişebiliriz. Ancak dışarıdan iki alt tire ile erişemeyiz. Dışarıdan ancak
``_sınıfismi__`` öneki ile erişebiliriz.

İki alt tireli bir nesne özniteliği sınıfın içerisinde değil de dışarıda oluşturulmuşsa bu durumda erişim iki alt tireli
isimle yapılabilmektedir. Örneğin:

.. code-block:: python

    class Sample:
        def __init__(self):
            self.__a = 10

    s = Sample()
    s.__b = 20
    print(s.__b)        # dışarıdan erişilebilir
    print(s.__a)        # dışarıdan erişilemez!

İsimlerin önüne tek alt tire getirilmesine *Python Language Reference* dokümanında bir atıfta bulunulmamıştır. Ancak
isimlerin başına iki alt tire getirilmesi konusu yukarıda açıklandığı gibi *Python Language Reference* dokümanında
(6.2.1) belirtilmektedir.

Sınıfların ``__xxx__`` biçiminde isimlendirilmiş elemanlarına dunder elemanlar dendiğini belirtmiştik. Bu dunder
elemanlar semantik olarak başı iki alt tire ile başlayan isimler gibi değerlendirilmemektedir. Yani iki alt tire ile
başlayan isimlerin sonunda da iki alt tire varsa bu isimlere dışarıdan aynı biçimde erişilebilmektedir.

Tek Alt Tire mi, İki Alt Tire mi?
=================================

Peki biz dışarıdan kullanılmasını istemediğimiz isimlerin başına tek alt tire mi yoksa iki alt tire mi getirmeliyiz? Bu
durum tamamen bizim isteğimize bağlıdır. Eğer biz *dışarıdan erişmeme* tavsiyesini vurgulamak istiyorsak iki alt tire
kullanabiliriz. Ancak programcıların çoğu tek alt tireyi tercih etmektedir.

Nesne Yönelimli Olmanın Koşulları
=================================

Pek çok teorisyene göre bir dilin *nesne yönelimli* olması için dilin şu üç özelliği destekliyor olması gerekmektedir:

- Sınıf kavramı
- Türetme kavramı
- Çokbiçimlilik (polymorphism)

Eğer bir dilde sınıflar olduğu halde çokbiçimlilik yoksa böyle dillere *nesne tabanlı (object based)* diller
denilmektedir. Başka bir deyişle dilin nesne yönelimli olabilmesi için *çokbiçimli mekanizmaya* sahip olması gerekir.
Örneğin C++, Java, C#, Python gibi dillerde çokbiçimli mekanizma bulunmaktadır. Dolayısıyla bu diller *nesne yönelimli*
dillerdir.

Biyolojide Çokbiçimlilik
========================

NYPT'de çokbiçimlilik (polymorphism) biyolojiden aktarılmış bir terimdir. Biyolojide çokbiçimlilik *canlıların çeşitli
doku ve organlarının temel işlevleri aynı kalmak üzere türlere göre farklılıklar göstermesi* anlamına gelmektedir. Yani
örneğin kulak pek çok canlıda vardır. Temel işlevi duymaktır. Ancak her canlı kendine göre bir kulak yapısına sahiptir.
Yani kendine göre duymaktadır. Örneğin köpekler daha tiz sesleri duyabilirler. Eşeğin kulağı daha büyüktür. Benzer
biçimde göz de pek çok canlıda vardır. Temel işlevi görmektir. Ancak her canlıda göz o canlıya göre değişik bir evrim
geçirerek farklılaşmıştır. Kartal çok keskin görebilmektedir. Bazı hayvanlar dünyayı siyah beyaz görmektedir.

NYPT'de Çokbiçimli Eylemler
===========================

NYPT'de bir eylem temel işlevi aynı olmak üzere sınıflar arasında farklılıklar gösteriyorsa bu eyleme *çokbiçimli* eylem
denilmektedir. Örneğin ``A``, ``B``, ``C``, ``D``, ``E`` sınıflarının ``disp`` isimli metotları olsun. Bu metotlar kendi
sınıflarının birtakım elemanlarını kendilerine özgü biçimde ekrana yazdırıyor olsun. Burada ``disp`` metodu *çokbiçimli*
bir metottur. Çünkü çeşitli sınıflarda bu metot vardır. Temel işlevi sınıf hakkında bilgileri ekrana yazdırmaktır. Ancak
her sınıfın ``disp`` metodu kendine özgüdür ve temel işlevi aynı olmasına karşın birbirlerinden farklıdır. Örneğin bir
personel takip programında iş yerinde çalışan kişilerin görevlerine göre ``Worker``, ``Manager``, ``Executive``,
``SalesPerson`` gibi farklı sınıflarla temsil edildiğini düşünelim. Bu sınıfların hepsinde kişilerin maaşlarını
hesaplayan ``calculate_salary`` isimli bir metot olsun. Buradaki maaş hesaplama eylemi çokbiçimlidir. Bu sınıfların
hepsinde vardır ama her sınıfın maaş hesabı kendine özgü bir biçimde yapılmaktadır. Çokbiçimli metotlar farklı
sınıflarda aynı isimle bulunurlar. Bunların yaptıkları işler ana hatlarıyla aynıdır ancak o sınıfa özgü farklılıklar
içermektedir.

Python'da Çokbiçimlilik
=======================

C++, Java, C# gibi dillerde çokbiçimli mekanizma *türetme yoluyla* sağlanmaktadır. Bu dillerde tipik olarak bir taban
sınıf oluşturulur. O taban sınıftan sınıflar türetilir. Taban sınıftaki bir metot türemiş sınıfta aynı isimle yeniden
yazılır. Buna taban sınıftaki metodun türemiş sınıfta *override* edilmesi denilmektedir. Ancak Python dinamik tür
sistemine sahip olduğu için zaten doğuştan çokbiçimlidir. Python'da isim araması programın çalışma zamanında yapıldığı
için çokbiçimli mekanizma türetmeye bağlı değildir. Bu nedenle Python'da çokbiçimli mekanizmayı oluşturmak için özel bir
sentaks da yoktur. Yani Python'da çokbiçimli mekanizma türetme yapılmadan da kullanılabilmektedir. Ancak çokbiçimli
mekanizmaların türetme yoluyla oluşturulması diğer dillerde de uygulanan bir yöntemdir.

Çokbiçimlilik NYPT'de *türden bağımsız kod parçalarının (fonksiyonların ve metotların)* oluşturulmasına olanak
sağlamaktadır. Çokbiçimlilik sayesinde *birbirine benzeyen ancak farklı olan nesnelere sanki aynı nesneymiş muamalesi*
yapılabilmektedir.

Aşağıdaki örnekte *duy* metodu çokbiçimli bir metottur. Farklı sınıflarda aynı isimle bulunmaktadır. Ancak bu ``duy``
metodunun o sınıflara özgü bir gerçekleştirimi vardır. Örneğimizde ``foo`` fonksiyonu bir canlıyı alır. O canlının hangi
canlı olduğunu bilmeden onun duyma eyleminden hareketle ona özgü eylemleri gerçekleştirmektedir.

.. code-block:: python

    class Kedi:
        def duy(self):
            print('kedi duyuyor')

    class Köpek:
        def duy(self):
            print('köpek duyuyor')

    class At:
        def duy(self):
            print('at duyuyor')

    class Aslan:
        def duy(self):
            print('aslan duyuyor')

    class İnsan:
        def duy(self):
            print('insan duyuyor')

    def foo(canlı):
        print('--------')
        canlı.duy()
        #....
        canlı.duy()
        #...
        canlı.duy()

    kedi = Kedi()
    köpek = Köpek()
    at = At()
    aslan = Aslan()
    insan = İnsan()

    foo(kedi)
    foo(köpek)
    foo(at)
    foo(aslan)
    foo(insan)

Çokbiçimlilik Örneği: Toplar
============================

Top ile oynanan bir oyun yazacak olalım. Oyunda çeşitli toplar bulunuyor olsun. ``NormalTop`` vurulduğunda normal
gitsin. ``PatlakTop`` vurulduğunda sönümlenerek gitsin. ``ZıplayanTop`` vurulduğunda zıplaya zıplaya gitsin. Topların
gitmesinin sınıfların ``git`` isimli metotlarıyla sağlandığını varsayalım. Biz oyunun oynatılmasını sağlayan ``oynat``
isimli fonksiyona bu top nesnesini parametre yoluyla geçirmiş olalım. Örneğin:

.. code-block:: python

    def oynat(top):
        top.git()
        #....
        top.git()
        #....
        top.git()
        #....

Burada ``oynat`` fonksiyonu belli bir topa dayalı olarak değil genel bir top kavramına dayalı olarak yazılmıştır. Biz bu
fonksiyona hangi top nesnesini geçirirsek oyunda o top nesnesi gidecektir. Çünkü topun gitmesi çokbiçimli bir eylemdir.
Yani her top gider ancak kendine göre farklı bir biçimde gider. Örneğin:

.. code-block:: python

    class NormalTop:
        def git(self):
            print('NormalTop gidiyor')

    class PatlakTop:
        def git(self):
            print('PatlakTop gidiyor')

    class ZıplayanTop:
        def git(self):
            print("ZıplayanTop gidiyor")

    def oynat(top):
        top.git()
        # ....
        top.git()
        #...
        top.git()
        #...

    top = NormalTop()
    oynat(top)

    top = PatlakTop()
    oynat(top)

    top = ZıplayanTop()
    oynat(top)

Burada ``oynat`` fonksiyonu belli bir topu kullanacak biçimde değil ``git`` metodu olan bütün top nesnelerini
kullanabilecek biçimde yazılmıştır. Bu örnekte olduğu gibi çokbiçimlilik türden bağımsız kod parçalarını oluşturabilmek
için kullanılmaktadır.

Bu tür çokbiçimli metotlara sahip sınıflarda ortak elemanların bulunma potansiyeli de çok fazla olduğu için genellikle
bu sınıflar ortak bir taban sınıftan türetilirler. Örneğin:

.. code-block:: python

    class Top:
        pass

    class NormalTop(Top):
        def git(self):
            print('NormalTop gidiyor')

    class PatlakTop(Top):
        def git(self):
            print('PatlakTop gidiyor')

    class ZıplayanTop(Top):
        def git(self):
            print("ZıplayanTop gidiyor")

Burada tüm topların ortak özellikleri taban ``Top`` sınıfında tutulabilir. Diğer sınıflar bu sınıftan türetilebilir.

Çokbiçimliliğin Faydası: Türden Bağımsız Kod Parçaları
======================================================

Yukarıda da belirttiğimiz gibi çokbiçimlilikten elde edilecek en önemli fayda *türden bağımsız kod parçalarının*
oluşturulmasıdır. Çokbiçimlilik birbirine benzeyen ancak farklı olan nesnelerin sanki aynı nesneymiş gibi işleme
sokulmasına olanak sağlamaktadır. Bu sayede biz programımıza yeni öğeler eklediğimizde program üzerinde daha az
değişiklik yaparız. İdeal durumda NYPT'de kodda hiç değişiklik yapılmaz. Her zaman *ekleme* yoluyla geliştirme yapılır.

Örneğin bir Tetris oyunu yazacak olalım. Bu oyunda çeşitli şekiller düşmektedir. Bu şekiller duruma göre sola, sağa
hareket ettirilmekte ve döndürülebilmektedir. Şeklin sola, sağa hareket ettirilmesi, düşmesi ve döndürülmesi *çokbiçimli
(polymorphic)* eylemlerdir. Yani bu eylemler bu şekil sınıflarının hepsinde vardır. Ancak her şekil kendine göre bu
eylemleri yerine getirmektedir.

Aşağıdaki örnekte böyle bir Tetris oyunu mantıksal olarak simüle edilmeye çalışılmıştır. Burada biz Windows'a özgü
``msvcrt`` modülünü kullandık. Bu modül standart Python kütüphanesinde olmasına karşın yalnızca Windows sistemlerinde
kullanılabilmektedir. Ayrıca maalesef bu modül Spyder konsolunda çalışmamaktadır. Bu nedenle bu örneği Windows konsoluna
geçerek çalıştırınız. ``msvcrt`` modülündeki ``kbhit`` isimli fonksiyon bekleme yapmaz. O anda klavyeden bir tuşa
basılıp basılmadığına bakar. Eğer klavyeden bir tuşa basılmışsa ``True`` değerini, basılmamışsa ``False`` değerini geri
döndürür. Böylece hiç bekleme yapmadan o anda klavyeden bir tuşa basılıp basılmadığı anlaşılabilmektedir. ``msvcrt``
modülündeki ``getch`` fonksiyonu ise ENTER tuşuna gereksinim duymadan tuşa basılır basılmaz tuşu okur. Bu fonksiyon
basılan tuşa ilişkin bir byte nesnesi vermektedir. O halde hiç bekleme yapmadan tuş okumak için aşağıdaki gibi bir yol
izlenebilir:

.. code-block:: python

    while True:
        ...
        if msvcrt.kbhit():
            ch = msvcrt.getch()
        ...

UNIX/Linux sistemlerinde ENTER tuşuna gereksinim duymadan tuşa basar basmaz klavye okuması yapmak için Python standart
kütüphanesinde basit bir fonksiyon bulunmamaktadır. ``curses`` kütüphanesi bu amaçla kullanılabilir. Ancak kullanımı
biraz daha zordur. Başkaları tarafından yazılmış olan *getch* modülü ``pip`` programıyla indirilip kurulabilir. Örneğin:

.. code-block:: bash

    pip install getch

.. code-block:: python

    import random
    import time
    import msvcrt

    class Shape:
        def __init__(self):
            pass

    class BarShape(Shape):
        def __init__(self):
            super().__init__()

        def move_down(self):
            print('BarShape moves down')

        def move_left(self):
            print('<<BarShape moves left>>')

        def move_right(self):
            print('<<BarShape moves right>>')

        def rotate(self):
            print('<<BarShape rotates>>')

    class SquareShape(Shape):
        def __init__(self):
            super().__init__()

        def move_down(self):
            print('SquareShape moves down')

        def move_left(self):
            print('<<SquareShape moves left>>')

        def move_right(self):
            print('<<SquareShape moves right>>')

        def rotate(self):
            print('<<SquareShape rotates>>')

    class ZShape(Shape):
        def __init__(self):
            super().__init__()

        def move_down(self):
            print('ZShape moves down')

        def move_left(self):
            print('<<ZShape moves left>>')

        def move_right(self):
            print('<<ZShape moves right>>')

        def rotate(self):
            print('<<ZShape rotates>>')

    class LShape(Shape):
        def __init__(self):
            super().__init__()

        def move_down(self):
            print('LShape moves down')

        def move_left(self):
            print('<<LShape moves left>>')

        def move_right(self):
            print('<<LShape moves right>>')

        def rotate(self):
            print('<<LShape rotates>>')

    class TShape(Shape):
        def __init__(self):
            super().__init__()

        def move_down(self):
            print('TShape moves down')

        def move_left(self):
            print('<<TShape moves left>>')

        def move_right(self):
            print('<<TShape moves right>>')

        def rotate(self):
            print('<<TShape rotates>>')

    class Tetris:
        def __init__(self):
            pass

        def get_random_shape(self):
            shapes = [BarShape, TShape, ZShape, LShape, SquareShape]
            shape_type = random.choice(shapes)
            return shape_type()

        def run(self):
            while True:
                shape = self.get_random_shape()
                for _ in range(20):
                    shape.move_down()
                    if msvcrt.kbhit():
                        ch = msvcrt.getch()
                        if ch == b'a':
                            shape.move_left()
                        elif ch == b's':
                            shape.move_right()
                        elif ch == b'd':
                            shape.rotate()
                        elif ch == b'q':
                            return
                    time.sleep(0.5)

    tetris = Tetris()
    tetris.run()

=================================================
Metin Dönüşümü, Çöp Toplama ve Operatör Metotları
=================================================

Nesnenin str Türüne Dönüştürülmesi
==================================

Bir sınıf türünden nesneyi ``str`` türüne dönüştürebiliriz. Böyle bir dönüştürme için ilgili sınıfın ``__str__`` isimli
bir metodunun bulunuyor olması gerekir. ``s`` bir sınıf türünden değişken olmak üzere ``str(s)`` işlemi tamamen
``s.__str__()`` ile aynı anlamdadır. Programcı sınıfın ``__str__`` metodunu bir ``str`` nesnesiyle geri döndürmelidir.
Böylece ``str`` türüne dönüştürmede geri döndürülen bu yazı elde edilecektir.

Aslında ``print`` fonksiyonu yalnızca string'leri bastırmaktadır. Eğer ``print`` fonksiyonuna girdiğimiz argüman string
değilse ``print`` fonksiyonu onu ``str`` türüne dönüştürüp yazıyı ekrana basmaktadır. ``a`` string türünden olmayan bir
türden olsun. Bu durumda:

.. code-block:: python

    print(a)

ile

.. code-block:: python

    print(str(a))

ya da

.. code-block:: python

    print(a.__str__())

tamamen aynı anlamdadır. Örneğin:

.. code-block:: python

    class Point:
        def __init__(self, x, y):
            self.x = x
            self.y = y

        def __str__(self):
            return f'({self.x}, {self.y})'

    pt = Point(3, 2)

    print(pt)
    print(str(pt))
    print(pt.__str__())

Burada biz kendi sınıf nesnemizi ``print`` fonksiyonuyla yazdırmak istediğimizde aslında ``print`` fonksiyonu onu
``str`` türüne dönüştürüp yazdırmaktadır. ``str`` türüne dönüştürme sırasında sınıfımızın ``__str__`` metodu
çağrılmaktadır.

.. code-block:: python

    class Sample:
        def __str__(self):
            return 'this is a test'

    s = Sample()

    print(s)            # this is a test

    k = str(s)          # k = s.__str__()
    print(k)            # this is a test

Sınıflar İçin str Metodunun Yazılması
=====================================

Tipik olarak programcı kendi sınıfı için ``__str__`` metodunu yazarak o nesnenin tuttuğu bilgileri bu metotta bir yazıya
dönüştürüp bu yazıyla geri dönmektedir. Böylece ilgili türden bir sınıf nesnesi ``print`` ile yazdırılmak istendiğinde
ekranda o nesneyi betimleyen bir yazı görünecektir.

.. code-block:: python

    class Date:
        def __init__(self, day, month, year):
            self.day = day
            self.month = month
            self.year = year

        def __str__(self):
            return f'{self.day:02d}/{self.month:02d}/{self.year:04d}'

    d = Date(4, 10, 2022)
    print(d)

    k = Date(11, 10, 2008)
    print(k)

str Metodu Yazılmamışsa Ne Olur?
================================

Peki ya sınıfımız için ``__str__`` metodunu yazmamışsak bu durumda bu sınıf türünden nesneyi ``str`` türüne
dönüştürürken ya da ``print`` ederken nasıl bir yazı görünecektir? İşte eğer biz sınıfımız için ``__str__`` metodunu
yazmamışsak MRO sırasına göre taban sınıflardan birinin ``__str__`` metodu çağrılır. Tüm sınıflar doğrudan ya da dolaylı
olarak ``object`` sınıfından türetildiğine göre en kötü olasılıkla ``object`` sınıfının ``__str__`` metodu
çağrılacaktır. ``object`` sınıfının ``__str__`` metodu da nesnenin türünü ve bellek adresini (``id`` bilgisini) bir yazı
biçiminde vermektedir. Örneğin:

.. code-block:: pycon

    >>> class Sample:
    ...     pass
    ...
    >>> s = Sample()
    >>> s.__str__()
    '<__main__.Sample object at 0x000002C64EF290C0>'
    >>> str(s)
    '<__main__.Sample object at 0x000002C64EF290C0>'
    >>> print(s)
    <__main__.Sample object at 0x000002C64EF290C0>

str Metodunun Geri Döndüreceği Yazı
===================================

Sınıfların ``__str__`` metotlarının nasıl bir yazı geri döndüreceği konusunda bir standart yoktur. Sınıfları yazanlar
nesnenin içerisindeki özniteliklere ilişkin özet bir yazı geri döndürmektedir. Bir nesnenin çok fazla özniteliği
olabilir. Bu özniteliklerin hepsinin ``__str__`` metodunda bir yazı biçiminde geri döndürülmesi uygun olmaz. Genellikle
nesneyi temsil eden en önemli özniteliklerin yazı biçiminde geri verilmesi uygun olur. Örneğin ``Date`` sınıfı ``Date``
nesnesinin tuttuğu gün, ay, yıl değerini, ``Point`` sınıfı nesnenin tuttuğu ``x`` ve ``y`` değerlerini, ``Complex``
sınıfı nesnenin tuttuğu ``real`` ve ``imag`` değerlerini yazı biçiminde geri döndürebilir.

Standart Kütüphanedeki Sınıflarda str Metodu
============================================

Python'un standart kütüphanesindeki sınıflarda genel olarak ``__str__`` metodu zaten yazılmış durumdadır. Böylece biz
standart kütüphanedeki bir sınıf nesnesini ``print`` ile doğrudan yazdırırsak o nesneye ilişkin özet bilgileri
görüntülemiş oluruz. Örneğin:

.. code-block:: python

    import datetime

    d = datetime.date(2024, 1, 4)
    print(d)        # 2024-01-04

Görüldüğü gibi ``date`` sınıfını yazanlar tıpkı bizim yaptığımız gibi ``__str__`` metodunda nesnenin tuttuğu gün, ay,
bilgilerini bir yazı biçiminde geri döndürmüşlerdir.

.. code-block:: python

    import datetime

    d = datetime.date(2024, 1, 4)
    print(d)        # 2024-01-04

list ve dict Nesnelerinin Yazdırılması
======================================

Aslında biz ``list`` gibi, ``tuple`` gibi sınıf nesnelerini ``print`` ile yazdırdığımızda önce o nesneler string türüne
dönüştürülüp elde edilen yazılar yazdırılmaktadır. Tabii bu sınıflarda ``__str__`` metotları bulunmaktadır. Örneğin:

.. code-block:: pycon

    >>> a = [1, 2, 3, 4, 5]
    >>> a.__str__()
    '[1, 2, 3, 4, 5]'
    >>> d = {'ali': 10, 'veli': 20, 'selami': 40}
    >>> d.__str__()
    "{'ali': 10, 'veli': 20, 'selami': 40}"

Bir listenin ``print`` ile nasıl yazdırılabildiği hakkında fikir edinmeniz için aşağıdaki örneği veriyoruz.

.. code-block:: python

    class MyList:
        def __init__(self, *args):
            self.args = args

        def __str__(self):
            s = '['
            for x in self.args:
                if s != '[':
                    s += ', '
                s += str(x)
            s += ']'
            return s

    ml = MyList(1, 2, 3, 4, 5)
    print(ml)

Örneğin bir karmaşık sayıları temsil eden bir sınıfın ``__str__`` metodu nesnenin tuttuğu karmaşık sayıyı yazı olarak
verebilir.

.. code-block:: python

    class Complex:
        def __init__(self, real, imag):
            self.real = real
            self.imag = imag

        def __str__(self):
            return f'{self.real}+{self.imag}i'

    z = Complex(3, 2)
    print(z)            # 3+2i

str Metodunun Önemi ve Çokbiçimliliği
=====================================

Programcı tarafından her yazılan sınıfta bir ``__str__`` metodunun bulundurulması iyi bir tekniktir. Yukarıda da
belirttiğimiz gibi programcı bu metotlarda genel olarak sınıfın örnek özniteliklerini yazısal olarak kendisinin istediği
biçimde verir. Yukarıda da belirttiğimiz gibi Python'un standart kütüphanesindeki sınıflarda da hep bu ``__str__``
metotları yazılmış durumdadır. Örneğin:

.. code-block:: pycon

    >>> import datetime
    >>> d = datetime.date(2023, 10, 17)
    >>> d.__str__()
    '2023-10-17'
    >>> str(d)
    '2023-10-17'
    >>> print(d)
    2023-10-17

.. code-block:: python

    import datetime

    d = datetime.date(2022, 10, 4)
    print(d)        # 2022-10-04

    s = str(d)
    print(s)        # 2022-10-04

``__str__`` metodunun çokbiçimli (polymorphic) bir metot olduğuna dikkat ediniz. Yani her nesnenin bir betimleyici
yazısı vardır. Bu yazı ilgili nesneye göre değişiklik göstermektedir. Bu sayede biz nesnenin türünü bilmesek bile onu
``print`` fonksiyonu ile yazdırabiliriz.

str ve repr Metotları Arasındaki Fark
=====================================

``__str__`` metodunun ``__repr__`` isminde bir benzeri de vardır. ``__repr__`` metodu da tıpkı ``__str__`` metodunda
olduğu gibi bir string ile geri dönmelidir. Peki iki metot arasındaki farklılık nedir? İşte ``__str__`` metodu *daha çok
kullanıcıya yönelik*, ``__repr__`` metodu ise *daha çok programcıya yönelik* bir yazı verme iddiasındadır. Tabii bu iki
metodun verdiği yazılar aynı da olabilir. Örneğin Python'un komut satırında, Spyder'ın komut satırında (IPython) bir
değişkeni yazıp ENTER tuşuna bastığımızda bu komut satırı programları değişken ile ``__repr__`` metodunu çağırıp buradan
elde edilen yazıyı bastırmaktadır. Örneğin:

.. code-block:: pycon

    >>> class Sample:
    ...     def __str__(self):
    ...         return '__str__'
    ...
    ...     def __repr__(self):
    ...         return '__repr__'
    ...
    >>> s = Sample()
    >>> s
    __repr__
    >>> print(s)
    __str__

Özetle:

1) Bir sınıf türünden değişken ``str`` türüne dönüştürüldüğünde (ya da ``print`` fonksiyonu ile yazdırıldığında)
   ``__str__`` metodu çağrılarak onun geri döndürdüğü yazı elde edilmektedir.

2) Bir değişkenin ismi komut satırında yazılıp ENTER tuşuna basıldığında ``__repr__`` metodunun geri döndürdüğü yazı
   görüntülenmektedir.

Aslında programcının bu iki metodu ayrı ayrı yazması da gerekmez. Çünkü:

1) Eğer sınıfın ``__repr__`` metodu varsa fakat ``__str__`` metodu yoksa hem ``str`` türüne dönüştürmede hem de komut
   satırında değişken ismi yazılıp ENTER tuşuna basıldığında bu ``__repr__`` metodunun geri döndürdüğü yazı kullanılır.
   Yani biz sınıf için yalnızca ``__repr__`` metodunu yazarsak hem ``str`` türüne dönüştürmelerde hem de komut satırında
   değişken ismini yazıp ENTER tuşuna basıldığında bu metot çağrılacaktır.

2) Sınıfta hem ``__str__`` hem de ``__repr__`` metodu varsa bu durumda ``str`` türüne dönüştürmede ``__str__`` metodu,
   komut satırında değişken ismi yazılıp ENTER tuşuna basıldığında ise ``__repr__`` metodu çağrılmaktadır.

3) Sınıfta yalnızca ``__str__`` metodu varsa ``str`` türüne dönüştürmede ``__str__`` metodu çağrılır. Komut satırında
   değişken ismi yazılıp ENTER tuşuna basıldığında ``object`` sınıfının ``__repr__`` metodu çağrılır. ``object``
   sınıfının ``__repr__`` metodu da tıpkı ``__str__`` metodu gibi nesnenin türünü ve onun bellek adresini bir yazı
   biçiminde geri döndürmektedir.

.. code-block:: pycon

    >>> class Sample:
    ...     def __str__(self):
    ...         return '__str__'
    ...
    >>> s = Sample()
    >>> print(s)
    __str__
    >>> s
    <__main__.Sample object at 0x0000026954AC5850>

O halde bu metotların yazımı konusunda ne tavsiye edilebilir? Eğer programcı tek bir metot yazacaksa ``__repr__``
metodunu yazması daha uygun olur. Eğer programcı bu iki yazıyı birbirinden ayırmak istiyorsa her iki metodu da
yazmalıdır. Python'un standart kütüphanesindeki sınıflarda genellikle bu metotlar ayrı ayrı yazılmıştır. Örneğin:

.. code-block:: pycon

    >>> import datetime
    >>> d = datetime.date(2022, 10, 4)
    >>> print(d)
    2022-10-04
    >>> d
    datetime.date(2022, 10, 4)

repr Fonksiyonu
===============

Ayrıca standart kütüphanede ``repr`` isimli bir built-in fonksiyon da vardır. Bu fonksiyon aslında parametresiyle aldığı
nesne ile ``__repr__`` metodunu çağırıp onun geri döndürdüğü yazıyla geri dönmektedir. Yani gerçekleştirimi kabaca
şöyledir:

.. code-block:: python

    def repr(o):
        return o.__repr__()

Bazen programcı komut satırında değil de kendi programı içerisinde de ``__str__`` yerine ``__repr__`` metodunu kullanmak
isteyebilir. Örneğin:

.. code-block:: python

    import datetime

    d = datetime.date(2022, 10, 4)
    print(d)
    print(repr(d))      # print(d.__repr__())

Örneğin bazen programcı birtakım yazılardaki özel karakterleri görebilmek için yazıyı ``__repr__`` metodu ile yazdırmak
isteyebilir:

.. code-block:: python

    f = open('test.txt', encoding='utf-8')
    s = f.read()
    print(repr(s))
    f.close()

Biz henüz dosya işlemlerini görmedik. Ancak burada bir dosya açılmış, içerisindeki bilgiler okunup ekrana
yazdırılmıştır. Bu sırada ``str`` sınıfının ``__repr__`` metodundan faydalanılmıştır. ``str`` sınıfının ``__repr__``
metodu yazıyı ters bölü karakterlerini de belirterek yazdırmaktadır. İki metodun geri döndürdüğü yazılar arasındaki
farka dikkat ediniz:

.. code-block:: pycon

    >>> s = 'ali\nveli'
    >>> print(s)
    ali
    veli
    >>> print(repr(s))
    'ali\nveli'

hasattr Fonksiyonu
==================

Bazen bir sınıfın ya da nesnenin bir özniteliğinin (metotların da aslında sınıf öznitelikleri olduğunu anımsayınız) var
olup olmadığını anlamak isteyebiliriz. Örneğin ``Sample`` sınıfının bir ``foo`` metodunun olup olmadığını bilmek
isteyebiliriz. Bunun için standart kütüphanede bulunan ``hasattr`` isimli built-in fonksiyon kullanılmaktadır.
``hasattr`` fonksiyonu iki parametreye sahiptir. Fonksiyonun birinci parametresi ilgili sınıf türünden değişkeni ikinci
parametresi ise söz konusu özniteliğin string biçiminde ismini almaktadır. Fonksiyon ``bool`` bir değere geri döner.
Eğer değişken bir sınıf türündense bu fonksiyon önce o sınıf nesnesinin içerisindeki örnek özniteliklerine bakmakta
sonra o nesnenin ilişkin olduğu sınıf içerisindeki özniteliklere bakmaktadır. Eğer birinci parametre ``type`` türündense
fonksiyon doğrudan ilgili sınıfın özniteliklerine bakar.

Örneğin:

.. code-block:: python

    class Sample:
        def foo(self):
            pass

    s = Sample()
    s.a = 10

    result = hasattr(s, 'foo')
    print(result)                       # True

    result = hasattr(Sample, 'foo')
    print(result)                       # True

    result = hasattr(s, 'a')
    print(result)                       # True

``hasattr`` fonksiyonu sınıfın taban sınıflarına da bakmaktadır. Örneğin:

.. code-block:: python

    class Sample:
        def foo(self):
            pass

    class Mample(Sample):
        pass

    m = Mample()

    result = hasattr(m, 'foo')
    print(result)               # True

    result = hasattr(Mample, 'foo')
    print(result)               # True

Değişken, Nesne ve Çöp Toplama Kavramı
======================================

Anımsanacağı gibi Python'da değişken kavramı ile nesne kavramı farklı anlamlara geliyordu. Python'da değişkenler
nesnelerin adreslerini tutmaktadır. Biz Python'da değişken dediğimizde adres tutan varlıkları, nesne dediğimizde gerçek
bilgileri tutan varlıkları kastetmekteyiz. Örneğin:

.. code-block:: python

    s = 'ankara'

Burada ``s`` bir değişkendir. *ankara* yazısı ``str`` türünden bir nesnede tutulmaktadır. ``s``'nin içerisinde o
nesnenin adresi vardır. Yine anımsanacağı gibi Python'da her türlü atama *adres ataması* anlamına geliyordu. Örneğin:

.. code-block:: python

    s = 'ankara'
    k = s

Burada bir tek nesne vardır. İki değişken aynı nesneyi göstermektedir.

Peki bir değişken bir nesneyi gösterirken başka bir nesneyi göstermeye başladığında ya da ``del`` deyimi ile
silindiğinde onun gösterdiği nesneye ne olacaktır? Örneğin:

.. code-block:: python

    s = 'ankara'
    s = None

Burada ``s`` değişkeni bir ``str`` nesnesini gösterirken daha sonra onu göstermez hale gelmiştir. Peki o nesne ne
olacaktır?

İşte programlama dillerinde *kullanılmayan nesnelerin otomatik biçimde silinmesini sağlayan mekanizmalara* çöp toplama
(garbage collection) mekanizması, bu işlemi yapan alt sistemlere de *çöp toplayıcı (garbage collector)* denilmektedir.
C#, Java, Swift, Kotlin, Python gibi dillerde çöp toplama mekanizması vardır. Ancak C, C++ gibi aşağı seviyeli dillerde
böyle bir mekanizma bulunmamaktadır.

Çöp toplama mekanizması bir nesne artık kimse tarafından kullanılamaz noktaya geldiğinde o nesneyi silen bir
mekanizmadır. Örneğin:

.. code-block:: text

    s = 'ankara'
    s = 100
    ---> Bu noktaya dikkat!

Burada çöp toplama mekanizması, içerisinde *ankara* yazısının bulunduğu ``str`` nesnesini silebilir. Ancak örneğin:

.. code-block:: python

    s = 'ankara'
    k = s
    s = 100

Burada çöp toplama mekanizması, içerisinde *ankara* yazısının bulunduğu ``str`` nesnesini silmemelidir. Çünkü o nesneyi
kullanan başka bir değişken de vardır. Örneğin:

.. code-block:: python

    def foo():
        s = 'ankara'
        print(s)

    foo()

Burada ``foo`` fonksiyonu çağrıldıktan sonra içerisinde *ankara* yazısının bulunduğu nesne silinebilir mi? Yerel
değişkenler fonksiyon ya da metot sonlandığında otomatik yok edilmektedir. Dolayısıyla bu örnekte fonksiyon bittiğinde
söz konusu nesneyi gösteren herhangi bir değişken kalmayacaktır. O halde bu nesne çöp toplayıcı tarafından silinebilir
durumda olacaktır.

Çöp Toplama Yöntemleri
======================

Çöp toplama mekanizmalarının gerçekleştiriminde çeşitli yöntemler kullanılabilmektedir. Python referans kitaplarında çöp
toplama mekanizmasının gerçekleştirimi hakkında bir şey söylenmemiştir. Yani gerçekleştirim yöntemi Python
yorumlayıcısına bağlı olarak değişebilmektedir. Örneğin *Iron Python* .NET ortamı için kod ürettiğinden .NET ortamının
*mark and sweep* denilen çöp toplama yöntemini kullanmaktadır. Halbuki CPython gerçekleştirimi *referans sayacı* tekniği
ile çöp toplaması yapmaktadır. Biz de kursumuzda CPython yorumlayıcısının kullandığı referans sayacı tekniğini
açıklayacağız.

Referans Sayacı
===============

Python'da bir nesne yaratıldığında yorumlayıcı o nesnenin kaç değişken tarafından refere edildiğini (yani
gösterildiğini) nesnenin içerisinde tutmaktadır. Buna nesnenin *referans sayacı (reference counter)* denilmektedir.
Nesnenin referans sayacı programın çalışması sırasında azalıp artabilmektedir. Nesnenin referans sayacı 0 olduğunda
artık o nesneyi hiçbir değişken göstermiyor durumda olur.

Aşağıdaki örnekte ``list`` nesnesinin çeşitli durumlardaki referans sayacının kaç olduğu gösterilmiştir:

.. code-block:: python

    def foo(x):
        # RC: 3
        y = x
        # RC: 4

    a = [100, 200, 300]
    # RC: 1
    b = a
    # RC: 2
    foo(b)
    # RC: 2
    b = None
    # RC: 1
    a = None
    # RC: 0

İşte CPython yorumlayıcısının çöp toplama mekanizmasında bir nesnenin referans sayacı 0'a düştüğünde yorumlayıcı hemen o
nesneyi silmektedir. Çünkü referans sayacı 0'a düşmüş bir nesnenin artık programcı tarafından kullanılma olanağı
kalmamıştır.

getrefcount Fonksiyonu
======================

Bir nesnenin referans sayacı ``sys`` modülündeki ``getrefcount`` isimli fonksiyonla elde edilebilir. Bu fonksiyon
nesnenin referans sayacını daha olması gerekenden daha fazla olarak verebilmektedir. Çünkü bu fonksiyon referans sayacı
bulunacak nesnenin adresini parametre yoluyla aldığı için fonksiyonun içerisinde nesnenin referans sayacı en azından bir
artmış olmaktadır. Ayrıca örneğin bir değişken bir fonksiyona parametre olarak geçirildiğinde Python yorumlayıcısı
fonksiyonun parametre değişkenini de ayrıca bir sözlükte tuttuğu için nesnenin referans sayacı bir değil daha fazla da
artabilmektedir. Tabii burada aslında sayıların pek önemi yoktur. Buradaki en önemli nokta nesnenin referans sayacının
sıfıra düşmesidir.

Python'da aslında ``int``, ``float``, ``str``, ``bool`` gibi temel türler de birer sınıf biçimindedir. Dolayısıyla
örneğin ``int`` bir nesnenin de ``float`` bir nesnenin de referans sayacı vardır.

Aşağıdaki programda bir nesnenin referans sayacı çeşitli aşamalarda yazdırılmıştır.

.. code-block:: python

    import sys

    def foo(x):
        print(sys.getrefcount(x))
        y = x
        print(sys.getrefcount(x))

    a = [100, 200, 300]
    print(sys.getrefcount(a))
    b = a
    print(sys.getrefcount(a))
    foo(b)
    print(sys.getrefcount(a))
    b = None
    print(sys.getrefcount(a))
    a = None

``getrefcount`` fonksiyonu ile nesnelerin referans sayaçlarını elde ettiğinizde bu sayılar umduğunuz gibi çıkmayabilir.
Çünkü Python yorumlayıcıları kendi içlerinde çeşitli nedenlerden dolayı nesnenin başka değişkenler tarafından da
gösterilmesini sağlayabilmektedir. Ayrıca CPython gibi yorumlayıcılar belli sabitleri işin başında bir kez yaratıp o
sabitler kullanıldığında zaten yaratılmış olan nesnelerin adreslerini kullanabilmektedir. Bu nedenle pek çok sabitin
yüksek bir referans sayacı olabilmektedir. Örneğin:

.. code-block:: pycon

    >>> a = 0
    >>> sys.getrefcount(a)
    313

Buradaki yüksek değer kişiler tarafından şüpheyle karşılanabilmektedir. Ancak yukarıda da belirttiğimiz gibi CPython
yorumlayıcısı belli sabitleri işin başında yaratıp o sabitler bir değişkene atandığında zaten yaratılmış olan nesnenin
adresini o değişkene atamaktadır. Böylece çok kullanılan sabitler için her defasında ayrı ayrı nesneler yaratılmamış
olmaktadır.

CPython'da Çöp Toplayıcı
========================

Yukarıda da belirttiğimiz gibi CPython'da bir nesne yaratıldıktan sonra o nesnenin referans sayacı sıfıra düştüğünde
nesne artık çöp duruma gelmektedir ve *çöp toplayıcı (garbage collector)* mekanizma sayesinde nesne bellekten yok
edilmektedir. Yani Python'da programcı nesneleri yaratır ancak onların yok edilmesiyle uğraşmaz. Onların yok edilmesi
yorumlayıcı sistem tarafından otomatik yapılmaktadır.

Yukarıda da belirttiğimiz gibi çöp toplama mekanizması Python'a özgü değildir. Java, C# gibi dillerde ve onların
kullanıldığı ortamlarda da çöp toplama mekanizması bulunmaktadır. Yine yukarıda belirttiğimiz gibi çöp toplama
mekanizması için değişik yöntemler kullanılmaktadır. Çöp toplama sisteminin gerçekleştiriminde kullanılan bu yöntemlerin
birbirlerine göre avantajları ve dezavantajları vardır. Örneğin CPython yorumlayıcısı *referans sayacı yoluyla çöp
toplama yöntemini* kullanır. Bu yöntemde bir nesnenin referans sayacı sıfıra düşer düşmez çöp toplayıcı onu hemen
silmektedir. Ancak örneğin .NET ve Java ortamlarında *mark and sweep* yöntemi tercih edilmektedir. O ortamlarda nesnenin
silinmesi hemen değil belli bir zaman sonra sistem durdurularak yapılmaktadır. Örneğin Iron Python ve Jython
yorumlayıcıları bu ortamlarda çalıştığı için bu ortamların çöp toplama mekanizmasını kullanmaktadır. Yukarıda da
belirttiğimiz gibi Python referans kitaplarında çöp toplama yöntemi hakkında ayrıntılar verilmemiş dolayısıyla bu konu
yorumlayıcıları yazanların isteğine bırakılmıştır.

del Metodu
==========

Bazen (seyrek olarak) bir sınıfı yazan programcı sınıfın ``__init__`` metodu içerisinde Python dünyasının dışındaki
(örneğin işletim sistemi düzeyindeki) bir kaynağı tahsis edebilir. Bu kaynak bir bellek alanı olabileceği gibi, işletim
sisteminin kontrol ettiği çeşitli nesneler de olabilmektedir. Bazen nesne yaratılırken bir dosya yaratılır, nesne bu
dosyayı kullanır. İşte bu tür durumlarda nesnenin yaratımı sırasında ``__init__`` metodunda yapılan tahsisatların nesne
yok edilmeden önce otomatik olarak serbest bırakılması gerekmektedir. Örneğin:

.. code-block:: python

    s = Sample()
    s.foo()
    s.bar()

Burada konu kolay anlaşılsın diye ``Sample`` sınıfının ``__init__`` metodunun bir dosya yaratıp sınıfın metotlarının o
dosyayı kullandığını varsayalım. Bu nesnenin kullanımı bittiğinde bu dosyayı da silmek isteriz. Örneğin:

.. code-block:: python

    s = None

Burada çöp toplayıcı nesneyi yok edecektir. Fakat tabii yaratılmış olan bu dosyayı silmeyecektir. İşte bu tür geri alma
işlemlerinin otomatize edilmesi için ``__del__`` isimli bir metottan faydalanılmaktadır.

Python'un çöp toplayıcı mekanizması nesneyi yok etmeden hemen önce o nesne için *eğer varsa* ilgili sınıfın ``__del__``
isimli metodunu çağırmaktadır. Böylece programcı nesne yok edilmeden önce nesne ile ilgili birtakım son işlemleri
yapabilir. ``__del__`` metodu çağrılırken çöp toplayıcı mekanizma yok edilecek olan nesnenin adresini metodun ``self``
parametresine geçirmektedir. Tabii programcılar genel olarak Python dünyasının içerisinde kaldıklarından dolayı bu
metodu yazmaya pek gereksinim duymazlar. Ancak yukarıda da belirttiğimiz gibi eğer programcı Python dünyasının dışında
birtakım tahsisatları sınıfın ``__init__`` metodunda yapmışsa bu tahsisatların otomatik geri bırakılmasını ``__del__``
metodunda sağlayabilir. İşletim sistemi düzeyinde tahsis edilen kaynaklara .NET ve Java dünyasında *unmanaged* kaynaklar
denilmektedir. Aslında Python'un standart kütüphanesi zaten bu tür *unmanaged kaynakları* kullanmaktadır ve onların
boşaltımını ilgili sınıfların ``__del__`` metotlarında zaten yapmaktadır. Yukarıda da belirttiğimiz gibi programcılar
genel olarak bu ``__del__`` metotlarını yazmayı gerektirecek uygulamalar içerisinde seyrek olarak bulunurlar.

Python'da program bittiğinde hala birtakım nesnelerin referans sayaçları 0'dan büyükse onlar için ``__del__`` metodunun
çağrılıp çağrılmayacağı konusunda bir belirlemede bulunulmamıştır. Ancak CPython yorumlayıcısı program bittiğinde hala
birtakım nesnelerin referans sayaçları 0'dan büyükse onlar için de son kez ``__del__`` metotları çağrılmaktadır. Ancak
programınızı Spyder'dan çalıştırıyorsanız Spyder programları IPython içerisinde çalıştırdığı için programın çalışması
bitse bile nesne IPython tarafından tutulduğu için nesne için ``__del__`` metodu çağrılmayabilir. Bu tür testleri
Spyder'dan yapmayınız. Eğer Spyder'dan yapacaksanız IPython konsolundan aşağıdaki gibi çalıştırmayı deneyebilirsiniz:

.. code-block:: text

    !python sample.py

IPython konsolunda *!* karakteri komutun kabuk üzerinden çalıştırılacağı anlamına gelmektedir.

Aşağıdaki programı çalıştırarak çıktısını dikkatle inceleyiniz. CPython yorumlayıcısının tam olarak nesneyi nerede yok
ettiğini tespit etmeye çalışınız. Program çalıştırıldığında şöyle bir çıktı elde edilecektir:

.. code-block:: text

    bir
    işletim sistemi düzeyinde bir kaynak tahsis ediliyor
    iki
    tahsis edilen kaynak boşaltılıyor
    üç

.. code-block:: python

    class Sample:
        def __init__(self):
            print('işletim sistemi düzeyinde bir kaynak tahsis ediliyor')

        def __del__(self):
            print('tahsis edilen kaynak boşaltılıyor')

    print('bir')
    s = Sample()
    print('iki')
    s = 10
    print('üç')

Aşağıdaki örnekte ``File`` isimli sınıfın ``__init__`` metodunda içi boş bir dosya yaratılmıştır. Sınıfın ``write``
metodu bu dosyaya bir şeyler yazmaktadır. ``disp`` metodu ise dosyanın içerisindekileri ekrana yazdırmaktadır. Burada
istenilen şey bu yaratılan dosyanın nesnenin kullanımı bittiğinde otomatik yok edilmesidir. İşte örneğimizde sınıfın
``__del__`` metodunda bu işlem otomatize edilmiştir.

.. code-block:: python

    import os

    class File:
        def __init__(self, path):
            self.path = path
            self.f = open(path, 'w+')

        def write(self, text):
            self.f.seek(0, 0)
            self.f.write(text)

        def disp(self):
            self.f.seek(0, 0)
            text = self.f.read()
            print(text)

        def __del__(self):
            self.f.close()
            os.remove(self.path)

    file1 = File('test.txt')
    file1.write('This is a test')
    file1.disp()

    file2 = File("mest.txt")
    file2.write('Another example')
    file2.disp()

del Metodu Hakkında Sorular ve Yanıtlar
=======================================

Sınıfın ``__del__`` metodu ile ilgili soru ve yanıtlar şunlar olabilir:

**SORU:** ``__del__`` metodu ne zaman çağrılmaktadır?

**YANIT:** ``__del__`` metodu nesnenin referans sayacı 0'a düşer düşmez nesne yorumlayıcının çöp toplayıcı alt sistemi
tarafından yok edilmeden az önce çağrılmaktadır.

**SORU:** ``__del__`` metodunu kim çağırmaktadır?

**YANIT:** Bu metodu yorumlayıcı (yani çöp toplayıcı) çağırmaktadır.

**SORU:** Ben sınıfım için ``__del__`` metodu yazmalı mıyım?

**YANIT:** Sınıfınız için ``__del__`` metodunu yazmanız için bir gerekçenizin olması gerekir. Aslında ``__del__``
metodunun yazılması gerektiği durumlarla seyrek karşılaşılmaktadır. Bu metot özellikle sınıfın ``__init__`` metodunda
Python dünyasının dışında yapılan birtakım kaynak tahsisatlarının otomatik geri bırakılması için kullanılmaktadır.

**SORU:** ``__del__`` metodu yazılmamışsa yorumlayıcı ne yapar?

**YANIT:** ``__del__`` metodu yorumlayıcı tarafından *eğer varsa* çağrılmaktadır. Siz sınıfınız için bu metodu
yazmadıysanız yorumlayıcı (çöp toplayıcı) bunu çağırmaya çalışmayacaktır. ``object`` sınıfının ``__del__`` isminde bir
metodu yoktur.

del Metodunun Çağrılması Deterministik mi?
==========================================

Peki CPython'daki ``__del__`` metodunun çağrılması tamamen deterministik midir? Aslında büyük ölçüde CPython'da bu
``__del__`` metodunun çağrılması deterministik gibi gözükmektedir. Ancak yine de tam olarak böyle bir durum söz konusu
değildir. Örneğin:

.. code-block:: python

    def foo():
        print('foo begins')
        s = Sample()
        print('foo ends')

Burada ``s`` ne zaman hayatını kaybetmektedir? CPython yorumlayıcısı ``s``'in bir daha kullanılmadığını fark edip hemen
son ``print``'ten önce nesneyi silebilmektedir. Halbuki örneğin C++'ta kesinlikle bu durumda *destructor* fonksiyonunun
nerede çağrılacağı tam olarak bellidir. Ayrıca bazı durumlarda nesne referanslarının gizlice başka collection nesnelerde
tutulduğu durumlarda nesnenin tam olarak ne zaman silineceği yine kestirilememektedir. Program bittiğinde referans
sayacı 0'a düşmemiş olan nesneler için de ``__del__`` metodunun çağrılıp çağrılmayacağı da aslında Python'da standart
bir biçimde belirlenmemiştir. Ancak CPython yorumlayıcısı program bitmeden önce yok edilmemiş nesneler için ``__del__``
metodunu çağırmaktadır. Örneğin:

.. code-block:: python

    class Sample:
        def __del__(self):
            print('Sample.__del__')

        def foo(self):
            print('foo')

    s = Sample()
    s.foo()

Burada ``s`` nesnesinin referans sayacı program bittiğinde henüz 0'a düşmemiştir. Peki program bitmeden önce ``__del__``
metodu yine de çağrılacak mıdır? İşte bu durum Python yorumlayıcıları arasında farklılıklar oluşturabilmektedir.

del Metodu Kullanılırken Dikkat Edilecek Noktalar
=================================================

``__del__`` metodu kullanılırken dikkat edilmelidir. Çünkü bu metodun kullanımında yukarıda belirttiğimiz bazı özel
durumlar programların umulduğu gibi çalışmamasına yol açabilmektedir. Bunları bir kez daha özetlemek istiyoruz:

- ``__del__`` metodunun hangi noktada çağrılacağı konusunda bazen belirsizlikler olabilmektedir. Dolayısıyla Python'da
  ve özel olarak CPython gerçekleştiriminde çöp toplama mekanizması tamamen deterministik değildir.

- Bir nesnenin başka bir nesneyi göstermesi, onun da onu göstermesi durumunda (döngüsel durum) çöp toplayıcının
  çalışması programcının umduğu gibi olmayabilir.

- Program bittiğinde referans sayacı 0'a düşmemiş olan nesneler için ``__del__`` metodunun çağrılması ile ilgili kesin
  bir belirleme yoktur.

Türetme ve del Metodu
=====================

Biz bir sınıftan türetme yapıyorsak ve sınıfımız için ``__del__`` metodunu yazmışsak bu durumda türemiş sınıf türünden
nesnemiz çöp toplayıcı tarafından yok edilirken bizim türemiş sınıfımızın ``__del__`` metodu çağrılacaktır. Ancak eğer
taban sınıfın da ``__del__`` metodu varsa bizim türemiş sınıfın ``__del__`` metodu içerisinde taban sınıfın ``__del__``
metodunu çağırmamız gerekir. Bu çağırma işlemi tipik olarak türemiş sınıfın ``__del__`` metodunun sonunda yapılmalıdır.
Örneğin:

.. code-block:: python

    class A:
        def __init__(self):
            print('A.__init__')

        def __del__(self):
            print('A.__del__')

    class B(A):
        def __init__(self):
            super().__init__()
            print('B.__init__')

        def __del__(self):
            print('B.__del__')
            super().__del__()

    b = B()
    b = None

Burada yaratılan ``B`` nesnesinin referans sayacı 0'a düştüğünde ``B`` sınıfının ``__del__`` metodu çağrılacaktır. Bu
metot da taban sınıfın ``__del__`` metodunu çağırmaktadır.

.. code-block:: python

    class A:
        def __init__(self):
            print('A.__init__')

        def __del__(self):
            print('A.__del__')

    class B(A):
        def __init__(self):
            super().__init__()
            print('B.__init__')

        def __del__(self):
            print('B.__del__')
            super().__del__()

    b = B()
    b = None

Taban Sınıfta del Metodunun Olup Olmadığının Denetlenmesi
=========================================================

Tabii eğer taban sınıfın bir ``__del__`` metodu yoksa biz türemiş sınıfın ``__del__`` metodu içerisinde taban sınıfın
``__del__`` metodunu çağırmamalıyız. Çünkü Python'da ``object`` sınıfının bir ``__del__`` metodu yoktur. O halde biz
türemiş sınıf için ``__del__`` metodunu yazarken eğer taban sınıfta ``__del__`` metodu varsa onu çağırmaya çalışmalıyız.
Peki biz taban sınıfın ``__del__`` metodunun olup olmadığını nasıl anlayabiliriz? Aslında en sağlam yol dokümantasyona
bakmak olabilir. Ya da biz manuel olarak ``dir`` gibi bir fonksiyonla taban sınıfın ``__del__`` metodunun olup
olmadığını anlayabiliriz. Eğer elimizde taban sınıfa ilişkin bir dokümantasyon yoksa biz de taban sınıfın ``__del__``
metoduna sahip olup olmadığını bilemeyecek durumdaysak o zaman ``hasattr`` fonksiyonuyla bu kontrolü yapabiliriz.
Örneğin:

.. code-block:: python

    class B(A):
        def __del__(self):
            ...
            base = super()
            if hasattr(base, '__del__'):
                base.__del__()

Aşağıdaki örnekte türemiş sınıfın ``__del__`` metodu önce ``hasattr`` fonksiyonu ile taban sınıfın ``__del__`` metodu
var mı diye bakmıştır. Sonra eğer varsa taban sınıfın ``__del__`` metodunu çağırmıştır.

.. code-block:: python

    class A:
        def __init__(self):
            print('A.__init__')

        def __del__(self):
            print('A.__del__')

    class B(A):
        def __init__(self):
            super().__init__()
            print('B.__init__')

        def __del__(self):
            print('B.__del__')
            base = super()
            if hasattr(base, '__del__'):
                base.__del__()

    b = B()
    del b

Operatör Metotları
==================

*Operatör metotları* konusu nesne yönelimli dillerin çoğunda bulunmaktadır. Örneğin bu özellik C++'ta, C#'ta, Swift'te
vardır. Fakat örneğin Java'da bulunmamaktadır. Python da operatör metotlarını desteklemektedir. Operatör metotları
aslında dile ekstra bir özellik katmamaktadır. Yalnızca okunabilirlik bakımından bir avantaj sağlamaktadır. Yani başka
bir deyişle nesne yönelimli bir dilde operatör metotları olmasa da (örneğin Java'da yok) bu işlemler normal metotlarla
sağlanabilir. Ancak operatör metotları güzel bir görünüm sunmakta ve kodun daha anlaşılabilir olmasını sağlamaktadır.

Aşağıdaki örnekte bir ``Complex`` sayı sınıfı oluşturulmuştur. Bu sınıfa iki ``Complex`` sayıyı toplayabilen ve bir
``Complex`` sayıdan başka bir ``Complex`` sayıyı çıkartabilen ``add`` ve ``sub`` metotları eklenmiştir.

.. code-block:: python

    class Complex:
        def __init__(self, real = 0, imag = 0):
            self.real = real
            self.imag = imag

        def add(self, z):
            real = self.real + z.real
            imag = self.imag + z.imag
            return Complex(real, imag)

        def sub(self, z):
            real = self.real - z.real
            imag = self.imag - z.imag
            return Complex(real, imag)
        def __repr__(self):
            return f'{self.real}+{self.imag}i'

    x = Complex(7, 4)
    y = Complex(5, 2)

    result = x.add(y)
    print(result)

    result = x.sub(y)
    print(result)

Operatör Metotlarının İsimleri ve Çağrılması
============================================

Operatör metotları özel dunder isimli metotlardır. Yani operatör metotlarının isimleri dilin kuralları içerisinde
önceden belirlenmiştir. Örneğin toplama işlemini yapan operatör metodu ``__add__``, çıkartma işlemini yapan operatör
metodu ``__sub__``, çarpma işlemini yapan operatör metodu ``__mul__`` ismindedir. Programcı bu metotları yazarak ilgili
operatörler kullanıldığında kendi metotlarının çağrılmasını sağlayabilir. Örneğin ``Sample`` sınıfının ``__add__``
isimli metodu bulunuyor olsun:

.. code-block:: python

    a = Sample()
    b = Sample()

Biz burada ``a + b`` gibi bir işlem yaptığımızda aslında yorumlayıcı ``Sample`` sınıfının ``__add__`` metodunu
çağırmaktadır. Daha açık bir deyişle:

.. code-block:: python

    result = a + b

işleminin eşdeğeri şöyledir:

.. code-block:: python

    result = a.__add__(b)

Python yorumlayıcısı sınıf türünden bir değişkenin bir operatör ile kullanıldığını gördüğünde bu ifadeyi eşdeğer metot
çağrısına dönüştürmektedir. Örneğin ``a`` bir sınıf türünden olmak üzere ``a + b`` ifadesi yukarıda da belirttiğimiz
gibi tamamen ``a.__add__(b)`` ile eşdeğerdir. Ya da örneğin ``a > b`` ifadesi de ``a.__gt__(b)`` ile eşdeğerdir. Böylece
aslında biz bir sınıf türünden değişkenleri operatörlerle işleme soktuğumuzda arka planda sınıfın dunder'lı operatör
metotları çağrılmaktadır. Tabii biz de ``a + b`` yerine aslında ``a.__add__(b)`` yazabilirdik. İki ifade arasında bir
farklılık yoktur.

Peki örneğin ``__add__`` metodunun parametrik yapısı nasıl olmalıdır? Mademki ``a + b`` işleminin eşdeğeri
``a.__add__(b)`` biçimindedir. O halde ``__add__`` metodunun iki parametresi olmalıdır. İlk parametre zorunlu ``self``
parametresidir. ``a + b`` ifadesindeki ``a`` değeri bu ``self`` parametresine aktarılacaktır. İkinci parametre buradaki
``b`` değerini alan parametredir. Örneğin:

.. code-block:: python

    def __add__(self, x):
        pass

Burada ``a + b`` işleminde ``a`` değeri ``self`` parametresine ``b`` değeri ise ``x`` parametresine atanacaktır. Tabii
bizim de mantıksal olarak iki değeri toplayıp bunun sonucuyla geri dönmemiz gerekir.

Python yorumlayıcısı operatör metotlarında o operatöre uygun bir işlem yapılıp yapılmadığını denetleyememektedir.
Dolayısıyla bu konuda sorumluluk tamamen programcıya aittir. (Yani biz örneğin ``__add__`` metodu içerisinde çıkartma
işlemi de yapabiliriz. Bu konuda bir denetim uygulanmamaktadır. Tabii operatör metodunda operatöre uygun olmayan bir
işlem yapmak kötü bir tekniktir.)

Operatör Metotlarının Kombine Edilmesi
======================================

Operatör metotları kombine edilebilmektedir. Örneğin ``a``, ``b`` ve ``c`` bir sınıf türünden değişkenler olsun. ``a + b
+ c`` işleminin eşdeğeri ``a.__add__(b).__add__(c)`` biçimindedir. Yani burada ilgili sınıfın ``__add__`` metodu iki
kere çağrılacaktır. Önce ``a + b`` işlemi yapılacak buradan bir sınıf nesnesi elde edilecek o nesne bu kez ``c`` ile
toplanacaktır.

.. code-block:: python

    class Complex:
        def __init__(self, real = 0, imag = 0):
            self.real = real
            self.imag = imag

        def __add__(self, z):
            real = self.real + z.real
            imag = self.imag + z.imag
            return Complex(real, imag)

        def __sub__(self, z):
            real = self.real - z.real
            imag = self.imag - z.imag
            return Complex(real, imag)

        def __repr__(self):
            return f'{self.real}+{self.imag}i'

    x = Complex(7, 4)
    y = Complex(5, 2)
    z = Complex(1, 2)

    result = x + y + z
    print(result)

    result = x.__add__(y).__add__(z)
    print(result)

Operatör Metotları ve Operatör Öncelikleri
==========================================

Operatör metotları operatör önceliklerini değiştirmez. Örneğin ``a``, ``b`` ve ``c`` birer sınıf türünden olmak üzere
``a + b * c`` işleminde yine önce ``b * c`` yapılıp bunun sonucu ``a`` ile toplanacaktır. Dolayısıyla bu işlemin çağrı
karşılığı şöyledir:

.. code-block:: python

    a.__add__(b.__mul__(c))

Görüldüğü gibi önce ``__mul__`` metodu çağrılacak buradan elde edilen değer ``__add__`` metoduna argüman olarak
verilecektir.

.. code-block:: python

    class Complex:
        def __init__(self, real = 0, imag = 0):
            self.real = real
            self.imag = imag

        def __add__(self, z):
            real = self.real + z.real
            imag = self.imag + z.imag
            return Complex(real, imag)

        def __sub__(self, z):
            real = self.real - z.real
            imag = self.imag - z.imag
            return Complex(real, imag)

        def __mul__(self, z):
            real = self.real * z.real - self.imag * z.imag
            imag = self.real * z.imag + self.imag * z.real
            return Complex(real, imag)

        def __repr__(self):
            return f'{self.real}+{self.imag}i'

    x = Complex(7, 4)
    y = Complex(5, 2)
    z = Complex(1, 2)

    result = x + y * z      # x.__add__(y.__mul__(z))
    print(result)

    result = x.__add__(y.__mul__(z))
    print(result)

Operatör Metotlarında Farklı Türlerin Kullanılması
==================================================

Peki ``a + b`` gibi bir işlemde ``b``'nin ``a`` ile aynı sınıf türünden olma zorunluluğu var mıdır? Hayır yoktur. Bu
durumda farklı ``b`` türleri için farklı işlemler yapılabilir. C++, C# gibi dillerde *function/method overloading*
özelliği olduğundan her farklı tür için farklı bir operatör fonksiyonu/metodu yazılabilmektedir. Python'da bir sınıf
için aynı isimli tek bir operatör metodu bulunabileceğinden dolayı bu işlem tür kontrolleriyle gerçekleştirilir. Örneğin
biz bir ``Complex`` sayının hem bir ``Complex`` sayı ile hem de ``int`` ya da ``float`` türden bir sayı ile
toplanabilmesini şöyle sağlayabiliriz:

.. code-block:: python

    class Complex:
        def __init__(self, real, imag):
            self.real = real
            self.imag = imag

        def __add__(self, z):
            if isinstance(z, int|float):
                real = self.real + z
                imag = self.imag
            else:
                real = self.real + z.real
                imag = self.imag + z.imag
            return Complex(real, imag)

        def __str__(self):
            return f'{self.real}+{self.imag}i'

Burada ``__add__`` metodunda önce sağ taraftaki operand'ın türüne bakılmış ona uygun bir işlem yapılmıştır.
