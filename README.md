<p align="center"><img src="logo.png" alt="OrchestrAI" width="96"></p>

# OrchestrAI

Claude CLI'a sıralı, zamanlı ve paralel görev veren yerel Windows uygulaması. Görevleri arka planda çalıştırır, sonuçları tarayıcıda gösterir.

**[Son sürümü indir](https://github.com/candogg/OrchestrAI/releases/latest)**

## Kurulum

1. Son sürümün zip dosyasını indirip açın.
2. `OrchestrAI.exe` dosyasını çalıştırın. Ayrıca .NET kurmanız gerekmez.

Exe imzalı değildir; Windows ilk açılışta uyarı gösterebilir. Dosyayı sürüm sayfasındaki SHA-256 değeriyle karşılaştırabilirsiniz.

## Gerekenler

- Windows 10 veya 11 (64 bit)
- Kurulu ve oturumu açık Claude CLI
- Paralel ve zamanlanmış görevler için Git 2.40 veya üstü

## Özellikler

**Görevler**
- Claude CLI'a sıralı, zamanlı ve paralel görev verme
- Aynı projede paralel görevleri ayrı git kopyalarında çalıştırıp sonra birleştirme
- Çakışmaları Claude'a çözdürme
- Görev bitince otomatik derleme ve test, hata çıkarsa Claude'a düzelttirme
- Değişiklikleri dosya dosya görme, geri alma ve yeniden uygulama
- Hata veya limit durumunda bitene kadar yeniden deneme
- Uygulama kapanırsa yarım kalan görevlere açılışta devam etme
- Sıradaki görevleri görme, öne alma, hemen başlatma, iptal etme
- Çalışan görevi durdurma, projeyi veya bütün kuyruğu duraklatma
- Görev bazında model seçme ve değiştirme
- Görevleri yeniden adlandırma, kopyalama, baştan çalıştırma

**Takip ve yazışma**
- Canlı konuşma ve konsol ekranı
- Claude'un başlattığı alt ajanları ayrı sekmede izleme
- Görev sonunda rapor
- Aynı konuşmada yeni istekle devam etme
- Görev belirsizse Claude'un başlamadan soru sorması
- Projesiz serbest yazışma, geçmişi saklama ve aynı oturumdan sürdürme

**Zamanlanmış görevler**
- Belirli gün ve saatte tekrarlayan görevler
- Değişiklikleri onaya sunma, onaylanmadan sonrakini başlatmama
- Çalışma geçmişi ve her çalışmada yapılan değişiklikler
- Anahtarları şifreli saklama ve çıktıda gizleme
- Bilgisayarı uykudan uyandırma, görev sürerken uyanık tutma

**Skill, eklenti ve MCP**
- Skill listeleme, yazma, klasörden ekleme, düzenleme, silme
- Eklenti arama, kurma, güncelleme, kapatma, kaldırma
- Yeni eklenti kaynağı ekleme
- MCP sunucusu ekleme, hazır JSON yapıştırma, bağlantıyı deneme

**Model bağlantıları**
- Claude aboneliğiyle çalışma
- OpenAI uyumlu sunucularla çalışma (DeepSeek, Qwen gibi)
- Bağlantıyı ve modelin araç kullanabildiğini deneme

**Uygulama**
- Tek exe, kurulum ve .NET gerektirmez
- Logolu açılış ekranı
- Tray'de arka planda çalışma
- Windows ve tarayıcı bildirimleri
- Tarayıcı küçültülünce görev özetini gösteren mini pencere
- Renk temaları ve kapatılabilir animasyonlar
- İlk açılışta mevcut Claude ayarlarından kurulum önerisi
- Verileri bilgisayarda saklama, arayüze yalnızca bu bilgisayardan erişim

## Kaynak kodu

Bu depo yalnızca sürümleri yayınlamak içindir. Kaynak kodu paylaşılmaz.
