# AdverseWeather-Restoration

### Khôi phục hình ảnh giao thông trong điều kiện thời tiết bất lợi bằng mô hình InstructPix2Pix được tinh chỉnh (Fine-tuned InstructPix2Pix)

---

## 1. Giới thiệu đề tài

Trong các hệ thống hỗ trợ người lái nâng cao (Advanced Driver Assistance Systems - ADAS), camera giao thông đóng vai trò quan trọng trong việc quan sát môi trường và nhận diện các đối tượng trên đường.

Tuy nhiên, các điều kiện thời tiết bất lợi như sương mù, mưa lớn, ngược sáng và thiếu sáng có thể làm suy giảm chất lượng hình ảnh, khiến các đặc trưng quan trọng của phương tiện, biển báo và kết cấu đường bị che khuất. Điều này gây khó khăn cho các mô hình thị giác máy tính, đặc biệt là những hệ thống nhận diện đối tượng giao thông.

Đề tài nghiên cứu và xây dựng phương pháp khôi phục hình ảnh giao thông dựa trên mô hình tạo sinh **InstructPix2Pix**, được tinh chỉnh từ nền tảng Stable Diffusion.

Mô hình được sử dụng như một module tiền xử lý hình ảnh, nhằm cải thiện khả năng quan sát trong điều kiện thời tiết bất lợi trước khi đưa hình ảnh vào các hệ thống nhận diện đối tượng.

## 2. Mục tiêu nghiên cứu

- Nghiên cứu và ứng dụng mô hình InstructPix2Pix trong bài toán khôi phục hình ảnh giao thông.
- Xây dựng quy trình tổng hợp dữ liệu thời tiết bất lợi từ hình ảnh giao thông chất lượng cao.
- Cải thiện độ tương phản, khả năng quan sát và chi tiết của các đối tượng giao thông.
- Hạn chế làm thay đổi cấu trúc và ngữ nghĩa của bối cảnh giao thông trong quá trình khôi phục.
- Đánh giá hiệu quả của hình ảnh sau khôi phục thông qua các chỉ số chất lượng ảnh và mô hình nhận diện YOLOv8.

## 3. Phương pháp đề xuất

Nghiên cứu triển khai quy trình xử lý gồm hai giai đoạn chính:

### 3.1. Khôi phục hình ảnh bằng InstructPix2Pix

Sử dụng mô hình InstructPix2Pix đã được tinh chỉnh (Fine-tuning) để thực hiện chuyển đổi hình ảnh từ trạng thái bị suy giảm chất lượng do thời tiết sang trạng thái có khả năng quan sát tốt hơn.

Mô hình tiếp nhận:

- Hình ảnh giao thông bị ảnh hưởng bởi thời tiết.
- Câu lệnh hướng dẫn khôi phục (Text Prompt).

Sau đó, mô hình thực hiện quá trình Image-to-Image Translation nhằm giảm các ảnh hưởng của thời tiết và tái tạo những chi tiết hình ảnh cần thiết.

### 3.2. Đánh giá khả năng nhận diện đối tượng

Hình ảnh sau khi khôi phục được đưa vào mô hình YOLOv8 để đánh giá khả năng nhận diện đối tượng giao thông.

Hai kịch bản được so sánh:

- **Baseline:** Đưa trực tiếp hình ảnh thời tiết xấu vào YOLOv8.
- **Proposed Method:** Khôi phục hình ảnh bằng InstructPix2Pix trước khi đưa vào YOLOv8.

Các chỉ số Precision, Recall, mAP@0.5 và mAP@0.5:0.95 được sử dụng để đánh giá hiệu quả của phương pháp đề xuất.

## 4. Dữ liệu nghiên cứu (Dataset)

### 4.1. Dữ liệu huấn luyện

Nghiên cứu sử dụng bộ dữ liệu giao thông **BDD100K** làm nguồn hình ảnh ban đầu để xây dựng dữ liệu huấn luyện.

Một quy trình tổng hợp dữ liệu thời tiết (Synthetic Weather Data Generation) được xây dựng nhằm mô phỏng các điều kiện thời tiết bất lợi, bao gồm:

| Điều kiện thời tiết | Phương pháp mô phỏng |
|---|---|
| Sương mù (Fog) | Mô phỏng suy giảm quang học dựa trên Pseudo-depth Map |
| Ngược sáng, lóa sáng (Glare) | Phân phối Gaussian và kỹ thuật hòa trộn ánh sáng |
| Mưa lớn (Heavy Rain) | Sinh các vệt mưa và mô phỏng Motion Blur |
| Thiếu sáng (Low Light) | Giảm cường độ sáng và bổ sung nhiễu Gaussian |

Kết quả thu được là **2.500 cặp ảnh** gồm ảnh bị suy giảm chất lượng và ảnh gốc tương ứng.

Dữ liệu được tổ chức theo định dạng `metadata.jsonl` với các thông tin:

- `file_name`: Tên ảnh bị suy giảm chất lượng.
- `edited_image_file_name`: Tên ảnh mục tiêu sau khôi phục.
- `edit_prompt`: Câu lệnh hướng dẫn mô hình.

### 4.2. Dữ liệu đánh giá

Sử dụng bộ dữ liệu **DAWN (Detection in Adverse Weather Nature)** làm tập dữ liệu đối chứng thực tế.

DAWN cung cấp hình ảnh giao thông trong các điều kiện thời tiết tự nhiên như:

- Sương mù (Fog).
- Mưa (Rain).
- Bão cát (Sand).
- Tuyết (Snow).

Trong phần đánh giá định lượng bằng YOLOv8, nghiên cứu tập trung vào tập con sương mù (Fog), gồm **173 hình ảnh và 342 đối tượng được gán nhãn**.

## 5. Mô hình và cấu hình huấn luyện

Mô hình được tinh chỉnh dựa trên kiến trúc InstructPix2Pix, sử dụng nền tảng Stable Diffusion.

| Thành phần | Cấu hình |
|---|---|
| Mô hình | InstructPix2Pix |
| Mô hình khởi tạo | Stable Diffusion v1.5 |
| Kích thước ảnh | 512 × 512 pixels |
| GPU huấn luyện | NVIDIA Tesla T4 (15GB VRAM) |
| Nền tảng | Google Colab |
| Batch Size | 1 |
| Gradient Accumulation Steps | 8 |
| Learning Rate | 5e-5 |
| Mixed Precision | FP16 |
| Tổng số Training Steps | 5.000 |
| Thời gian huấn luyện | Khoảng 5,36 giờ |

Do giới hạn bộ nhớ GPU, nghiên cứu sử dụng Batch Size bằng 1 kết hợp Gradient Accumulation 8 bước để mô phỏng hiệu ứng Batch Size bằng 8.

Kỹ thuật FP16 Mixed Precision được áp dụng nhằm giảm mức sử dụng bộ nhớ và tăng hiệu quả tính toán trên GPU.

## 6. Kết quả và đánh giá thực nghiệm

### 6.1. Đánh giá trực quan (Qualitative Evaluation)

Kết quả thử nghiệm trên tập dữ liệu kiểm thử cho thấy mô hình có khả năng cải thiện hình ảnh trong điều kiện sương mù và mưa.

**Đối với sương mù (Fog):**

- Giảm lớp màng mờ màu trắng xám bao phủ khung hình.
- Cải thiện độ tương phản cục bộ (Local Contrast).
- Tăng khả năng quan sát các phương tiện ở xa, vạch kẻ đường và đèn tín hiệu giao thông.

**Đối với mưa (Rain):**

- Giảm các vệt mưa che khuất tầm nhìn.
- Cải thiện độ sắc nét của các đường viền phương tiện.
- Hỗ trợ bảo toàn các chi tiết như biển báo và vạch kẻ đường.

Các hình ảnh trước và sau khi khôi phục được sử dụng để minh họa kết quả thực nghiệm.

### 6.2. Đánh giá định lượng bằng YOLOv8

Nghiên cứu tiến hành kiểm thử YOLOv8 trên tập dữ liệu DAWN trong điều kiện sương mù, với quy mô 173 ảnh và 342 đối tượng.

Kết quả so sánh giữa hình ảnh gốc và hình ảnh sau khôi phục:

| Chỉ số | Ảnh gốc (Original) | Ảnh khôi phục (Restored) |
|---|---:|---:|
| Precision | 58,7% | 37,5% |
| Recall | 56,2% | 62,6% |
| mAP@0.5 | 46,5% | 45,3% |
| mAP@0.5:0.95 | 28,5% | 14,6% |

**Nhận xét kết quả:**

- **Recall tăng 6,4 điểm phần trăm:** Từ 56,2% lên 62,6%. Điều này cho thấy YOLOv8 có thể phát hiện thêm một số đối tượng vốn bị bỏ sót trong hình ảnh sương mù ban đầu.
- **Precision giảm:** Từ 58,7% xuống 37,5%. Một nguyên nhân được phân tích trong nghiên cứu là hiện tượng khôi phục quá mức (Over-enhancement) đối với những hình ảnh vốn đã có chất lượng tương đối rõ.
- **mAP@0.5 giảm nhẹ:** Từ 46,5% xuống 45,3%.
- **mAP@0.5:0.95 giảm:** Từ 28,5% xuống 14,6%.

Kết quả cho thấy phương pháp có sự đánh đổi giữa khả năng phát hiện thêm đối tượng và độ chính xác của các dự đoán. Vì vậy, việc khôi phục hình ảnh cần được xem xét theo mức độ suy giảm chất lượng thực tế của từng khung hình.

### 6.3. Đánh giá chất lượng ảnh bằng NIQE và BRISQUE

Bên cạnh đánh giá bằng YOLOv8, nghiên cứu sử dụng hai chỉ số đánh giá chất lượng ảnh không tham chiếu (No-Reference Image Quality Assessment):

- **NIQE (Natural Image Quality Evaluator).**
- **BRISQUE (Blind/Referenceless Image Spatial Quality Evaluator).**

Theo nguyên lý của hai chỉ số, giá trị thấp hơn thường biểu thị chất lượng ảnh tự nhiên tốt hơn.

Một số kết quả đánh giá trên các mẫu ảnh DAWN:

| Tên ảnh | NIQE (Gốc → Khôi phục) | BRISQUE (Gốc → Khôi phục) |
|---|---:|---:|
| foggy-008.jpg | 8,38 → 5,80 | 83,15 → 59,59 |
| foggy-047.jpg | 9,26 → 8,80 | 43,71 → 71,94 |
| mưa_bão_01 | 8,94 → 8,11 | 87,95 → 70,07 |
| rain_storm-018.jpg | 7,70 → 6,88 | 59,72 → 52,00 |
| rain_storm-022.jpg | 6,18 → 5,95 | 52,01 → 51,40 |

**Nhận xét kết quả:**

- Phần lớn các mẫu ảnh được đánh giá có chỉ số NIQE và BRISQUE giảm sau khi khôi phục.
- Một số hình ảnh cho thấy khả năng cải thiện độ tương phản và khả năng quan sát các chi tiết.
- Trường hợp `foggy-047.jpg` ghi nhận BRISQUE tăng từ 43,71 lên 71,94 mặc dù NIQE giảm nhẹ. Nguyên nhân được phân tích là hiện tượng xuất hiện nhiễu khối (Blocky Artifacts) và biến dạng không gian trong quá trình khôi phục.

Kết quả cho thấy mô hình có khả năng cải thiện chất lượng trên nhiều mẫu ảnh, tuy nhiên vẫn tồn tại những trường hợp khôi phục chưa tốt.

## 7. Hạn chế của phương pháp

Qua quá trình thực nghiệm, nghiên cứu ghi nhận một số hạn chế:

- Mô hình khuếch tán yêu cầu tài nguyên tính toán lớn, chưa tối ưu cho xử lý thời gian thực.
- Hiện tượng khôi phục quá mức có thể xảy ra đối với hình ảnh vốn đã tương đối rõ nét.
- Một số hình ảnh sau khôi phục vẫn xuất hiện nhiễu giả hoặc biến dạng chi tiết.
- Kết quả đánh giá nhận diện cho thấy Precision và mAP có thể suy giảm dù Recall được cải thiện.
- Nghiên cứu hiện tập trung vào xử lý hình ảnh tĩnh, chưa đánh giá đầy đủ trên chuỗi video liên tục.

## 8. Hướng phát triển

Một số hướng phát triển được đề xuất:

1. **Adaptive Preprocessing:** Tích hợp mô hình phân loại mức độ thời tiết (Weather Severity Classifier) để xác định khi nào cần kích hoạt module khôi phục.
2. **ControlNet:** Nghiên cứu ứng dụng ControlNet nhằm kiểm soát cấu trúc hình ảnh tốt hơn và hạn chế hiện tượng thay đổi chi tiết nền.
3. **Edge Deployment:** Tối ưu mô hình bằng Model Quantization và TensorRT để hướng đến triển khai trên phần cứng nhúng.
4. **Video Restoration:** Mở rộng từ xử lý ảnh tĩnh sang khôi phục video và kết hợp các thuật toán Multi-Object Tracking như BoT-SORT hoặc DeepSORT.

## 9. Ứng dụng Demo (Streamlit)

**Trạng thái: Đang phát triển (In Progress).**

Ứng dụng web được xây dựng bằng Streamlit nhằm cung cấp giao diện trực quan để thử nghiệm mô hình khôi phục hình ảnh.

Các chức năng dự kiến:

1. Tải lên hình ảnh giao thông từ thiết bị.
2. Lựa chọn chế độ khôi phục: Rain hoặc Fog.
3. Thực hiện khôi phục hình ảnh bằng mô hình InstructPix2Pix đã tinh chỉnh.
4. Hiển thị và so sánh hình ảnh trước và sau khi khôi phục.
5. Tải xuống hình ảnh kết quả.

## 10. Công nghệ sử dụng

| Nhóm | Công nghệ |
|---|---|
| Ngôn ngữ lập trình | Python |
| Deep Learning | PyTorch |
| Generative AI | Stable Diffusion, InstructPix2Pix |
| Model Framework | Hugging Face Diffusers |
| Object Detection | YOLOv8 |
| Image Processing | OpenCV, Pillow |
| Training Environment | Google Colab |
| Web Application | Streamlit (đang phát triển) |

## 11. Cấu trúc Repository

```text
AdverseWeather-Restoration/
│
├── app.py
│
├── src/
│   ├── model_loader.py
│   ├── inference.py
│   └── prompts.py
│
├── notebooks/
│   ├── training.ipynb
│   └── evaluation.ipynb
│
├── models/
│   └── README.md
│
├── dataset/
│   └── README.md
│
├── requirements.txt
├── .gitignore
└── README.md
