[English](USAGE.md) · **Türkçe**

# session-cleanup nasıl kullanılır

Bu beceri, bir ajan oturumunda oluşan geçici dosyaları ve debug kodlarını listeler, onayladıklarını çöpe taşır.

## 1. Kur (bir kere)
Claude Code için en kısa yol [README](README.tr.md#kurulum)'deki tek satırlık komuttur. Elle kurmak istersen `SKILL.md` dosyasını `session-cleanup` adlı bir klasöre koy ve klasörü aracın beceri dizinine kopyala.

- **Claude Code, tüm projeler:** `~/.claude/skills/session-cleanup/SKILL.md`
- **Claude Code, tek proje:** `<proje>/.claude/skills/session-cleanup/SKILL.md`
- **Codex, OpenCode, Gemini CLI, Antigravity:** Beceri klasörünün yerini aracın güncel belgesinden kontrol et. Beceri desteği yoksa `SKILL.md`'nin baştaki `---` bloğu dışındaki metnini aracın talimat dosyasına yapıştır.
- **Web sohbetleri (claude.ai, ChatGPT, Gemini):** Ajan bilgisayarındaki dosyalara erişemiyorsa yalnızca aday listesi verebilir, silmeyi sen yaparsın.

## 2. Kalıcı kuralı ekle (önerilir)
Temizliği her seferinde hatırlamak zorunda kalmaman için bu metni talimat dosyana ekle:

```
## Geçici dosyalar
- Geçici, deneme, indirilen ve ara dosyaları .scratch/ klasörüne yaz.
- Nihai çıktıları projedeki asıl yerine koy.
- Geçici dosya bırakan bir iş tamamlandığında, ben istemeden session-cleanup becerisiyle temizlik adaylarını kısaca öner. Onayım olmadan hiçbir şeyi silme.
```

- **Claude Code:** `CLAUDE.md` (tüm projeler için `~/.claude/CLAUDE.md`)
- **Codex ve OpenCode:** `AGENTS.md`
- **Gemini CLI:** `GEMINI.md`

Git kullanan projelerde `.gitignore` dosyasına şunları ekle:

```
.scratch/
.session-trash/
```

Ajan bu kuralı ara sıra atlayabilir. O zaman "temizlik yap" demen yeterli.

## 3. Kullan
"temizlik yap", "oturumu toparla" ya da "rapor hazır, gerisini sil" de. Claude Code'da `/session-cleanup` da yazabilirsin.

Ajan en fazla beş gruplu, numaralı bir liste gösterir:

1. **Silinecek:** Bu oturumda oluştuğu kesin olan artıklar.
2. **Kod içi temizlik:** Debug satırları ve yoruma alınmış kod gibi kalıntılar.
3. **Süreçler ve git kalemleri:** Açık kalan sunucular, stash'ler, worktree'ler, deneme dalları.
4. **Emin değilim:** Kime ait olduğu ya da gerekip gerekmediği belirsiz olanlar.
5. **Önceki oturumlardan:** Eski işlerin `.scratch/` içinde bıraktığı klasörler, tarihi ve işin adıyla.

Yanıt örnekleri:
- "uygula": 1. grubu ve kod temizliğini yapar.
- "2, 5 ve 7": Yalnızca o numaraları işler.
- "yalnızca kod": Dosyalara dokunmaz.
- "vazgeç": Hiçbir şey yapmaz.

3., 4. ve 5. gruptakiler, sen numarasını söylemedikçe olduğu gibi kalır.

## 4. Geri al
Dosyalar sistem çöpüne, çöp komutu yoksa projedeki `.session-trash/` klasörüne gider. Oradan geri alabilirsin. Çöpü ajan boşaltmaz; disk alanı sen boşaltınca açılır.

## 5. İpuçları
- Temizliği commit'ten hemen önce yaptır.
- Temizliği işi yapan oturumda iste. Yeni bir oturum yalnızca `.scratch/` içindeki iş klasörlerinin `SESSION.md` kaydında yazanı bilir; kaydı olmayan dosyalar "Emin değilim" grubuna düşer.
- Hep kalmasını istediğin klasörü talimat dosyana yaz: "`veri/ham/` klasörüne dokunma."
