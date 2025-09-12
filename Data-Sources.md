# 📊 資料來源

本專案的所有 YouBike 相關資料均來自官方提供的公開 API。

### 主要 API

*   **YouBike 官網**: [https://www.youbike.com.tw](https://www.youbike.com.tw)

*   **站點基本資料 API**:
    *   `https://apis.youbike.com.tw/json/station-min-yb2.json`
    *   提供全台灣所有 YouBike 2.0 站點的靜態資料，如站點編號、中英文名稱、地址、經緯度等。

*   **即時車位資料 API**:
    *   `https://apis.youbike.com.tw/tw2/parkingInfo`
    *   透過 `POST` 請求，傳入站點編號，獲取指定站點的即時動態資料，包括可借車輛數 (2.0 & 2.0E) 和可停車位數。

*   **電輔車詳細資料 API**:
    *   `https://apis.youbike.com.tw/api/front/bike/lists`
    *   透過傳入站點編號，獲取該站點所有電輔車的詳細列表，包含車輛編號和剩餘電量。

> ⚠️ **請求限制**: 在修改或二次開發時，請注意 YouBike 官方 API 的請求時間間隔，避免過於頻繁地大量請求，以免造成您的 IP 被暫時封鎖。```