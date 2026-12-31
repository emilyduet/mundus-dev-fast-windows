# 用到的東西、授權、我們改了什麼

| 東西 | 作者 | 怎麼來的 | 授權 |
|---|---|---|---|
| Mundus Dev（只有 `fast` 快速版） | Sperid Labs Corp. | `app/mundus`，來自 https://github.com/speridlabs/mundus-dev 版本 `f6d984f9`，**有改** | Mundus Dev Open Weights License Agreement（`licenses/LICENSE-Mundus-Dev-SperidLabs.md`） |
| Orb | Sperid Labs Corp. | `app/orb`，來自 https://github.com/speridlabs/orb 版本 `7202a2c4`，沒改 | Orb Software License Agreement（`licenses/LICENSE-Orb-SperidLabs.md`） |
| MoGe 程式 | Microsoft；DINOv2 部分是 Meta | `app/moge`，來自 https://github.com/microsoft/MoGe 版本 `74fbce05`，只留推論要用的部分 | MIT，DINOv2 部分是 Apache-2.0（`licenses/LICENSE-MoGe-code-MIT-Apache.txt`） |
| MoGe-3 模型權重 | Microsoft | **這一包裡沒有**。安裝時從 https://huggingface.co/speridlabs/mundus-dev 下載（版本 `8198a173`） | Mundus 的頁面附的是 MoGe 的 MIT／Apache 文件；微軟自己的[模型頁](https://huggingface.co/microsoft/moge-3-vitl)標 **CC BY-NC-SA 4.0**，不可商用。我們照比較嚴的那個說明 |
| utils3d | EasternJournalist | `app/utils3d_moge`，來自 https://github.com/EasternJournalist/utils3d-moge 版本 `62f09d58`，沒改 | MIT（`licenses/LICENSE-utils3d-MIT.txt`） |
| FlexGEMM 的介面 | Jianfeng Xiang | `app/flex_gemm` 是我們照它的介面用純 PyTorch 重寫的 | 原作 MIT（`licenses/LICENSE-FlexGEMM-MIT.txt`） |
| SuperSplat Viewer（看 3D 的網頁） | PlayCanvas | `viewer/` | MIT（`licenses/LICENSE-PlayCanvas-SuperSplat-viewer-MIT.txt`） |
| 範例照片 Lythwood Room、Lakeside Sunrise | Poly Haven | `samples/`，轉成 JPG | CC0 |
| PyTorch、torchvision（含 NVIDIA CUDA 執行檔） | PyTorch；NVIDIA | 安裝時從 download.pytorch.org 下載 | BSD-3-Clause；NVIDIA CUDA EULA |
| Python 3.12 和 `requirements.txt` 的套件 | 各自的作者 | 安裝時從 nuget.org、pypi.org 下載 | 各自的授權 |

iris-360（用文字產生全景圖的模型）**沒有**放進來，也不會下載。`app/iris360` 只是讓程式能啟動的替身，裡面沒有它的程式。

## 我們改了什麼（EmilyDuet，2026-12-31）
- `mundus/splat_files.py`（新增）：自己寫 PLY 和 SOG 存檔，取代只有 Linux 版、沒公開原始碼的 `fornax`
- `mundus/types/world.py`：沒有 `fornax` 就改用上面那個
- `mundus/memory.py`：在 Windows 用 `psutil` 看剩多少記憶體
- `mundus/model/__init__.py`、`mundus/__init__.py`：拿掉 `dev` 版（要 Linux 和 64 GB 的下載）
- `flex_gemm/`：純 PyTorch 重寫，不用在 Windows 編譯 CUDA 程式
