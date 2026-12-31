# Mundus Dev fast Windows 一鍵安裝包（非官方，繁體中文）

拖一張 360 度照片進去，大約半分鐘變成可以轉頭看的 3D 場景。全部在自己的電腦上跑，照片不會上傳。

### 📦 [下載安裝包](https://github.com/emilyduet/mundus-dev-fast-windows/releases/latest)（點進去選 `mundus-dev-fast-windows-oneclick.zip`）

⭐ **覺得有用，請按這一頁右上角的「Star」**，讓更多人找得到。

**這不是官方版本。** 模型 [Mundus Dev](https://github.com/speridlabs/mundus-dev) 是 Sperid Labs 的作品，官方只支援 Linux。我們把它的快速版（fast）改到能在 Windows 跑，再加上安裝程式和拖照片的網頁。

![按範例「湖邊日出」做出來的 3D 場景](samples/screenshot.jpg)

## 先看這三件事
1. **要 360 度照片**：360 相機，或手機「全景球」拍的那種，寬剛好是高的 2 倍，寬至少 2048。一般照片、手機橫掃的長條全景都不能用
2. **站在原地附近看最清楚**：可以轉頭、前後左右移動一點點。走遠了，家具背後和照片沒拍到的地方會破。這是快速版本來就有的限制
3. **不可以商用散布**：可以自己玩、評估、研究，不可以拿去賣或做成線上服務

## 電腦要多大
- Windows 10 或 11（64 位元）
- NVIDIA 顯示卡 8 GB 以上，驅動程式 580 以上，官方建議 24 GB。**我們只在單張 RTX 5090（32 GB）、Windows 11 測過，其他卡都沒測過**。不限制時最多用到 12.2 GB；用軟體把上限壓到 4～6 GB 模擬，也跑得完，慢約 4 秒，畫質幾乎一樣
- 硬碟：安裝過程約 12 GB，裝好後約 4.8 GB
- 不用先裝 Python、CUDA Toolkit、Visual Studio。需要 Microsoft Visual C++ 執行階段（大部分電腦已經有，沒有的話安裝程式會告訴你去哪裡下載）

## 怎麼裝
1. 下載 [mundus-dev-fast-windows-oneclick.zip](https://github.com/emilyduet/mundus-dev-fast-windows/releases/latest)，解壓縮到短一點的位置，例如 `D:\Mundus`（名字有中文、有空白都可以，整個路徑最多 81 個字）
2. 點 `安裝.bat`。它會先檢查顯示卡和硬碟，不夠就停
3. 看清楚要下載什麼和授權，輸入 Y 同意。總共約 3.5 GB
4. 等它跑完。網路斷了再點一次，會接著抓
5. 點桌面的「360 照片變 3D 場景」或 `啟動.bat`，瀏覽器會打開。先按範例「臥室」試試

Windows 可能會跳「Windows 已保護您的電腦」，因為這些檔案沒有數位簽章。這是真的沒有簽章，不是誤報；你信任來源再按「其他資訊」→「仍要執行」。我們不會叫你關防毒。

## 怎麼用
- 照片拖進左邊的框，或點一下選檔案
- 滑鼠拖曳轉頭，滾輪前後移動
- 「存成一個網頁檔」：約 22 MB，傳給別人用瀏覽器就能看，不用裝任何東西
- 做好的場景都在 `output` 資料夾
- 關掉黑色視窗就結束，顯示卡也會放掉

不想開網頁：`.\啟動.bat 照片.jpg`；檢查有沒有裝好：`.\啟動.bat --check`

## 移除
點 `解除安裝.bat`。會刪掉程式和模型，你做好的場景會留著。

## 踩過的坑
- 官方存檔用的 `fornax` 只有 Linux 版，也沒有原始碼，所以存檔是我們自己寫的
- `flex_gemm` 在 Windows 要自己編譯 CUDA 程式，我們改寫成純 PyTorch
- 官方的 `dev` 版可以補沒拍到的地方、用文字產生場景，但要 Linux 和 64 GB 的下載，**這一包沒有**
- 打開場景如果看到的是屋頂外面，是鏡頭位置沒設好。這一包已經設成從房間裡面開始

## 授權
Mundus Dev 和 Orb 用 Sperid Labs 的授權；我們改的部分也是同一份條款。MoGe-3 的權重微軟標示 CC BY-NC-SA 4.0。完整清單和我們改了什麼：[THIRD-PARTY.md](THIRD-PARTY.md)、[LICENSE](LICENSE)、`licenses` 資料夾。

你做出來的場景：Sperid Labs 不主張擁有，也不要求標示。要拿去賣或商用之前，先自己看過官方授權和 MoGe-3 的非商用條款。

製作：[EmilyDuet](https://www.youtube.com/@EmilyDuet)
