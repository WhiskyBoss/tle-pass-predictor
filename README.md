# TLE 過境預測 TLE Pass Predictor

單一自包含 `index.html`（零外部相依）的教學網站：解析兩行式軌道根數（TLE），以克卜勒方程式 + J2 長期攝動做近似傳播，預測地面站過境（AOS／TCA／LOS、最大仰角、方位角、斜距、都卜勒頻移），附天空極座標軌跡圖與仰角／都卜勒曲線。

- 內含 ISS 範例 TLE（舊曆元，僅供示範格式，預設起始時間為 TLE 曆元）。
- 地面站預設（台北／高雄／東京／矽谷／倫敦／雪梨）與自訂經緯度、站高、下行頻率、預測時長、最低仰角。
- `window.__app` 暴露 `parseTLE`、`solveKepler`、`gmstDeg`、`propagate`、`lookAngles`、`dopplerHz`、`predictPasses`。

⚠️ 近似傳播，**非 SGP4 精度**；非營利教育用途，不可用於導航或通訊排程。
