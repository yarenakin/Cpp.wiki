Const üye işlevler içinde sınıfın non-static veri elemanlarını değiştiremeyiz. 
Void Nec::func()
{
 mx=20;
}

Mx = 302 = 302 hata.(çünkü mx türü aslında const p*)

Const p* dan p* türüne otomatik dönüşüm yoktur. 

Const üye işlevler i,çinde sınıfın non-const very elemanlarını çağıramayız. 
Yani aslında sınıfın üye fonksyionlarının önünde pointer vardır. Ve biz const tanımlı bir fonk içinde başka bir fonk çağırırsak hatalı olur.

Void foo() const;
Void func();

Void Nec::foo()const
{
	Func(); hatalıdır. Ve olmamalıdır değiştirmeyeceğiz diyoruz const diyoruz ve non-cınst fonk çağırıyoruz.
}

Ama p* dan const p* a dönüşüm vardır. Yani Non-const üye fonk. Const üye fonk çağırabilir. 
Const sınıf nesneleri için sınıfın non-const üye fonksiyonlarını çağıramayız. 

Const üye fonksiyon ne demek? 
-> Sınıfın veri elemanlarını değiştirmeme garantisi veren fonksiyondur demek yanlış bir tanımdır. Doğrusu bu fonksiyon nesneyi değiştirmeyecek demektir. Örnek;
Class Fighter
{
	Public: 
		Void shoot();
}

İnt main()
{
	Fighter myfighter; 
	myfighter.shoot();  // bu fonksiyon const olmamalı çünkü bu işlemden sonra myfighter nesnesi durumsal bir değişikliğe uğrayacak. (ateş etme fonk. )  Veri elemanları falan önemli değil. Problem domainindeki anlamı önemlidir. 
}

Örneğin const bir fonk içinde int bir değişkeni arttırmak semantik açıdan doğrudur yani normal bir değişkeni arttırmak fonk. durumunu değiştirmez. Ama syntax hatasıdır.  Ama mutable int tanımlarsak çağırabiliriz ve arttırabiliriz.  Geçerli olur. 

THİS POİNTER
This bir anahtar sözcüktür. This anahtar sözcüğü yalnızca sınıfın non-static member functionlarında kullanılır. 
Yani this demek üye fonksiyon hangi nesne için çağrıldıysa o nesnenin adresi demektir. 

class myclass{
private:
    int mx;
public:
    void  func(int);
};
void myclass::func(int x){
    //Bu fonksiyon hangi nesne için çağrılmışsa onun adresidir.
    this
    //Bu fonksiyon hangi nesne için çağrılmışsa o nesnedir.
    *this
yani:
    mx = x;
    this->mx = x;
    (*this).mx = x;
    myclass::mx = x; //hepsi aynı anlama gelir. 
}
Sınıfın veri elemanı olduğunu belirtmek istersek this anahtar sözcüğü yerine x_ veya m_x şeklinde tanımlama yapabiliriz.

This pointerı neden kullanılır? 
Bunun için özel bazı senaryolar vardır.
Örneğin;
class myclass{
private:
    int mx;
public:
    void  func(int);
};
void f(myclass*);
void myclass::func(int x)
{
    f(this); // bir global fonsiyona üye fonk hangi nesne için çağrıldıysa onun adresini göndermem gerekirse mecbur this ile göndermek zorundayız.
}
int main()
{
    myclass m;
    m.func(12);
}

Örneğin sık kullanıldığı bir senaryo;

class Myclass{
private:
public:
    Myclass& foo();
    Myclass& func();
};
Myclass& Myclass::foo()
{   
    //code
    return *this;
}
int main()
{
    Myclass m;
    m.foo().foo();
    m.foo().func();
    m.func().foo(); şeklinde fonksiyonları çağırabiliriz.Ve bu tür bir çağırmaya (çeyning gibi bir şey anlamadım) denilir. 
}

Aslında cout.operator<<(x).operator(dval);  demek  cout<<x<<dval; demektir. 

Function overloading = func() ve func()const;  Burada fonk const bir nesne için çağrılırsa const olanı const olmayan nesne için çağrılırsa const olmayan func çağrılacak. (Çok sık kullanılır).

SINIFLARIN CONSTRUCTORLARI VE DESTRUCTORLARI 

Derleyici belirli koşullar sağlandığında bu fonksiyonları bizim yerimize tanımlıyor. 
Sınıf nesnelerinin;
	a) Hayata getirilmesi 
	b) Hayatının bitmesi 
	c) Kopyalanması
	ç) Taşınması  
	d) Birbirine atanması işlemlerini gerçekleştiren fonksiyonlardır. 

Sınıfların Özel Üye Fonksiyonları(Special member functions):
Default Constructor,
Destructor,
Copy Constructor,
Move Constructor, 
Copy Assigment,
Move Assigment.

	1. Constructor Ne demek?
Bir sınıf nesnesini hayata getiren sınıfın üye fonksiyonlarına sınıfın constructorları denir.
	a) Bir sınıfın constructorı sınıfla aynı isimle olmak zorundadır. 
	b) Global fonksiyon olamaz.
	c) Sınıfın statik üye fonksiyonu olamaz.(non-static)
	ç) Geri dönüş değeri kavramı yoktur. Yani void de değildir. --> MyClass();
	d) Const olamaz.
	e) Sınıfın public, private yada protected üye fonksiyonu olabilir. 
	f) Overload edilebilir. Yani birden fazla constructor olabilir.
	g) Nokta operatörü veya ok operatörü ile çağrılamaz. 
	
Bir sınıfın;
	a) Parametre değişkeni olmayan
	b) Tüm parametreleri varsayılan argüman alan 
Constructorlarına default constructor denir. 
Myclass mx;     //default init.
Myclass my{};  //value init. İkisindede default const. Çağrılır. 
Örneğin; Myclass a[10]; olursa dizinin her elemanı için const. Ve dest. Çağrılır.  

Sınıf nesnesini kullanılabilir hale getirir yaptığı iş budur. 
1.1. Constructor Initializer List (Member Initializer List-MIL)
Class Myclass()
{
Public:
	Myclass();
Private:
	İnt m_a,m_b;
};
Myclass::Myclass():m_a(0),m_b(10){ // bu şekilde nesneleri hayata 0 ve 10 değeriyle hayata getiriyoruz. 
}
Myclass::Myclass():m_a{0},m_b{10}{ // bu şekilde nesneleri hayata 0 ve 10 değeriyle hayata getiriyoruz.  C++11 le bu şekilde de hayata getirilebiliyor küme parantezi ile. 
}
Ama küme parantezi ile ilk değer verilmesi durumunda (uniform-initializer) (brace init).
Narrowing conversetion sorunu olur. Yani double tanımlarken parantez içinde syntax hatası olmaz. Ama küme parantezi içinde tanımlarken eğer bir veri kaybına yönelik dönüşüm söz konusu ise syntax hatası olur. 
Tercihin uniform-initializer olması daha iyidir. 
Myclass::Myclass()
{
	m_a = 10;
	m_b = 20;
	Bu şekilde tanımlama yapmak initializer değildir. Burada önce nesne hayata gelir ve değerini değiştirirsin ama initializer ederken nesneyi o değerle hayata getirirsin.
}
Bazı varlıkların initialize edilmesi zorunludur. Eğer initialize edilmesi aritmetik türden elemanlar çöp değer ile hayata başlar. 
Örnek olarak sınıfın veri elemanı eğer referans ise default initialize edilemez ve syntax hatasıdır. 
Örnek olarak sınıfın veri elemanı eğer const ise default initialize edilemez ve syntax hatasıdır. 

Soru:
Aşağıdaki kod bloğunda syntax hatası olur mu ? İsim arama ile ilgili bir problem olur mu? 
Class Nec{
Nec(int,int,int);
	Private:
	İnt x,y,z; 
}
Nec::Nec(int x,int y,int z): x{x},y{y},z{z}
{
}
İnt main()
{
	Nec mynec(1,3,7);
}
Burada syntax açısından bir problem olmaz. Küme parantezi içindeki isimler class scopeda aranmaz isim arama da sorun olmaz. 
Soru:
Aşağıdaki kod bloğunda syntax hatası varmıdır ve hayata gelme sırası bildirimdeki sıramı yoksa const. İnitializer listteki sıramıdır? 

Class Nec{
Nec(int,int);
	Private:
	İnt mx,my; //burada önce mx sonra my bildirilmiş.
}
Nec::Nec(int a,int b,): my{a},mx{b} //burada önce my sonra mx initialize edilmiş.
{
}
Syntax hatası değildir. Ve bildirimdeki sıra geçerli olur. Yani önce mx sonra my hayata gelir. Bu sorunun amacı örneğin; 
Nec::Nec(int a): my{a},mx{my / 5} 
{
}
Olduğunda mx hayata gelirken my çöp değerdedir ve undefined behaviour olur.(Çöp değer kullanma sorunu)
Bu nedenlerden dolayı initialize ederken sırayı değiştirmek doğru değildir. Bildirim sırası ile aynı olması daha doğrudur ve temizdir.

M.I.L veri elemanlarına ilk değer vermek için her zaman ilk tercihimiz olmalı. Bazı durumlarda ciddi veri kaybına

Örneğin;
Class Nec{
Public: 
	Nec(const char *p);
Private:
	Std::string m_str;
	};
Nec::Nec(const char *p) : m_str{p} {
}
Ve 
Nec::Nec(const char *p) {
	m_str = p;
}
Bu iki kod bloğu arasında ciddi bir veri farkı vardır. Olması gereken baştaki gibidir. 

Bir parametreli const. Olması durumunda bu const. Nesneyi hayata getirmek için neler yapabiliriz? 
	1) Direct initialization: Yani myclass m(10); şeklinde nesneyi çağırdığım yerde direk değerini argüman olarak gönderme.
	2) Direct list initialization (c++11): Yani myclass m{10}; şeklinde nesneyi çağırdığım yerde direk değerini argüman olarak gönderme.
	3) Copy İnitialization: myclass m = 10; şeklinde initializate etme. 

Bir sınıfın default constructorı olmayabilir. Ama çok doğal bir durum değildir. Genellikle vardır. O sınıfın belirli bağlamlarda kullanılmasını engellemek demektir.
 
Derleyici tarafından default edilen default const.:
	a) Sınıfın non-static
	b) İnline
	c) Public üye fonksiyonudur. 
 Derleyicinin yazdığı default const. Sınıfın tüm veri elemanlarını default initialize eder. 

1.2. Default Member Initializer
Class myclass:
Private:
	İnt m{10};
	İnt my = 20;
	İnt mz(30); //geçersiz çünkü default init. Değil biz derleyiciye bizim verdiğimiz şekilde initialize edeceksin diyoruz. Kendimiz const. Yazıp memberlerı bu şekilde class içinde initialize edebiliriz veya derleyici yapabilir.
Birden fazla const. Olması durumda kullanılır.

NOT;
vector<int> a(10);
Vector<int> b{10};   yazdığımızda main içinde. A nın size ı 10 olarak b nin size ı ise 1 olarak hayata başlar. Yani bu iki parantezde bazı özel durumlardan farklar vardır.  Bunun nedeni  sınıflarının const nın parametresinin initializer_list sınıf türünden olmasında geçerlidir. 

Bir Akronim: ODR(one definition rule) tanımlama tek olmalı.  İhlal edilmemeli. Aynı kaynak dosyada ihlal edilirse derleyici syntax hatası verir. Yani bir sınıf, bir fonk. Tanımlaması tek olmalı.  
Projede birden fazla header veya cpp dosyasında da asla aynı isimle fonksiyonlar veya global değişkenler olmamalı tanımsız davranış olur. 
Bazı istisnaları vardır. Aşağıdakilerin tanımı birden fazla kaynak dosyada token by token aynıysa ODR ihlal edilmez. Token by token, tamamen aynı olması demektir. 
	a) Class definition,
	b) İnline functions,
	c) İnline variables(c++17).

Not:
Compiler optimization nedir? 
-> C ve c++ dillerinin diğer dillerin çoğuna göre verimli olmasının arkasında yatan en önemli nedenlerinden biri compiler optimization olmasıdır. Derleyici sizin yazdığınız kodun semantik karşılığını değiştirmeden belirli koşullara uyarak yeniden düzenleme hakkına sahiptir. 
Yani derleyici kodu birebir çevirmez. Derleyici çok sayıda teknik kullanarak kodu yeniden düzenleyerek çevirir. Derleyici kodu çevirir hızlandırır, bellek alanını düzenler ama kodda tanımsız davranış olmaması durumunda.  
Örneğin, en fazla zaman kaybeden yerler döngülerdir. Döngüler derleyici optimizasyon tekniklerinde en çok analiz edilenlerdir. 
Örneğin;
	A = (x*5) +y;
	B = (x*5)+z;
	C = (x*5)-t; Derleyici bu kod bloğunu gördüğünde derki neden 3 kere aynı işlemi yapayım (x*5) onun yerine hesaplayıp bunu bir bellek alanında tutarım. 
Örneğin;
	Döngü(){
		X = 10; // derleyici bunu sadece bir kere çalıştırır.  10 kere x'i 10 a eşitlemez. 
	}
İnline expantion Optimization ? 
Bir fonk. Çağrısı yapıldığında derleyici normalde çağrı karşılığında fonk. Giriş kodlarını üretir ve çıkış kodlarını üretir ve araya linker için referans İsim yazar (external referance).  Bunun belirli bir maliyeti vardır. Ama öyle durumlar var ki derleyici çağrının yapıldığı noktada fonksiyonun tanımını da görüyor. Ve yaptığı analiz sonucu bu işler yerine bu fonksiyonun derlenmiş kodunu çağrının yapıldığı yere gömüyor. Bu özellikle kodu küçük ve sık çağrılan fonksiyonlarda işe yarar. Ve daha verimli sonuç oluşur. 
			A = func();
Yalnız derleyici inline expantion yapabilmek için;
	a)  fonksiyonun tanımını görmek zorunda. 
	b) Yaptığı analizde bir avantaj elde edilebileceği sonucunu çıkaracak.
	c) Teknik olarak bunu yapabiliyor olacak. 
	ç) Ve derleyicinin switchleriyle de ilgili.  Yani istersek bu özelliği derleyici switchlerini düzenleyerek kapatabiliriz. 
		
1.3. İnline Functions 
İnline anahtar sözcüğü ile tanımlanan fonksiyonlardır. Tanımda veya bildirimde bir tane olması veya her ikisindede olması sorun teşkil etmez. İnline int func(int x);
İnline fonksiyonlara yapılan çağrılarda linkera havale etmek yerine fonksiyon çağrısının yapıldığı yere direk derlenmiş fonksiyonu yerleştirmektir.  Derleyici bunu uygun görürse yapar. 
Amaç derleyicinin tanımı bilmesini sağlamaktır. Hangi kaynak dosyadan çağrılırsa çağrılsın fonksiyon tanımını göstermek için biz inline anahtar sözcüğüyle başlık dosyalarında bu fonksiyonları tanımlarız. Ve bu sayede;
	a) Tanımsız davranışı engelleriz. 
	b) Derleyiciye seçenek sunuyoruz. 
Bu fonksiyonlar başlık dosyasında olduğundan kod içeriği ifşa edilmiş olur. 
Eğer inline fonksiyonda parametre türü veya yerel değişken türü veya geri dönüş değeri türü olarak bir user defined tür kullanıyorsak fonk. Tanımını başlık doyasına konulduğunda  derleyici user defined türlere ilişkin bildirimleri de görmek zorunda.
Yani başlık dosyası kullandığımız değişkenlerin türlerinin bulunduğu başlık dosyalarını inculude etmek zorunda. Dezavantajı budur.
Derleyicinin bu optimizasyonu yapıp yapmadığını assembly koduna bakarak anlayabiliriz. Veya modern derleyicilerde bunun uyarısı verilebiliyor. 

Yani fonksiyonu inline yapmak inline olacak demek değildir yapmamak da inline olmayacak demek değildir derleyiciye bağlıdır. İnline fonksiyon yapmak;
	a) Tanımını başlık dosyasına koyma hakkı verir. 
	b) Derleyiciye optimazyon seçeneği sunmamızı sağlar. 

Fonksiyonun tanımını doğrudan sınıf içinde yapmak da inline fonksiyon yazmak demektir. Aşağıdaki gibi. Bu durumda inline anahtar sözcüğü kullanılması zorunlu değildir. 
Class Date
{
Public:
	Date();
	Void set(int m)
	{
		//inline olarak tanımlanmış oldu.
	}
};

Not:
Header only library
Sadece text dosyasında kodu yazmak. Ayrı bir cpp dosyasının olmaması demektir. Bunun bazı avantajları vardır. Ve engelleyen senaryolar vardır. 
Ama statik ömürlü global değişkenler dışarıya açmak istendiğinde header only library olmuyordu. Ama c++17 ile global değişkenlerde inline olabiliyor ve header only library kullanılabiliyor. 

Not: Modern C++ 'da Fonksiyonların,
	a) Delete edilmesi
	Bir fonksiyonun delete edilmesi bir fonksiyonun bildirilmesi ama buna yapılan çağrının syntax hatası oluşturması demek. 
	İnt func(int) = delete;
	İnt main()
	{
	     foo(12); //syntax hatası verir.
	}

	Class myclass{
	  public:
		myclass(const myclass&) = delete; //bu fonksiyonlarda delete edilebilir. 
		Void func(int) = delete;  //bu fonksiyonlarda delete edilebilir. 
	}
	
	Soru:
	Void func(int);
	Void func(double) = delete;
	Void func(unsigned);
	Void func(const char*);
	İnt main()
	{
		Func(12); 
	}
	Böyle bir çağrı yapıldığında kaç tane aday fonksiyon vardır ? 4
           Kaç tane vaible fonksiyon vardır? 3
	Function overload resolutiona kaç tane fonksiyon seçilecek?  1
	
	Ama biz func(1.4); şeklinde çağrı yaparsak fonksiyon delete edildiği için syntax hatası oluşacak. 
	
	Diyelimki ben fonksiyonumun tam sayılarda çağrılmasını istemiyorum. Örneğin
	Void func(douuble);
	Void func(int) = delete; yaparız.
	
	Soru:
	Mesela bir fonksiyonun sadece gönderilen argüman int olursa legal olmasını istiyoruz int dışında ne gönderilse gönderilsin illegal olmasını istiyoruz. 
		Void func(int);
		
		Template<typename T>
		Void func(T x) = delete; 
		
		İnt main()
		{
			Func(12); // burada ilk fonksiyon seçilecek. 
			Func(1.5) // bu olduğunda illegal olacak ve syntax hatası verecek. 
		}

	a) Default edilmesi
	Derleyici bu fonksiyonun kodunu benim için yaz demektir.  User-declared bir fonksiyon haline gelir. Myclass() = default;  şeklinde
	
Destructor ? 
Sınıfın hayatını sona erdiren fonksiyondur. ~myClass(); şeklinde tanımlanır. (tilde işareti)
	a) Sınıfla aynı isimle olmak zorundadır.
	b) Global fonksiyon olamaz.
	c) Sınıfın statik üye fonksiyonu olamaz.(non-static)
	ç) Geri dönüş değeri kavramı yoktur. Yani void de değildir. --> MyClass();
	d) Const olamaz.
	e) Sınıfın public, private yada protected üye fonksiyonu olabilir. 
	f) Overload edilemez. Parametre değişkeni olmayan bir fonksiyon olmak zorunda.
	g) İsmiyle çağrılabilir. (Asla ismiyle çağırmayın). Yani m.. ~myClass(); şeklinde çağırma. 

Nesnenin kullandığı kaynakların geri verilmesini sağlar. Bazı sınıf nesneleri işini görmek için kaynaklar kullanılır(resources)
Bunu const. Nesneye bağlar.Nesnenin hayatı bitince dest. kaynakları geri verir.  
RAII idiomu ->> Resources Acquisition is initialization(kaynak edinimi ilk değer verme yoluyla olur). 

Otomatik ömürlü, statik ömürlü ve dinamik ömürlü nesneler vardır. Statik ömürlü nesneler global ve statik yerel değişkenlerdir. 
Önce constructor sonra main sonra destructor çağrılır.  Const. Ve dest. İçinde this pointerı aynı adresi gösterir.
Nesnelerin hayatının bitmesi  hayat gelmeleriyle ters sırada olur. Yani en son çağrılan nesnenin destructorı ilk çağrılır. 

Otomatik ömürlü nesneler bir kodun yürütülmesi süresince hayatta kalan nesneler. Yani func() main içinde çağırınca func başlar ve main bittiğinde hayata son verir. Yani scopelar sonunda biter.

Statik ömürlü nesneler fonk. İlk kez çağrılıdığında hayata gelirler.  2. 3. kez çağrıldıklarında tekrar hayata gelmezler.  Örneğin;
Func();
Func();
Func();
Func(); dediğimizde sadece bir kere const. Ve sonra destructor çağrılır. 

Soru: 
Ekrana döngü kullanmadan 0 dan 100 e kadar sayılar yazdır? 
Constructor içinde statik bir değişkeni arttırırım.  Ve ekrana 100 e kadar sayı yazdırmış olurum. 
Myclass a[100]; çağırırım.
