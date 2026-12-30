<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/DyPlugin/.github/main/assets/banner-dark.svg">
  <img src="https://raw.githubusercontent.com/DyPlugin/.github/main/assets/banner-light.svg" alt="Dynasty Plugins" width="100%">
</picture>

<p align="center">
  <a href="https://dynastyplugins.com">dynastyplugins.com</a> · <a href="https://modrinth.com/organization/dyplugin">Modrinth</a> · <a href="https://discord.gg/wNCAaDpzve">Discord</a> · <a href="https://github.com/DyPlugin/.github/blob/main/profile/README.md">English</a>
</p>

Dynasty Plugins, Türkiye'den [Claw](https://github.com/cl5w) tarafından geliştirilen küçük bir Minecraft sunucu eklentileri ailesi. Her eklenti tek bir işi yapar, ayarları okunaklıdır ve tek başına çalışır; birlikte kurulduklarında daha da kullanışlı hale gelirler.

## Eklentiler

| Eklenti | | |
| --- | --- | --- |
| [DyClaim](https://github.com/DyPlugin/DyClaim) | Güven seviyeleri, sahiplik devri ve isteğe bağlı ekonomiyle chunk tabanlı arazi koruması. | [İndir](https://github.com/DyPlugin/DyClaim/releases) |
| [DyMarket](https://github.com/DyPlugin/DyMarket) | Vault desteği olan çok para birimli ekonomi, geri alınabilir işlem kaydı, açık artırma evi, web mağazası kredi köprüsü ve DyClaim üzerinden arazi satışı ve kiralama. Tek bir SQLite dosyası. | [İndir](https://github.com/DyPlugin/DyMarket/releases) |
| [DyHomes](https://github.com/DyPlugin/DyHomes) | Rütbe limitli evler, warplar ve doğma noktası; güvenli ışınlanma ve Folia desteği. | [İndir](https://github.com/DyPlugin/DyHomes/releases) |
| [DyRTP](https://github.com/DyPlugin/DyRTP) | Güvenli hedef kontrolleri, dünya profilleri ve biyom seçimiyle rastgele ışınlanma. | [İndir](https://github.com/DyPlugin/DyRTP/releases) |
| [DyDiscord](https://github.com/DyPlugin/DyDiscord) | Sunucuyu kendi botunuz üzerinden Discord'a bağlar: hesap eşleştirme, çift yönlü sohbet, roller ve sunucu bildirimleri. | [İndir](https://github.com/DyPlugin/DyDiscord/releases) |

Hepsi [Modrinth](https://modrinth.com/organization/dyplugin) üzerinde de yayında. Desteklenen sunucu sürümleri, Java sürümü ve bağımlılıklar her deponun kendi README dosyasında yazıyor.

## Birlikte nasıl çalışırlar

- DyRTP, hedef seçerken sahipli arazilerden kaçınabilir.
- DyHomes, oyuncu bir arazinin içinde ev kurarken veya eve giderken DyClaim güven yetkisine bakar.
- DyMarket para birimini Vault üzerinden sunar; DyHomes, DyRTP ve diğer Vault eklentileri ücretlerini bu para biriminden alır.
- DyClaim 1.3.1 veya sonrası kuruluysa DyMarket ile oyuncular arazilerini satabilir ya da kiraya verebilir. Kiracı, kira süresi boyunca arazide güven yetkisi alır.
- DyDiscord, DyClaim ve DyRTP olaylarını seçtiğiniz bir Discord kanalına gönderebilir.

Bu bağlantıların hiçbiri zorunlu değil. Tek bir eklentiyle başlayıp diğerlerini ihtiyaç duydukça ekleyebilirsiniz.

## Kurulum

1. Eklentinin README dosyasından hangi sunucu yazılımını ve Java sürümünü istediğine bakın.
2. JAR dosyasını deponun sürümler sayfasından ya da Modrinth'ten indirin.
3. Sunucuyu durdurun, güncelleme yapıyorsanız eklentinin eski veri klasörünü yedekleyin ve JAR dosyasını `plugins/` klasörüne koyun.
4. Sunucuyu başlatın ve oluşan ayar dosyasını düzenleyin.

## Destek ve hata bildirimi

Sorularınız için [DyHub Discord](https://discord.gg/wNCAaDpzve) sunucusuna gelebilirsiniz. Hata ve özellik istekleri için eklentinin deposunda bir issue açın. Eklenti sürümünü, sunucu yazılımını, Minecraft ve Java sürümlerini, hatayı tekrarlama adımlarını ve ilgili log kaydını ekleyin. Ayar dosyalarını paylaşmadan önce içindeki token ve şifreleri silin.

Düzeltme, çeviri ve belge için pull request gönderebilirsiniz. Daha büyük değişiklikler için önce bir issue açın, birlikte konuşalım.

## Lisans

Eklentiler Dynasty Plugins Source-Available License 1.0 ile yayımlanır. Ticari olanlar dahil her sunucuda kullanabilir ve değiştirebilirsiniz. Yeniden dağıtılan sürümler ücretsiz olmalı ve kaynak koduyla birlikte paylaşılmalıdır. Bu özel bir lisanstır, OSI onaylı bir açık kaynak lisansı değildir; kesin koşullar her depodaki `LICENSE` dosyasında yazar.