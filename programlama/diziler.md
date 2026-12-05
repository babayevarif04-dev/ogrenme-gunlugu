# C# Programlama Dilinde Diziler (Arrays)

## Nerede karşılaştım?

Sakarya Üniversitesi Bilgisayar Mühendisliği bölümünde
Bilgisayar Mühendisliğine Giriş dersi kapsamında
kişisel araştırmalarım sırasında C# programlama dilinde
diziler konusuyla karşılaştım.

## Ne öğrendim?

Dizilerin aynı veri türündeki birden fazla değeri tek
bir değişken altında saklamamızı sağladığını öğrendim.

C# dilinde diziler oluşturulurken int[], string[] gibi
veri türleri kullanılabilir. Dizilerde indeks numaraları
0'dan başlar. Length özelliği dizinin eleman sayısını
öğrenmemizi sağlar.

## Örnek

int[] notlar = { 70, 85, 90, 65, 100 };

for (int i = 0; i < notlar.Length; i++)
{
    Console.WriteLine(notlar[i]);
}

## Kaynak

[Microsoft Learn - C# Diziler](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/arrays)
