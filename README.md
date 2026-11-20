# 03 — Multi-Layer ECCM & Smart Anti-DRFM Radar Defense

**Pulse-to-Pulse Waveform Agility (+26.3 dB Suppression), DRFM Quantization/Spur Fingerprinting (ROC/AUC) & Kinematic Kalman Anti-RGPO Tracker**

Bu proje, faz tutarlı DRFM aldatma saldırılarını (tekrarlayıcı sahte hedef, RGPO, VGPO) 3 bağımsız savunma katmanıyla (Sinyal Seviyesi + Mikro-İmza / Makine Öğrenmesi + Kinematik İzleme) tespit edip etkisiz hale getiren bir **Karşı-Karşı Tedbir (ECCM)** radar mimarisidir.

## Görsel Çıktı
![ECCM Defense Dashboard](assets/phase3_eccm_defense_dashboard.png)

## Hızlı Başlangıç
```powershell
pip install -r requirements.txt
python -m unittest discover -s tests -v
python demo.py
```

## Detaylı Mühendislik Raporu
Katmanlı savunma matematiği ve ROC/RMS ölçüm tabloları için bkz: [docs/PROJECT_REPORT.md](docs/PROJECT_REPORT.md).
