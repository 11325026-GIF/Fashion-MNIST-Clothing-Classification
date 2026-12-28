# Fashion MNIST 服飾影像辨識 AI 專題

## 一、專題介紹

本專題使用 Fashion MNIST 服飾影像資料集，透過 Python、TensorFlow 和 Keras 建立人工神經網路模型，讓電腦能夠自動辨識不同種類的服飾圖片。

## 二、研究目的

1. 學習人工神經網路的基本原理。
2. 熟悉 TensorFlow 與 Keras 的使用方式。
3. 利用 AI 模型進行服飾影像分類。
4. 了解模型訓練及測試準確率。

## 三、使用工具

- Google Colab
- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- GitHub

## 四、資料集介紹

本專題使用 Fashion MNIST 資料集：

- 訓練圖片：60,000 張
- 測試圖片：10,000 張
- 圖片大小：28 × 28 像素
- 圖片格式：灰階影像
- 分類種類：10 種服飾類別

## 五、模型架構

本專題使用 Sequential 神經網路模型，包含：

1. Flatten：將 28 × 28 的圖片轉換成一維資料。
2. Dense：使用 128 個神經元，並採用 ReLU 激活函數。
3. Dense：輸出 10 種服飾分類，使用 Softmax 激活函數。

模型設定：
- Optimizer：Adam
- Loss：Sparse Categorical Crossentropy
- Metrics：Accuracy
- Epoch：5

## 六、實驗成果

模型訓練及測試結果：

- 最後一次訓練準確率：約 89.08%
- 測試資料準確率：約 87.46%
- 測試資料 Loss：約 0.3435

另外，透過模型預測測試圖片，成功辨識短靴、長褲、襯衫、外套、涼鞋等服飾種類。

## 七、專題執行流程

1. 載入 Fashion MNIST 資料集。
2. 顯示服飾圖片。
3. 將圖片像素值正規化。
4. 建立神經網路模型。
5. 編譯模型。
6. 訓練模型 5 個 Epoch。
7. 使用測試資料評估模型。
8. 儲存及重新載入模型。
9. 使用模型進行服飾圖片預測。

## 八、成果與心得

透過本次專題，我學習到如何使用 TensorFlow 建立人工神經網路模型，並了解 AI 從資料載入、資料前處理、模型訓練到測試預測的完整流程。

本次模型在測試資料中達到約 87.46% 的準確率，讓我更加了解人工智慧在影像辨識上的應用。

## 九、專題檔案

[點此查看 Fashion MNIST 完整程式](./Fashion_MNIST_服飾影像辨識.ipynb)

本檔案包含完整的 Colab 程式碼及模型訓練、測試與預測流程。
