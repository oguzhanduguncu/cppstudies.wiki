# Modern CPU Architecture

## CPU ↔ Cache ↔ RAM, Cache Hit/Miss, Paylaşılan Cache'ler, MESI/MOESI & Pipeline

------------------------------------------------------------------------

## 0. Büyük Resim: Bir Yük (LOAD) İşlemi Gerçekte Ne Yapar?

Bir C++ satırı:

``` cpp
int x = *p;
```

Modern bir CPU'da şu zinciri tetikler:

    Register ← L1 ← L2 ← L3 ← RAM

Ama bu zincir: - Pipeline - Out-of-Order execution - Store / Load
buffer - Cache coherence protokolleri ile birlikte çalışır.

Bu doküman, **bu zincirin tüm halkalarını bağlayarak** anlatır.

------------------------------------------------------------------------

## 1. Cache Hiyerarşisi ve Hangi Cache'ler Paylaşılandır?

### 1.1 Tipik Modern CPU Düzeni

                  +-------------------+
                  |       Core 0      |
                  |  L1 + L2 (Özel)   |
                  +---------+---------+
                            |
                  +---------v---------+
                  |       Core 1      |
                  |  L1 + L2 (Özel)   |
                  +---------+---------+
                            |
                    +-------v-------+
                    |      L3       |   ← PAYLAŞILAN CACHE
                    +-------+-------+
                            |
                            v
                          RAM

### 1.2 Paylaşım Özeti

  Cache   Core'a Özel mi          Tüm CPU'da Ortak mı
  ------- ----------------------- ---------------------
  L1      ✅ Evet                 ❌ Hayır
  L2      ✅ Evet (çoğu mimari)   ❌ Hayır
  L3      ❌ Hayır                ✅ Evet

> ⚠️ Bazı eski veya özel mimarilerde L2 de paylaşılan olabilir. Ancak
> güncel x86 ve ARM server mimarilerinde **L3 paylaşılandır**.

------------------------------------------------------------------------

## 2. Cache Line Kavramı

-   Cache'ler veri taşırken **byte değil cache line (blok)** taşır.
-   Tipik cache line = **64 byte**
-   4 byte'lık bir `int` için bile:

```{=html}
<!-- -->
```
    RAM’den 64 byte → Cache’e kopyalanır

Bu, performansın hem gücü hem de tuzağıdır.

------------------------------------------------------------------------

## 3. Cache Hit ve Cache Miss Akışı

### 3.1 Cache Hit

    CPU → L1 Cache → ✅ Veri bulundu

-   En hızlı senaryo
-   Ortalama: **\~3 cycle**

------------------------------------------------------------------------

### 3.2 Katmanlı Cache Miss

#### L1 Miss

    CPU → L1 ❌ → L2 ✅

#### L2 Miss

    CPU → L1 ❌ → L2 ❌ → L3 ✅

#### L3 Miss (RAM)

    CPU → L1 ❌ → L2 ❌ → L3 ❌ → RAM ✅

-   RAM erişimi: **200--400 cycle**
-   Bu fark, algoritma performansını dramatik biçimde değiştirir.

------------------------------------------------------------------------

## 4. Cache'ler Paylaşılıyorsa Tutarlılık Nasıl Sağlanır?

→ Cache Coherence Motivasyonu

L1 ve L2 **core'a özel**, L3 **paylaşılan** olduğu için şu problem
ortaya çıkar:

    Core 0: x = 10   (L1’de)
    Core 1: x = ?    (Kendi L1’inde eski değer var)

Bu noktada **cache coherence protokolü** devreye girmezse: - Core'lar
farklı bir "gerçeklik" görür. - Program mantıksal olarak bozulur.

Bu problemi çözen mekanizma: \> **MESI / MOESI Protokolleri**

------------------------------------------------------------------------

## 5. MESI Protokolü (Detaylı)

### 5.1 MESI State'leri

  State   Açılım      Anlam
  ------- ----------- -------------------------------------------
  M       Modified    Sadece bu core'da var, RAM güncel değil
  E       Exclusive   Sadece bu core'da var, RAM ile tutarlı
  S       Shared      Birden fazla core'da var, RAM ile tutarlı
  I       Invalid     Geçersiz, yeniden yüklenmeli

------------------------------------------------------------------------

### 5.2 Tipik Okuma Senaryosu

    Core 0: x okur → RAM → L1 (E)
    Core 1: x okur → Core 0 (S), Core 1 (S)

Aynı cache line artık **Shared** durumdadır.

------------------------------------------------------------------------

### 5.3 Tipik Yazma Senaryosu (Invalidate Mekanizması)

    Core 0: x++  → state = M
    Core 1: x++ yapmak ister
    → Core 0’daki satır I yapılır
    → Core 1 satırı M alır

Bu **invalidate trafiği**, false sharing'in temel maliyetidir.

------------------------------------------------------------------------

## 6. MOESI Protokolü: MESI'nin Genişletilmiş Hali

MOESI, MESI'ye ek olarak:

  State   Anlam
  ------- ------------------------------------------------------------
  O       Owned -- RAM güncel değil ama birden fazla cache'te mevcut

Avantaj: - RAM'e beklenenden daha az yazılır - Çok çekirdekli
sistemlerde daha az bellek trafiği oluşur

------------------------------------------------------------------------

## 7. False Sharing'in Coherence Üzerindeki Gerçek Etkisi

    Core 0 → a++ (cache line: M)
    Core 1 → b++ (aynı cache line → invalidate)
    Core 0 → tekrar a++ (cache geri taşınır)

Sonuç: - Sürekli: - Invalidate - Cache line transferi - Gerçek veri
paylaşımı yoktur - Ama **coherence trafiği patlar**

------------------------------------------------------------------------

## 8. Modern CPU Pipeline (Zaman Çizgisiyle)

Basitleştirilmiş 5 aşamalı model:

    IF  →  ID  →  EX  →  MEM  →  WB

  Aşama   Açıklama
  ------- -------------------
  IF      Instruction Fetch
  ID      Decode
  EX      Execute
  MEM     Memory Access
  WB      Write Back

Pipeline mantığı:

    Cycle 1: I1(IF)
    Cycle 2: I1(ID), I2(IF)
    Cycle 3: I1(EX), I2(ID), I3(IF)
    ...

Her cycle'da birden fazla instruction ilerler (**instruction-level
parallelism**).

------------------------------------------------------------------------

## 9. Out-of-Order Execution ve Reorder Buffer

Gerçek işlem sırası:

    Fetch → Decode → Reorder Buffer → Execute → Commit

-   Bağımsız instruction'lar sıraları değiştirilerek çalıştırılır
-   Sonuçlar **program sırasına göre commit edilir**
-   Memory ordering sorunlarının mimari temelidir

------------------------------------------------------------------------

## 10. Store Buffer ve Load Buffer

    STORE → Store Buffer → Cache → RAM
    LOAD  ← Load Buffer  ← Cache ← RAM

-   Yazmalar önce store buffer'a gider
-   Diğer core'lar bu yazmayı anında görmek zorunda değildir
-   Relaxed atomiklerde "gecikmeli görünürlük" buradan gelir

Acquire/Release bu mekanizma üzerinde **donanımsal bariyer** oluşturur.

------------------------------------------------------------------------

## 11. Cache, Pipeline ve Concurrency Arasındaki Doğal Bağ

-   Cache hit → pipeline akıcı
-   Cache miss → pipeline stall
-   Store buffer → görünürlük gecikmesi
-   MESI invalidate → core'lar arası trafik
-   Mutex → kernel + pipeline flush + context switch

Bu yüzden: \> Concurrency problemleri **sadece yazılım problemi değil**,
doğrudan **mikro-mimari problemidir**.

------------------------------------------------------------------------

## 12. Performans Perspektifi (Yaklaşık Cycle Değerleri)

  Erişim     Ortalama Süre
  ---------- ---------------
  Register   \~1
  L1 Cache   \~3
  L2 Cache   \~10
  L3 Cache   \~40--60
  RAM        200--400

Bu tablo, algorithm + data layout kararlarının neden bu kadar kritik
olduğunu açıklar.

------------------------------------------------------------------------

## 13. Kısa Ama Hatırlatıcı Özet

-   L1 & L2 → core'a özel
-   L3 → paylaşılan
-   Cache line → performansın atomu
-   MESI/MOESI → doğruluğun garantisi
-   Store buffer → memory ordering'in donanımsal kaynağı
-   Pipeline + OoO → modern CPU hızının anahtarı
-   False sharing → coherence'ın karanlık yüzü

------------------------------------------------------------------------

## Referanslar

-   Intel Software Developer Manual, Vol 3 -- Memory & Cache
-   AMD Optimization Guide
-   Ulrich Drepper -- *What Every Programmer Should Know About Memory*
-   Paul McKenney -- Memory Barriers
-   Agner Fog -- Microarchitecture Manuals
