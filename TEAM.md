# LAB 21 · Nhóm

Tên nhóm: cá nhân · Lớp: L3B · Repo: K5-L3B-Track3-Day21-LeHaiLan-2A202603915-LoRASFT

| STT | Họ và tên | MSSV | Vai trò | Đã nộp link LMS |
|---|---|---|---|---|
| 1 | Le Hai Lan | 2A202603915 | Làm toàn bộ CP1–CP4 và báo cáo | Rồi |

# Cá nhân

## LeHaiLan-2A202603915

- Checkpoint đã làm: CP1 / CP2 / CP3 / CP4
- Đã làm gì: Tôi chạy mask audit và viết nhận xét, smoke train trên RTX 3050, rồi train LoRA full trên Colab T4 (1040 dòng, 11.3 phút). Sau đó tôi so sánh base (zero/few) với adapted trên 60 task dev, k=3, có regression SQL, rồi export GGUF f16/Q8_0/Q4_K_M và chạy lại 30 task dev trên llama-server. Tôi xử lý các lỗi môi trường (triton trên Windows, OOM khi đánh giá, thiếu thư viện CUDA 12 cho llama.cpp) và viết REPORT.
- Đóng góp: 100%
