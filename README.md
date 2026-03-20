# Türkçe Küfür Listesi

Türkçe küfür, hakaret ve argo kelimelerin açık kaynak listesi.

## Kullanım

`karaliste.txt` dosyasını uygulamanıza dahil edebilirsiniz.

- `#` ile başlayan satırlar yorum satırıdır
- Her kelime ayrı satırdadır
- Küçük harf kullanılmıştır

## C# Örnek Kullanım

```csharp
string icerik = await httpClient.GetStringAsync("RAW_URL_BURAYA");
string[] satirlar = icerik.Split(new char[]{'\n','\r'}, StringSplitOptions.RemoveEmptyEntries);
foreach (string satir in satirlar)
{
    string kelime = satir.Trim().ToLower();
    if (!string.IsNullOrEmpty(kelime) && !kelime.StartsWith("#"))
        kufurListesi.Add(kelime);
}
```
