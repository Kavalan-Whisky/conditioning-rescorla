# 古典制約 Rescorla–Wagner 模擬器

單一自包含 `index.html`（零外部相依），繁體中文介面，手機優先響應式。

## 功能
- 真實 Rescorla–Wagner 更新：ΔV_i = α_i·β·(λ − ΣV)，多線索競爭同一預測誤差。
- 六種範式：習得、消退、阻斷（blocking）、遮蔽（overshadowing）、條件抑制、部分增強。
- α_A / α_B / β / λ / 試次數可調；學習曲線（canvas）、單步試次、對照組 V_B 疊圖、階段分界線。
- α_B 參數敏感性掃描表，呈現阻斷下顯著性再高也學不到。
- `window.__app` 暴露 `rwUpdate`、`simulate`、`runPreset`、`sweepAlphaB` 供測試/模擬。

## 免責聲明
非營利教育用途。模擬結果僅供教學示範，不構成任何臨床診斷或治療建議。原始 RW 模型無法解釋潛伏抑制等現象，頁面內已註明限制。
