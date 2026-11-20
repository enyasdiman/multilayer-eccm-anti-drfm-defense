# Proje Raporu 03: Çok Katmanlı ECCM ve Anti-DRFM Akıllı Radar Savunması

## 1. Geliştirme Amacı ve Problem Tanımı
DRFM tabanlı karıştırıcılar radar darbesini birebir kopyaladığı için klasik CFAR dedektörlerini kolayca kandırır. Bu proje, "Kendi ürettiğimiz DRFM saldırılarını bir radar nasıl yakalar ve bastırır?" sorusuna 3 ortogonal savunma katmanıyla çözüm üretir.

## 2. Repo İçeriği ve 3 ECCM Savunma Katmanı
1. **Katman 1 — Sinyal Seviyesi Dalgaformu Çevikliği (`src/aegis_eccm/waveform_agility.py`):**
   - Darbeden darbeye ortogonal Up-Chirp / Down-Chirp ve alt-bant atlaması uygular. 1-PRI gecikmeli DRFM tekrarlayıcısı bir önceki darbeyi yayınladığı için yeni darbenin eşleşik filtresinde yüksek oranda bastırılır.
2. **Katman 2 — DRFM Mikro-İmza / Parmak İzi Dedektörü (`src/aegis_eccm/drfm_fingerprint.py`):**
   - Alınan darbeyi de-chirp ederek kuantalama harmoniklerini (ters SFDR), spektral düzlüğü, zarf varyasyonunu ve faz jitter özniteliklerini çıkarır; standardize Fisher LDA ile gerçek yankı vs. DRFM ayrımı yapar ve ROC/AUC üretir.
3. **Katman 3 — Kinematik Tutarlılıklı Kalman İzleyici (`src/aegis_eccm/kinematic_tracker.py`):**
   - Çok adımlı $|dR/dt - v_{	ext{Doppler}}|$ tutarlılık monitörü ve Mahalanobis geçidi ile koordine edilmemiş RGPO/VGPO saldırılarını yakalar; bozulmuş kanalı dışlayıp yalnızca güvenilir kanaldan güncelleme yapar.

## 3. Ölçülen Performans Sonuçları
- **Dalgaformu Çevikliği:** Sabit LFM `SJR = -12.0 dB` → Çevik ECCM `SJR = +14.3 dB` (**+26.3 dB bastırma kazancı**).
- **DRFM Parmak İzi (SNR = 18 dB):** 1-bit, 2-bit ve 4-bit DRFM için **`AUC = 1.000`**; 8-bit DRFM'de termal gürültü sınırı nedeniyle **`AUC = 0.670`**.
- **Kinematik Kalman vs. +800 m Parabolik RGPO:** Korumasız izleme hatası `RMS = 251.3 m` → **ECCM Kalman `RMS = 1.4 m`**.
