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

