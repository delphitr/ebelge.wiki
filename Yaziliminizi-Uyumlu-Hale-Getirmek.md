# Firma Yönetimi
İlgili firmanın e-fatura, e-arşiv, e-defter, e-irsaliye, v.b. sistemlerine üye olup olmadığını, üyeyse hangi tarihte başladığını kayıt altına almalısınız. Ek olarak gönderici etiketini saklamalısınız.
# Müşteri Yönetimi
Müşterilerin e-fatura üyesi olup olmadığını takip etmeniz gerekir. Bu amaçla boolean bir alan ekleyebilirsiniz.  
Müşterinin e-faturaya ne zaman üye olduğunu kayıt altına almanız gerekir.  
Özel entegratörden belirli aralıkla müşterilerinizin durumunu kontrol ederek e-fatura üyesi olup olmadığını kontrol ediniz. Kontrolü toplu olarak yapabileceğiniz gibi fatura oluşturma anında da kontrol edebilirsiniz.  
e-fatura yeni üye olan bir müşteriye 7 gün içinde e-fatura kesmeye başlamanız gerekir. Bu nedenle günlük kontrol yapınız. 7 gün boyunca güncelleme yapamadığınız durumda fatura kesmeyi durdurunuz. Yanlış kesilen fatura yok hükmündedir (vergi indirimine konu edilemez).  
Toplu güncelleme yapıyorsanız son güncelle tarihinizi bir tabloya yazabilirsiniz. Müşterileri tek tek güncelleceksiniz yine müşteri kartına son kontrol tarihini kaydedebilirsiniz.  
Opsiyonel olarak müşterinin varsayılan alıcı etiketini müşteri kartına kaydedebilirsiniz. Güncellme sırasında etiketin geçerliliğini kontrol ediniz. Etiketler değiştirilebilmektedir.    
Yeni müşteri yaratıldığında ya da vergi numarası değiştirildiğinde e-fatura üyeliğini kontrol etmelisiniz.
# Fatura Numarası Yönetimi
e-fatura, e-arşiv ve e-irsaliye için tekil fatura numaralandırma yapmalısınız. Fatura numarası 16 karakterdir. İlk üç karakter ön ek (harf veya rakam), 4 karakter yıl bilgisi ve onu izleyen 9 karakter ardışık numaradan oluşur.  
Numaralama her yıl 1'den başlar.  
Tarih ile birlikte numara artmalıdır; serinin son kullanıldığı tarihten önceye fatura kesemezsiniz.  
Geçmişe yönelik fatura kesmeniz gerekirse birden fazla seri kullanabilirsiniz. Çoklu seri kullanımı bazı durumlarda yasaldır:
* Şube
* Farklı fiziki lokasyon
* (Bir kaç tane daha vardı)   

Aşağıdaki her bir ayrım için farklı seriler kullanmanız gerekir:
* e-fatura
* e-arşiv
* e-arşiv internet 
# Fatura Türleri
Fatura, profil ve tip olmak üzere iki temel özelliğe sahiptir.
## Fatura Profilleri
### Temel Fatura
Kağıt fatura ile benzer yapıda 
### Ticari Fatura
Gönderdiğiniz ya da aldığınız faturaya 8 gün içinde ticari cevap vermelisiniz ya da almalısınız. İlgili süre içinde cevaplanmayan faturalar kabul edilmiş sayılır. Süre faturayı aldığınız tarihde başlar.
## Fatura Tipleri
### Satış
### İade
Fatura profili Temel olmalıdır. İade fatura numarası ilgili yere girilmeli ya da notlara eklenmelidir.
### Tevkifat
Belirli şartlarda vergisi sonradan ya da müşteri tarafından ödenecek fatura türüdür.  
Belirlenmiş tevkifat kodları kullanılmalıdır.
### İstisna
Yasal nedenlerle vergiden muhaf olan durumlar için düzenlenen faturadır.    
Belirlenmiş istisna kodları kullanılmalıdır.
# Fatura Oluşturma
e-fatura üyesi olduğunuzda 7 gün boyunca kağıt fatura kesmeye devam edebilirsiniz. Yine, yeni e-fatura üyesi olan müşterinize 7 gün boyunca kağıt fatura düzenleyebilirsiniz.
Fatura numarasının defter ya da e-defterde mevcut olması gerekir.  
Faturanın göndermi için kullanılan zarf bilgisi: sistem üzerinden gidip/gelen her veri zarf ile gönderilir ve takip edilir. İnceleme ihtiyacı olduğunda ihtiyaç duyulmaktadır.  
Vergileri kodlarıyla birlikte takip etmeniz gerekir. Vergilerin birden çok çeşidi olabilmektedir. Örneğin ÖTV çeşitleri.
Fatura tutarından iskonto yaparsanız, vergisini iskonto edemezsiniz.  
Kalem ya da faturaya vergi eklemek için yayınlanmış olan vergi kodlarını kullanmalısınız.
# Önlemler
Uygulamanızda gelen fatura girişinde fatura düzenleyeni kontrol ederek; eğer e-fatura üyesi ise girilen fatura numarasının 16 karakter olup olmadığını kontrol edin.
7 gün boyunca mükellef listesini güncelleyemezseniz fatura kesmeyi durdurun.