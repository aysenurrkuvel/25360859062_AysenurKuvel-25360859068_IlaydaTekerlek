# Isıl Deneyler Laboratuvar Simülasyonu
## Öğrencilerin Bilgileri

- **Üniversite:** Bursa Teknik Üniversitesi
- **Bölüm:** Bilgisayar Mühendisliği
- **Ders:** Algoritmalar ve Programlama
- **Proje:** Isıl Deneyler Laboratuvar Simülasyonu
- **Hazırlayanlar:** Ayşenur Kuvel – İlayda Tekerlek
- **Öğrenci Numaraları:** 25360859062 – 25360859068
- **Dönem:** 2026-2027 Güz

## Proje Hakkında

Bu proje, Bursa Teknik Üniversitesi Bilgisayar Mühendisliği Bölümü Algoritmalar ve Programlama dersi kapsamında C programlama diliyle hazırlanmıştır.

Program, bir malzeme mühendisinin sekiz farklı malzeme üzerinde ısıl deneyler yapmasını sağlayan konsol tabanlı bir simülasyondur. Kullanıcı menüden yapmak istediği deneyi seçer ve gerekli değerleri girer. Program, girilen değerlere göre sekiz malzemenin tamamı için hesaplama yaparak sonuçları ekrana yazdırır.

## Programın Çalışma Şekli

Program başladığında mühendis bilgileri ve laboratuvar sicil numarası alınır. Daha sonra dokuz farklı deneyin bulunduğu menü ekrana gelir.

Kullanıcı bir deney seçtikten sonra o deneye ait gerekli değerleri girer. Hesaplamalar her malzeme için ayrı ayrı yapılır. Sonuçlar ekrana yazdırıldıktan sonra en yüksek ve en düşük sonucu veren malzemeler de gösterilir.

Bir deney tamamlandığında tekrar menüye dönülür. Kullanıcı 0 seçeneğini seçerek programı bitirebilir. Program kapanırken o oturumda toplam kaç deney yapıldığı gösterilir.

## Programda Bulunan Deneyler

Programda aşağıdaki dokuz deney bulunmaktadır:

1. Isı Miktarı Deneyi
2. Sıcaklık Değişimi Deneyi
3. Kütle Ölçüm Deneyi
4. Isı Sığası Deneyi
5. Boyca Uzama Deneyi
6. Hacimce Genleşme Deneyi
7. Isı İletimi Deneyi
8. Isıtıcı Süresi Deneyi
9. Isıl Denge (Kalorimetre) Deneyi

## Kullanılan Malzemeler

Hesaplamalar sekiz farklı malzeme için yapılmaktadır:

- Alüminyum
- Bakır
- Demir
- Gümüş
- Altın
- Kurşun
- Titanyum
- Cam

Malzemelerin fiziksel özellikleri ayrı dizilerde tutulmuştur. Suyun özgül ısı değeri ise `#define` kullanılarak sabit olarak tanımlanmıştır.

## Kodda Kullanılan Yapılar

Projeyi hazırlarken C dilinde öğrendiğimiz temel konulardan yararlandım.

**Diziler:** Malzeme isimleri ve malzemelerin fiziksel özellikleri ayrı dizilerde tutulmuştur. Aynı indiste bulunan değerler aynı malzemeye aittir.

**Fonksiyonlar:** Her deneyin hesaplaması ayrı bir fonksiyonda yapılmıştır. En yüksek ve en düşük sonuçları bulmak için ayrıca `enBuyukEnKucuk()` isimli ortak bir fonksiyon kullanılmıştır.

**Pointer:** Dizi elemanlarına erişirken pointer aritmetiği kullanılmıştır. Örneğin `*(ozgul_isi + i)` ifadesiyle dizinin elemanlarına ulaşılmıştır.

**Dinamik Bellek:** Her deneyin sonuçlarını saklamak için `malloc()` ile bellek ayrılmıştır. Bellek ayırma işleminin başarılı olup olmadığı kontrol edilmiştir. İşlem bittikten sonra `free()` ile ayrılan bellek serbest bırakılmıştır.

**Döngüler ve Koşullu İfadeler:** Malzemeler üzerinde işlem yapmak için `for`, menünün tekrar gösterilmesi için `do-while` döngüsü kullanılmıştır. Deney seçimlerinde `switch-case`, giriş kontrollerinde ise `if-else` yapılarından yararlanılmıştır.

**Ternary Operatör:** Negatif girilebilen kütle, uzunluk, alan, hacim, kalınlık ve güç değerlerini pozitif değere çevirmek için ternary operatör kullanılmıştır.

## Girdi Kontrolleri

Programda hatalı girişlerin hesaplamaları etkilememesi için bazı kontroller bulunmaktadır. Sıfıra bölmeye neden olabilecek değerlerde kullanıcı uyarılır ve yeniden değer girmesi istenir. Isıtıcı deneyinde negatif sıcaklık artışı kabul edilmez. Menüde geçersiz bir seçim yapıldığında da kullanıcıya uyarı verilir.

## Kullanılan Kütüphaneler

- `stdio.h`
- `stdlib.h`


