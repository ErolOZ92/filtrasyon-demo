# HMI tasarımı

Ana ekran önerisi (1280x800): [hmi-ekran.svg](hmi-ekran.svg)

Renk kuralı: yeşil = açık/çalışıyor, beyaz = kapalı, kırmızı = durdurma ve alarm.

## Butonlar

Start, stop, reset ve yıkama butonlarında "SetBit" kullanın. PLC biti çevrim sonunda kendisi sıfırlar.

| Buton | Tag |
|---|---|
| Başlat | `DB_Station.command.start` |
| Durdur | `DB_Station.command.stop` |
| Alarm reset | `DB_Station.command.reset` |
| Oto / manuel | `DB_Station.command.autoMode` (InvertBit) |
| Filtre 1 / 2 yıka | `DB_Station.command.wash1`, `wash2` |
| Manuel pompa | `DB_Station.command.manualPump` (InvertBit) |
| Manuel vanalar | `DB_Station.command.manual1`, `manual2` altındaki bitler (InvertBit) |

## Göstergeler

| Gösterge | Tag |
|---|---|
| Çalışıyor | `DB_Station.status.running` |
| Pompa | `DB_Station.status.pumpRun` |
| Vanalar | `DB_Station.status.filter1.inletValve`, `outletValve`, `backwashValve`, `drainValve` |
| Fark basıncı | `DB_Station.status.filter1.dp` |
| Servis süresi | `DB_Station.status.filter1.serviceTime` |
| Yıkama sayısı | `DB_Station.status.filter1.washCount` |

Filtre 2 için `filter2` kullanın.

Durum metin listesi (`status.filter1.state`): 0 Kapalı, 10 Servis, 20 Vanalar kapanıyor, 30 Ters yıkama, 40 Bekleme, 50 Durulama.

## Alarmlar

Tetik tag'i: `DB_Station.status.alarmWord`

| Bit | Alarm | Sonuç |
|---|---|---|
| 0 | Acil stop | İstasyon durur |
| 1 | Besleme tankı seviyesi düşük | İstasyon durur |
| 2 | Pompa geri bildirimi yok | İstasyon durur |
| 3 | Filtre 1 fark basıncı ölçümü arızalı | Çalışma sürer, yıkama süreye göre yapılır |
| 4 | Filtre 2 fark basıncı ölçümü arızalı | Çalışma sürer, yıkama süreye göre yapılır |
| 5 | Filtre 1 yıkama etkisiz | Çalışma sürer, basınca bağlı yıkama durur |
| 6 | Filtre 2 yıkama etkisiz | Çalışma sürer, basınca bağlı yıkama durur |
