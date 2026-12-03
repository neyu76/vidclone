# EP06 La Mala Hora (New Mexico): lịch sử dựng, từ ý tưởng đến video hoàn chỉnh

Tập TT-001 của series bang Mỹ. Video cuối: `EP06_LaMalaHora_DarkAtlas.mp4` (1080×1920, 71,8 s, QA 11/11 ĐẠT). Tập này đang chờ người dùng duyệt "Đạt"; chưa ghi vào PROJECT_STATE hay SERIES_PLAN.
Mọi lệnh dưới đây chạy trong thư mục `dark_atlas/` (gọi tắt là DA), dùng Python của venv `~/.darkatlas-venv` (cài theo `requirements.txt`).

## 1. Chuẩn bị kit (22/11, commit 56354ac)
- Tải `DarkAtlas_US_States_Kit_2026-11-21.zip` từ Drive về `styles/dark-atlas-tales/`. File lớn (WAV gốc, video mẫu) lấy lại bằng `fetch_kit.sh`.
- Sửa để chạy được trên Linux:
  - Font chỉ có trên Windows được thay bằng Gelasio Bold và Kalam (giấy phép OFL).
  - `mix_episode.py` dùng bản `.mp3` của nhạc nền khi thiếu file `.wav`.
- Kiểm tra lại: ảnh tĩnh EP02/EP04/EP05 đều render được; chạy `qa_full` trên EP05 v3 đã duyệt cho kết quả 11/11.

## 2. Kịch bản bằng bộ TikTok suite v4.0 (22/11, commit 2eb312f)
1. **ADAPT_SKILLS:** tạo 3 skill riêng cho kênh (`darkatlas-topic-studio`, `darkatlas-script-all-in-one`, `darkatlas-studio-doctor`) và `tiktok_script_assembler.py`. Bổ sung thêm 2 lệnh: `atlas-audit` (khuôn 10 nhịp) và `kit-scenes` (phân cảnh khớp với kit).
2. **Chọn đề tài:**
   - Chạy 5-Axis Twin Check với các tập đã có (Belsnickel, Kushtaka, Nimerigar, Kuchisake-onna) và video mẫu, rồi chọn La Mala Hora (New Mexico).
   - Kết quả nằm ở `TT/TT-001_TT_TOPIC_PACKET_V1.yaml`, `TT/TT-001_TWIN_SEO_SHORTLIST.json` và `SOURCES.md`.
3. **Viết từng phần P01→P04** (`TT/PARTS/`), qua `verify-part` → `opening-audit` → `stitch-draft` → `beat-audit` → `atlas-audit` → QA P0/P1.
   - Viết 5 hook (`TT/TT-001_HOOK_DRAFTS.md`), chọn 1: *"…a woman in black is standing at the crossroads... keep walking."*
   - Sửa trong vòng này:
     - Nhịp 1 của P01 rơi vào giây 9,1, nên tách câu (R2).
     - Bản 180 từ cho thời lượng ước tính 78,3 s, nên cắt còn 178 từ.
     - "empty road" đổi thành "at a crossroads" cho khớp chuỗi cảnh.
     - Nới `atlas-audit` cho khớp các tập đã duyệt: lệnh nói ≤ 6 từ, 1–2 dấu "…".
     - Sửa lỗi cột từ trong `kit-scenes` và cách chia cụm phụ đề.
4. **Lock-export:** `TT/out/01-TT-SCRIPT`, `02-TT-VOICE`, `03-TT-TIMELINE.csv`, `04-TT-MANIFEST.json`, `05-TT-KIT-SCENES/NOTES` và `TT-001_QA_REPORT.md`. Kịch bản chốt: `script.txt` (178 từ).

## 3. Giọng đọc (22/11)
```bash
cd EP06_la_mala_hora
SONIC_API_KEY=<key> python ../tools/sonic_tts.py speak script.txt voice_milo.mp3 --voice GUDYcgRAONiI1nXDcNQQ --speed 1.05
PYTHONIOENCODING=utf-8 python -I ../tools/transcribe.py . voice_milo.mp3
python -I ../tools/check_transcript.py .
```
- **Bản thô:** 77,0 s với 23 chỗ nghỉ dài hơn 0,35 s (giới hạn ≤ 18; thời lượng cũng vượt mục tiêu). Tốn khoảng 1.526 credit Sonic.
- **Whisper bịa câu "At that exact moment":** transcribe lại riêng đoạn đó thì thấy câu này không có trong âm thanh, nên sửa JSON.
- **Rút ngắn chỗ nghỉ và tăng tốc nhẹ** thay vì tạo lại giọng. Giữ 4 chỗ nghỉ kịch tính:
```bash
mv voice_milo.mp3 voice_milo_raw.mp3; mv voice_milo_transcript.json voice_milo_raw_transcript.json
python -I ../tools/fit_voice.py voice_milo_raw.mp3 voice_milo.mp3 --keep "6.87:0.6,13.61:0.6,55.50:0.6,73.48:0.55" --cap 0.33 --tempo 0.97
PYTHONIOENCODING=utf-8 python -I ../tools/transcribe.py . voice_milo.mp3
python -I ../tools/check_transcript.py .      # OK
```
→ 71,16 s, 150 từ/phút.

## 4. SFX riêng của tập (22/11)
Phiên này không có Magnific (báo giá: 8 s = 40 credit), nên tự tổng hợp 3 tiếng bằng code (0 credit):
```bash
python -I tools/synth_sfx_ep06.py .
```
Tạo ra `assets/sfx/ep06_la_mala_hora/`:
- `church_bell_toll_single` (5,8 s): chuông nhà thờ.
- `mala_hora_breath_rasp` (4 s): tiếng thở khàn của chính La Mala Hora, dùng cho jumpscare và cảnh lộ mặt.
- `rebozo_rustle_gravel` (2,5 s): khăn choàng sột soạt và bước chân trên sỏi.

Lỗi gặp phải: phần reverb lệch độ dài mảng (lỗi broadcast). Sửa bằng cách đệm `fftconvolve` cho đủ `len(x)+n`.

Cue: `sfx_cues.json` (33 cue):
- Gió nền suốt video.
- Jumpscare 3 lớp tiếng thở khàn kèm sub_boom ở giây 0,83–0,87.
- Chuông, drone, tiếng khăn choàng, cùng các tiếng ở cảnh tiêu đề, cảnh "terrifying part" và cảnh lộ mặt.

```bash
python -I tools/build_sfx.py EP06_la_mala_hora EP06_la_mala_hora/sfx_cues.json EP06_la_mala_hora/sfx.wav
python -I tools/mix_episode.py EP06_la_mala_hora/voice_milo.mp3 EP06_la_mala_hora/mix.wav 71.91 --sfx EP06_la_mala_hora/sfx.wav --sfx_gain 1.0 --bed us_bed_master_5min.wav
```
Đỉnh SFX ban đầu là 2,01; `build_sfx` chuẩn hoá về 0,9. Sau khi trộn, âm lượng tổng là −16 LUFS, nhạc nền ở −25 LUFS.

## 5. Dựng hình: `tools/render_ep06.py` (33 cảnh)
Lấy `render_ep05.py` làm khung, rồi đổi để tập này khác các tập trước:

| Phần | Bản cuối |
|---|---|
| Jumpscare (s0j) | 0,85 s, kết thúc ở `T("walking",1)`, chớp tím, mặt quái vật há miệng |
| Thẻ hook (s3) | "KEEP WALKING." đỏ trên nền đen, bóng người đi ngang |
| Tiêu đề | ngọn nến trên descanso (thánh giá ven đường) tắt dần, khói thành chữ LA MALA HORA, chuyển cảnh mờ 0,27 s |
| Chuyển cảnh | `shadow_wipe_mask`: khăn choàng quét ngang ở cảnh s7 và s15 (WP 0,32 s) |
| Camera | trượt ngang (các tập trước dùng đẩy vào) |
| Màu | gần đơn sắc `lum mix 0.28`, tông chàm/tím `img*[0.95,0.94,1.08]+[2,0,6]` |
| Lộ mặt | s21: lưng chuyển dần sang góc ba phần tư; s21b: quay mặt, miệng mở sau chữ "home" |
| Kết | `END = VOICE_END + 0.75` |

Kiểm tra ảnh tĩnh trước khi render toàn bộ: `python -I tools/render_ep06.py . "t1,t2,…" stillsX.jpg`, cho ra `stillsA`–`stillsD.jpg`. Sửa tạo hình và phụ đề qua nhiều vòng đến khi sạch.

**Render toàn bộ:**
- Lần 1 dừng ở khung khoảng 1.945 (64,8 s). Lần 2 hết RAM (OOM khoảng 13 GB) ở khung khoảng 1.800/2.158.
- Cách xử lý: render theo đoạn (commit 0c0fc7b):
```bash
for a in 0 540 1080 1620; do RENDER_RANGE=$a:$((a+540)) python -I tools/render_ep06.py . || exit 1; done
ls EP06_la_mala_hora/seg_*.mp4 | sed "s|EP06_la_mala_hora/|file '|;s|$|'|" > EP06_la_mala_hora/segs.txt
ffmpeg -y -f concat -safe 0 -i EP06_la_mala_hora/segs.txt -c copy EP06_la_mala_hora/ep06_noaudio.mp4
```

## 6. Ghép và QA (22/11)
```bash
ffmpeg -y -i EP06_la_mala_hora/ep06_noaudio.mp4 -i EP06_la_mala_hora/mix.wav -map 0:v -map 1:a -c:v copy -c:a aac -b:a 192k -shortest -movflags +faststart EP06_la_mala_hora/EP06_LaMalaHora_DarkAtlas.mp4
python -I tools/qa_full.py EP06_la_mala_hora/EP06_LaMalaHora_DarkAtlas.mp4
```
| Chỉ số | Kết quả | Cho phép |
|---|---|---|
| Thời lượng | 71,8 s | 68–78 |
| Số lần cắt | 32 | 26–34 |
| Cảnh trung bình / dài nhất | 2,18 / 5,17 s | 2,1–2,7 / ≤ 7 |
| Khung đứng yên | 0,078 | > 0 |
| Từ/phút | 150 | 138–152 |
| Chỗ nghỉ > 0,35 s | 3 | ≤ 18 |
| LUFS / đỉnh | −16,0 / −1,7 dBFS | −16 ± 0,5 / ≤ −1,0 |
| Nói − nghỉ | 2,6 dB | 1–5 |
| Đoạn lặng < −45 dB | 0 | 0 |

`qa_sheet.jpg` (1 khung mỗi giây) đã được xem lại bằng mắt. `TITLE.txt` chứa tiêu đề, mô tả và hashtag. Video chưa được đăng ở đâu.

## Còn lại
- Chờ người dùng duyệt "Đạt", rồi ghi PROJECT_STATE và SERIES_PLAN.
- Tuỳ chọn: thay 3 SFX tự tổng hợp bằng bản Magnific/ElevenLabs (khoảng 40 credit).
