# Modern CPU Architecture

## CPU ↔ Cache ↔ RAM, Cache Hit/Miss, Paylaşılan Cache'ler, MESI/MOESI, Pipeline ve NEDEN Cache VAR?

------------------------------------------------------------------------

## 0. Büyük Resim: Bir Yük (LOAD) İşlemi Gerçekte Ne Yapar?

``` cpp
int x = *p;
```

    Register ← L1 ← L2 ← L3 ← RAM

Bu zincir: - Pipeline - Out-of-Order execution - Store / Load buffer -
Cache coherence protokolleri ile birlikte çalışır.

------------------------------------------------------------------------

## 1. NEDEN CACHE VAR? (Temel Motivasyon)

### 1.1 CPU--RAM Hız Uçurumu

  Bileşen        Yaklaşık Gecikme
  -------------- ------------------
  CPU Register   \~1 cycle
  L1 Cache       \~3 cycle
  L2 Cache       \~10 cycle
  L3 Cache       \~40--60 cycle
  RAM            200--400 cycle

Eğer cache olmasaydı:

    Her LOAD → RAM → 300 cycle bekleme

Pipeline sürekli **stall** olurdu. CPU saniyede milyarlarca komutu
işleyemezdi.

### 1.2 Cache'in Varlık Sebepleri

-   ✅ RAM çok yavaştır
-   ✅ Programlar **locality of reference** gösterir:
    -   **Temporal locality**: Aynı veriye kısa sürede tekrar erişilir
    -   **Spatial locality**: Yakın adreslere ardışık erişilir
-   ✅ Cache bu iki özelliği sömürerek CPU'yu RAM'den kurtarır

------------------------------------------------------------------------

## 2. Cache Hiyerarşisi ve Hangi Cache'ler Paylaşılandır?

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

| Cache  | Tür     | Core’a Özel mi | Tüm CPU’da Ortak mı | Tipik Gecikme (Cycle) | Tipik Boyut |
|--------|---------|----------------|----------------------|------------------------|-------------|
| L1     | L1I     | ✅ Evet        | ❌ Hayır             | ~1–2 cycle            | 32 KB       |
| L1     | L1D     | ✅ Evet        | ❌ Hayır             | ~3–4 cycle            | 32 KB       |
| L2     | Unified | ✅ Evet        | ❌ Hayır             | ~10–14 cycle          | 256 KB – 1 MB |
| L3     | Unified | ❌ Hayır       | ✅ Evet              | ~35–50 cycle          | 8 MB – 64 MB |
| RAM    | —       | ❌ Hayır       | ✅ Evet              | ~150–300+ cycle       | GB seviyesi |

------------------------------------------------------------------------

## 3. Cache Line Kavramı

-   Cache veri taşıma birimi = **cache line**
-   Tipik boyut: **64 byte**
-   4 baytlık `int` okunsa bile 64 bayt taşınır

Bu, performansın hem kaynağı hem de **false sharing'in sebebidir.**

------------------------------------------------------------------------

## 4. Cache Hit ve Cache Miss Akışı

### 4.1 Cache Hit

    CPU → L1 → ✅

### 4.2 Katmanlı Miss

    CPU → L1 ❌ → L2 ❌ → L3 ❌ → RAM ✅

------------------------------------------------------------------------

## 5. Cache'ler Paylaşılıyorsa Tutarlılık Nasıl Sağlanır?

→ Cache Coherence Motivasyonu

Core'lar farklı cache'lerde **aynı adresin farklı kopyalarını**
tutabilir.\
Bu, tek doğru değerin hangisi olduğu sorusunu doğurur.

Çözüm: \> **MESI / MOESI protokolleri**

------------------------------------------------------------------------

## 6. MESI Protokolü

  State   Açılım      Anlam
  ------- ----------- -------------------------------------------
  M       Modified    Sadece bu core'da var, RAM güncel değil
  E       Exclusive   Sadece bu core'da var, RAM ile tutarlı
  S       Shared      Birden fazla core'da var, RAM ile tutarlı
  I       Invalid     Geçersiz

------------------------------------------------------------------------

## 7. MOESI Protokolü (Owned Eklentisi)

  State   Anlam
  ------- ----------------------------------------------
  O       Owned -- RAM güncel değil ama paylaşılabilir

RAM yazma trafiğini azaltır.

------------------------------------------------------------------------

## 8. False Sharing'in Gerçek Donanım Bedeli

    Core 0 → a++ → Invalidate
    Core 1 → b++ → Invalidate

-   Gerçek veri paylaşımı yoktur
-   Ama **coherence trafiği patlar**
-   L3 ve veri yolu yüklenir

------------------------------------------------------------------------

## 9. Modern CPU Pipeline

    IF → ID → EX → MEM → WB

-   Aynı anda birden fazla instruction farklı aşamalardadır
-   Pipeline stall'ları cache miss ile tetiklenir

------------------------------------------------------------------------

## 10. Out-of-Order ve Reorder Buffer

    Fetch → Decode → ROB → Execute → Commit

-   Bağımsız komutlar yeniden sıralanır
-   Commit aşaması program sırasını korur

------------------------------------------------------------------------

## 11. Store Buffer & Load Buffer

    STORE → Store Buffer → Cache → RAM
    LOAD  ← Load Buffer  ← Cache ← RAM

-   Store buffer görünürlük gecikmesi yaratır
-   Memory ordering sorunlarının donanım köküdür
-   Acquire/Release bariyer görevi görür

------------------------------------------------------------------------

## 12. Concurrency ile Doğrudan Bağ

-   Relaxed atomik → görünürlük gecikebilir
-   Acquire/Release → sıralama garantisi
-   Mutex → kernel + context switch + pipeline flush
-   False sharing → MESI invalidate maliyeti

------------------------------------------------------------------------

## 13. Q&A

### ❓ "Neden cache var?"

→ Çünkü RAM CPU'ya göre **yüzlerce kat yavaş**.

### ❓ "Hangi cache'ler ortak?"

→ L1 & L2 core'a özel, L3 ortaktır.

### ❓ "False sharing neden bu kadar yıkıcı?"

→ Çünkü **veri değil cache line taşınır.**

### ❓ "Cache coherence olmazsa ne olur?"

→ Core'lar farklı gerçeklikler görür, program bozulur.

### ❓ "Store buffer neyi bozar?"

→ Görünürlük zamanlamasını.

------------------------------------------------------------------------

## 14. Kısa Hatırlatma Özeti

-   Cache = CPU--RAM hız uçurumunun ilacı
-   L3 = paylaşılan cache
-   Cache line = performans atomu
-   MESI/MOESI = doğruluk garantisi
-   Pipeline + OoO = hızın kaynağı
-   Store buffer = memory ordering'in donanım sebebi

------------------------------------------------------------------------

## Referanslar

-   Intel Software Developer Manual, Vol 3
-   AMD Optimization Guide
-   Ulrich Drepper -- *What Every Programmer Should Know About Memory*
-   Paul McKenney -- Memory Barriers
-   Agner Fog -- Microarchitecture Manuals
