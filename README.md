# Project Latihan

Proyek pembelajaran yang mendemonstrasikan pipeline machine learning lengkap menggunakan dataset Titanic.

## Isi File

### HO_DSML40_Day28_Moh Rifan Fitrotul Muttaqin.ipynb

Notebook ini berisi implementasi machine learning end-to-end dengan tahapan:

#### 1. **Import Library**
   - Mengimpor library yang diperlukan: NumPy, Pandas, Scikit-learn, Matplotlib, Seaborn

#### 2. **Load Dataset**
   - Memuat dataset Titanic dari Seaborn
   - Exploratory Data Analysis (EDA) dengan visualisasi distribusi data

#### 3. **Data Preprocessing**
   - **Missing Value Handling**: Mengatasi nilai yang hilang pada kolom age dan embark_town
   - **Feature Removal**: Menghapus kolom yang tidak berguna (deck)
   - **Categorical Encoding**: Menggunakan LabelEncoder untuk mengkonversi fitur kategorikal
   - **Outlier Handling**: Menerapkan transformasi logaritmik untuk feature fare
   - **Feature Scaling**: Menggunakan StandardScaler untuk normalisasi data

#### 4. **Train-Test Split**
   - Membagi data menjadi training (80%) dan test set (20%)
   - Menerapkan preprocessing pipeline terpisah untuk training dan test set

#### 5. **Model Training & Evaluation**
   - Menggunakan **RandomForestClassifier** sebagai model
   - **Cross-validation** dengan 10-fold untuk evaluasi yang robust
   - **Metrics**: F1-score, Precision, Recall, dan Classification Report

#### 6. **Prediction & Testing**
   - Melakukan prediksi pada test set
   - Menampilkan detailed classification metrics untuk train dan test data

#### 7. **Sections untuk Development Lanjutan**
   - Analisis hasil model dan insights
   - Deployment planning

## Tujuan

Notebook ini mengajarkan:
- Praktik pipeline machine learning yang benar
- Cara menangani missing values dan kategorikal data
- Model training dengan cross-validation
- Evaluasi model dengan multiple metrics
