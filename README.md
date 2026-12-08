# Tugas Besar Sistem Keamanan Cerdas (CII4K3) — Kelompok G10

ML-Based Intrusion Detection pada dataset UNSW-NB15.

- **Model:** Autoencoder (+ baseline Decision Tree)
- **Task:** Task A (binary: Normal vs Attack)
- **Held-out attack (zero-day):** Exploits

## Isi repo

| File | Keterangan |
|---|---|
| `G10_Autoencoder_Full.ipynb` | Notebook utama: audit data, preprocessing, training, testing, evaluasi, zero-day test, feature analysis |
| `UNSW-NB15 dataset/CSV Files/Training and Testing Sets/` | Training set (175.341 baris) dan testing set (82.332 baris) resmi |
| `Spesifikasi Tugas Besar Sistem Keamanan Cerdas.pdf` | Dokumen spesifikasi tugas |

## Cara menjalankan

### Lokal

```bash
git clone https://github.com/rahadyadaffa-glitch/Tubes_Siskacer.git
cd Tubes_Siskacer
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt jupyter
jupyter notebook G10_Autoencoder_Full.ipynb
```

### Google Colab

Buat sel baru paling atas, lalu Runtime → Run all:

```python
!git clone https://github.com/rahadyadaffa-glitch/Tubes_Siskacer.git
%cd Tubes_Siskacer
```

Hasil preprocessing, model, dan angka evaluasi otomatis tersimpan di folder `processed_g10/`.

## Dataset

UNSW-NB15 — Moustafa, N., & Slay, J. (2015). UNSW-NB15: a comprehensive data set for network intrusion detection systems. *MilCIS 2015*.
