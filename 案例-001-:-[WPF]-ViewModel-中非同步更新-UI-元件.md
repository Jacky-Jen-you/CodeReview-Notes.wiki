## [WPF] ViewModel 中非同步更新 UI 元件

### 說明

在此案例中，我們的 `LogViewModel` 允許多執行緒 (Threads) 透過 `AddLog` 方法將訊息傳入，並顯示在 `LogView` 上。由於 WPF (Windows Presentation Foundation) 的 UI 必須在主執行緒中更新，且我們的 `LogViewModel` 涉及來自多個執行緒的日誌記錄，因此需要特別處理非同步執行緒安全，確保日誌可以正確地顯示在 UI 上，而不會引發執行緒相關的錯誤。

此案例展示了如何透過 `Dispatcher` 來將跨執行緒的日誌變更安全地應用到 UI 元件，確保多執行緒環境下的 UI 更新不會引起異常，並且保持應用程式的穩定性。

---

### 應用情境

此案例常見於需要在 UI 上動態顯示日誌、狀態或其他實時資料的應用場景中，尤其是在多執行緒或後台工作任務頻繁更新資料的情況下。具體的應用情境包括但不限於：

- **即時系統監控**：應用程式持續從多個後台任務中接收日誌訊息，並需要即時在 UI 中顯示。
- **背景處理的狀態追蹤**：當應用程式同時執行多個任務時，需要在前端 UI 中顯示每個任務的狀態或進度更新。
- **分散式系統中的訊息聚合**：來自不同來源或執行緒的日誌被動態加入 UI，並能保持系統執行緒安全。

例如，一個伺服器監控應用程式會從多個伺服器的不同執行緒接收監控日誌，並即時顯示在 WPF 的前端頁面上。在這樣的應用程式中，為了避免非 UI 執行緒直接更新 UI 控制項而導致的例外錯誤，必須透過 `Dispatcher` 在主執行緒上處理日誌變更。

---


### 以下是 `LogViewModel` V1 版本的範例程式碼
```csharp
public class LogViewModel : ViewModelBase, IDisposable
{
	private bool _isDirty;
	private System.Timers.Timer _timer;
	private ObservableCollection<string> _logs = new ObservableCollection<string>();
	private List<string> _logBuffer = new List<string>();

	public ObservableCollection<string> Logs {get; set;}

	public LogViewModel()
	{
		_logs = new ObservableCollection<string>();

		InitializeTimer();
	}

	private void TimerElapsed( object sender, ElapsedEventArgs e )
	{

		if ( _isDirty )
		{
			Application.Current?.Dispatcher.BeginInvoke( () =>
			{
				RaisePropertyChanged( nameof( this.Logs ) );

				_isDirty = false;
			} );
		}
	}

	public void AddLog( string message )
	{
		if ( !string.IsNullOrEmpty( message ) )
		{
			string timestampedMessage = $"{DateTime.Now:yyyy-MM-dd HH:mm:ss} - {message}";
			this.Logs.Add( message );

			_isDirty = true;
		}
	}


	public void Dispose()
	{
		_timer = new System.Timers.Timer()
		_timer.Elapsed -= TimerElapsed;
		_timer.Stop();
		_timer.Dispose();
	}
}
```

### V1 版本主要問題

1. **非同步 UI 更新問題**  
   在 `AddLog` 方法中，會將接收到的訊息加入到 `Logs` 屬性 (其型別為 `ObservableCollection<string>`)。當 `Logs` 的內容變更時，將會觸發 UI 的更新。因此，更新操作必須在主執行緒 (MainThread) 上執行，否則會引發異常。

   解決方案建議：可以使用 `Application.Current?.Dispatcher` 或其他方法來確保在正確的執行緒上進行更新。

2. **`Logs` 集合長度限制**  
   目前沒有對 `Logs` 集合的長度進行限制。如果持續地添加日誌，可能會導致應用程序的內存不斷增長。

   解決方案建議：設置 `Logs` 集合的最大長度。例如，可以在添加新的日誌時檢查集合的長度，並在超過某個閾值時刪除舊的日誌。

---

### 以下是經修改後的 `LogViewModel` V2 版本的範例程式碼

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

	private void InitializeTimer()
	{
		_timer = new System.Timers.Timer( 500 );
		_timer.Elapsed += TimerElapsed;
		_timer.AutoReset = true;
		_timer.Enabled = true;
	}

	private void TimerElapsed( object sender, ElapsedEventArgs e )
	{
		if ( _isDirty && _logBuffer.Count > 0 )
		{
			Application.Current?.Dispatcher.BeginInvoke( () =>
			{
				int maxLogCount = 500;

				foreach ( var message in _logBuffer )
				{
					while ( Logs.Count > maxLogCount )
						Logs.RemoveAt( 0 );
						
					Logs.Add( message );
				}
				_logBuffer.Clear();

			} );

			_isDirty = false;
		}
	}

	public void AddLog( string message )
	{
		if ( !string.IsNullOrEmpty( message ) )
		{
			string timestampedMessage = $"{DateTime.Now:yyyy-MM-dd HH:mm:ss} - {message}";

			_logBuffer.Add( timestampedMessage );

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

### V2 版本改善

1. **非同步 UI 更新問題**  
   透過使用 `_logBuffer` (其型別為 `List<string>`) 暫存傳入的訊息，並在固定的時間週期內，透過 `TimerElapsed` 方法在主執行緒將內容更新至 `Logs` 屬性後清空 `_logBuffer`，以避免多執行緒直接操作 UI。
   
2. **Logs 集合長度限制**  
   新增了 `maxLogCount` 變數，限制 `Logs` 集合的最大長度為 500，防止持續增加日誌導致的內存增長。

### V2 版本潛在問題點

1. **_logBuffer非執行緒安全**  
   `_logBuffer` 可能會被不同執行緒同時使用。由於 `AddLog` 和 `TimerElapsed` 都會操作 `_logBuffer`，需要確保 `_logBuffer` 的執行緒安全（Thread Safety）問題。建議使用鎖定（lock）機制來同步這些操作。

2. **IsDirty 變數可移除**  
   由於 `_logBuffer` 的數量可以作為是否需要更新的依據，`IsDirty` 變數變得不再必要。只需要檢查 `_logBuffer.Count` 即可決定是否需要更新。

---

### 以下是經修改後的 `LogViewModel` V3 版本的範例程式碼

```csharp
public class LogViewModel : ViewModelBase, IDisposable
{
    private const int MAX_LOG_COUNT = 500;

	private System.Timers.Timer _timer;
	private List<string> _logBuffer = new List<string>();
	public ObservableCollection<string> Logs {get; set;}
    
    private object _lock = new object();

	public LogViewModel()
	{
		this.Logs = new ObservableCollection<string>();

		InitializeTimer();
	}

	private void InitializeTimer()
	{
		_timer = new System.Timers.Timer( 500 );
		_timer.Elapsed += TimerElapsed;
		_timer.AutoReset = true;
		_timer.Enabled = true;
	}

	private void TimerElapsed( object sender, ElapsedEventArgs e )
	{
		if ( _logBuffer.Count > 0 )
		{
            string[] tempLogs;

            lock ( _lock )
            {
                tempLogs = _logBuffer.ToArray();
                _logBuffer.Clear();
            }

			Application.Current?.Dispatcher.BeginInvoke( ( lastLogs ) =>
			{
				foreach ( var message in lastLogs )
				{
					while ( this.Logs.Count > MAX_LOG_COUNT )
						this.Logs.RemoveAt( 0 );
						
					this.Logs.Add( message );
				}
			}, tempLogs );
		}
	}

	public void AddLog( string message )
	{
		if ( !string.IsNullOrEmpty( message ) )
		{
			string timestampedMessage = $"{DateTime.Now:yyyy-MM-dd HH:mm:ss} - {message}";

            lock ( _lock )
            {
                _logBuffer.Add( timestampedMessage );
            }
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

### V3 版本改善

1. **使用 Lock 機制確保執行緒安全**  
   在 V3 版本中，針對 `_logBuffer` 的操作使用了 `lock` 機制來確保執行緒安全性，防止多個執行緒同時操作 `_logBuffer`。需要注意的是，`lock` 僅應用於需要保護的區域，例如新增訊息到 `_logBuffer` 或將其內容清空，而不需要將整個 `TimerElapsed` 方法包裹在 `lock` 中，以免降低效能。

2. **將 Logs 最大長度限制宣告為 `const`**  
   V3 將 `MAX_LOG_COUNT` 常數定義為類別層級的 `const`，使其具有一致性並便於日後修改，避免 Hard Code 在方法內。

3. **移除 IsDirty 變數**  
   由於 V2 已經使用 `_logBuffer.Count` 來判斷是否需要更新日誌，因此 V3 進一步移除了 `IsDirty` 變數。當 `_logBuffer` 有內容時，則執行 UI 更新，這樣簡化了邏輯，避免不必要的狀態變數。

---

### 總結
在多執行緒環境下更新 WPF UI 時，特別是需要即時顯示日誌或狀態資訊，必須處理好執行緒安全與 UI 更新機制。通過 `Dispatcher` 確保跨執行緒的日誌更新能夠安全地反映到 UI 元件中，避免非主執行緒直接操作 UI 而導致例外錯誤。

`LogViewModel` 從 V1 版本到 V3 版本的演進，逐步解決了多執行緒下的非同步 UI 更新問題，並優化了內存使用與執行緒安全：

1. **非同步 UI 更新問題**：透過 `Dispatcher.BeginInvoke` 在主執行緒進行 UI 更新，避免跨執行緒的操作引發錯誤。
2. **`Logs` 集合長度限制**：在 V2 和 V3 版本中，加入了 `MAX_LOG_COUNT` 限制，防止日誌數量無限增長導致內存問題。
3. **執行緒安全的處理**：V3 版本通過 `lock` 機制，確保多執行緒環境下對 `_logBuffer` 的操作不會發生衝突，提升了系統穩定性。
4. **移除不必要的狀態變數**：V3 移除了 `IsDirty` 變數，改為使用 `_logBuffer.Count` 判斷是否需要進行更新，簡化了程式邏輯。

此架構的應用，對於多執行緒更新 UI 的場景，如伺服器監控、背景處理狀態追蹤等，能夠有效提高穩定性與效能，並避免常見的執行緒安全問題。
