# PLC Tabanlı Akıllı Yük Atma Sistemi

**Durum:** Geliştirme aşamasında · **Alan:** Güç sistemleri ve endüstriyel otomasyon

## Proje özeti

Gerilim ve frekans eşiklerini izleyen, yük önceliklerini dikkate alarak sıralı yük atma ve alarm mantığını ele alan bir PLC çalışmasıdır. Amaç, elektrik şebekesindeki olağan dışı koşullarda kritik yüklerin korunmasına yönelik kontrol yaklaşımını simülasyon ortamında geliştirmektir.

## Teknolojiler

- Siemens TIA Portal
- S7-PLCSIM
- PLC programlama ve kontrol mantığı

## Kontrol yaklaşımı

```mermaid
flowchart TD
    A["Gerilim ve frekans değerleri"] --> B["Eşik kontrolü"]
    B --> C["Alarm değerlendirmesi"]
    B --> D["Yük önceliklerinin değerlendirilmesi"]
    D --> E["Sıralı yük atma komutları"]
```

Şema tasarımın genel yaklaşımını gösterir. Eşikler ve yük öncelikleri proje üzerinde incelenebilir.

## İnceleme ve test senaryoları

Aşağıdaki senaryolar doğrulama için önerilir.

- Normal gerilim ve frekansta yüklerin durumunu kontrol etme
- Eşik aşımında alarm mantığını inceleme
- Birden fazla yük için öncelik sırasını kontrol etme
- Değerler normale döndüğünde sistem davranışını inceleme

## Proje dosyası

[TIA Portal proje arşivi](../smart-load-shedding.zip)

1. Arşivi çıkarın.
2. İçindeki `.ap15_1` dosyasını TIA Portal V15.1 ile açın.
3. Uygun PLC simülasyon ortamında blokları ve parametreleri inceleyin.

Simülasyon bu depo düzenlemesi sırasında yeniden çalıştırılmamıştır.

## English summary

A Siemens PLC project exploring threshold-based alarms and priority-based load shedding for electrical power systems. Developed in TIA Portal with S7-PLCSIM as the intended simulation environment. The project is in development.
