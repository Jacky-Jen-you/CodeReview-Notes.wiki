以下是補充應用情境後的 GitHub Wiki 格式範例：

## [WPF] ViewModel 中非同步更新 UI 元件

### 案例名稱

**[WPF] ViewModel 中非同步更新 UI 元件**

### 說明

在此案例中，我們的 `LogViewModel` 允許多執行緒 (Threads) 透過 `AddLog` 方法將訊息傳入，並顯示在 `LogView` 上。由於 WPF (Windows Presentation Foundation) 的 UI 必須在主執行緒中更新，且我們的 `LogViewModel` 涉及來自多個執行緒的日誌記錄，因此需要特別處理非同步執行緒安全，確保日誌可以正確地顯示在 UI 上，而不會引發執行緒相關的錯誤。

此案例展示了如何透過 `Dispatcher` 來將跨執行緒的日誌變更安全地應用到 UI 元件，確保多執行緒環境下的 UI 更新不會引起異常，並且保持應用程式的穩定性。

---

### 主要問題

1. **非同步 UI 更新問題**  
   WPF 不允許在非 UI 執行緒上直接更新 UI 控制項。因此，在 `LogViewModel` 中，當日誌 (`Logs` 集合) 被來自不同執行緒的訊息更新時，必須透過 WPF 的 `Dispatcher` 在主執行緒上觸發 UI 的變更，以防止因為多執行緒導致的異常。

2. **多執行緒的日誌傳入**  
   多個執行緒可以同時呼叫 `AddLog` 方法來傳入日誌，這可能導致日誌在 UI 上無法及時更新或產生衝突。為了處理這一問題，我們需要在日誌變更後利用 `Dispatcher` 來確保 UI 的安全更新。

---

### 應用情境

此案例常見於需要在 UI 上動態顯示日誌、狀態或其他實時資料的應用場景中，尤其是在多執行緒或後台工作任務頻繁更新資料的情況下。具體的應用情境包括但不限於：

- **即時系統監控**：應用程式持續從多個後台任務中接收日誌訊息，並需要即時在 UI 中顯示。
- **背景處理的狀態追蹤**：當應用程式同時執行多個任務時，需要在前端 UI 中顯示每個任務的狀態或進度更新。
- **分散式系統中的訊息聚合**：來自不同來源或執行緒的日誌被動態加入 UI，並能保持系統執行緒安全。

例如，一個伺服器監控應用程式會從多個伺服器的不同執行緒接收監控日誌，並即時顯示在 WPF 的前端頁面上。在這樣的應用程式中，為了避免非 UI 執行緒直接更新 UI 控制項而導致的例外錯誤，必須透過 `Dispatcher` 在主執行緒上處理日誌變更。

---

### 範例程式碼

以下是 `LogViewModel` 的範例程式碼，展示了如何在多執行緒環境中安全地更新 WPF 的 UI 元件：

```csharp
public class LogViewModel : ViewModelBase, IDisposable
{
    private bool _isDirty;
    private System.Timers.Timer _timer;
    private ObservableCollection<string> _logs = new ObservableCollection<string>();

    public ObservableCollection<string> Logs { get; set; }

    public LogViewModel()
    {
        Logs = new ObservableCollection<string>();
        InitializeTimer();
    }

    private void TimerElapsed(object sender, ElapsedEventArgs e)
    {
        if (_isDirty)
        {
            // 確保 UI 更新在主執行緒中進行
            Application.Current?.Dispatcher.BeginInvoke(() =>
            {
                RaisePropertyChanged(nameof(this.Logs));
                _isDirty = false;
            });
        }
    }

    public void AddLog(string message)
    {
        if (!string.IsNullOrEmpty(message))
        {
            string timestampedMessage = $"{DateTime.Now:yyyy-MM-dd HH:mm:ss} - {message}";
            Logs.Add(timestampedMessage);
            _isDirty = true;
        }
    }

    public void Dispose()
    {
        _timer.Elapsed -= TimerElapsed;
        _timer.Stop();
        _timer.Dispose();
    }
}
```

---

### 解決方案與最佳實踐

1. **使用 `Dispatcher` 確保主執行緒更新 UI**：  
   使用 `Application.Current.Dispatcher.BeginInvoke` 方法來確保來自不同執行緒的更新能夠安全地應用到 WPF UI 元件中。

2. **考慮設置日誌集合的最大長度**：  
   為了避免日誌集合無限制地增長，應設置 `Logs` 集合的最大長度，定期清理過時的日誌，確保應用程式的效能。

3. **處理資源釋放問題**：  
   當 `LogViewModel` 不再使用時，應正確釋放計時器資源 (`_timer`)，以避免記憶體洩漏和其他潛在問題。可以使用 `Dispose` 模式來實現這一點。

---

### 結論

此案例展示了如何在 WPF 應用程式中，使用 `Dispatcher` 安全處理來自多執行緒的 UI 更新問題，並保持應用程式的穩定性和效能。在類似的多執行緒應用場景下，這是實踐非同步更新 UI 的重要方式。

以下是您的 CodeReview 記錄轉換成 GitHub Wiki 格式的結果：

## LogViewModel Code Review

### 類別：`LogViewModel`

```csharp
public class LogViewModel : ViewModelBase, IDisposable
{
    private bool _isDirty;
    private System.Timers.Timer _timer;
    private ObservableCollection<string> _logs = new ObservableCollection<string>();
    private List<string> _logBuffer = new List<string>();

    public ObservableCollection<string> Logs { get; set; }

    public LogViewModel()
    {
        _logs = new ObservableCollection<string>();
        InitializeTimer();
    }

    private void TimerElapsed(object sender, ElapsedEventArgs e)
    {
        if (_isDirty)
        {
            Application.Current?.Dispatcher.BeginInvoke(() =>
            {
                RaisePropertyChanged(nameof(this.Logs));
                _isDirty = false;
            });
        }
    }

    public void AddLog(string message)
    {
        if (!string.IsNullOrEmpty(message))
        {
            string timestampedMessage = $"{DateTime.Now:yyyy-MM-dd HH:mm:ss} - {message}";
            this.Logs.Add(message);
            _isDirty = true;
        }
    }

    public void Dispose()
    {
        _timer.Elapsed -= TimerElapsed;
        _timer.Stop();
        _timer.Dispose();
    }
}
```

---

### V1 版本潛在問題點

1. **UI 更新限制**：  
   在 `AddLog` 方法中，會將接收到的訊息加入到 `Logs` 屬性 (其型別為 `ObservableCollection<string>`)。當 `Logs` 的內容變更時，將會觸發 UI 的更新。因此，更新操作必須在主執行緒 (MainThread) 上執行，否則會引發異常。
   
   **解決方案建議**：可以使用 `Application.Current?.Dispatcher` 或其他方法來確保在正確的執行緒上進行更新。

2. **Logs 集合長度限制**：  
   目前沒有對 `Logs` 集合的長度進行限制。如果持續地添加日誌，可能會導致應用程序的內存不斷增長。

   **解決方案建議**：
   - 設置 `Logs` 集合的最大長度。例如，可以在添加新的日誌時檢查集合的長度，並在超過某個閾值時刪除舊的日誌。
   - 可實現類似如下的邏輯：
   ```csharp
   public void AddLog(string message)
   {
       if (!string.IsNullOrEmpty(message))
       {
           string timestampedMessage = $"{DateTime.Now:yyyy-MM-dd HH:mm:ss} - {message}";
           if (Logs.Count >= MaxLogCount) // MaxLogCount 是您設定的最大日誌條數
           {
               Logs.RemoveAt(0); // 移除最舊的日誌
           }
           Logs.Add(timestampedMessage);
           _isDirty = true;
       }
   }
   ```

---

### 建議優化

1. **使用 `Logs` 屬性代替私有字段 `_logs`**：  
   目前程式碼中，類別初始化時有兩個 `ObservableCollection<string>` 類型的字段 `_logs` 和 `Logs`。可以將 `_logs` 移除，統一使用 `Logs` 屬性來減少混淆。

   ```csharp
   public LogViewModel()
   {
       Logs = new ObservableCollection<string>();
       InitializeTimer();
   }
   ```

2. **`_timer` 初始化缺失**：  
   在目前程式碼中， `_timer` 尚未初始化，可能會導致 `NullReferenceException`。

   **解決方案建議**：應在 `LogViewModel` 構造函數中初始化 `_timer`。

   ```csharp
   _timer = new System.Timers.Timer();
   ```

3. **最佳化資源釋放**：  
   在 `Dispose` 方法中，應考慮 `GC.SuppressFinalize(this)` 來避免物件被重複釋放。

   ```csharp
   public void Dispose()
   {
       _timer.Elapsed -= TimerElapsed;
       _timer.Stop();
       _timer.Dispose();
       GC.SuppressFinalize(this);
   }
   ```

---

### 其他注意事項

- **日誌時間格式**：在 `AddLog` 方法中，日誌使用的時間格式為 `yyyy-MM-dd HH:mm:ss`，這是符合常見格式的。但如果有需要，可以考慮加入時區信息或使用本地化時間格式。

---
