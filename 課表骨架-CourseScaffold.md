提供顯示課表(Course Table)骨架，支援響應式介面，另將上課通知加入此頁面，屬於非介面功能

-------

## CourseScaffold

| 參數名稱                         | 型態                             | 描述                             |
| ------------------------------- | ------------------------------- | ------------------------------- |
| state | CourseState | 必要欄位，總共有 `loading` `finish` `error` `empty` `offlineEmpty` `custom` 的狀態，只有`finish`才會顯示課表介面，其餘都是顯示錯誤狀況 |
| customStateHint | String | 當 `state` 是 `custom` 時，會顯示此字串 |
| title | String | Scaffold 標題 |
| semesters | List<String> | 學期列表 |
| onSelect | Function(int index) | 目前選取得學期的索引值 |
| isShowSearchButton | String | 是否顯示右下角搜尋按鍵 |
| onSearchButtonClick | Function | 搜尋按鍵點擊事件 |
| onRefresh | Function | 下拉更新事件 |
| actions | List<Widget> | 右上角的元件 |
| customHint | String | 學期選擇器與課表中間的提示字 |
| enableNotifyControl | bool | 是否顯示上課通知按鍵 |
| notifyData | Function | 上課通知資料 |
| autoNotifySave | bool | 是否自動儲存上課更新資料 |
| onNotifyClick | Function | 上課通知按鍵點擊事件 |
| courseNotifySaveKey | String | 若`autoNotifySave`有開啟，儲存的Preference key |
| enableAddToCalendar | bool | 是否顯示課表加入行事曆按鍵 |
| androidResourceIcon | String | Android的原生資源圖示 |