# Filtrasyon İstasyonu Demosu (TIA Portal, SCL)

İki filtreli, otomatik ters yıkamalı bir filtrasyon istasyonu. S7-1500 için SCL ile yazıldı. Donanım gerektirmez, içindeki proses modeliyle PLCSIM'de denenebilir.

Sıfırdan yazılmış genel bir örnektir, gerçek bir tesise ait değildir.

![HMI ekran tasarımı](docs/hmi-ekran.svg)

## Ne yapar

- Filtreleri fark basıncına, servis süresine veya operatör isteğine göre yıkar
- Aynı anda tek filtre yıkar, diğeri üretime devam eder
- Yıkama yarıda kalırsa yeniden başlatınca baştan yapar
- Yıkama filtreyi temizlemiyorsa döngüye girmez, alarm verir
- Transmiter kablosu koparsa süreye göre yıkamaya devam eder
- Pompayı açık bir akış yolu olmadan çalıştırmaz

Yıkama sırası: servis → vanaları kapat → ters yıkama → bekleme → durulama → servis

## Dosyalar

| Dosya | İçerik |
|---|---|
| `src/01_UDT.udt` | Veri tipleri ve ayarlar |
| `src/02_Blocks.scl` | Ölçekleme, pompa, filtre, istasyon ve simülasyon blokları |
| `src/03_Main.scl` | Veri blokları ve OB1 |
| `docs/HMI.md` | HMI tag ve alarm listesi |

## Kurulum

1. TIA Portal'da boş bir S7-1500 projesi açın.
2. "External source files" altına üç dosyayı ekleyin.
3. Sırayla (01, 02, 03) sağ tıklayıp "Generate blocks from source" seçin. 03, mevcut `Main` bloğunun yerine geçer.
4. Derleyip PLCSIM'e yükleyin.
5. `DB_Station.command.start` bitini 1 yapın. Yaklaşık 30 saniye içinde ilk yıkama başlar.

## Deneme senaryoları

`DB_Station` içindeki bitler: `simEStopPressed`, `simLevelLow`, `simPumpFail`, `simWireBreak1`, `simNoCleaning`

## Notlar

- Süreler demo için kısa tutuldu. Gerçek değerler `DB_Station.config` içinden ayarlanır.
- Gerçek girişler için `simulationOn` 0 yapılır ve giriş/çıkışlar OB1'de işaretli yerlere bağlanır.
- Acil stop burada yalnızca bilgi sinyalidir. Emniyet fonksiyonu emniyet rölesi veya F-CPU ile yapılmalıdır.
