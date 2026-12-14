# FitJeton Keepwarm

Supabase'de ilk istek gecikmesini azaltmak için her beş dakikada bir Auth sağlık uç noktasına ve `app_release_gate` tablosuna birer GET isteği gönderir. Tablo yalnızca Android ve iOS sürüm ayarlarını içerir ve `anon` rolüyle okunabilir. Sorgu yalnızca bir satırın `platform` alanını ister.

1. **Settings → Secrets and variables → Actions → New repository secret** bölümünden `SUPABASE_URL` ve `SUPABASE_ANON_KEY` değerlerini ayrı ayrı ekleyin. İkinci değer Supabase'in `anon` anahtarıdır.
2. **Actions → Supabase Keepwarm → Run workflow** yolundan varsayılan dalda elle başlatın.
3. Çalıştırma sayfasında **keepwarm → Ping Supabase** adımını açın. Logda her istek için HTTP kodu ve geçen süre (saniye) yer alır. İstek hataları da aynı adımda görünür.

GitHub yoğunlukta zamanlanmış çalıştırmaları geciktirebilir. Public depolarda 60 gün etkinlik olmazsa zamanlama devre dışı kalır. [GitHub Actions zamanlama kuralları](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule)
