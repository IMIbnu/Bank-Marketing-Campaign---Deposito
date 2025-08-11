# Bank Marketing Campaign - Deposito Prediction

## Background
Proyek ini bertujuan untuk memprediksi apakah seorang nasabah akan membuka deposito berjangka berdasarkan data kampanye pemasaran bank. Analisis dilakukan menggunakan model **LightGBM** yang telah dilakukan tuning hyperparameter.

## Tujuan
- Mengidentifikasi faktor-faktor yang mempengaruhi keputusan nasabah untuk membuka deposito.
- Mengembangkan model machine learning dengan performa optimal untuk membantu tim marketing melakukan targeting yang lebih efektif.

## Dataset
Dataset: `data_bank_marketing_campaign.csv`  

**Deskripsi Kolom Utama:**
- `age`: Usia nasabah.
- `job`: Jenis pekerjaan nasabah.
- `marital`: Status pernikahan.
- `education`: Tingkat pendidikan.
- `balance`: Saldo rata-rata tahunan nasabah.
- `housing`: Kepemilikan pinjaman rumah.
- `loan`: Kepemilikan pinjaman pribadi.
- `contact`: Jenis kontak komunikasi terakhir.
- `day`, `month`: Tanggal dan bulan kontak terakhir.
- `duration`: Durasi panggilan terakhir (detik).
- `campaign`: Jumlah kontak selama kampanye ini.
- `pdays`: Hari sejak kampanye sebelumnya.
- `previous`: Jumlah kontak dari kampanye sebelumnya.
- `poutcome`: Hasil kampanye pemasaran sebelumnya.
- `deposit`: Target (y) — Apakah nasabah membuka deposito (`yes`/`no`).

## Langkah Analisis
1. **Pembersihan Data**
   - Mengecek missing value.
   - Mengubah tipe data kategorikal menjadi numerik dengan One-Hot Encoding.
   - Normalisasi variabel numerik.

2. **EDA (Exploratory Data Analysis)**
   - Distribusi target variabel.
   - Analisis hubungan antar fitur dengan target.
   - Visualisasi saldo, umur, dan variabel kampanye.

3. **Preprocessing**
   - Encoding variabel kategorikal.
   - Scaling variabel numerik.
   - Train-Test Split.

4. **Pemodelan**
   - Model yang diuji: Logistic Regression, Random Forest, LightGBM.
   - Hyperparameter tuning pada LightGBM menggunakan `RandomizedSearchCV`.

5. **Evaluasi**
   - Metrik: Accuracy, Precision, Recall, F1-Score, ROC-AUC.
   - Analisis feature importance.

## Hasil Utama
Model terbaik: **LightGBM (tuned)**  
- Accuracy: **73.80%**  
- Precision: **0.779**  
- Recall: **0.630**  
- F1-Score: **0.697**  
- AUC: **0.788**  

**Top 5 Feature Importance:**
1. `balance` (165)
2. `month` (159)
3. `pdays` (159)
4. `age` (146)
5. `campaign` (85)

## 📈 Kesimpulan
Model LightGBM mampu memberikan keseimbangan yang baik antara precision dan recall, sehingga dapat membantu meminimalkan false positive sekaligus tetap mengenali nasabah potensial.

## 💡 Rekomendasi Bisnis
- Fokus pada nasabah dengan saldo tinggi.
- Lakukan kampanye pada bulan dengan tingkat keberhasilan tertinggi.
- Optimalkan follow-up berdasarkan jeda waktu yang efektif (`pdays`).
- Targetkan segmen usia dengan tingkat konversi tertinggi.
- Prioritaskan nasabah yang pernah merespons positif kampanye sebelumnya.
- Kurangi biaya pada segmen yang cenderung kurang responsif.