# Tugas Computer Vision — Image Segmentation (Pemetaan Objek Jalan Raya)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Avin1731/Dataset_CV_SDT_2/blob/main/ImageSegmentation_540133_541440_542159_535871.ipynb)

Repositori notebook, dataset, *segmentation mask* (label), data uji pribadi, dan bobot model terlatih untuk proyek **Semantic Segmentation: Pemetaan Objek Adegan Jalan Raya (*Road Scene Segmentation*)** pada mata kuliah **Computer Vision (Teori: Sains Data Terapan)**.

---

## Anggota Kelompok
* **Yafi Nuqman Elianto** (`24/540133/SV/24782`)
* **Javian Oktaviansyah** (`24/541440/SV/24906`)
* **Hilarius Christiano Avin Paliling** (`24/542159/SV/25009`)
* **Brilian Fatih Wicaksono** (`24/535871/SV/24320`)

---

## Informasi Proyek
* **Topik:** Semantic Segmentation — Pemetaan Objek Adegan Jalan Raya (*Road Scene Segmentation*)
* **Arsitektur:** U-Net dengan Encoder ResNet-34 (*Pretrained ImageNet*, 24,44 juta parameter)
* **Dataset Utama:** CamVid (*Cambridge-driving Labeled Video Database*)
* **Notebook Eksperimen:** [`ImageSegmentation_540133_541440_542159_535871.ipynb`](ImageSegmentation_540133_541440_542159_535871.ipynb)
* **Judul Paper Referensi:** *U-Net: Convolutional Networks for Biomedical Image Segmentation* (Ronneberger et al., 2015)
* **Link Paper:** [ArXiv (1505.04597)](https://arxiv.org/abs/1505.04597)
* **Library Model Pretrained:** [GitHub — segmentation_models.pytorch](https://github.com/qubvel/segmentation_models.pytorch)
* **Sumber Dataset:** [GitHub — CamVid (SegNet-Tutorial)](https://github.com/alexgkendall/SegNet-Tutorial/tree/master/CamVid)

---

## Struktur Repositori

```text
Dataset_CV_SDT_2/
├── DATASET/
│   ├── train/                                                # 367 gambar latih RGB adegan jalan raya (.png)
│   └── test/                                                 # 233 gambar uji RGB adegan jalan raya (.png)
├── LABELS/
│   ├── train/                                                # 367 segmentation mask latih (ID piksel 0–11, .png)
│   └── test/                                                 # 233 segmentation mask uji (ID piksel 0–11, .png)
├── DATASET-PRIVATE/                                          # 5 gambar uji jalanan pribadi (.jpeg)
├── train_labels.csv                                          # Pemetaan pasangan gambar & mask data latih
├── test_labels.csv                                           # Pemetaan pasangan gambar & mask data uji
├── class_dict.csv                                            # Kamus 12 kelas CamVid beserta palet warna RGB
├── best_camvid_unet.pth                                      # Bobot model U-Net (ResNet-34) terbaik (~93,4 MB)
├── ImageSegmentation_540133_541440_542159_535871.ipynb       # Notebook Google Colab lengkap
└── README.md
```

---

## Ringkasan Dataset & Keterangan Kelas Warna

| Split | Folder Gambar | Folder Label (Mask) | Jumlah Sampel |
| :--- | :--- | :--- | --: |
| **Train** | `DATASET/train/` | `LABELS/train/` | 367 |
| **Test** | `DATASET/test/` | `LABELS/test/` | 233 |
| **Private** | `DATASET-PRIVATE/` | *(Uji inferensi Before–After)* | 5 |

Setiap piksel pada berkas mask di `LABELS/` bernilai bilangan bulat `0–11` yang mewakili kelas objek berikut (terdokumentasi pula di [`class_dict.csv`](class_dict.csv)):

| ID | Kelas | Deskripsi | Warna Visualisasi | Kode RGB |
| :-: | :--- | :--- | :--- | :--- |
| `0` | **Sky** | Langit | Biru langit | `(135, 206, 235)` |
| `1` | **Building** | Gedung / Bangunan | Merah marun | `(128, 0, 0)` |
| `2` | **Pole** | Tiang listrik / lampu | Krem | `(192, 192, 128)` |
| `3` | **Road** | Jalan aspal | Ungu | `(128, 64, 128)` |
| `4` | **Pavement** | Trotoar | Biru tua | `(60, 40, 222)` |
| `5` | **Tree** | Pohon / Vegetasi | Hijau | `(34, 139, 34)` |
| `6` | **SignSymbol** | Rambu lalu lintas | Kuning emas | `(255, 215, 0)` |
| `7` | **Fence** | Pagar | Cokelat muda | `(190, 153, 153)` |
| `8` | **Car** | Mobil / Kendaraan | Merah cerah | `(220, 20, 60)` |
| `9` | **Pedestrian** | Pejalan kaki | Pink terang | `(255, 105, 180)` |
| `10` | **Bicyclist** | Pesepeda | Cyan | `(0, 255, 255)` |
| `11` | **Unlabelled** | Tidak berlabel *(diabaikan saat evaluasi)* | Hitam | `(0, 0, 0)` |

---

## Hasil Pelatihan & Evaluasi

Pelatihan dilakukan di **Google Colab (GPU Tesla T4)** selama **25 epoch** dengan resolusi input `352 × 480`, kombinasi loss `0.5 × CrossEntropyLoss + 0.5 × DiceLoss` (`ignore_index=11`), optimizer `AdamW`, dan `CosineAnnealingLR`.

### 1. Ringkasan Performa Model
| Split Evaluasi | Jumlah Gambar | Pixel Accuracy | Mean IoU (mIoU) |
| :--- | --: | --: | --: |
| **Validation Best** *(Epoch 24/25)* | 101 | `94.35%` | `73.26%` |
| **Test Set (Akhir)** | 233 | **`89.28%`** | **`63.66%`** |

### 2. Skor IoU per Kelas pada Test Set (233 gambar)
| Kelas | IoU (%) |
| :--- | --: |
| **Sky** | 91.93% |
| **Road** | 89.63% |
| **Building** | 81.19% |
| **Car** | 76.23% |
| **Tree** | 74.14% |
| **Pavement** | 68.33% |
| **Bicyclist** | 58.63% |
| **Pedestrian** | 52.69% |
| **SignSymbol** | 43.46% |
| **Fence** | 39.95% |
| **Pole** | 24.04% |

*(Objek berukuran besar dan dominan seperti `Sky`, `Road`, `Building`, `Car`, dan `Tree` mencapai IoU tinggi di atas 74%, sedangkan objek tipis/kecil seperti `Pole` dan `Fence` lebih menantang pada resolusi `352 × 480`.)*

### 3. Uji Coba Dataset Private (5 Gambar)
Model berhasil diuji pada 5 foto jalanan pribadi di folder `DATASET-PRIVATE/` dengan visualisasi **Before (Foto Asli)** vs **After (Peta Segmen & Overlay Warna)** serta kalkulasi proporsi luas objek per gambar (selengkapnya tersedia pada Sel 11 di notebook).

---

## Cara Penggunaan di Google Colab

### 1. Clone Repositori & Instal Dependensi
```bash
!git clone https://github.com/Avin1731/Dataset_CV_SDT_2.git
!pip install -q segmentation-models-pytorch albumentations
```

### 2. Memuat Bobot Model Terlatih (`best_camvid_unet.pth`)
```python
import torch
import segmentation_models_pytorch as smp

device = torch.device("cuda" if torch.cuda.is_available() else "cpu")

model = smp.Unet(
    encoder_name="resnet34",
    encoder_weights=None,
    in_channels=3,
    classes=12,
).to(device)

model.load_state_dict(
    torch.load("Dataset_CV_SDT_2/best_camvid_unet.pth", map_location=device)
)
model.eval()
```

---

## Repositori Terkait
* Proyek 1 (Image Classification — RAF-DB + ResNet-50): [Avin1731/Dataset_CV_SDT](https://github.com/Avin1731/Dataset_CV_SDT)
