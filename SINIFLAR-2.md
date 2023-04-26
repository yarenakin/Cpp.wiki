	1. C++ Dilinin Tür Dönüştürme Operatörleri (type-cast operators)
	1.1. C Style Cast 
	a) İmplicit Type Conversion(örtülü tür dönüşümü)
	 Yazdığımız kodda açık açık bir tür dönüşümü talep etmememize rağmen derleyici dönüşüm yapar.
	ÖRNEK;
		char c = 10;
		+c; (bu ifadenin türü int'tir dönüşüm olur.)
		 
	b) Explicit Type Conversion
	Dilin bir operatörünün kullanılması ile gerçekleştirilen tür dönüşümleridir. 
	(target type)expr ->>>>> (double)ival; şeklinde. 
	
	Bu tarz dönüşümlere C style cast denilir. Ve modern C++ da kullanılması önerilmez. Kodun kalitesini düşürür. Neden kullanılması önerilmez? 
	a) Her tür dönüşümü farklı amaçlar,niyetler ve riskler için yapılır. 
	İva = dval; şeklinde kod yazmak çok yanlış int değeri double eşitliyoruz ama bunu istiyorsak tür dönüşümü yapabiliriz tabi bazı durumlarda yine tanımsız davranış olabilir. 
	b) Const nesnenin adresinin const olmayan nesne adresine dönüştürülmesi. 
	İki  tür const vardır fiziksel const ve contractual constness. 
	
	void func(const int* ptr)
	{
		const int x = 10; //tanımsız davranış ve fiziksel const.
		
		*ptr 'nin constluğu ise sözleşmeye bağlı consttur.  Ama aynı zamanda koda bağlı olarak fiziksel constta olabilir. Örneğin;
		
		Bu fonksiyona int x = 10; şeklinde bir değişken yollarsak. *ptr fiziksel olarak const olmaz ama sözleşmeye bağlı olarak consttur aslında. Biz const int x = 10; şeklinde bir değişkeni parametre 
		Olarak yollarsak fiziksel olarak da *ptr değişkenimiz const olmuş olur. 
	}
	
	Başka bir örnek;
	İnt *func(const int* ptr)
	{
		return ptr; // const p* dan p* dan dönüşüme zorlarsak c++ hata verir C uyarı verir.  Burda niyetimizi anlatmak için  return(int*)ptr; yapıyoruz ve buna const cast dönüşümü deniliyor. Burada syntax hatasını da önlemiş oluyoruz.
	}
	
	C'de bir const cast örneği, 
	char *Strchr(const char*p,int ch)
	{
		While(*p)
		{
			İf(*p == ch)
			{
				return (char*)p;
			}
			++p;
		}
		İf(ch == '\0')
		{
			return (char*)p;
		}
		return NULL;
	}
	c) Strict Aliasing Rules
	Bir nesnenin adresini sanki o nesne başka bir türdenmiş gibi farklı türden adrese dönüştürme. (İstisnalar dışında tanımsız davranıştır). 
	C standartları derki, her nesneyi char diziymiş gibi kullanabiliriz. 
	Bir istisna;
		int x = 1;
		İf(*(char*)&x)
		{
			//little endian
		}
		else{
			//big endian
		}
	
	
	1.2. Static_cast
	1.3. Const_cast
	1.4.  reinterpret_cast
	1.5. dynamic_cast
	                         
	                                                                                                                  
	
	static_cast<int >(dval); 
	const_cast<int*>(ptr); şeklinde dönüşüm yapılır. 
	
	Reinterpret_cast adresler arasında dönüşüm için kullanılır. Örneğin int * dan double * a dönüşüm gibi. 
	Enum ve aritmetik tğrler arası dönüşümler static_cast ile yapılır. 
	Color mycolor{Red};
	İnt ival = mycolor; 
	
	Mycolor = ival; // bunu yapamayız. Yapmak istersek static_Cast<Color>(ival); kullanırız. 
	Void* dan T* a dönüşüm yapılırken reinter veya static cast kullanabiliriz.
	
Extern "C" Bildirimleri 
C ile derlenmiş kaynak dosyalarını Cpp ile çalıştırmaya çalışırsak linker aşamasında hata verir. (Build). 
C'de function overloading yok ama cpp 'da vardır. C kodundan fonksiyon çağrısı yapıldığında aynı isimde fonksiyon olmadığı için C derleyicisi bu fonksiyon için obje koda bir referans isim yazar. Bu ismi oluştururken linker için bir isim oluşturması gerekiyor. Derleyici bunu yaparken fonksiyon ismine bakmaz ve sadece fonksiyon isimden hareketle bir isim oluşturur. Bu isim oluşturmaya name mangling denir. 
Cpp da ise function overloading olduğu için Cpp derleyicisi sadece fonksiyon ismi değil imzasınıda kullanır. 
Bu nedenle derleyici C fonksiyonu olduğunu bilmediği için link aşamasında uyumsuzluk oluşur. 
Bu nedenle bu fonksiyonun C fonksiyonu olduğunu bildirmeye extern C bildirimi denir. Şöyle kullanılır:
         extern C{} şeklinde blok oluşturunca içinde kalan her fonksiyonu derleyiciye C olduğunu bildiririz(bunu C kaynak dosyasında yapıyoruz). Veya tek bir fonksiyon için ise extern C void func(int);  çağırdığımız yerde şeklinde yapabiliriz.

Başlık dosyasının hem C hem Cpp include edilmesini istersek ne yapabiliriz ?
Bunun bir yolu koşullu derleme kullanmak. Bunun için özel makrolar vardır. __STDC__. Bunun karşılığı Cpp karşılığı __Cpp demektir.
Başka bir yolu c .h dosyasında:
#ifdef __cplusplus
	Extern "C" 
	{
#endif 
	void func();
	void func_2(int);
#ifdef __cplusplus
}
#endif

 Tüm bu dönüşümler C++ da kullanılmalıdır. Yukarıdaki
 dönüşümlerin yerine. Ve tüm bu dönüşümler niyeti açıkça    
 belli eder. Ve birbirleri yerine kullanıldığında hata verecektir. 
 Tür dönüşümleri kodlama hatalarının tipik örneklerinden biridir.
 En yüksek rsikli dönüşüm reinterpret_cast. Örneğin nerde reinterpret_cast 
 yaptığımıza bakmak istersek direk bunu yazıp kodlardan rahatlıkla    okuyabiliriz. 
