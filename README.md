# 🎭 Deep Learning Age & Gender Classification

<p align="left">
  <img src="https://img.shields.io/badge/Python-3.8%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/TensorFlow-2.x-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white" />
  <img src="https://img.shields.io/badge/PyTorch-Framework-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" />
  <img src="https://img.shields.io/badge/OpenCV-Computer%20Vision-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white" />
  <img src="https://img.shields.io/badge/License-MIT-41533B?style=for-the-badge" />
</p>

A multi-task deep learning neural network built to perform simultaneous facial analysis for age estimation and gender classification.

---

## 📊 Visual Analytics & Model Performance

### 🔹 Overall Classification Accuracy
![Gender Classification Accuracy](https://quickchart.io/chart?c={type:%27radialGauge%27,data:{datasets:[{data:[94],backgroundColor:%27%2300E676%27}]},options:{domain:[0,100],trackColor:%27%231C2833%27,centerPercentage:80,title:{display:true,text:%27Gender%20Accuracy%20(94%25)%27,fontColor:%27%23FFFFFF%27,fontSize:18}}})

---

### 🔹 Age Group Distribution (3D Demographic Breakdown)
Dataset and prediction density across target age brackets:

![3D Age Distribution](https://quickchart.io/chart?c={type:%27pie%27,data:{labels:[%27Children%20(0-14)%27,%27Youth%20(15-24)%27,%27Adults%20(25-54)%27,%27Seniors%20(55%2B)%27],datasets:[{data:[15,30,40,15],backgroundColor:[%27%237952b3%27,%27%23e83e8c%27,%27%23fd7e14%27,%27%2320c997%27]}]},"options":{plugins:{legend:{position:%27right%27}},pie3d:true}})

---

### 🔹 Age Estimation Error Spread (MAE Histogram)
Distribution of absolute age estimation error (in years) across validation samples:

![Age MAE Histogram](https://quickchart.io/chart?c={type:%27bar%27,data:{labels:[%270-1%20yr%27,%271-2%20yrs%27,%272-3%20yrs%27,%273-4%20yrs%27,%274-5%20yrs%27,%275-6%20yrs%27,%276-7%20yrs%27,%277%2B%20yrs%27],datasets:[{label:%27Sample%20Count%27,data:[450,380,290,180,95,50,30,15],backgroundColor:%27rgba(255,%2099,%20132,%200.75)%27,borderColor:%27%23FF6384%27,borderWidth:1}]},options:{scales:{x:{title:{display:true,text:%27Absolute%20Error%20Range%27}},y:{title:{display:true,text:%27Sample%20Count%27}}},plugins:{legend:{display:false}}}})

---

## 📁 Repository Layout

```text
Age-and-gender-classification/
├── ⚙️ age_gender_revised.ipynb   # Main notebook (data preprocessing, CNN/multi-output model & evaluation)
└── 📄 README.md                 # Project documentation
