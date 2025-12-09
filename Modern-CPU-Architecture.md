# Modern CPU Architecture: CPU ↔ Cache ↔ RAM, Cache Hit/Miss, MESI/MOESI & Pipeline

## Genel Akış Şeması

              +-------------------+
              |       CPU         |
              |  Registers / ALU |
              +---------+---------+
                        |
                        v
              +-------------------+
              |       L1 Cache    |
              +-------------------+
                        |
                        v
              +-------------------+
              |       L2 Cache    |
              +-------------------+
                        |
                        v
              +-------------------+
              |       L3 Cache    |
              +-------------------+
                        |
                        v
              +-------------------+
              |        RAM        |
              +-------------------+

------------------------------------------------------------------------

## 1. Cache Line Kavramı

-   Cache, veriyi **byte byte değil, blok halinde (cache line)** taşır.
-   Tipik cache line boyutu: **64 byte**
-   4 byte'lık bir `int` okunsa bile:
    -   64 byte RAM → Cache'e taşınır.

------------------------------------------------------------------------

## 2. Cache Hit

    CPU → L1 Cache → ✅ Veri bulundu

-   En hızlı erişim
-   1--4 CPU cycle civarı

------------------------------------------------------------------------

## 3. Cache Miss Türleri

### L1 Miss:

    CPU → L1 ❌ → L2 ✅

### L2 Miss:

    CPU → L1 ❌ → L2 ❌ → L3 ✅

### L3 Miss:

    CPU → L1 ❌ → L2 ❌ → L3 ❌ → RAM ✅

-   RAM erişimi yüzlerce cycle sürebilir.

------------------------------------------------------------------------

## 4. Cache Coherence -- MESI Protokolü (Özet)

Cache coherence, **bir core'un yazdığı verinin diğer core'larda tutarlı
görünmesini** sağlar.

### MESI State'leri

  State   Açılımı     Anlamı
  ------- ----------- -----------------------------------------
  M       Modified    Sadece bu core'da var, RAM güncel değil
  E       Exclusive   Sadece bu core'da var, RAM ile aynı
  S       Shared      Birden fazla core'da var, RAM ile aynı
  I       Invalid     Geçersiz, yeniden yüklenmeli

------------------------------------------------------------------------

### MESI Durum Geçiş Örneği (Yazma)

    Core 0: a++  → cache line = M
    Core 1: aynı satırı okur → Core 0 satırı S yapar
    Core 1: yazmak ister → Core 0’daki satır I olur

-   Yazma sırasında diğer core'lardaki kopyalar **invalidate edilir**.

------------------------------------------------------------------------

## 5. MOESI Protokolü (MESI + Owned)

MOESI, MESI'ye ek olarak **Owned (O)** durumunu getirir.

  State   Anlamı
  ------- ---------------------------------------------------------
  O       Owned -- RAM güncel değil ama birden fazla cache'te var

Avantajı: - RAM'e yazma trafiğini azaltır. - Çok çekirdekli sistemlerde
daha az bellek erişimi yapılır.

------------------------------------------------------------------------

## 6. False Sharing Bu Akışta Nerede Patlar?

    Core 0 → a++ (cache line M)
    Core 1 → b++ (aynı cache line, invalidate)
    Core 0 → a++ (line geri gelir)

-   Sürekli cache hattı taşınır.
-   Core'lar arası trafik patlar.
-   Performans ciddi biçimde düşer.

------------------------------------------------------------------------

## 7. Cache Hit / Miss Performans Karşılaştırması

  Erişim     Ortalama Süre
  ---------- ----------------
  Register   \~1 cycle
  L1 Cache   \~3 cycle
  L2 Cache   \~10 cycle
  L3 Cache   \~40--60 cycle
  RAM        200--400 cycle

------------------------------------------------------------------------

## 8. Modern CPU Pipeline (Basitleştirilmiş)

    IF  →  ID  →  EX  →  MEM  →  WB

  Aşama   Açıklama
  ------- -------------------
  IF      Instruction Fetch
  ID      Decode
  EX      Execute
  MEM     Memory Access
  WB      Write Back

Her cycle'da farklı instruction'lar aynı anda farklı aşamalardadır
(**pipeline parallelism**).

------------------------------------------------------------------------

## 9. Out-of-Order ve Speculative Execution

    Fetch → Decode → (Reorder Buffer) → Execute → Commit

-   Instruction'lar bağımlılık yoksa sıraları değiştirilerek
    çalıştırılır.
-   Branch prediction ile olası yollar **önceden hesaplanır**.
-   Yanlış tahmin olursa pipeline temizlenir (**pipeline flush**).

------------------------------------------------------------------------

## 10. Store Buffer & Load Buffer

    STORE → Store Buffer → Cache
    LOAD  ← Load Buffer  ← Cache

-   Yazmalar önce store buffer'a alınır.
-   Diğer core'lar bu yazmayı hemen görmeyebilir.
-   Memory ordering problemlerinin donanım temel nedeni budur.

------------------------------------------------------------------------

## 11. Modern CPU + Concurrency Bağlantısı

-   Relaxed atomikler store buffer yüzünden **gecikmeli görünürlük**
    yaratabilir.
-   Acquire/Release → store buffer flush + load barrier davranışı
    sağlar.
-   False sharing → MESI invalidate trafiğini patlatır.
-   Mutex → kernel + memory barrier + context switch ek maliyeti
    getirir.

------------------------------------------------------------------------

## 12. Kısa Özet

-   Cache line = performansın atomu
-   Cache coherence = doğruluğun temeli
-   Store buffer = memory ordering problemlerinin kaynağı
-   Pipeline + OoO = modern CPU hızının anahtarı

------------------------------------------------------------------------

## Referanslar

-   Intel Software Developer Manual, Vol 3
-   AMD Optimization Guide
-   Ulrich Drepper -- What Every Programmer Should Know About Memory
-   Paul McKenney -- Memory Barriers
