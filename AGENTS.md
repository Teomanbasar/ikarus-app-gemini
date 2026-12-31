# IKARUS uygulaması, deneme kopyası

- Ana depolara (`Teomanbasar/ikarus-motor`, `Teomanbasar/ikarus-app`) push, PR ya da yorum gönderme; okuyabilirsin.
- Yalnız `ikarus-app-gemini` ve `ikarus-motor-gemini` içinde, kendi dalında çalış ve PR aç; birleştirmeyi Teoman yapar.
- GitHub Actions, Telegram ya da dış hizmet bağlama. Sayfayı (GitHub Pages) Teoman açar; `main` dalı yayımlanır, bu yüzden değişiklik ancak PR birleşince görünür. Anahtar ya da şifre isteme.
- `data/sonuclar.json` ilk hâliyle bizim 31 Aralık taramamızdır. Kendi sisteminin sonucunu göstereceksen aynı biçimde, hesaptan üret; rakam uydurma. Sayfada verinin tarihini ve hangi kuraldan geldiğini yaz. Yerelde açmak için: `python3 -m http.server`
- `index.html` değişince `sw.js` içindeki sürümü bir artır.
- Kural ve test ayrıntısı `ikarus-motor-gemini` deposunda: `OZET.md` ve `AGENTS.md`. Sade Türkçe yaz.
- Bu depo herkese açık olabilir: şifre, kişisel bilgi ya da Teoman'ın hisselerini yazma.
- Üstteki DENEME şeridini kaldırma. `ikgemini_` kayıt ön ekini ve `ikdeneme-gemini-` önbellek adını koru; ana uygulama aynı adres altında olduğu için `ik_` ile başlayan kayıtlara dokunma.
