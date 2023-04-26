Special memberların devamı…
	3. Copy Constructor
Örneğin aşağıdaki kodda constructor 1 kere çağrılırken, destructor 2 defa çağrılır. 
class Nec{
public: 
	Nec()
	{
		std::cout<<"const";
	}
	~Nec()
	{
		std::cout<<"dest";
	}
 };

int main()
{
     Nec x;
     Nec y = x; 
}

Aşağıdaki bir kod örneğinde const -> func çağrıldı->func sona erdi-> destructor şeklinde çağrım yapılır. 
class Nec{
public: 
	Nec()
	{
		std::cout<<"const";
	}
	~Nec()
	{
		std::cout<<"dest";
	}
 };
void func(Nec a)
{
	cout<<"func çağrıldı";
	cout<<"func sona erdi";
}

int main()
{
	Nec x;
	func(x); 
	getchar();
}

C++ dilinde eğer bir sınıf nesnesi değerini kopyalama yoluyla aynı türden başka sınıf nesnesinden alarak hayata gelecekse sınıfın "copy constructor" denilen özel bir kurucu çağrılır. 

Hangi durumlarda copy ctor çağrırız? 
Aşağıdaki örneklerde bir nesne hayata değerini aynı türden nesneden alarak gelir. 
T x;
T y = x;  //T bir sınıf
T y(x);
T y{x};

auto y = z;
auto y(z);
auto y{z};

void func(T x);
T y;
func(y);

T foo()
{
  return g;
}
 
Bir sınıfın copy ctor her zaman vardır. Yazmasak bile derleyici tarafından yazılır. 
Derleyicinin yazdığı copy ctor (cc);
	a) sınıfın public
	b) sınıfın non-static
	c) inline fonksiyonudur.

class Myclass{
public: 
	Myclass(const Myclass &other): ax(other.ax) :  bx(other.bx): cx(other.cx) //default cc
private:
	A ax;
	B bx;
	C cx;
	//…
};

My class x = y; olduğunda *this x nesnesi olacak ve other referans y olacak. 

Bir örnek;
class Myclass{
public: 
	Myclass(int val = 0): mx(val) // default ctor default argüman alabilir.
	{
		cout<<"Myclass default ctor:"<< this;
	}
	Myclass(const Myclass &other): mx(other.mx)
	{
		cout<<"myclass default copy cc"<<this<<&other;
	}
	~Myclass()
	{
		cout<<"myclass destructor this = "<<this;
	}
private:
	int mx;
};

int main()
{
	Myclass a(10);
	Myclass b= a;
	
	cout<<"anın adresi: "<<&a;
	cout<<"bnin adresi: "<<&b;
}

Çıktı:
Myclass default ctor:005FF728
myclass default copy cc 005FF71C &other 005FF728
anın adresi:005FF728
bnin adresi:005FF71C
myclass destructor this = 005FF71C
myclass destructor this = 005FF728

Her zaman ilk tercih özel üye fonksiyonlarının derleyici tarafından yazılmasıdır. Buna rule of zero denir. Anlamı special memberlara dokunma onları derleyici halletsin demektir. 

Ama bazı durumlarda copy constructorı bizim yazmamız gerekebilir. Çok istisna durumlar. 
Hangi durumlarda? 

C++ da belirli türlere value type denir. Value type, nesnelerin doğal türleridir. Her nesnenin değeri kendine demektir. x = y; yaptığımızda x ynin değerini alır ama x değişince y değişmez.

Shallow Copy (bitwise copy)
Deep Copy(memberwise copy)

		
 

 Her sınıf nesnesinin kendine ait olması için kendimiz copy ctor yazmamız lazım. Örnek;

class Sentence
{
   public:
	Sentence(const char* p):mlen{strlen (p)}
	{
		mp = static_cast<char*>(malloc(mlen + 1)); // +1 çünkü NULL karakter olsun diye çöp olmasın diye. Tabi bu c dilinde.
		if(!mp)
		{         
			cout<<"bellek yetersiz";
			exit(EXIT_FAILURE);
		}
		cout<<"edinilen bellek bloğunun adresi: " << static_cast<void*>(mp);
		strcpy(mp, p);
	}
	~Sentence()
	{
		cout<<static_cast<void*>(mp)<<"adresindeki blok free ediliyor.";
		free(mp);
	}
	void print()const;
	{
		cout<<mp;
	}
	int length()const
	{
		return mlen;
	}
   public:
	char* mp;
	size_t mlen;
};
int main()
{
	Sentence  sx{"sabah video izledim."};
	sx.print();
	auto len = sx.length();
}
Çıktı:
edinilen bellek bloğunun adresi: 01394B58
sabah video izledim.
01394B58 adresindeki blok free ediliyor.

Koda foo fonksiyonunu ekleyelim; 
class Sentence
{
   public:
	Sentence(const char* p):mlen{strlen (p)}
	{
		mp = static_cast<char*>(malloc(mlen + 1)); // +1 çünkü NULL karakter için.
		if(!mp)
		{         
			cout<<"bellek yetersiz";
			exit(EXIT_FAILURE);
		}
		cout<<"edinilen bellek bloğunun adresi: " << static_cast<void*>(mp);
		strcpy(mp, p);
	}
	~Sentence()
	{
		cout<<static_cast<void*>(mp)<<"adresindeki blok free ediliyor.";
		free(mp);
	}
	void print()const;
	{
		cout<<mp;
	}
	int length()const
	{
		return mlen;
	}
   public:
	char* mp;
	size_t mlen;
};
void foo(Sentence s)
{
	cout<<"foo işlevi çağrıldı";
	s.print();
	cout<<"foo işlevi sona erdi";
	
}
int main()
{
	Sentence  sx{"sabah video izledim."};
	sx.print();
	auto len = sx.length();
	foo(sx);
	getchar();
}
Çıktı:
edinilen bellek bloğunun adresi: 01394B58
sabah video izledim.
foo işlevi çağrıldı.
sabah video izledim.
foo işlevi sona erdi.
01394B58 adresindeki blok free ediliyor. // işte burada aslında s nesnesi bittiği için bunu çağırdı. Ben en son sx.print(); çağrırısam dambling pointer kullanılmış olur buda istenmez. Aslında 2 nesnenin bağımsız olması gerekirken copy ctoru da derleyici yazdığı için bir runtime hata olur. Zaten free edilmiş bellek tekrar free edilmeye çalışır. Bu tür kopyalamaya shallow copy denir bunun önüne geçmek için deep copy yapmak gerekir.
Derleyici burada runtime hatasına neden olmasaydı bile value semantik ortadan kalkacağı için yine tanımsız davranış olmuş olur. 
Peki run time hatası olmaması için copy ctor yazalım;

Sentence(const Sentence& other):mlen(other.mlen)
{
	mp = static_cast<char*>(malloc(mlen + 1));
	if(!mp)
	{         
		cout<<"bellek yetersiz";
		exit(EXIT_FAILURE);
	}
	cout<<"edinilen bellek bloğunun adresi: " << static_cast<void*>(mp);
	strcpy(mp, other.mp);
	Yukarıda yeni bir beelk bloğu ayırdık. Sonra yeni bellek bloğunun değerini otherın mp sine kopyaladık.  Yani Deep Copy yapmış olduk.
}

Bir başka örnek; bazı sınıflar özellikle kopyalamaya karşı kapatılabilir. 
int main()
{
	ostream mycout(cout); // örneğin bu sınıf kopyalamaya karşı (delete edilmiş),kapatılmış.O nedenle syntax hatası olur. 
}

	4. Copy Assigment Function

Myclass a,b;
a = b; //copy assigment fonksiyonu çağrılır. 
Bu da her sınıfta olmalı ya derleyici yazar, yada biz yazarız. 

Derleyicinin default ettiği copy assigment function;
	a) sınıfın public
	b) non-static
	c) inline

class Myclass
{
	public:
    Myclass(const Myclass& other): ax(other.ax),bx(other.bx),cx(other.cx){ }

Myclass& operator = (const Myclass& other)
{
	ax = other.ax;
	bx= other.bx;
	cx = other.cx;
	return *this;
}
};
a = b demek aslında >>>> a.operator = (b);demek oluyor.


Burada atama istediğimiz gibiyse derleyici yazmalı ama eğer copy ctor yazdığımız durumlar varsa copy assigment da yazmamız gerekir. Çünkü pointerları birbirine atama söz konusu. Problem çıkar.
Bir sınıfta eğer destructor yazıyorsak, destructor için bir neden var kaynak verilecek demekki bu nedenle copy ctor da yamamız gerekiyor ve cc yazıyorsak memory leek önlemek için copy assigmentta yazmamız gerekiyor. 
Modern C++ 'dan önce Big 3 diye bir kavram vardı. Yani bu destructor ,cc ve copy assigment ifadelerinin birbirine bağlı olduğunu gösterirdi. Modern C++ da bunun adı big 5 veya rule of 5 oldu. Çünkü move ctor ve move asiigment da kullanılması gerekiyor. 

Bir atama operatörü fonksiyonu tipik olarak;
	a) Kaynağı geri verecek destructor gibi.
	b) kaynak için yeni bir bellek alanı ayıracak.

Atama operator fonksiyonun yazımında sık kullanılan bir idiyom copy swap idiyomu.

Bir atama operatörü fonksiyonu örneği;
Sentence& Sentence::operator=(const Sentence& other)
{
	free(mp); //a
	if(!mp)
	{         
		cout<<"bellek yetersiz";
		exit(EXIT_FAILURE);
	}
	cout<<"edinilen bellek bloğunun adresi: " << static_cast<void*>(mp);
	strcpy(mp, other.mp); //b
	return *this;
}

Bir nesnenin kendine atanmasına self assigment deniliyor. 
int x;
x =x; şeklinde. Bunun yapılması normal değildir. Ama copy assigmentta diyelim ki self assigment kullandık o zaman ne olur? 

Tanımsız davranış olur. Çünkü other da a *this de a olur. Biz nesnenin değeri değişmemesi gerekirsen nesnenin kaynağını free ettiğimiz için sorun oluşur. Yeni bir bellek oluşur ve dambling pointer olmuş olur.

Birbirine atamamız gerekirse nesnelerin yanı olup olmadığını kontrol etmemiz gerekir. Şöyle;
if(this == &other) //self assigment var demek burada return yapmalıyız. 

Not: 
int x = 10;
int a,b,c;
a=b=c=x; //sağdan sola öncelik artar. Bu semantik yapının korunması için burada çağrılan fonksiyonun değerinin sınıf türünden olması gerekiyor. 
C++ da atama operatörü ile oluşturulan ifade lvalue expressiondur. 
(a = x) = 20; 


