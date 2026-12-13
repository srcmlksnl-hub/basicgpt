# Basic GPT

Gemini ve Groq ile çalışan, tek dosyalık, hafif bir yapay zekâ sohbet uygulaması. Telefonda ve masaüstü tarayıcıda çalışır, kurulum ya da derleme gerektirmez.

## Özellikler

- Gemini ve Groq arasında geçiş
- Sohbet geçmişi (yeni sohbet, tek tek silme)
- Sesle yazma (Türkçe) ve "Hey Basic" ile sesli uyandırma
- Hazır asistanlar: çevirmen, özetleyici, kod yardımcısı, yazım denetimi
- API anahtarları yalnızca kullanıcının cihazında saklanır, depoda anahtar yoktur

## Kullanım

1. `index.html` dosyasını tarayıcıda aç (ya da GitHub Pages ile yayınla).
2. **Ayarlar**'a gir ve kendi anahtarını yapıştır:
   - Gemini: https://aistudio.google.com/apikey
   - Groq: https://console.groq.com/keys
3. Üstteki seçiciden sağlayıcıyı seç ve yazmaya başla.

Sesli özellikler Chrome tabanlı tarayıcılarda çalışır.

## GitHub Pages ile yayınlama

Depo ayarlarında **Settings → Pages → Branch: main / root** seç. Birkaç dakika sonra uygulama `https://KULLANICI.github.io/DEPO/` adresinde açılır.

## Gizlilik

Mesajlar doğrudan seçtiğin sağlayıcının API'sine gider. Sohbetler ve anahtarlar tarayıcının `localStorage` alanında tutulur, başka bir sunucuya gönderilmez.

## Lisans

MIT
