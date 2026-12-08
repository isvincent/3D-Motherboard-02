# 主機板立體拆解教室 · Motherboard Exploded-View Lab

以瀏覽器即時運算的 **3D 互動教材**，帶學生認識目前常見 ATX 主機板的結構、重要元件與運作原理。
場景是一間電腦實驗室：工作桌上有可拆解的主機板、電源供應器、示波器、三用電表與監控螢幕，
工程師老師會走到元件旁邊指著講解（含**中文語音**），同學會出題考大家。

> 不需安裝任何軟體，用 Chrome / Edge / Safari / Firefox 開啟即可；也能「安裝」成 App（PWA）離線使用。

---

## 功能一覽

| 類別 | 內容 |
| --- | --- |
| 3D 場景 | 實驗室（地板、牆面、窗戶、門、層架、吊燈、時鐘）、工作桌、抽屜櫃、板凳、電腦主機 |
| 主機板模型 | 20 個元件，依 ATX 30.5 × 24.4 cm 比例建模：PCB、CPU 插槽、CPU、散熱器、VRM、DIMM、DDR5、PCIe、顯示卡、M.2、晶片組、SATA、24-pin、8-pin、背板 I/O、BIOS、CMOS 電池、音效、排針、PSU |
| 拆解動畫 | 「拆解／組裝」按鈕與滑桿，元件依層次分離（散熱器升起、記憶體展開、顯示卡前移、散熱片與擋板拆下） |
| 元件教學 | 點元件 → 高亮、鏡頭飛到元件、說明卡（介紹、規格重點、運作原理） |
| 運轉物件 | CPU／顯示卡／PSU／機殼風扇（轉速隨溫度變化）、RGB 燈效、會走的時鐘、可拉開的抽屜、可開關的檯燈 |
| 儀表與顯示器 | 硬體監控螢幕（溫度、負載、時脈、Vcore、功耗、轉速、歷史曲線）、示波器（VRM 開關波形與漣波）、三用電表、Q-Code 除錯燈、狀態 LED、牆面架構圖 |
| 人物互動 | 老師：走位、指向元件、揮手、對話泡泡＋語音講解；同學：聊天、出題 |
| 教學模式 | 自由探索、資料傳輸（8 條匯流排光點動畫）、供電路徑、開機流程（9 步 POST）、隨堂測驗 |
| 語音 | Web Speech API 中文朗讀，可開關、可調語速；開機流程自動播放時會等老師講完才進下一步 |
| 音效 | Tone.js：選取音、拆解氣流聲、POST 嗶聲、答對／答錯音、風扇噪音（隨轉速變化） |
| RWD | 桌機、平板、手機直式、手機橫式皆有專屬版面；支援瀏海與底部手勢列安全區 |
| PWA | 可安裝到主畫面／桌面，第一次開啟後可離線使用 |

## 操作方式

| 動作 | 桌機 | 手機／平板 |
| --- | --- | --- |
| 旋轉視角 | 左鍵拖曳 | 單指拖曳 |
| 縮放 | 滾輪 | 雙指開合 |
| 平移 | 右鍵拖曳 | 雙指拖曳 |
| 選取元件／人物／物品 | 點擊 | 點一下 |
| 回到全景 | 「全景」按鈕或 `H` 鍵 | 「全景」按鈕 |
| 拆解／組裝 | 「拆解」按鈕或空白鍵 | 「拆解」按鈕 |
| 關閉說明 | `Esc` | 說明卡右上角 × |

小提示：主機板右上角的**紅色電源鍵**可直接開始「開機流程」；點檯燈可開關燈、點抽屜可拉開、點電腦主機可切換燈效、點螢幕可切換監控／規格頁。

## 專案結構

```
.
├── index.html             # 首頁（全部程式、樣式與教學資料都在這個檔案）
├── manifest.webmanifest   # PWA 設定：名稱、圖示、顏色、顯示模式
├── sw.js                  # Service Worker：離線快取
├── icons/
│   ├── icon.svg               # 向量圖示（瀏覽器分頁）
│   ├── favicon-32.png
│   ├── icon-192.png           # PWA 圖示
│   ├── icon-512.png
│   ├── icon-maskable-512.png  # Android 自適應圖示
│   └── apple-touch-icon.png   # iOS 主畫面圖示
├── .nojekyll              # 讓 GitHub Pages 原樣提供檔案
├── .gitignore
└── README.md
```

## 本機執行

PWA 與語音需要透過 `http://localhost` 或 `https://` 開啟（直接雙擊 `index.html` 也能看 3D，但不會啟用離線功能）。

```bash
# 方法一：Python
python -m http.server 8765

# 方法二：Node.js
npx serve .
```

然後開啟 <http://localhost:8765>。

## 上傳到 GitHub 並發布（GitHub Pages）

1. 在 GitHub 建立新的儲存庫（例如 `motherboard-3d-lab`）。
2. 在專案資料夾執行：

   ```bash
   git init
   git add .
   git commit -m "主機板立體拆解教室"
   git branch -M main
   git remote add origin https://github.com/<你的帳號>/motherboard-3d-lab.git
   git push -u origin main
   ```

   或者直接在 GitHub 網頁按 **Add file → Upload files**，把上方結構中的所有檔案（含 `icons` 資料夾）拖曳上傳。
3. 到儲存庫 **Settings → Pages**，Source 選 **Deploy from a branch**，Branch 選 `main`、資料夾 `/ (root)`，按 Save。
4. 約一分鐘後，網址會是 `https://<你的帳號>.github.io/motherboard-3d-lab/`。

> 所有路徑都是相對路徑，放在 GitHub Pages 子路徑下也能正常運作。

### 更新版本

修改任何檔案後，請把 `sw.js` 第一行的 `VERSION`（例如 `mb-lab-v2` → `mb-lab-v3`）加一，
使用者下次開啟時就會取得新版，不會一直看到舊的快取。

## PWA 說明

- **安裝**：Chrome／Edge 會在工具列出現「安裝 App」按鈕（或網址列的安裝圖示）；iPhone／iPad 用 Safari 的「分享 → 加入主畫面」。
- **離線**：第一次在有網路的情況下開啟後，網頁本體與 Three.js、GSAP、Tone.js 函式庫都會被快取，之後離線也能使用。
- 字型（Noto Sans TC）也會在第一次載入時快取；未快取時會改用系統內建中文字型。

## 語音講解說明

- 使用瀏覽器內建的 **Web Speech API**，不需金鑰、不需上網；聲音取決於作業系統安裝的中文語音。
  - Windows：設定 → 時間與語言 → 語音，可加裝「中文（台灣）」語音。
  - Edge 內建高品質的 *Microsoft … Online (Natural)* 中文語音，效果最好。
  - iOS／macOS：設定 → 輔助使用 → 朗讀內容 → 聲音，可下載「美佳」等中文（台灣）語音。
- 瀏覽器規定語音必須在使用者互動之後才能播放，所以開頁的歡迎詞不會發聲；**點一下畫面後**就會開始朗讀。
- 下方工具列可切換「語音：開／關」與「慢速／中速／快速」，設定會記在瀏覽器中。

## 技術

| 用途 | 技術 |
| --- | --- |
| 3D 幾何、材質、光源、陰影、鏡頭 | [Three.js](https://threejs.org/) r160（OrbitControls、RoomEnvironment、RoundedBoxGeometry） |
| 鏡頭移動、拆解、人物動作補間 | [GSAP](https://gsap.com/) 3.12 |
| 音效合成 | [Tone.js](https://tonejs.github.io/) 14.8 |
| 語音講解 | Web Speech API（`speechSynthesis`） |
| 儀表板、示波器、架構圖、PCB 紋理 | Canvas 2D 即時繪製成 `CanvasTexture` |
| 離線與安裝 | Web App Manifest＋Service Worker |

所有 3D 模型都是用程式即時產生的幾何體，沒有外部模型或圖片檔，因此檔案很小、載入很快。

## 修改教學內容

教學文字集中在 `index.html` 開頭的「教學資料」區塊：

| 常數 | 內容 |
| --- | --- |
| `PART_DATA` | 每個元件的名稱、英文名、介紹、規格、運作原理 |
| `PART_ORDER` | 元件清單的順序 |
| `TIPS` | 點老師時的小提醒 |
| `QUIZ` | 隨堂測驗題目（`q` 題目、`o` 選項、`a` 正確答案索引、`part` 對應元件、`exp` 解說） |
| `BOOT` | 開機流程各步驟（對應元件、Q-Code、狀態燈、顯示的流向、螢幕文字） |

## 瀏覽器支援

需要支援 WebGL 與 ES Modules 的瀏覽器：Chrome／Edge 89+、Safari 15+、Firefox 108+。
行動裝置建議使用近三年的機型以獲得流暢的效果。

## 注意事項

- 元件型號、時脈、Q-Code 等數值為**教學示意**，實際值依各廠牌型號而異。
- 「EDU-BOARD」「EDU POWER」等名稱皆為虛構的教學用品牌。
