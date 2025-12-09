# False Sharing on Stack

## 1. Genel Tanım

False sharing, iki farklı thread'in **aynı cache line içindeki farklı
değişkenlere** yazması sonucu oluşan performans problemidir.

Stack değişkenleri normalde thread'e özeldir. Ancak **adresleri başka
thread'lere sızarsa**, false sharing mümkündür.

------------------------------------------------------------------------

## 2. Normal Durum: Stack Thread'e Özeldir

``` cpp
void worker() {
    int x;
    int y;
}
```

    Thread A Stack: [ x | y | ... ]
    Thread B Stack: [ a | b | ... ]

-   İki stack fiziksel olarak farklı bellek bölgelerindedir.
-   Aynı cache line'a düşmezler.
-   **False sharing oluşmaz.**

------------------------------------------------------------------------

## 3. Tehlikeli Durum: Stack Adresinin Paylaşılması

``` cpp
int* shared_ptr;

void threadA() {
    int x = 0;
    shared_ptr = &x;   // ❌ Stack adresi dışarı sızdı
    while (true) x++;
}

void threadB() {
    while (true) (*shared_ptr)++;
}
```

    Cache Line:
    +---------------------------------------+
    |  x (Thread A stack) | other data ...  |
    +---------------------------------------+

-   Thread B artık Thread A'nın stack'indeki veriye yazıyor.
-   Cache line sürekli invalidate edilir.
-   Bu teknik olarak **false sharing + data race** üretir.

------------------------------------------------------------------------

## 4. Dolaylı Stack False Sharing (Struct Pointer)

``` cpp
struct Data {
    int a;
    int b;
};

void threadA(Data* p) {
    while (true) p->a++;
}

void threadB(Data* p) {
    while (true) p->b++;
}
```

    Cache Line (64 byte):
    +---------------------------------+
    | a | b | padding ...             |
    +---------------------------------+

-   a ve b aynı cache line içinde.
-   Thread'ler farklı alana yazsa bile cache çarpışması olur.

------------------------------------------------------------------------

## 5. Çözüm

``` cpp
struct alignas(64) Data {
    int a;
    char pad[60];
    int b;
};
```

veya ayrı nesneler:

``` cpp
alignas(64) int a;
alignas(64) int b;
```

------------------------------------------------------------------------

## 6. Kısa Özet

  Senaryo                         False Sharing
  ------------------------------- ---------------
  Thread'e özel stack             ❌
  Stack adresi paylaşılırsa       ✅
  Struct pointer ile ortak alan   ✅
  alignas uygulanırsa             ❌

------------------------------------------------------------------------

## Referanslar

-   Intel SDM -- Cache Coherence
-   Ulrich Drepper -- Memory
-   Herb Sutter -- False Sharing Explained
