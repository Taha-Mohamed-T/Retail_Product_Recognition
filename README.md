

 📄 Retail Product Recognition System — Project Report

### 1. Problem Statement

Retail stores handle a large number of products across different categories. Manual product identification and categorization can be time-consuming and may lead to human errors. Computer Vision and Deep Learning can be used to automatically recognize products from images.

The objective of this project is to develop a Computer Vision system capable of classifying retail product images into six predefined categories using TensorFlow/Keras and Convolutional Neural Networks.

The selected product categories are:

* Apple
* Juice
* Milk
* Yoghurt
* Melon
* Tomato

The project also investigates different deep learning approaches and compares their classification performance.

---

## 2. Dataset Description

The project uses the **Grocery Store Dataset** as the primary dataset.

A subset containing six product categories was selected for this project:

| Category  | Training Images | Test Images |
| --------- | --------------: | ----------: |
| Apple     |             278 |         276 |
| Juice     |             247 |         219 |
| Milk      |             182 |         164 |
| Yoghurt   |             181 |         172 |
| Melon     |             154 |         153 |
| Tomato    |             127 |         100 |
| **Total** |       **1,169** |   **1,084** |

The dataset contains RGB product images representing different retail products. The images vary in appearance, shape, color, and background, providing a suitable environment for evaluating image classification models.

---

## 3. Data Preprocessing

Before training the deep learning models, the images were processed using a consistent preprocessing pipeline.

The main preprocessing steps were:

1. **Image Loading**
   Images were loaded from their file paths using TensorFlow.

2. **Image Resizing**
   All images were resized to:

```text
224 × 224 × 3
```

3. **RGB Conversion**
   Images were processed using three color channels.

4. **Pixel Preprocessing**
   Images were converted to floating-point values and the appropriate preprocessing function was applied according to the selected model.

5. **Data Augmentation**
   Data augmentation was applied to the training data to improve generalization and reduce overfitting.

6. **Batching and Prefetching**
   The dataset was divided into batches and TensorFlow prefetching was used to improve the training pipeline.

---

## 4. Exploratory Data Analysis

Exploratory Data Analysis was performed to understand the distribution of the selected product categories.

The training dataset contains different numbers of images for each category. Apple has the largest number of training images (**278**), while Tomato has the smallest (**127**).

This difference in class size was considered when analyzing the model's class-level performance.

**Figure 1:** Training Dataset Distribution

> *Insert the class distribution bar chart here.*

---

## 5. Model Development

Three deep learning approaches were evaluated:

### 5.1 Custom CNN

A Convolutional Neural Network was developed using TensorFlow/Keras. The model uses convolutional and pooling layers to extract visual features, followed by dense layers for classification.

The Custom CNN achieved a test accuracy of:

**88.47%**

---

### 5.2 MobileNetV2

MobileNetV2 was evaluated as a transfer-learning-based architecture. Its pretrained feature extraction capabilities were used for retail product image classification.

The model achieved:

**86.25% Test Accuracy**

---

### 5.3 EfficientNetB0

EfficientNetB0 was also evaluated using transfer learning. The model achieved the best performance among the evaluated approaches.

Results:

* Training Accuracy: **99.66%**
* Validation Accuracy: **97.60%**
* Test Accuracy: **98.15%**
* Test Loss: **0.0837**

EfficientNetB0 was therefore selected as the **final model**.

---

# 6. Model Comparison

The three evaluated approaches were compared using their test accuracy.

| Model              | Test Accuracy |
| ------------------ | ------------: |
| Custom CNN         |        88.47% |
| MobileNetV2        |        86.25% |
| **EfficientNetB0** |    **98.15%** |

**Figure 2:** Final Model Comparison

> *Insert the Model Comparison bar chart here.*

EfficientNetB0 outperformed the Custom CNN by **9.68 percentage points** and MobileNetV2 by **11.90 percentage points**.

This demonstrates the effectiveness of EfficientNetB0 for the selected retail product classification task.

---

# 7. Model Evaluation

The final EfficientNetB0 model was evaluated using the test dataset.

The model achieved:

> **98.15% Test Accuracy**

The confusion matrix shows that most predictions were correctly classified, with the majority of values concentrated along the main diagonal.

**Figure 3:** EfficientNetB0 Confusion Matrix

> *Insert the confusion matrix here.*

### Class-level observations

* **Apple:** 99.64% recall
* **Juice:** 99.54% recall
* **Milk:** 90.85% recall
* **Yoghurt:** 98.84% recall
* **Melon:** 97.39% recall
* **Tomato:** 100% recall

Milk was the most challenging category. Out of 164 Milk images, 149 were correctly classified, while 6 were predicted as Juice and 9 were predicted as Yoghurt.

---

# 8. Prediction Visualization

Correct and misclassified test predictions were visualized to provide a qualitative evaluation of the final model.

**Figure 4:** Correct Predictions

> *Insert correct prediction examples here.*

**Figure 5:** Misclassified Predictions

> *Insert misclassified prediction examples here.*

The correctly classified samples demonstrate the model's ability to identify the selected products from their visual characteristics. Misclassified samples provide useful information about challenging cases and potential areas for future improvement.

---

# 9. Business Insights

The results demonstrate that deep learning can provide highly accurate automated product recognition for the selected retail categories.

The main business insights are:

1. **High Recognition Accuracy**
   EfficientNetB0 achieved 98.15% test accuracy, indicating strong potential for automated product classification.

2. **Transfer Learning Benefit**
   EfficientNetB0 significantly outperformed the Custom CNN and MobileNetV2 models.

3. **Category-Level Analysis**
   Most product categories achieved very high recall, while Milk was relatively more challenging.

4. **Error Analysis**
   The main confusion occurred between Milk and Yoghurt, providing a clear direction for future model improvements.

5. **Retail Application**
   An accurate product recognition system could support tasks such as product categorization, inventory organization, and automated product data collection.

---

# 10. Conclusion

This project developed a deep learning-based Computer Vision system for retail product recognition across six product categories.

Three different approaches were evaluated: Custom CNN, MobileNetV2, and EfficientNetB0. Among them, EfficientNetB0 achieved the best performance with a **98.15% test accuracy**.

The confusion matrix and prediction analysis showed that the model performs strongly across most categories, although Milk remains the most challenging class.

Overall, the results demonstrate the potential of Deep Learning and Computer Vision for automating product recognition tasks in retail environments.

---

