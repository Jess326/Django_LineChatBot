# Django_LineChatBot

智慧健身房 [trAInsformer](https://github.com/Jess326/trAInsformer) 的 LINE 聊天機器人後端，用 Django 製作。會員可以在 LINE 上註冊、拍照辨識健身器材並取得教學影片，也能查看自己的訓練紀錄圖表。

> 2021–2022 年的團隊專題作品。

## 功能

| 在 LINE 輸入 | 機器人回應 |
|---|---|
| `註冊` | 把會員的 LINE User ID 做成 QR Code 回傳，在健身房掃碼就能綁定會員 |
| `查詢器材名稱` | 跳出「拍照」「相簿」快速按鈕；上傳器材照片後，回覆器材名稱與 YouTube 教學影片連結 |
| `訓練紀錄` | 回傳個人訓練紀錄網頁的連結 |

### 健身器材辨識

- 自己訓練的 CNN（卷積神經網路）影像分類模型（Keras），輸入 150×150 的照片
- 可辨識 10 種器材：大腿內收外展機、二頭彎舉機、滑輪訓練機、蝴蝶機、哈克深蹲機、腿部推舉機、雙槓抬腿機、划船機、坐式腿推機、史密斯架
- 最高類別的機率低於 50% 時回覆 `unsure`，避免亂猜

### 訓練紀錄圖表

- 從 MongoDB 讀取會員的深蹲、二頭彎舉訓練資料
- 用 pyecharts 畫成「長條圖（次數、重量）＋折線圖（分數）」的互動圖表，可縮放時間範圍、另存圖片
- 兩種運動用分頁切換，網址為 `/trAInsformers/history/<LINE User ID>`

## 系統架構

```
LINE App ──► LINE Messaging API ──► Django webhook (/trAInsformers/callback)
                                        ├─ 註冊      → 產生 QR Code
                                        ├─ 器材照片  → Keras CNN 模型 → 器材名稱 + 教學影片
                                        └─ 訓練紀錄  → MongoDB → pyecharts 圖表網頁
```

## 技術

- **後端**：Django、line-bot-sdk（LINE Messaging API）
- **AI 模型**：Keras / TensorFlow（CNN 影像分類）
- **資料庫**：MongoDB（訓練紀錄）、SQLite（Django 預設）
- **圖表**：pyecharts、pandas
- **其他**：qrcode、ngrok（本機開發時對外提供 webhook 網址）

## 專案結構

```
Django_LineChatBot/
├── manage.py
├── djangolinebot/          # Django 專案設定
│   ├── settings.py
│   └── urls.py
├── trAInsformers/          # LINE Bot 主要程式
│   ├── views.py            # webhook、訊息處理、訓練紀錄圖表
│   ├── urls.py
│   ├── gymequippred.py     # 器材辨識模型（CNN）
│   └── sport_name.h5       # 訓練好的模型權重
├── gymequippred.py
└── sport_name.h5
```

## 執行前準備

### 1. 安裝套件

```bash
pip install django line-bot-sdk tensorflow keras pymongo pandas pyecharts qrcode pillow
```

### 2. 設定 LINE Channel

到 [LINE Developers](https://developers.line.biz/) 建立 Messaging API Channel，取得 **Channel access token** 和 **Channel secret**，填入 `djangolinebot/settings.py`：

```python
LINE_CHANNEL_ACCESS_TOKEN = '你的 Channel access token'
LINE_CHANNEL_SECRET = '你的 Channel secret'
```

建議改用環境變數讀取，不要把金鑰直接寫在程式裡上傳到 GitHub。

### 3. 建立資料夾

```bash
mkdir static templates gepimage
```

- `static/`：存放註冊用的 QR Code 圖片
- `templates/`：存放每位會員的訓練紀錄圖表網頁
- `gepimage/`：存放會員上傳的器材照片

### 4. 啟動 MongoDB

訓練紀錄存在本機 MongoDB（`localhost:27017`），每位會員一個資料庫（以 LINE User ID 命名），裡面有 `squat`（深蹲）和 `biceps_curl`（二頭彎舉）兩個 collection。

### 5. 啟動伺服器

```bash
python manage.py runserver
ngrok http 8000
```

把 ngrok 產生的網址加上 `/trAInsformers/callback`，填到 LINE Developers 的 **Webhook URL**，並開啟 Use webhook。

> `views.py` 裡 QR Code 圖片網址與訓練紀錄網址寫死了當時的網域，部署時請改成自己的網址。

## 目前限制

- 器材辨識模型在每次收到照片時都會重新載入，回應較慢；可改成伺服器啟動時載入一次
- 訓練紀錄圖表只支援深蹲、二頭彎舉兩種運動
- 部分網址（ngrok、正式網域）寫死在程式裡
