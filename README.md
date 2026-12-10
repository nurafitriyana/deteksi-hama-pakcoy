# Sistem Deteksi Hama Tanaman Pakcoy Berbasis Computer Vision (YOLOv5 & YOLOv8)

Repositori ini berisi kode pelatihan (*training*), evaluasi, dan pengujian model *object detection* menggunakan arsitektur **YOLOv5** dan **YOLOv8** untuk mendeteksi hama pada tanaman pakcoy secara otomatis sebagai bagian dari penelitian Tugas Akhir.

---

## 📌 Kelas Objek (Target Deteksi)
Model dilatih untuk mengenali **3 kelas hama utama** pada tanaman pakcoy:
1. **Ulat Daun** (*Plutella xylostella*)
2. **Lalat Penggorok Daun** (*Spodoptera litura*)
3. **Kutu Daun** (*Aphids*)

---

## 📂 Struktur Repositori
```text
├── notebooks/
│   ├── training_yolov5.ipynb     # Notebook pelatihan dan evaluasi YOLOv5
│   └── training_yolov8.ipynb     # Notebook pelatihan dan evaluasi YOLOv8
└── README.md                     # Dokumentasi utama proyek
```

---

## 🔗 Tautan Dataset & Hasil Training (Google Drive)
Karena ukuran file gambar dan bobot model yang besar, seluruh dataset serta keluaran hasil pelatihan disimpan di Google Drive:

* **📦 Dataset Hama Pakcoy (.zip):**
  * **YOLOv5:** [Unduh Dataset YOLOv5 di Google Drive](https://drive.google.com/file/d/1zoeGdlfC6WOt_NTK-FQECyOl-WS6XgiA/view?usp=sharing)
  * **YOLOv8:** [Unduh Dataset YOLOv8 di Google Drive](https://drive.google.com/file/d/1DKlgsYaz4S2-AYmKqzFZjWIKO-VeVOEv/view?usp=sharing)
  * **Jumlah Data:** 900 citra (pengambilan multi-sudut *top-down* dan *side view* pada berbagai kondisi pencahayaan).
  * **Format & Anotasi:** Diolah menggunakan Roboflow dalam format YOLO PyTorch (sudah terbagi ke dalam `train`, `valid`, dan `test`).
* **📁 Folder Hasil Training & Bobot Model (Results):** [Buka Folder Results di Google Drive](GANTI_DENGAN_LINK_FOLDER_RESULTS_ANDA)
  * Berisi file bobot model terbaik (`best.pt`, `last.pt`), grafik kurva pelatihan (*loss*, *Precision-Recall*), *Confusion Matrix*, serta contoh hasil prediksi deteksi untuk YOLOv5 dan YOLOv8.

---

## 🚀 Cara Menjalankan di Google Colab
1. Buka salah satu file notebook di dalam folder `notebooks/` melalui GitHub.
2. Klik tombol **"Open in Colab"** di bagian atas tampilan notebook.
3. Aktifkan akselerasi GPU di Google Colab melalui menu:
   `Runtime` > `Change runtime type` > pilih **T4 GPU**.
4. Jalankan sel kode secara berurutan dari atas ke bawah. Dataset akan otomatis diunduh dari Google Drive melalui `gdown` dan diekstrak ke direktori `/content/dataset`.

> **💡 Catatan Alternatif (Jika `gdown` Gagal / Limit Kuota):**  
> Apabila pengunduhan otomatis melalui `gdown` mengalami kendala (seperti batas kuota unduhan Google Drive), Anda dapat membuka tautan dataset di atas, lalu menyalin atau menyimpan salinan file/folder dataset tersebut ke **Google Drive pribadi Anda**. Setelah itu, hubungkan Google Drive ke Colab (`drive.mount('/content/drive')`) dan arahkan perintah `!unzip` ke lokasi penyimpanan file di Drive Anda.

---

## 📈 Metrik Evaluasi
Performa perbandingan antara model **YOLOv5** dan **YOLOv8** dievaluasi menggunakan metrik standar *object detection*:
* **Intersection over Union (IoU)**
* **Precision & Recall**
* **F1-Score**
* **mean Average Precision (mAP@0.5 & mAP@0.5:0.95)**
* **Confusion Matrix**

---

## 🛠️ Teknologi & Library Utama
* **Framework Deep Learning:** PyTorch, Ultralytics (YOLOv5 & YOLOv8)
* **Pengolahan Citra & Data:** OpenCV (`cv2`), NumPy, PIL, PyYAML
* **Visualisasi:** Matplotlib, Seaborn
* **Lingkungan Pelatihan:** Google Colaboratory (NVIDIA T4 GPU)
