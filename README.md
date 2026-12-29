# Digitalisasi Aksara Jawa dari Citra Nyata ke Unicode dan Teks Latin

## 1. Deskripsi 

Proyek ini bertujuan mengembangkan sistem digitalisasi Aksara Jawa dari citra nyata menjadi karakter Unicode dan teks Latin. Sistem menggunakan pendekatan *Object Detection* dan *Text Recognition* untuk mendeteksi serta mengenali karakter Aksara Jawa pada gambar.

Penelitian ini mengintegrasikan YOLOv5s sebagai model deteksi karakter dan CRNN-CTC sebagai model pengenalan karakter.

## 2. Tujuan Penelitian
- Mendeteksi karakter Aksara Jawa pada citra nyata menggunakan YOLOv5s.
- Mengenali hasil deteksi karakter menggunakan CRNN.
- Mengubah hasil pengenalan menjadi representasi Unicode Aksara Jawa.
- Melakukan transliterasi dari Unicode Aksara Jawa ke teks Latin.
- Membandingkan hasil CRNN dengan Bilateral Filter dan CRNN Baseline.

## 3. Metodologi
Sistem dikembangkan melalui beberapa tahapan:

1. **Input Citra**  
   Memasukkan gambar yang mengandung tulisan Aksara Jawa.

2. **Deteksi Karakter (YOLOv5s)**  
   Mendeteksi dan menentukan lokasi karakter Aksara Jawa pada gambar.

3. **Preprocessing**  
   Melakukan pemrosesan citra sebelum tahap pengenalan karakter, termasuk penggunaan Bilateral Filter pada salah satu variasi model.

4. **Pengenalan Karakter (CRNN-CTC)**  
   Mengenali karakter Aksara Jawa dari hasil deteksi menggunakan dua variasi model:
   - CRNN dengan Bilateral Filter.
   - CRNN Baseline.

5. **Konversi Unicode dan Transliterasi**  
   Mengubah hasil pengenalan menjadi Unicode Aksara Jawa dan selanjutnya ke teks Latin menggunakan aturan transliterasi.

## 4. Arsitektur Sistem
YOLOv5s → Cropping Karakter/Baris → CRNN-CTC → Unicode Aksara Jawa → Transliterasi Latin

## 5. Dataset
Dataset yang digunakan berasal dari beberapa sumber:

- **Dataset YOLOv5:** Aksara Jawa Augmentation – Roboflow Universe.
- **Dataset CRNN:** NusaAksara – Hugging Face, dengan pemilihan data berlabel script Jawa.
- **Dataset Pengujian:** Citra nyata Aksara Jawa yang dikumpulkan untuk pengujian sistem.

Tautan dataset:
- YOLOv5: https://universe.roboflow.com/stikom-cki-nxvnf/aksara-jawa-augmentation
- CRNN: https://huggingface.co/datasets/NusaAksara/NusaAksara

## 6. Hasil dan Evaluasi
### 6.1 Evaluasi YOLOv5s
Hasil evaluasi model YOLOv5s pada data validasi:

| Metrik | Hasil |
|---|---:|
| Precision | 0.908 |
| Recall | 0.950 |
| mAP@0.5 | 0.959 |
| mAP@0.5:0.95 | 0.734 |

### 6.2 Perbandingan Model CRNN
Evaluasi dilakukan terhadap 37 data hasil integrasi sistem pada tahap pengenalan karakter. Perbandingan dilakukan berdasarkan jumlah prediksi yang menghasilkan output dan prediksi kosong pada masing-masing model.

| Model | Jumlah Data | Prediksi Terisi | Prediksi Kosong | Persentase Terisi |
|---|---:|---:|---:|---:|
| CRNN Bilateral Filter | 37 | 36 | 1 | 97.30% |
| CRNN Baseline | 37 | 25 | 12 | 67.57% |

Persentase prediksi terisi dihitung dengan membandingkan jumlah data yang menghasilkan output dengan keseluruhan data pengujian.

Berdasarkan hasil pengujian, CRNN dengan Bilateral Filter menghasilkan prediksi tidak kosong sebanyak 36 data (97.30%), sedangkan CRNN Baseline menghasilkan 25 data (67.57%). Terdapat selisih sebesar 29.73 poin persentase antara kedua model.

Hasil tersebut menunjukkan bahwa CRNN dengan Bilateral Filter memiliki tingkat keberhasilan menghasilkan output yang lebih tinggi pada data pengujian ini. Namun, hasil tersebut belum dapat digunakan untuk menyimpulkan model mana yang memiliki akurasi pengenalan karakter lebih baik karena evaluasi belum menggunakan ground truth.

## 7. Output Penelitian

Output penelitian berupa hasil pengembangan dan pengujian sistem digitalisasi Aksara Jawa pada citra nyata disimpan dalam Google Drive. Penyimpanan terpisah dilakukan karena beberapa file hasil pengujian memiliki ukuran yang cukup besar.

Output yang tersedia meliputi:

- Hasil deteksi karakter menggunakan YOLOv5s.
- Hasil cropping karakter dan baris Aksara Jawa.
- Hasil pengenalan menggunakan CRNN Bilateral Filter.
- Hasil pengenalan menggunakan CRNN Baseline.
- Hasil konversi Unicode Aksara Jawa dan transliterasi ke teks Latin.
- Tabel perbandingan hasil prediksi kedua model.
- Grafik perbandingan hasil prediksi kedua model.

**Tautan Output Penelitian:**  
https://drive.google.com/drive/folders/17jfBk_ta-nTrEIgIpjscs2KPmVt7nQO9?usp=sharing

## 8. Teknologi yang Digunakan

- Python
- PyTorch
- YOLOv5
- Convolutional Recurrent Neural Network (CRNN)
- Connectionist Temporal Classification (CTC)
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Google Colab

## 7. Output Penelitian
Seluruh hasil output dari proses pengembangan dan pengujian sistem digitalisasi Aksara Jawa disimpan dalam Google Drive karena beberapa file memiliki ukuran yang cukup besar.

Output yang tersedia meliputi:
- Hasil deteksi karakter menggunakan YOLOv5s.
- Hasil cropping karakter dan baris Aksara Jawa.
- Hasil pengenalan karakter menggunakan CRNN Bilateral Filter.
- Hasil pengenalan karakter menggunakan CRNN Baseline.
- Hasil konversi Unicode Aksara Jawa dan transliterasi Latin.
- Tabel perbandingan hasil prediksi kedua model.
- Grafik perbandingan hasil prediksi kedua model.

Link Output Penelitian:
https://drive.google.com/drive/folders/17jfBk_ta-nTrEIgIpjscs2KPmVt7nQO9?usp=sharing

## 8. Teknologi yang Digunakan
- Python
- PyTorch
- YOLOv5
- CRNN
- Connectionist Temporal Classification (CTC)
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Google Colab

## 9. Catatan
Repository ini berisi notebook, file pendukung model, serta dokumentasi hasil pengembangan sistem digitalisasi Aksara Jawa. Beberapa file dataset dan bobot model berukuran besar dapat diakses melalui tautan penyimpanan eksternal apabila tidak tersedia langsung di repository.

## 10. Pengembang
**Proyek Penelitian Digitalisasi Aksara Jawa**

