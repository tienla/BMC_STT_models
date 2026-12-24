# BMC_STT_models

Bản sao tạm thời của các mô hình mà thư viện BMC_STT dùng, để ứng dụng tải về. Giữ nguyên tệp gốc, không sửa đổi.

Thư mục `tienla/` theo đường dẫn mà thư viện dùng hiện nay; `doanhlt/` và `cun-research/` giữ cho bản thư viện cũ.

| Mô hình | Nguồn (Hugging Face) | Giấy phép |
|---|---|---|
| Nhận dạng, lượt 1 | [doanhlt/cabin-asr-vi-zipformer-streaming-r1](https://huggingface.co/doanhlt/cabin-asr-vi-zipformer-streaming-r1) | Apache-2.0 |
| Nhận dạng, lượt 2 | [doanhlt/cabin-asr-vi-zipformer-offline-r3](https://huggingface.co/doanhlt/cabin-asr-vi-zipformer-offline-r3) | Apache-2.0 |
| Dấu câu, viết hoa | [cun-research/CunCAPU](https://huggingface.co/cun-research/CunCAPU) | Trọng số CC BY-SA 4.0, xem `MODEL_LICENSE.md` cạnh mô hình |

Đường dẫn giữ dạng `<repo>/resolve/<revision>/<thư mục>/<tệp>`, nên chỉ cần đổi `baseUrl`:

```dart
ModelStore(dir, baseUrl: 'https://raw.githubusercontent.com/tienla/BMC_STT_models/main')
```

Thư viện kiểm tra SHA-256 của từng tệp sau khi tải.
