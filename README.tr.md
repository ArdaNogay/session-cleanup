[English](README.md) · **Türkçe**

# session-cleanup

Yapay zekâ ajanlarıyla çalışırken geride kalan geçici dosyaları ve debug kodlarını bulan, onayını alıp toparlayan bir beceri (skill).

Bir ajanla kod yazarken ya da araştırma yaparken deneme betikleri, loglar, indirilen PDF'ler, eski taslaklar ve unutulmuş `console.log` satırları birikir. Her oturumun sonunda bunları tek tek tarif etmek yerine "temizlik yap" demen yeterli.

## Ne yapar?
1. Oturumdan neyin kalması gerektiğini belirler: kod, rapor, veri.
2. Geçici dosyaları, yedekleri, ara verileri ve debug kodlarını arar.
3. Bulduklarını nedenleriyle birlikte numaralı bir liste halinde gösterir.
4. Yalnızca onayladıklarını temizler ve sonucu özetler.

Örnek liste:

```
Silinecek
  1. debug_api.py          2 KB    tek seferlik deneme betiği
  2. .scratch/makale.pdf   4 MB    kaynakçada bağlantısı var

Kod içi temizlik
  3. src/api.ts:42                 debug için eklenen console.log

Emin değilim
  4. notlar.md             1 KB    kimin oluşturduğu belli değil
```

Beceri İngilizce yazıldı, ama ajana senin dilinde yanıt vermesi söyleniyor.

## Güvenlik kuralları
Bunlar ajana verilen talimatlardır, teknik bir kilit değildir. Onaylamadan önce listeyi oku.

- Sen listeyi onaylamadan hiçbir şey silinmez.
- Dosyalar kalıcı silinmez, çöpe taşınır.
- Kaynağı belirsiz dosyalar ayrı listelenir, sen seçmedikçe kalır.
- `.env` dosyalarına, anahtarlara, veritabanlarına ve ayarlara dokunulmaz.
- Commit edilmemiş işini silebilecek git komutları kullanılmaz.

## Kurulum
**Claude Code** (macOS ve Linux):

```bash
git clone https://github.com/ArdaNogay/session-cleanup.git ~/.claude/skills/session-cleanup
```

Yeni bir oturum aç ve iş bitince "temizlik yap" de ya da `/session-cleanup` yaz.

Güncellemek için:

```bash
git -C ~/.claude/skills/session-cleanup pull
```

**Codex, OpenCode, Gemini CLI ve diğerleri:** Beceri, araca özel bir komuta bağlı değildir. Kurulum adımları [KULLANIM.md](KULLANIM.md) dosyasında.

Ajanın temizliği sen istemeden önermesi için [kalıcı kuralı](KULLANIM.md#2-kalıcı-kuralı-ekle-önerilir) da ekle.

## Dosyalar
- [SKILL.md](SKILL.md): ajanın okuduğu talimatlar
- [KULLANIM.md](KULLANIM.md): kurulum, kullanım ve geri alma rehberi
- [README.md](README.md) ve [USAGE.md](USAGE.md): aynı belgelerin İngilizcesi
