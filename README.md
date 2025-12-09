# Analisis Time-Series Data Saham

## 📋 Ringkasan Project

Project ini menganalisis data harga saham untuk memahami pola temporal dan stationaritas data menggunakan beberapa teknik analisis time-series. Tujuan utamanya adalah mempersiapkan data agar dapat digunakan untuk pemodelan prediktif di masa depan.

---

## 🔍 Tahapan Analisis

### 1. **Pemuatan & Pembersihan Data**

```python
stock = pd.read_csv(r"D:\time-series-project\data\stock_data.csv")
stock.drop(columns="Unnamed: 0", inplace=True)
```

**Penjelasan (First Principle):**
- Data dimulai dari file CSV yang berisi informasi harga saham
- Kolom "Unnamed: 0" dihapus karena merupakan index duplikat dari pandas dan tidak mengandung informasi yang bermakna
- **Implikasi:** Kualitas data meningkat karena menghilangkan noise dan redundansi

---

### 2. **Visualisasi Data Awal**

```python
plt.figure(figsize=(12, 6))
sns.lineplot(data=stock, x="Date", y="High", color="blue")
plt.title("Share Highest Price Over Time")
plt.show()
```

**Penjelasan (First Principle):**
- Visualisasi adalah cara pertama untuk memahami pola data secara intuitif
- Kita mengamati pergerakan harga tertinggi (High Price) seiring waktu
- **Implikasi:** Membantu identifikasi trend naik/turun, volatilitas, dan anomali secara visual

---

### 3. **Konversi Tipe Data & Pengindeksan Waktu**

```python
stock["Date"] = pd.to_datetime(stock["Date"])
stock = stock.set_index(stock["Date"])
```

**Penjelasan (First Principle):**
- Time-series memerlukan waktu sebagai index untuk operasi temporal yang akurat
- Konversi string ke datetime memungkinkan pandas memahami urutan kronologis
- **Implikasi:** Operasi seperti resampling, differencing, dan time-based grouping menjadi tersedia

---

### 4. **Resampling Data (Monthly Aggregation)**

```python
df_resampling = stock.resample("ME").mean(numeric_only=True)
```

**Penjelasan (First Principle):**
- Data harian dikonversi ke agregat bulanan dengan menghitung rata-rata
- Resampling mengurangi noise dan mengungkap pola jangka panjang
- **Implikasi:** 
  - Volatilitas jangka pendek berkurang
  - Trend fundamental menjadi lebih jelas
  - Komputasi lebih efisien dengan data yang lebih sedikit

---

### 5. **Deteksi Musiman (Autocorrelation Function)**

```python
plot_acf(stock["High"], lags=40)
```

**Penjelasan (First Principle):**
- ACF mengukur korelasi antara nilai saat ini dengan nilai di masa lalu (lag)
- Pola berulang dalam ACF menunjukkan adanya seasonality (musiman)
- **Implikasi:**
  - Lag dengan nilai ACF tinggi menunjukkan periode musiman
  - Pola berulang berarti ada informasi prediktif dari data historis
  - Membantu menentukan parameter model ARIMA

---

### 6. **Uji Stationaritas (Augmented Dickey-Fuller Test)**

```python
result = adfuller(stock["High"])
print(f"ADF Statistic: {result[0]}")
print(f"p-value: {result[1]}")
```

**Penjelasan (First Principle):**
- Stationaritas adalah properti fundamental untuk modeling time-series
- Data stasioner memiliki mean, variance, dan autocorrelation yang konstan sepanjang waktu
- ADF test menguji hipotesis nol: "data memiliki unit root" (non-stasioner)
- **Implikasi:**
  - Jika p-value < 0.05: Data stasioner → siap untuk modeling
  - Jika p-value ≥ 0.05: Data non-stasioner → perlu transformasi

---

### 7. **Differencing untuk Mencapai Stationaritas**

```python
stock['high_diff'] = stock['High'].diff()
```

**Penjelasan (First Principle):**
- Differencing menghitung perbedaan nilai antar periode: `Y_diff(t) = Y(t) - Y(t-1)`
- Transformasi ini menghilangkan trend dan membuat data stasioner
- **Implikasi:**
  - Mengurangi pengaruh trend jangka panjang
  - Mengubah fokus dari "nilai absolut" ke "perubahan nilai"
  - Memungkinkan model untuk belajar dari pola perubahan bukan level harga

---

### 8. **Smoothing Data (Moving Average)**

```python
window_size = 120
stock['high_smoothed'] = stock['High'].rolling(window=window_size).mean()
```

**Penjelasan (First Principle):**
- Moving average menghitung rata-rata dalam jendela bergerak sepanjang waktu
- Teknik ini meredam fluktuasi jangka pendek (noise)
- **Implikasi:**
  - Trend fundamental menjadi lebih terlihat
  - Volatilitas tinggi (noise trading) diminimalkan
  - Ukuran window (120 hari) menentukan tingkat smoothing

---

### 9. **Verifikasi Stationaritas Data Differencing**

```python
result = adfuller(stock['high_diff'])
```

**Penjelasan (First Principle):**
- Setelah differencing, data diuji ulang untuk memastikan stationaritas tercapai
- Jika p-value < 0.05, maka differencing berhasil
- **Implikasi:**
  - Konfirmasi bahwa transformasi efektif
  - Data siap untuk pemodelan ARIMA atau eksponensial smoothing
  - Mengurangi risiko hasil model yang spurious (palsu)

---

## 📊 Alur Logis Analisis

```
Data Mentah
    ↓
[Visualisasi & Eksplorasi]
    ↓
[Konversi Format & Indexing]
    ↓
[Resampling & Agregasi]
    ↓
[Deteksi Pola: ACF]
    ↓
[Uji Stationaritas: ADF]
    ↓
[Jika Non-Stasioner → Differencing/Smoothing]
    ↓
[Verifikasi Stationaritas Ulang]
    ↓
[Data Siap untuk Modeling]
```

---

## 🎯 Kesimpulan & Implikasi Keseluruhan

1. **Persiapan Data Crucial:** Cleaning dan transformasi menentukan kualitas model prediktif
2. **Stationaritas Essential:** Mayoritas model time-series (ARIMA, Vector AR) memerlukan data stasioner
3. **Pola & Seasonality:** ACF membantu identifikasi struktur temporal untuk parameter modeling
4. **Iteratif Process:** Testing → Transformasi → Verifikasi adalah siklus standar dalam time-series analysis

---

## 📁 File Struktur

```
time-series-project/
├── data/
│   ├── README.md
│   └── stock_data.csv
└── notebooks/
    └── main.ipynb (Analisis lengkap)
```

---

## 🔧 Library yang Digunakan

- **pandas**: Data manipulation dan time-series operations
- **numpy**: Numerical computation
- **matplotlib & seaborn**: Visualisasi data
- **statsmodels**: ACF plotting dan ADF testing

