# PLC Tabanlı Renk Algılama ve Ayırma Sistemi

**Alan:** Endüstriyel otomasyon · **Ortam:** Siemens PLC ve Factory I/O

## Proje özeti

Renk sensörü verilerine göre mavi ve yeşil ürünleri farklı konveyörlere yönlendiren bir otomasyon çalışmasıdır. PLC kontrol mantığında ürün tipi hafızası, zamanlayıcılar ve sıralı ürün aktarımı kullanılmıştır.

## Teknolojiler

- Siemens S7-1200
- TIA Portal
- Factory I/O

## Çalışma mantığı

```mermaid
flowchart TD
    A["Ürün algılama"] --> B["Renk bilgisini okuma"]
    B --> C["Ürün tipini hafızada tutma"]
    C --> D["Yönlendirme ve zamanlama"]
    D --> E["İlgili konveyöre aktarım"]
```

Şema kontrol akışını özetler. Sensör ve çıkış adreslerini çalıştırmadan önce TIA Portal ile Factory I/O üzerinde karşılaştırın.

## İnceleme ve test senaryoları

- Mavi ürünün ilgili hatta yönlendirilmesi
- Yeşil ürünün ilgili hatta yönlendirilmesi
- Ardışık ürünlerde renk bilgisinin korunması
- Zamanlayıcıların ve ürün aktarım sırasının kontrolü

Bunlar önerilen doğrulama senaryolarıdır. Arşiv bu düzenleme sırasında yeniden simüle edilmemiştir.

## Proje dosyaları

[TIA Portal ve Factory I/O arşivi](../color-sorting-station.zip)

1. Arşivi çıkarın.
2. TIA Portal proje klasöründeki `.ap15_1` dosyasını V15.1 ile açın.
3. `FactoryIO/Sorting Station.factoryio` sahnesini Factory I/O ile açın.
4. PLC sürücüsünü ve I/O eşlemesini kontrol edin.

## English summary

A PLC-based color sorting station using Siemens S7-1200, TIA Portal and Factory I/O. The control logic stores product type and uses timers to sequence product routing to the corresponding conveyor.
