# 撥號數據機交握模擬 · Dial-up Modem Sim

Hayes AT 指令終端機（AT/ATZ/ATDT/ATH/ATE/ATV/ATS0=/AT&V/+++ 等，含 verbose／numeric 結果碼）、ITU Q.23 DTMF 雙音合成與 Goertzel 偵測、Bell 103 FSK 調變解調、16-QAM 星座與雜訊下符號錯誤率，以及 WebAudio 合成的完整交握聲（撥號音 350+440 Hz → DTMF → 回鈴 440+480 Hz → 2100 Hz 應答音 → 載波／訓練 → CONNECT）。

單一 `index.html`、零外部相依、繁體中文 UI。核心邏輯掛在 `window.__app`（`createModem`/`dtmfFreqs`/`synthHandshake`/`fskModulate`/`qamTransmit` 等）。

非營利教育用途。交握聲為依公開頻率合成之近似重現，訓練序列經簡化。
