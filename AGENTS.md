# Rust 開發規範

目前 `vslam-rs` 是 Rust 2024 單一執行檔套件，入口為 `src/main.rs`。尚未指定最低 Rust 版本或 CI 平台，使用 stable 工具鏈。[架構草案](docs/ARCHITECTURE.md) 中的 workspace、CUDA 與 ROS 2 目標待實作後再納入驗證。

Cargo 控制編譯器、Clippy 與 rustdoc 的 lint 等級。ast-grep 檢查原始碼中的註解、公開函式文件與抑制屬性。審查時另核對巨集展開、條件屬性、掃描忽略指令、trait 契約及文件內容。新增來源路徑時，確認隱藏目錄、忽略清單及 `target`、`vendor` 排除規則沒有漏掉自有程式。

### 先改善設計，再考慮文件

- 自有 Rust 程式只允許檔首 `//!` 說明檔案職責，以及函式、方法、trait 函式宣告前的 `///`。禁止一般行註解、行尾註解、區塊註解、停用的程式碼及用 `#[doc]` 繞過限制。測試、範例與建置腳本同樣適用。
- 想加註解時，先說出讀者可能誤解的地方。改用具體命名、具單位的型別、列舉、具名常數、提早返回或拆出單一職責函式。用測試固定邊界行為。重新閱讀後仍有必要保留的設計取捨放在專案文件。
- 例如重試延遲用 `Duration::from_millis(250)` 搭配 `retry_delay`，讓單位和用途直接可見。若依賴特定協定時序，在函式文件寫出呼叫契約，在測試驗證最短間隔。
- 公開函式與方法須有實質文件，交代輸入、輸出、單位、副作用與適用的錯誤條件。複雜 API 附可執行 doctest。型別與常數以名稱表達意義，需要長篇解說時寫入 Markdown。禁止把實作步驟偽裝成 rustdoc。

### 正確性與維護

- 自有 crate 根使用 `#![forbid(unsafe_code)]`。以借用、slice、所有權與安全抽象表達生命週期和邊界。不得用 lint 降級、停用測試或改動檢查範圍消除失敗。
- 可恢復錯誤使用 `Result` 與 `?`，保留錯誤來源。區分缺值和非法輸入。檢查長度、索引、整數溢位、窄化轉型與資源上限。測試也可回傳 `Result`。
- 每個模組聚焦單一職責，單檔以 400 行內為目標。以行為與依賴邊界決定拆分。避免為達行數刪除文件或測試。
- 修改行為時覆蓋正常、空值、極值與錯誤路徑。修復缺陷先建立可重現測試。解析器及數值核心加入性質測試。重構以固定種子比對前後結果，浮點容差須有領域依據。

### 效能驗收

- 先辨識代表性輸入、熱點與時間和空間複雜度。優先消除重複掃描、無界佇列與不必要的 I/O，避免熱迴圈逐項配置、複製、格式化及搶鎖。依已驗證的容量預留空間並重用緩衝區，避免讓極端輸入永久墊高記憶體。
- 縮短鎖的持有時間，避免跨 `.await` 持有同步鎖。平行化要量測排程成本、背壓與尾端延遲。僅在實測受益且輸出一致時採用 SoA、安全 SIMD、LTO 或 PGO，保留部署目標相容性。
- 變更熱路徑、配置策略或演算法前，先記錄基準與可接受退化幅度。使用相同硬體、工具鏈、target、features、最佳化設定及資料集，在 release 或 bench 模式暖機並交錯重複量測新舊版本。驗證輸出，保留原始樣本、命令、版本與變異範圍。
- 依工作負載報告吞吐量、延遲中位數、足量樣本的 p95、峰值 RSS 或配置次數。嵌入式另量測 Flash、RAM、堆疊、週期及最差時限，以目標板結果為準。超出既定預算須修正。差異落在雜訊內視為無定論，缺基準時明列未驗證。

### 提交前檢查

使用專案指定的 Rust 工具鏈。首次設定時執行以下命令，已安裝相符版本可略過。

```sh
rustup component add rustfmt clippy
cargo install ast-grep --locked --version 0.51.4
```

在 Cargo 根目錄按順序執行。CI 逐項檢查結束碼，任一步驟失敗即阻擋合併。文件建置步驟將環境變數 `RUSTDOCFLAGS` 設為 `-Dwarnings`，保留既有必要旗標。若已有 `CARGO_ENCODED_RUSTDOCFLAGS`，在該變數內追加對應旗標。

```sh
cargo fmt --all -- --check
ast-grep scan --rule tools/rust-rules.yml .
cargo clippy --workspace --all-targets --no-deps -- -Dwarnings -Funsafe-code
cargo test --workspace --all-targets
RUSTDOCFLAGS="${RUSTDOCFLAGS:-} -Dwarnings" cargo doc --workspace --no-deps
```

目前只有執行檔，Cargo 對 `--doc` 會回報缺少函式庫。新增函式庫後，必須在一般測試與文件建置之間執行 `cargo test --workspace --doc`，並納入相同的 feature 矩陣。

在 PowerShell 中，最後一行改用以下命令。

```powershell
$env:RUSTDOCFLAGS = "$env:RUSTDOCFLAGS -Dwarnings"
cargo doc --workspace --no-deps
```

所有 features 能共存時，在 clippy、test、doc 的 Cargo 參數加上 `--all-features` 再跑一次。其餘組合按專案 CI 矩陣驗證。列出實際執行的命令與未驗證項目。靜態檢查通過仍須對照效能預算。
