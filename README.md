# Anser Tutorial Service

Anser 示範服務

這個專案以純 PHP（不使用框架）示範如何使用 [Anser](https://github.com/SDPM-lab/Anser)（`sdpmlab/anser`，`composer.lock` 鎖定 v0.2.6）連線並編排實驗室的其他 Demo Service，內含使用者、產品、訂單三個服務的 Action 定義，以及一個「使用者登入」編排器範例。

> **專案狀態**：最後一次提交為 2023-10-01，之後沒有再更新，目前不再維護。

## 環境需求

* Docker 與 Docker Compose
* 這些服務依賴 Anser 其他的 Demo Service 服務，請先確認其他服務已經啟動：
  * [User_service](https://github.com/SDPM-lab/User_service)
  * [Production_service](https://github.com/SDPM-lab/Production_service)
  * [Order_service](https://github.com/SDPM-lab/Order_service)

## 指令

### 初次部署
初次部署環境請記得建立 `anser_project_network` 網路，以利服務間的溝通。

```bash
docker network create anser_project_network
```

### 啟動環境

```bash
docker compose up
# 或
docker compose up -d
```

`docker-compose.yml` 會啟動兩個容器：

* `app`：`webdevops/php-nginx-dev:8.1`，以專案根目錄為網站根目錄，主機埠 `8083` 對應容器埠 `80`
* `anser_redis`：Redis，主機埠 `6379`，供 Anser 編排器的備援機制使用

### 關閉開發環境

```bash
docker compose down
```

### 進入容器

```bash
docker compose exec app bash
```

### 初始化專案

* 進入容器後，請執行以下指令：
    ```bash
    composer install
    ```
* 或是在容器外執行：
    ```bash
    docker compose exec app composer install
    ```

## 使用範例

`userlogin.php` 會執行 `UserLoginOrchestrator`：依序呼叫 User_service 的登入、取得使用者資訊與取得錢包資訊，並以 JSON 回傳結果。以表單欄位 `email`、`password` 送出 POST 請求即可：

```bash
curl -X POST http://localhost:8083/userlogin.php \
  -d "email=user1@anser.io" \
  -d "password=password"
```

上例的帳號密碼是 User_service 執行 `UserSeeder` 後建立的測試帳號。

## 專案設定

`init.php` 負責載入 Composer autoload，並完成以下設定：

* 以 `ServiceList::addLocalService()` 註冊三個服務：`ProductionService`（`production-service:8080`）、`UserService`（`user-service:8080`）、`OrderService`（`order-service:8080`）
* 定義 `LOG_PATH` 常數為 `Logs/`，`FailHandlerFilter` 會把 4XX / 5XX 錯誤寫入這個資料夾
* 以 `CacheFactory::initCacheDriver(CacheFactory::CACHE_DRIVER_PREDIS, ...)` 設定編排器備援用的 Redis（主機 `anser_redis`、埠 `6379`、db `1`、serverName `AnserTutorialService`）

## 專案結構

```
Filters/
├── JsonDoneHandlerFilter.php   # 將服務回應的 JSON 解析後存入 Action 的 meaning data
└── FailHandlerFilter.php       # 處理 4XX / 5XX 錯誤並寫入 Log
Orchestrators/
└── UserLoginOrchestrator.php   # 範例編排器：登入 → 取得使用者資訊 → 取得錢包資訊
Services/
├── UserService.php             # 使用者登入、使用者資訊、錢包相關 Action
├── ProductionService.php       # 產品列表 / 資訊 / 新增 / 更新、庫存增減 Action
├── OrderService.php            # 訂單列表 / 資訊 / 建立 / 補償 Action
└── Models/                     # 傳遞資料用的模型（ModifyProduct、OrderProductDetail）
Logs/                           # 錯誤 Log 輸出資料夾
init.php                        # 服務清單、Log 路徑與 Redis 快取設定
userlogin.php                   # 使用者登入編排器的進入點
```

## 授權

本專案以 MIT License 釋出，詳見 [LICENSE](LICENSE)。
