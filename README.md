# 📈 FinTech PNL Dashboard & Saha Operasyon Merkezi

Saha operasyonlarını yönetmek ve yatırımları anlık takip etmek için sıfırdan geliştirilmiş kişisel finansal kokpit.

### 🚀 Özellikler
- **Canlı Borsa Entegrasyonu:** Binance API üzerinden aracı olmadan, direkt 7/24 anlık spot altın (PAXG/USDT) ve Dolar/TL kuru çekimi.
- **Dinamik Banka Makas Simülatörü:** Yapı Kredi vb. bankaların mesai içi/dışı alış ve satış spread (makas) oranlarını algoritmik olarak hesaplar. Gerçek bozdurma (Net PNL) değerini simüle eder.
- **Akıllı Takvim & Yevmiye Algoritması:** Cihazın canlı saat ve takvim verisini asenkron olarak okur. Haftanın günlerini analiz ederek hafta içi ve hafta sonu değişen yevmiye tarifelerini, primleri ve bahşişleri otomatik hesaplayarak kasaya yansıtır.
- **Hedef ve Operasyon Takibi:** Günlük saha kazançları ve motor/araba hedeflerine kalan tutarın dinamik ilerleme çubuklarıyla (progress bar) takibi. Geleceğe dönük tahmini teslimat süresi hesaplama.
- **Karanlık Tema Motoru:** Rossoneri, Matrix, Galacticos gibi özel temalar barındıran tam duyarlı (responsive) mobil UI tasarımı.

### 🛠️ Teknolojiler
- HTML5, CSS3, Vanilla JavaScript
- Tailwind CSS 
- Fetch API (Binance Rest API direkt bağlantısı)
- Dinamik Date/Time Objeleri ve Zamanlayıcılar (Timers)
- LocalStorage Data Management
