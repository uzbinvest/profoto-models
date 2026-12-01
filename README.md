# ProFoto — AI modellar

[ProFoto](https://github.com/uzbinvest/Profoto) Android ilovasi foydalanadigan AI modellarning ochiq nusxasi.
Ilova modellarni faqat shu reponing **[v1 release](../../releases/tag/v1)** sidan yuklab oladi va har bir faylni
SHA-256 bilan tekshiradi — boshqa loyihalarning serverlariga bog'liq emas.

Modellar `models.txt` da ro'yxatlangan. Release ni `Modellarni joylash` workflow'i yaratadi:
har bir faylni yuklab oladi, SHA-256 ni tekshiradi va release ga joylaydi.
Yangi model qo'shish uchun `models.txt` ga qator qo'shish kifoya.

| Fayl | Vazifasi | Hajmi | Mualliflar | Litsenziya |
|---|---|---|---|---|
| `gfpgan_1.4.onnx` | Yuzni tiklash | 340 MB | TencentARC — [GFPGAN](https://github.com/TencentARC/GFPGAN) | Apache-2.0 |
| `codeformer.onnx` | Tabiiy yuz tiklash | 377 MB | S-Lab, NTU — [CodeFormer](https://github.com/sczhou/CodeFormer) | S-Lab License 1.0 — **faqat notijorat** |
| `restoreformer_plus_plus.onnx` | Yuzni tiklash (o'xshashlikni saqlab) | 294 MB | [RestoreFormer++](https://github.com/wzhouxiff/RestoreFormerPlusPlus) | Apache-2.0 |
| `gpen_bfr_512.onnx` | Juda xira yuzlar | 284 MB | Alibaba DAMO — [GPEN](https://github.com/yangxy/GPEN) | **faqat notijorat** |
| `real_esrgan_x2.onnx` | Tiniqlik (yengil blur) | 70 MB | [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN) | BSD-3-Clause |
| `ultra_sharp_2_x4.onnx` | Tiniqlik + tekstura | 52 MB | Kim2091 — [4x-UltraSharpV2](https://huggingface.co/Kim2091/UltraSharpV2) | CC-BY-NC-SA 4.0 — **faqat notijorat** |
| `modnet.onnx` | Odamni fondan ajratish | 26 MB | [MODNet](https://github.com/ZHKKKe/MODNet) | Apache-2.0 |
| `sd15_realistic_vision_v6_q8_0.gguf` | Fotorealistik qayta chizish (Stable Diffusion 1.5) | 1.97 GB | SG161222 — [Realistic Vision V6.0 B1](https://huggingface.co/SG161222/Realistic_Vision_V6.0_B1_noVAE) + [vae-ft-mse-840000](https://huggingface.co/stabilityai/sd-vae-ft-mse-original) | CreativeML OpenRAIL-M |
| `sd15_cyberrealistic_q8_0.gguf` | Fotorealistik qayta chizish (Stable Diffusion 1.5) | 1.80 GB | Cyberdelia — [CyberRealistic](https://huggingface.co/cyberdelia/CyberRealistic) (FINAL) | CreativeML OpenRAIL-M |
| `sd15_absolute_reality_181_q8_0.gguf` | Fotorealistik qayta chizish (Stable Diffusion 1.5) | 1.80 GB | Lykon — [AbsoluteReality 1.8.1](https://huggingface.co/Lykon/AbsoluteReality) | CreativeML OpenRAIL-M |

ONNX formatiga o'tkazilgan nusxalar [FaceFusion](https://github.com/facefusion/facefusion-assets) loyihasidan olingan.

## Stable Diffusion 1.5 modellari (GGUF)
`sd15_*.gguf` fayllarni `SD 1.5 modellar (GGUF)` workflow'i (`.github/workflows/sd15.yml`) yaratadi: har bir checkpoint ni
HuggingFace dan yuklab, [stable-diffusion.cpp](https://github.com/leejet/stable-diffusion.cpp) bilan bitta GGUF faylga o'tkazadi
(UNet va CLIP — q8_0, VAE — f16), `test/portrait.jpg` da img2img sinovidan o'tkazadi va release ga SHA-256 bilan joylaydi.
ProFoto ilovasi xuddi shu stable-diffusion.cpp versiyasidan foydalanadi (`SDCPP_COMMIT`) — ikkalasi birga yangilanadi.

Bu modellar [CreativeML OpenRAIL-M](https://huggingface.co/spaces/CompVis/stable-diffusion-license) litsenziyasi ostida
(AbsoluteReality uchun litsenziya muallifning [Civitai sahifasida](https://civitai.com/models/81458) ko'rsatilgan): tijoriy foydalanish
mumkin, lekin litsenziyadagi foydalanish cheklovlari (zararli, noqonuniy, kimnidir aldash yoki kamsitishga qaratilgan kontent yaratmaslik)
barcha foydalanuvchilar uchun majburiy va nusxa tarqatilganda shu shartlar bilan birga berilishi kerak.
Har bir model o'z mualliflarining litsenziyasiga bo'ysunadi; CodeFormer, GPEN va UltraSharp tijoriy maqsadda ishlatilmasligi kerak.
