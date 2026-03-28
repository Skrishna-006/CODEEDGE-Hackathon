# 🚀 Offroad Semantic Segmentation (Hackathon Submission)

## 📌 Overview

This project focuses on **semantic segmentation of offroad environments**, where each pixel in an image is classified into terrain categories such as trees, bushes, grass, rocks, landscape, and sky.

The model is built using a **SegFormer (B2)** architecture and optimized to achieve a strong Intersection over Union (IoU) score under hackathon time constraints.

---

## 🧠 Model Details

* **Architecture:** SegFormer (B2)
* **Framework:** PyTorch
* **Pretrained Backbone:** ADE20K pretrained weights
* **Loss Function:** Combined CrossEntropy + Dice Loss
* **Optimizer:** AdamW
* **Scheduler:** Cosine Annealing
* **Mixed Precision Training:** Enabled

---

## 📊 Performance

* **Best Validation IoU:** `0.5825`  <!-- Replace with your final score -->
* **final IoU  score :** '0.5773' 
* **Training Strategy:**

  * Initial training with data augmentation
  * Final 3-epoch fine-tuning with higher learning rate and reduced augmentation

---

## 📂 Dataset

The dataset is provided as part of the hackathon.

⚠️ Dataset is **not included in this repository** due to size limitations.

👉 Download from:

* **Training Dataset:**
  https://storage.googleapis.com/duality-public-share/Hackathons/Duality%20Hackathon/Offroad_Segmentation_Training_Dataset.zip

* **Test Dataset:**
  https://storage.googleapis.com/duality-public-share/Hackathons/Duality%20Hackathon/Offroad_Segmentation_testImages.zip

* **Reference Scripts:**
  https://storage.googleapis.com/duality-public-share/Hackathons/Duality%20Hackathon/Offroad_Segmentation_Scripts.zip

📌 Dataset is loaded and extracted automatically in the training pipeline.

---

## 🏗️ Project Structure

```
project/
│── train.py         # Main training notebook
│── best_model.pth ---  google drive link : https://drive.google.com/file/d/1TPez3oIVwYqt4K7X4fLTuf7RrMlGAWRR/view?usp=sharing     
  # Final trained model
│── requirements.txt     # Dependencies
│── README.md            # Documentation
```

---

## ⚙️ Setup & Installation

```bash
pip install -r requirements.txt
```

---
### 📁 Folder Structure (IMPORTANT)

After downloading and extracting the dataset, ensure the structure is exactly:

```
project/
│── train.py

Offroad_Segmentation_Training_Dataset/
│
├── train/
│   ├── Color_Images/
│   └── Segmentation/
│
└── val/
    ├── Color_Images/
    └── Segmentation/
```

⚠️ The dataset folder must be placed **one level above the script file**.

Example:

* If `train.py` is inside `project/`
* Then dataset should be outside it

---

### 📌 Note

The script automatically loads data using relative paths, so maintaining this structure is critical for successful execution.
## ▶️ Training Instructions

1. Download dataset from the above links
2. Extract into the appropriate directory
3. Run the training notebook:

```bash
train.py
```

---

## 🔄 Resume Training

The training pipeline supports automatic checkpoint loading and can resume from the last saved state.

---

## 🧪 Inference

* Generates segmentation masks for test images
* Outputs are saved as `.png` files
* Includes post-processing to remove noise

---

## 📈 Key Improvements

* Class-weighted loss for handling imbalance
* Strong data augmentation for generalization
* Test Time Augmentation (TTA) for improved predictions
* Final fine-tuning with higher learning rate

---

## 🏁 Final Output

* `best_model.pth` → Final trained model
* `iou_report.txt` → Evaluation metrics

---

## 🙌 Notes

* Training optimized for limited compute and time constraints
* Focused on maximizing IoU efficiently
* Code is structured for reproducibility

---

## 👤 Author

* Techies Team

---