# California House Pricing

Bu proje, California Housing verisiyle konut fiyatlarını tahmin etmeyi amaçlayan bir veri bilimi çalışmasıdır. Analiz ve modelleme ağırlıklı olarak notebook üzerinden yapılmıştır.

**Veri**
Beklenen dosya: `data/raw/housing.csv`
Not: `data/` klasörü `.gitignore` içinde hariç tuttum.

**Kurulum**
`python -m venv venv`
`source venv/bin/activate` (Windows: `venv\Scripts\activate`)
`pip install pandas numpy matplotlib scikit-learn jupyter`

**Kullanım**
Notebook: `jupyter lab` veya `jupyter notebook`
Ana çalışma dosyası: `notebooks/` klasöründeki keşif notebook'u
**Proje Yapısı**
`data/raw/` ham veri
`data/processed/` işlenmiş veri çıktıları
`notebooks/` keşif ve modelleme
`src/` yardımcı modüller (ön işleme vb.)
`main.py` başlangıç noktası
**Notlar**
CatBoost gibi modeller çalıştırıldıysa `notebooks/catboost_info/` klasörü otomatik üretilebilir.
