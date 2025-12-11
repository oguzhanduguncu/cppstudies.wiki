# MODERN CPU → OS → CONCURRENCY NOTLARI


====================================================
1) MODERN CPU MİMARİSİ (BÜYÜK RESİM)
====================================================

1.1 Yüksek Seviyede CPU Bileşenleri
-----------------------------------

              +-----------------------------+
              |          Program           |
              +--------------+-------------+
                             |
                             v
+----------------+     +-----+------+     +-------------------+
|   Registers    |<--->|   Core    |<--->|   L1 / L2 / L3     |
+----------------+     +-----+------+     +---------+---------+
                                      |           |
                                      v           v
                                   +-----+    +--------+
                                   | RAM |    |  I/O   |
                                   +-----+    +--------+

**Kaynaklar:**
- [Kitap] Patterson & Hennessy – *Computer Organization and Design RISC-V Edition*, Bölüm 1–2 (CPU overview, instruction path). :contentReference[oaicite:0]{index=0}  
- [Kitap] Hennessy & Patterson – *Computer Architecture: A Quantitative Approach*, Bölüm 1. :contentReference[oaicite:1]{index=1}  



1.2 Core İç Yapısı (Çok Basitleştirilmiş)
-----------------------------------------

                +---------------------------+
                |       Instruction         |
                +-------------+-------------+
                              |
                     +--------v---------+
                     |   Decode / Ren   |
                     +--------+---------+
                              |
          +-------------------+---------------------+
          |                   |                     |
   +------v-----+     +-------v------+      +-------v------+
   |  ALU(ler)  |     |   FPU(lar)   |      |  SIMD/Vector |
   +------------+     +--------------+      +--------------+

**Kaynaklar:**
- [Not] Agner Fog – *The microarchitecture of Intel, AMD and VIA CPUs* (genel core yapısı, execution units). :contentReference[oaicite:2]{index=2}  
- [Not] Intel – *64 and IA-32 Architectures Optimization Reference Manual*, Bölüm 2–3 (pipeline, execution units genel bakış). :contentReference[oaicite:3]{index=3}  



====================================================
2) PIPELINE & OUT-OF-ORDER
====================================================

2.1 Temel Pipeline Aşamaları
----------------------------

   Clock ->
            +-----+   +-----+   +-----+   +-----+   +-----+
   Instr -->| IF  |-->| ID  |-->| EX  |-->| MEM |-->| WB  |--> Retire
            +-----+   +-----+   +-----+   +-----+   +-----+

Tablo: Klasik 5-adımlı pipeline

| Aşama | Açıklama (kendin doldur) |
|-------|--------------------------|
| IF    |                          |
| ID    |                          |
| EX    |                          |
| MEM   |                          |
| WB    |                          |

**Kaynaklar:**
- [Kitap] Patterson & Hennessy – *Computer Organization and Design*, Pipeline Bölümü (genelde Bölüm 4). :contentReference[oaicite:4]{index=4}  
- [Kitap] *Computer Architecture: A Quantitative Approach*, Pipeline / ILP bölümleri. :contentReference[oaicite:5]{index=5}  



2.2 Out-of-Order + ROB Şeması
-----------------------------

               Fetch Queue
          +-------------------+
          |  I0 I1 I2 I3 ...  |
          +---------+---------+
                    |
                    v
              +-----+------+
              |  Decode    |
              +-----+------+
                    |
                    v
       +------------+---------------------------+
       |        Reorder Buffer (ROB)           |
       | +----+ +----+ +----+        +----+    |
       | |E0  | |E1  | |E2  |  ...   |En  |    |
       | +----+ +----+ +----+        +----+    |
       +------------+---------------------------+
                    |
      +-------------+-------------------------+
      |             |                         |
  +---v---+    +----v----+               +----v----+
  |  ALU  |    |   FPU   |               |  SIMD   |
  +-------+    +---------+               +---------+

**Kaynaklar:**
- [Not] Agner Fog – microarchitecture manual (OoO, ROB, reservation stations). :contentReference[oaicite:6]{index=6}  
- [Not] Intel Optimization Manual – ILP & Out-of-Order bölümleri. :contentReference[oaicite:7]{index=7}  



====================================================
3) CACHE VE MEMORY HİYERARŞİSİ
====================================================

3.1 Memory Hiyerarşisi
------------------------------
İnsanlık tarihinin ikili sayı sistemi bulmasıyla fikir olarak icat edilebilir hale gelen bilgisayarlar içlerinde milyarlarca transistör taşır ve en basit modeli bile bir insanın kendi duyularıyla yakalayamayacağı işleri yapabilir. Biz burada kullanıcı odaklı olarak bakacağız. Öncelikle, bilgisayarlar da bir ürün ve donanımıyla, işletim sistemiyle sadece hız odaklı değil de aslında en efektif halleriyle tasarlanıyor. 
          En hızlı / En küçük
          +------------------+
          |    Registers     |
          +------------------+
                  |
                  v
          +------------------+
          |  L1 Cache (I/D)  |
          +------------------+
                  |
                  v
          +------------------+
          |     L2 Cache     |
          +------------------+
                  |
                  v
          +------------------+
          |   L3 / LLC       |
          +------------------+
                  |
                  v
          +------------------+
          |      RAM         |
          +------------------+
                  |
                  v
          +------------------+
          |   Disk / SSD     |
          +------------------+
          En yavaş / En büyük

Hiyerarşide yer alan ASCII çizimi CPU’nun belleğe erişim önceliğini mantıksal olarak temsil eder. Analojik olarak, adeta bir askeri ordu mantığıyla işler, hiyerarşide aşağıya indikçe daha ucuz ve daha kalabalık byte'lar vardır. Alt-üst mantıksal bağı vardır.

| Seviye     | Kapasite  | Yaklaşık gecikme |    Not   |
|------------|-----------|------------------|----------|
| Register   |0.5-2 KB   |  300-500 ps      |     /core|     
| L1         |  64  KB   |        1 ns      |     /core|     
| L2         | 256  KB   |     3-10 ns      |     /core|     
| L3         | 4-8  MB   |    10-20 ns      |paylaşımlı|       
| RAM        |4-16  GB   |   50-100 ns      |          |   
| SSD/Disk   |   1  TB   |   50-150 µs      |       SSD| 

Buradan çıkarabileceğimiz sonuç, hiyerarşide CPU'dan uzaklaştıkça bir hız düşüşü fakat kapasite artışı var. Bu tasarım tamamen kullanıcı odaklı olup nedeni de hız arttıkça byte başına masrafın artacak olmasından kaynaklanır. Peki, bilgisayar bu donanımları nasıl kullanıyor ? Sistemini tanımak isteyen veya bu sistemde verim-kritik geliştirme yapmak isteyen biri için her şey burada başlıyor. 
İşlemci için ana hafıza kaynağı RAM'dir. Diskin hızını ve yaratacağı gecikmeyi matematiksel olarak ispat ettik. CPU'nun bir değere daha hızlı ulaşmasını sağlamak için iki farklı yer tutma işlemi vardır. Eğer bir adrese erişildiyse, bu adrese yeniden erişilecektir şeklinde yaklaşarak zamandan bir pay çıkarılır. Aynı şekilde bu adres lokasyon olarak da bir referanstır. Komşu adreslerine de bir sonraki adımda erişilebilir şeklinde bir çıkarım yapılır. Nitekim bunlar boşa değildir. Bir döngü kurduğumuzda aynı değere defalarca erişmek isteriz. Bir dizisel veri tipi kurduğumuzda yine komşu adreslerine erişmek isteriz. Bu zamandan ve mekandan pay çıkarılarak yapılan yerleştirmeler işlemcinin verilere daha yakındaki bir yerden erişebilmesini sağlar. Bu da register'dan yapılan bir çağrı için yalnızca 300 ps sürecek bir gecikme demektir.

1. **Zamansal Yerellik (Temporal Locality):** Yakın zamanda erişilen bir veri, kısa süre içinde tekrar erişilecektir.
2. **Mekânsal Yerellik (Spatial Locality):** Bir adrese erişildiyse, komşu adreslere de erişilme ihtimali yüksektir.

Bu iki ilke sayesinde cache donanımı, RAM’den veriyi satır (cache line) bazında önbelleğe alır ve işlemcinin ortalama bellek erişim süresini dramatik şekilde düşürür. Örneğin register’dan yapılan bir okuma ~0.3 ns sürerken, RAM erişimi 100 ns seviyesindedir. Bu fark, döngü yoğunluklu ve veri işleme ağırlıklı programlarda performansın doğrudan belirleyicisi olur.

Bu konu ilginizi çekiyorsa, performans-kritik konulara ilgi duyuyorsunuz demektir. Şu ana kadar görünen şey RAM'e kadar gitmenin bir maliyeti var ve bu ortalama 75 ns'lik gecikmenin bedelinin neler olabileceğini biliyorsunuz demektir. Örneğin bir audio plugin'de kaçırılabilecek sample'lar veya bir high-frequency trading uygulamasında kaçan fırsatlar... Bu hesap aslında bir geliştirici için yeterli gözükürken, daha detaylı hesaplama yapmak isteyebiliriz.

İşlemci register'ı ve RAM arasında bir yol var ve aslında tasarım olarak şuna dayanıyor; register'ın hızının RAM hızına göre kat kat hızlı olması nedeniyle ve endüstrinin gereksinimleri doğrultusunda bu hız farkını yumuşatmak gerekiyor. Bu yolda da aslında register'dan başlayan ve hiyerarşide adım adım RAM'e kadar giden bir kontrol yapılıyor. Hiyerarşide ikili olarak yapılan kontrolde önce üst eleman inceleniyor. Burada bulunduysa "hit" bulunamadıysa "miss" olarak adlandırılıyor. Cache'ler ve RAM için yapılan bu hesapta hafıza erişiminde kaç "hit" veya "miss" olduysa bunlar "hit rate" ve "miss rate" olarak adlandırılıyor. Adrese erişene kadar geçen süreye "hit time", toplam süre kaybına da "miss penalty" deniliyor. Bunu formülize etmek istersek, ortalama bellek erişim süresi için şu formül kullanılabilir:
AMAT = L1_hit_time  
     + L1_miss_rate × (L2_hit_time  
     + L2_miss_rate × (RAM_access_time))



**Kaynaklar:**
- [Kitap] Patterson & Hennessy – *Computer Organization and Design RISC-V*, Bölüm 5: *Large and Fast: Exploiting Memory Hierarchy*.
- [Kitap] *Computer Architecture: A Quantitative Approach*, Bölüm 2: *Memory Hierarchy Design*. 
- [Makale/Not] “Latency Numbers Every Programmer Should Know” (blog / poster).  



3.2 Cache Line
-------------------------
Cache Line

Örnek: 64-byte cache line, her kutu 8 byte varsayalım:

Memory:
+----+----+----+----+----+----+----+----+
| A0 | A1 | A2 | A3 | A4 | A5 | A6 | A7 |
+----+----+----+----+----+----+----+----+
  <----------  64-byte line  ---------->

Cache line, bellek hiyerarşisi üzerinde CPU ile cache arasında veri taşınan en küçük fiziksel transfer birimidir. CPU belleğe byte bazında değil, bu sabit boyutlu satırlar halinde erişir.

Cache line üzerine yerleştirilecek verilerin başlangıç adresi, programcı tarafından `alignas` specifier'ı ile bilinçli olarak cache line sınırına hizalanabilir. Bu mekanizma özellikle farklı thread’lerin aynı cache line üzerinde farklı değişkenlere yazması sonucu oluşan false sharing’i önlemek amacıyla kullanılır.

struct alignas(64) S {
    int x;
    int y;
};


**Kaynaklar:**
- [Kitap] COD RISC-V, “Basics of Caches"
- [Link] https://en.cppreference.com/w/cpp/language/alignas.html 



3.3 Cache Coherence (MESI) – Çok Çekirdek
-----------------------------------------

İki çekirdekli basit model:

          +----------+             +----------+
          |  Core 0  |             |  Core 1  |
          |  L1/L2   |             |  L1/L2   |
          +----+-----+             +----+-----+
               \                      /
                \                    /
                 v                  v
                +--------------------+
                |   Shared L3 (LLC)  |
                +--------------------+
                         |
                         v
                        RAM

MESI State Tablosu:              
                          
| State | Anlam (kısaca kendin yaz) |    | State |        Anlam              |    | State|        Anlam          |     
|-------|---------------------------|    |-------|---------------------------|    |------|-----------------------|
| M     |        Modified           |    | M     |        Modified           |    |  M   |        Modified       |
| E     |        Exclusive          |    | O     |        Owned              |    |  E   |        Exclusive      |
| S     |        Shared             |    | E     |        Exclusive          |    |  S   |        Shared         |
| I     |        Invalid            |    | S     |        Shared             |    |  I   |        Invalid        |
                                         | I     |        Invalid            |    |  F   |        Forward        |
1.Base State Table                       2. AMD Opteron processor family          3. Intel i7

Senaryo 1: 
----------------------------------------------

Başlangıç:

Core0: I

Core1: I

Core1 write yapar:

Satır önce RAM’den alınır (veya önce Read-For-Ownership yapılır)

Core1: I → M

Core0: I (hala yok, invalid)

Core0 aynı satırı okumak ister (read):

Bus üzerinde read isteği yayınlar

Core1 bakar: “bende bu satır M durumda”

Core1 içindeki satır M → S indirilir

Core0 satırı S olarak alır (cache-to-cache ya da RAM’den, mimariye göre)

Son durum:

Core0: S

Core1: S
Aynı satır her iki L1’de de paylaşımlı ve tutarlı

MESI senaryolarında burada kastedilen, farklı core’ların aynı bellek adresine (yani aynı değişkene) erişmesidir. Protokol değişken bazında değil, cache line bazında çalışır. Aynı cache line içinde farklı değişkenler bulunduğunda ise false sharing oluşur; bu durum ayrı bir performans problemidir.

False Sharing – MESI State Ping-Pong Senaryosu
----------------------------------------------

Başlangıç durumu:
- x ve y farklı değişkenlerdir fakat **aynı cache line içindedir**.
- Core0: x üzerinde çalışır
- Core1: y üzerinde çalışır

struct S {
    int x; // Core0 yazıyor
    int y; // Core1 yazıyor
}; // x ve y aynı cache line

Başlangıç:
Core0: I
Core1: I

1) Core0, x değişkenine write yapar:
- Cache line RAM’den Core0’a alınır
- Core0: I → M
- Core1: I

2) Core1, y değişkenine write yapar:
- Aynı cache line için Read-For-Ownership (RFO) gönderir
- Core0’daki cache line invalidate edilir: M → I
- Core1 cache line’ı alır ve yazar: I → M

Durum:
Core0: I
Core1: M

3) Core0 tekrar x yazmak ister:
- RFO yayınlar
- Core1’deki cache line invalidate edilir: M → I
- Core0 cache line’ı alır: I → M

Durum:
Core0: M
Core1: I

Bu süreç loop içinde tekrarlandığında:
- Cache line sürekli Core0 ↔ Core1 arasında taşınır
- Her write, karşı core’da **invalidate** üretir
- Buna **cache line ping-pong** denir
- Mantıksal paylaşım yoktur (farklı değişkenlerdir) fakat
  **donanımsal paylaşım vardır (aynı cache line)**

Sonuç:
- Ağır performans kaybı
- Yüksek coherence trafiği
- Pipeline stall ve latency artışı

Bu durum, değişkenlerin `alignas(64)` ile ayrı cache line’lara
yerleştirilmesiyle engellenebilir.


**Kaynaklar:**
- [Not] Intel / AMD cache coherence genel anlatımları (Intel SDM, MESI bölümleri).  
- [Kitap] *Computer Architecture: A Quantitative Approach*, cache coherence bölümü. 

====================================================
4) ATOMICS & MEMORY MODEL
====================================================

4.1 Atomic Operasyon Diyagramı
------------------------------
Birden fazla çekirdek, aynı veriye erişiyor ve en az biri yazma-ilişlili fonksiyon yapıyorsa, bu data race ile sonuçlanır. Tanımsız davranıştır. Bunun önüne geçmek için atomik operasyonlar kullanılabilir. Atomik bir objeye threadler arası erişim memory_order ile tanımlanmıştır. Atomik objeler kopyalanamaz veya taşınamaz.
Thread A (Writer):            Thread B (Reader):

atomic<int> x = 0;            while (true) {
                              │   int v = x.load(...);
x.store(1, memory_order_X);  │   // ...
                              }

Zaman çizgisi:

Time →
   A:  --- store(1) ------------->
   B:  --- load() --- load() --->


| memory_order     | Garanti (kendin doldur) |
|------------------|-------------------------|
| relaxed          |Bu sabitle tanınan atomik, atomik olmasından başka bir garanti vermez.                                     |
| acquire          |Bu sabitle tanınan atomik okunmadan, hiçbir okuma veya yazma işlemi olmayacaktır.                          |
| release          |Bu sabitle tanınan atomik yazılmadan, hiçbir okuma veya yazma işlemi olmayacaktır.                         |
| acq_rel          |Bu sabit bir acquire&release kombosudur.                                                                   |
| seq_cst          |Tüm thread’ler için **tek bir global atomik sıra** (total order) oluşturur. En güçlü ve en pahalı modeldir.|

**Kaynaklar:**
- [Standard] C++17 standard – atomics bölümü (özellikle memory_order).  
- [Makale] cppreference.com – `std::atomic` ve memory order sayfaları.  



4.2 Memory Barrier / Fence Şeması
---------------------------------
Memory barrier (fence), derleyicinin ve/veya işlemcinin bellek erişimlerini yeniden sıralamasını (reordering) engelleyen bir senkronizasyon noktasıdır. Amaç, farklı thread’lerde yapılan bellek işlemlerinin **görünürlük ve sıralama ilişkisini kesin olarak tanımlamaktır.** Fence tek başına atomiklik sağlamaz; sadece **sıralama garantisi** verir.

   CPU 0                         CPU 1
---------                     ----------
Store A                        Load B
Store B                        Load A

   |                                |
   |--- fence / barrier ----------->|
   v                                v

Kendi notun için basit bir “önce / sonra” tablosu:

| Fence'den önce             | Fence sonrası beklenen       |
|----------------------------|------------------------------|
|Store A - Store B           |Load A - LOAD B               |



====================================================
5) OS TEMELLERİ: USER / KERNEL / SYSCALL
====================================================

5.1 Ring / Privilege Levels
---------------------------

Basitleştirilmiş model:

+-------------------------------------------+
| Ring 3 – User Mode                        |
| (uygulamalar, C++ programın)              |
+---------------------+---------------------+
                      |
                      v
+-------------------------------------------+
| Ring 0 – Kernel Mode                      |
| (OS kernel, driverlar, scheduler, MMU)    |
+-------------------------------------------+

**Kaynaklar:**
- [Kitap] Tanenbaum & Bos – *Modern Operating Systems*, giriş + process management bölümleri.  
- [Doküman] Intel SDM, “Protection Rings / Privilege Levels” bölümü. :contentReference[oaicite:13]{index=13}  



5.2 System Call Akışı (Yüksek Seviye)
-------------------------------------

User space:

    C++ kodu:
    write(fd, buf, len)

          |
          v
    +-----------------+
    | libc / glibc    |
    +--------+--------+
             |
             v
    +-----------------+
    |  syscall gate   |
    +--------+--------+
             |
             v
Kernel space:

    +----------------------+
    |  sys_write handler   |
    +----------------------+
             |
             v
        Donanım / I/O

**Kaynaklar:**
- [Araç] `strace` man sayfası, örnek syscalls.  
- [Makale] Linux man pages: `man 2 write`, `man 2 read`.  



5.3 Interrupt & Timer
---------------------

          +--------------------+
          |    Donanım (NIC)   |
          +---------+----------+
                    |
                  IRQ Line
                    |
                    v
           +--------+---------+
           |  Interrupt Ctrl  |
           +--------+---------+
                    |
                    v
           +--------+---------+
           |   CPU  (IDT)     |
           +--------+---------+
                    |
                    v
           +------------------+
           |  ISR / Handler   |
           +------------------+

Timer özelinde:

- Periyodik timer interrupt → scheduler’ı tetikler (context switch, accounting, vs.)

**Kaynaklar:**
- [Kitap] *Modern Operating Systems*, interrupts & I/O bölümü.  
- [Doküman] OSDev Wiki – *Interrupts* ve *PIC / APIC* sayfaları.  



====================================================
6) PROCESS, THREAD, CONTEXT SWITCH
====================================================

6.1 Process Adres Alanı Layout
------------------------------

Tipik 64-bit Linux süreci (yüksekten aşağıya):

0xFFFFFFFFFFFFFFFF  +-----------------------+
                    |       Kernel space    |
                    +-----------------------+
                    |        (gap)         |
                    +-----------------------+
                    |        stack         |  (büyüyen ↓)
                    +-----------------------+
                    |        heap          |  (büyüyen ↑)
                    +-----------------------+
                    |   .bss (zero init)   |
                    +-----------------------+
                    |   .data (global var) |
                    +-----------------------+
                    | .rodata (const)      |
                    +-----------------------+
                    |  .text (code)        |
0x0000000000400000  +-----------------------+

Bu layout için tablo:

| Bölge   | Paylaşımlı mı? | Sıfırlı mı? | Not |
|---------|----------------|------------|-----|
| .text   |                |            |     |
| .rodata |                |            |     |
| .data   |                |            |     |
| .bss    |                |            |     |
| heap    |                |            |     |
| stack   |                |            |     |

**Kaynaklar:**
- [Kitap] *Linkers and Loaders* (Levine) – process image bölümü.  
- [Makale] Linux `proc` dokümantasyonu, `man proc` (maps).  



6.2 Thread Nedir? (Aynı Process İçinde)
---------------------------------------

+----------------------------------------------+
|              Process: P                      |
|  +----------+   +----------+   +----------+  |
|  | Thread 1 |   | Thread 2 |   | Thread 3 |  |
|  +----+-----+   +----+-----+   +----+-----+  |
|       |              |              |        |
|       +--------------+--------------+        |
|               Ortak adres alanı             |
+----------------------------------------------+

**Kaynaklar:**
- [Kitap] Tanenbaum – *Modern Operating Systems*, threads bölümü.  
- [Makale] POSIX Threads Programming (Lawrence Livermore guide).  



6.3 Context Switch Akışı
------------------------

Zaman çizgisi (tek core):

Time →
   [Thread A running]----timer IRQ---->[Save A ctx][Load B ctx]----[Thread B running]

Basit şema:

+-----------------------------+
|      CPU Registers          |
+---------------+-------------+
                |
      +---------+---------+
      |                   |
+-----v------+     +------v------+
| Thread A   |     | Thread B    |
| saved ctx  |     | saved ctx   |
+------------+     +-------------+

**Kaynaklar:**
- [Kitap] *Modern Operating Systems*, context switching bölümü.  
- [Makale] Linux Kernel Docs – `sched` / task struct / context switch bölümleri.  



====================================================
7) SCHEDULER: CFS + REAL-TIME
====================================================

7.1 CFS Runqueue & Red-Black Tree
---------------------------------

Runnable tasks:

          +-------------------------------+
          |  CFS runqueue (RB tree)      |
          +-------------------------------+
          |     vruntime key             |
          +-------------------------------+
                     |
       +-------------+-------------+
       |             |             |
   +---v---+     +---v---+     +---v---+
   |  T1   |     |  T2   |     |  T3   |
   |v=10   |     |v=20   |     |v=35   |
   +-------+     +-------+     +-------+

Scheduler her seferinde “en küçük vruntime” olan nodu seçer.

Basit CFS özeti için kendi tablon:

| Kavram      | Not (kendin yaz)       |
|-------------|------------------------|
| vruntime    |                        |
| weight      |                        |
| nice        |                        |

**Kaynaklar:**
- [Docs] Linux kernel docs – `sched-design-CFS.rst`. :contentReference[oaicite:14]{index=14}  
- [Makale] Ubuntu / SUSE / openSUSE tuning docs – CFS & vruntime açıklamaları. :contentReference[oaicite:15]{index=15}  
- [Blog] “Inside the Linux 2.6 Completely Fair Scheduler” (IBM Developer). :contentReference[oaicite:16]{index=16}  



7.2 Real-Time Scheduler’lar (FIFO / RR / DEADLINE)
--------------------------------------------------

Basit sınıflandırma tablosu:

| Policy        | Preempt? | Time slice? | Tipik kullanım        |
|---------------|----------|------------|------------------------|
| SCHED_OTHER   |          |            |                        |
| SCHED_FIFO    |          |            |                        |
| SCHED_RR      |          |            |                        |
| SCHED_DEADLINE|          |            |                        |

**Kaynaklar:**
- [Docs] `man 7 sched` (policy açıklamaları).  
- [Docs] Ubuntu Real-Time / PREEMPT_RT dokümantasyonu (scheduler overview). :contentReference[oaicite:17]{index=17}  



====================================================
8) CONCURRENCY PRIMITIFLERİ
====================================================

8.1 Mutex – ASCII Şema
-----------------------

Thread 1:                    Thread 2:

lock(m)                      lock(m)
  |                            |
  v                            v
[   CRITICAL SECTION   ]    (bekle)
  |
  v
unlock(m)                    (sonra lock alır)

Basit durum tablosu:

| Durum                 | Açıklama (kendin yaz) |
|-----------------------|----------------------|
| unlocked              |                      |
| locked (owner = T1)   |                      |
| contended (T2, T3...) |                      |

**Kaynaklar:**
- [Kitap] Butenhof – *Programming with POSIX Threads*, mutex chapters.  
- [Makale] cppreference – `std::mutex` / `std::unique_lock`.  



8.2 Spinlock
------------

Pseudo-code:

while (lock.test_and_set(std::memory_order_acquire)) {
    // spin
}

unlock:
lock.clear(std::memory_order_release);

ASCII:

CPU core:
   +------------------------+
   | spin, spin, spin ...   |
   +------------------------+

**Kaynaklar:**
- [Kitap] *Linux Kernel Development* (Love), spinlock bölümü.  
- [Docs] Linux kernel locking documentation.  



8.3 Condition Variable
----------------------

Sync pattern:

Thread A (waiter)                Thread B (signaller)
--------------------             ---------------------
lock(m)                           lock(m)
while (!ready)                    ready = true
    cv.wait(m)                    cv.notify_one()
...                               unlock(m)
unlock(m)

ASCII akış:

      +-------------+
      |   wait()    |
      +------+------+ 
             |
             v
        [ uyku / blok ]
             ^
             |
      +------+------+
      | notify_one |
      +-------------+

**Kaynaklar:**
- [Makale] cppreference – `std::condition_variable`.  
- [Kitap] Butenhof – condition variables bölümü.  



====================================================
9) PERFORMANS TUZAKLARI
====================================================

9.1 False Sharing
-----------------

Struct örneği (aynı cache line):

+-------------------------------+
|   x (core 0 yazar)            |
+-------------------------------+
|   y (core 1 yazar)            |
+-------------------------------+
   ^ aynı 64B line

Core 0: sürekli x++  
Core 1: sürekli y++

Padding’li versiyon için tablo:

| Versiyon         | Field layout           | Beklenen etki |
|------------------|------------------------|---------------|
| packed struct    | x,y aynı lifte         |               |
| padded struct    | x, boşluk, y ayrı line |               |

**Kaynaklar:**
- [Makale] “False sharing” blog yazıları (Mechanical Sympathy vb.).  
- [Not] Agner Fog – cache & memory allocation bölümleri. :contentReference[oaicite:18]{index=18}  



9.2 Priority Inversion
----------------------

Üç thread senaryosu:

  Low (L)   -> lock(m) -> uzun sürer
  High (H)  -> lock(m) -> bekler
  Medium(M) -> CPU’yu yer, L çalışamaz

Zaman çizgisi:

Time →
 L:  [lock(m) --- çalış ---]------unlock
 H:            [wait(m)----------]----run
 M:        [run][run][run][run]...

**Kaynaklar:**
- [Kitap] Real-time systems kitapları (Liu vb.), priority inversion bölümü.  
- [Makale] Mars Pathfinder priority inversion vakası.  



====================================================
10) ÖLÇÜM, PROFİL VE KENDİ DENEYLERİN
====================================================

10.1 Zaman Ölçümü
-----------------

rdtsc tabanlı basit şema:

+-------------+      +-------------+
|  read TSC   |----->|  read TSC   |
+------+------+      +------+------+
       |                     ^
      Kod                    |
       v                     |
   (ölçülecek)          cycles = T2-T1

Tablo (kendin doldur):

| Ölçüm aracı | Avantaj | Dezavantaj |
|------------|---------|-----------|
| rdtsc      |         |           |
| chrono     |         |           |
| perf       |         |           |


10.2 Cache Deneyi (Stride Test) – Şema
--------------------------------------

Array boyu: N  
Stride: s

for (i = 0; i < N; i += s)
    sum += a[i];

Çizim:

+----+----+----+----+----+----+----+----+
| 0  | 1  | 2  | 3  | 4  | 5  | 6  | 7  |
+----+----+----+----+----+----+----+----+
  ^       ^       ^       ^       ^
  |       |       |       |       |
 stride = 2  -> indexler

**Kaynaklar:**
- [Araç] `perf`, `valgrind --tool=cachegrind`, Intel VTune, vs. :contentReference[oaicite:19]{index=19}  



10.3 CFS Gözlem Deneyi
----------------------

Araç fikri (kendin komut yaz):

- `top` / `htop` / `ps` / `perf` + `taskset` / `chrt`

ASCII:

+-------------------------------+
|  taskset / chrt / nice        |
+-------------------------------+
            |
            v
+-------------------------------+
|   CFS / RT scheduler          |
+-------------------------------+
            |
            v
+-------------------------------+
|     Farklı vruntime akışı     |
+-------------------------------+

**Kaynaklar:**
- [Docs] `man taskset`, `man chrt`, `man nice`.  
- [Makale] CFS tuning dokümantasyonları. :contentReference[oaicite:20]{index=20}  

