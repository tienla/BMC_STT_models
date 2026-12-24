---
license: apache-2.0
language:
- vi
pipeline_tag: automatic-speech-recognition
library_name: sherpa-onnx
base_model:
- doanhlt/cabin-asr-vi-zipformer-streaming-r1
- doanhlt/cabin-asr-vi-zipformer-offline-r3
tags:
- onnx
- zipformer
- vietnamese
---

# viet-stt-asr

Bản sao nguyên vẹn của hai mô hình nhận dạng tiếng Việt mà thư viện viet_stt dùng. Không sửa đổi trọng số.

| Thư mục | Vai trò | Nguồn gốc |
|---|---|---|
| `streaming/` | Lượt 1: hiện chữ trong lúc nói | [doanhlt/cabin-asr-vi-zipformer-streaming-r1](https://huggingface.co/doanhlt/cabin-asr-vi-zipformer-streaming-r1), thư mục `package-c32` |
| `final/` | Lượt 2: chốt câu | [doanhlt/cabin-asr-vi-zipformer-offline-r3](https://huggingface.co/doanhlt/cabin-asr-vi-zipformer-offline-r3), thư mục `package` |

Mô hình do **doanhlt** (Cabin) huấn luyện, phát triển từ [zzasdf/viet_iter3_pseudo_label](https://huggingface.co/zzasdf/viet_iter3_pseudo_label). Phiên bản gốc chính xác ghi trong `SOURCE.txt`; dữ liệu huấn luyện, kết quả đo và ghi công xem `MODEL_CARD.md` trong từng thư mục.

Giấy phép: Apache-2.0, xem `LICENSE`.
