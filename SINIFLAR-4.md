	5. Move Ctor ve Move Assigment 
Öyle durumlar var ki aslında biz bir sınıf nesnesinin hayatının biteceğini ve hiç bir kodun sınıf nesnesini kullanma ihtimalinin olmadığını biliyoruz. 
-> A x = hayatı birazdan bitecek nesne. 
x = hayatı birazdan bitecek olan nesne. 
Yukarıdaki durumda nesnenin hayatını biteceğini bilmemize rağmen onu kopyalarız ve destructor ile geri veririz.Peki burada nasıl bir kod çalışırsa daha verimli olmuş olur ? 
Gereksiz kopyalamayı engellersek. Bu da;
	Bu kaynağı iade etmek yerine bu kaynağı başka nesneye vermek ile olur. Bu da verimi çok arttırır Modern C++ ile gelen özellik.

A x = expr; Bu ifade lvalue yada rvalue expression olabilir. Lvalue ise bu sınıf nesnesi hala kullanılabilir demektir. Rvalue expression ise bu nesnenin kaynağını çalabiliriz demektir. Buna taşıma semantiği denir. 

Peki sağ taraf refansıyla nasıl bir ilgisi var ? 
-> void func(const Myclass& r);  // const sol taraf referansı
->void func(Myclass&& r); //sağ taraf referansı 
Bu fonksiyonu ;
 func(L val); ile çağrırsam üstteki çağrılır. 
func(R val); ile çağrırsam her ikiside çağrılabilir olacaktır. Üstünlük sağ taraf referans parametreliye gider.  
Aynı mantık aşağıdaki görüldüğü gibi sınıf constructor tanımlamada da geçerlidir. 


Move ctor yazılmasının nedeni gereksiz kopyalamalardan da kaçınmaktır. 
A x = expr; //l value ise copy ama r value ise move yoksa copy ctor ç

Sınıfın move ctor nasıl yazılır? 
  

Yukarıdaki gibi yazılır. Fakat burada önemli olan destructorda eğer nesne çalınmadıysa adresini free etmektir. 
Aksi halde yapılan işlemlerin anlamı olmaz ve o da şu şekilde yazılmalıdır. 









Move assigment nasıl yazılır? 

Not:


Soru:

Burada func(ax) bildirildiğinde hangi fonksiyon çağrılır? 
2.fonksiyon çağrılır. Ama şöyle yaparsak yani rvalue expr. olmasını sağlarsak yukarıdaki fonksiyon çağrılır;



Bu şekilde yapabiliriz ama 
	a) yazım kolaylığı sağlasın diye,
	b) Jenerik programlama da sorun olmasın diye bu dönüşümü yapan bir fonksiyon çağrılır. Bu fonksiyonun adı
move(). Yani move tür dönüştürme fonksiyonudur taşıma ile alakası yoktur. L value'yu R value ya dönüştürür. Yani copy stor yerine move ctor çağırmak istersek bu move fonksiyonunu kullanmamız gerekir. 


Aşağıdaki kod bloğunda eğer x nesnesinin kaynağını çalmak istersek ne yapmamız gerektiği gösterilmiştir. 


Bir fonksiyonun parametresi neden R value referans olur? Çok önemli bir soru mülakatlarda çıkar. 
Taşımak için yani verim için. 


Yani taşıma işlemi fonksiyon çağrısıyla değil fonksiyonun içinde oluşturulan kod ile yapılır. Aşağıdaki 2 farklı kod bloğunda gösterilmiştir. Taşıma 2 şekilde olabilir.



Bir fonksiyon bir L value referans ile çağrılırsa nesnenin kaynağını kopyalayacak ama R value ile yapılırsa kaynağını çalacak bu nasıl olur? 



