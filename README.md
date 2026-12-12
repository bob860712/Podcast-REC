# Podcast 跨裝置雙軌錄音室

純前端、免後端錄音伺服器的跨裝置雙軌／多軌播客錄音室，支援電腦與手機透過瀏覽器即時語音連線，並在各自裝置本機錄製 16-bit PCM 無損 WAV 分軌音檔。

- **線上使用網址**：https://bob860712.github.io/podcast-studio/

---

## 主要功能

- **多裝置本機無損分軌錄音**：主持人與每位參與者皆於各自瀏覽器錄製原始 16-bit PCM WAV 音軌。
- **雙向同步分發完整錄音**：停錄後自動透過點對點加密通道互傳分軌，主持人與所有參與者皆可取得完整單軌與混音主軌（`MIX_all_mix.wav`）。
- **斷線救援與側錄備援**：錄音過程即時寫入本機 IndexedDB，意外關閉可至「錄音檔案庫」搶救遺留音段；若參與者中途斷線，主持人端將自動提供側錄分軌。
- **控場與安全機制**：支援密碼驗證、等候室核准進房、房間鎖定，以及主持人離房自動清場。
- **錄音室監聽介面**：即時 dBFS 音量表與削波警示、獨立耳返與來賓監聽音量滑桿，以及 20 種深／淺色介面主題。

## 快速使用說明

1. **開啟網址**：請使用支援 WebRTC 的現代瀏覽器（Chrome、Edge、Safari 等）透過上述 `https://` 網址開啟。
2. **佩戴耳機**：為維持無回音、無自動降噪裁切的播客原音品質，建議錄音雙方皆佩戴耳機。
3. **主持人開房**：輸入顯示名稱、房號與通關密碼，點選「開啟錄音室房間」，再將「複製邀請連結」傳給參與者。
4. **審核進房與開錄**：參與者點擊連結並通過密碼驗證後，經主持人於等候室點擊「核准進房」即可雙向通話；按下開始錄音後由主持人統一控錄與結束下載。

## 技術架構與隱私說明

- **音訊採集與封裝**：`MediaDevices.getUserMedia`（關閉自動回音消除與降噪之原音採集）、Web Audio API（`AudioContext` / `GainNode` / `AnalyserNode`）即時混音監聽與本地 WAV 編碼。
- **點對點傳輸與信令**：採用 WebRTC（`RTCPeerConnection`）進行語音通話與 DataChannel 傳檔，搭配 PeerJS Cloud（`0.peerjs.com`）與 Google Public STUN（`stun.l.google.com:19302`）協助跨網路建立連線；同裝置跨分頁並用 `BroadcastChannel`。
- **金鑰保護與本機儲存**：使用 Web Crypto API（`SHA-256`）雜湊房間配對金鑰、IndexedDB 暫存錄音片段、Wake Lock API 防止錄音期間螢幕休眠。
- **資料隱私**：無任何雲端錄音儲存伺服器，語音通話與 WAV 檔案僅存在於您與同房已核准成員的裝置與點對點連線中；信令與 STUN 節點僅處理連線所需的 IP 與雜湊後房間識別碼，無法取得密碼原文或對話內容。

## 版權與第三方服務條款

- **開源專案授權**：本程式整合使用 React / React DOM（MIT）、PeerJS（MIT，含 `webrtc-adapter` BSD-3-Clause、`@msgpack/msgpack` ISC、`eventemitter3` / `peerjs-js-binarypack` MIT）、Lucide Icons（ISC）、Tailwind CSS（MIT）、Vite 與 `vite-plugin-singlefile`（MIT）；字型採用 Google Fonts（SIL Open Font License 1.1）。
- **第三方公開節點**：跨網路連線依賴 PeerJS Cloud、Google Public STUN 與 Google Fonts 免費公開服務，各服務依其原廠條款提供且不附帶可用性保證（SLA）。
- **架構參考聲明**：點對點設計概念參考 VDO.Ninja 架構理念，本專案為獨立實作，未使用其原始碼，亦與其無任何隸屬或授權關係。
- **免責與合法錄音義務**：本工具依「現況（AS-IS）」提供，不負資料遺失賠償責任；錄音前請務必依當地法令事前取得所有通話者之明確同意。
