<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>黄金混合纯度计算器</title>
  <style>
    * {
      box-sizing: border-box;
    }
    body {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      max-width: 720px;
      margin: 20px auto;
      padding: 0 15px;
      background-color: #f8f8f8;
      color: #333;
      font-size: 17px;
      font-weight: 600;
    }
    h1 {
      text-align: center;
      color: #d4af37;
      margin: 15px 0 25px;
      font-size: 42px;
      font-weight: 900;
      line-height: 1.2;
    }

    .inputs {
      background: white;
      padding: 22px;
      border-radius: 12px;
      box-shadow: 0 3px 10px rgba(0,0,0,0.08);
      margin-bottom: 24px;
    }
    .input-group {
      margin-bottom: 18px;
    }
    label {
      display: block;
      margin-bottom: 6px;
      font-size: 18px;
      font-weight: 700;
    }
    input {
      width: 100%;
      padding: 12px 14px;
      border: 2px solid #ccc;
      border-radius: 8px;
      font-size: 18px;
      font-weight: 600;
    }

    /* 颜色语义 */
    #weight1, #purity1,
    label[for="weight1"],
    label[for="purity1"] {
      color: #1E90FF;
      border-color: #1E90FF;
    }
    #weight2, #purity2,
    label[for="weight2"],
    label[for="purity2"] {
      color: #FF8C00;
      border-color: #FF8C00;
    }
    #target,
    label[for="target"] {
      color: #FF4500;
      border-color: #FF4500;
    }

    button {
      width: 100%;
      padding: 15px;
      background-color: #d4af37;
      color: white;
      border: none;
      border-radius: 8px;
      font-size: 21px;
      font-weight: 700;
      cursor: pointer;
      margin-top: 8px;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
    }
    button:hover {
      background-color: #b89e2e;
    }

    /* 单行结果区 */
    .result {
      background: white;
      padding: 20px;
      border-radius: 12px;
      box-shadow: 0 3px 10px rgba(0,0,0,0.08);
      text-align: center;
      font-size: 19px;
      font-weight: 600;
      line-height: 1.5;
      word-break: break-word;
    }
    .result-content {
      display: flex;
      justify-content: center;
      flex-wrap: wrap;
      gap: 12px;
    }
    .result-item {
      display: inline-block;
    }
    .purity-text {
      /* 默认颜色 */
    }
    .status-success {
      color: #2e8b57;
      font-weight: 700;
    }
    .status-error {
      color: #dc3545;
      font-weight: 700;
    }
    .max-allow-text {
      color: #555;
      font-style: italic;
      font-weight: 600;
    }

    @media (max-width: 600px) {
      .result-content {
        gap: 8px;
        font-size: 17px;
      }
      h1 { font-size: 34px; }
    }
  </style>
</head>
<body>
  <h1>🟡 黄金混合纯度计算器</h1>

  <div class="inputs">
    <div class="input-group">
      <label for="weight1">原始黄金重量（克）</label>
      <input type="number" id="weight1" value="1000" step="0.1">
    </div>
    <div class="input-group">
      <label for="purity1">原始黄金纯度（%）</label>
      <input type="number" id="purity1" value="99.95" step="0.01">
    </div>
    <div class="input-group">
      <label for="weight2">掺入黄金重量（克）</label>
      <input type="number" id="weight2" value="46.5" step="0.1">
    </div>
    <div class="input-group">
      <label for="purity2">掺入黄金纯度（%）</label>
      <input type="number" id="purity2" value="99.5" step="0.01">
    </div>
    <div class="input-group">
      <label for="target">目标下限纯度值≥（%）</label>
      <input type="number" id="target" value="99.93" step="0.01">
    </div>

    <button onclick="calculate()">📊 立即计算纯度</button>
  </div>

  <div class="result">
    <div class="result-content">
      <span class="result-item purity-text">混合后纯度结果：<span id="purityResult">99.9300</span>%</span>
      <span class="result-item" id="statusResult">✅ 合格</span>
      <span class="result-item max-allow-text" id="maxAllowResult">💡 最多可掺入 46.51 克（当前掺入 46.5 克）</span>
    </div>
  </div>

  <script>
    function calculate() {
      const w1 = parseFloat(document.getElementById('weight1').value) || 0;
      const p1 = parseFloat(document.getElementById('purity1').value) || 0;
      const w2 = parseFloat(document.getElementById('weight2').value) || 0;
      const p2 = parseFloat(document.getElementById('purity2').value) || 0;
      const target = parseFloat(document.getElementById('target').value) || 0;

      const totalWeight = w1 + w2;
      if (totalWeight <= 0) {
        alert("总重量必须大于 0！");
        return;
      }

      const totalGold = (w1 * p1 / 100) + (w2 * p2 / 100);
      const finalPurity = (totalGold / totalWeight) * 100;

      const isPass = finalPurity >= target;
      const statusText = isPass ? "✅ 合格" : "❌ 超标！";
      const statusClass = isPass ? "status-success" : "status-error";

      document.getElementById('purityResult').textContent = finalPurity.toFixed(4);
      const statusEl = document.getElementById('statusResult');
      statusEl.textContent = statusText;
      statusEl.className = "result-item " + statusClass;

      let maxAllowText = "";
      if (p2 < target && p1 > target) {
        const maxWeight = (w1 * (p1 - target)) / (target - p2);
        maxAllowText = `💡 最多可掺入 ${maxWeight.toFixed(2)} 克（当前掺入 ${w2} 克）`;
      } else if (p2 >= target) {
        maxAllowText = "💡 掺料纯度 ≥ 目标，可无限掺入（理论上）";
      } else {
        maxAllowText = "⚠️ 无法达到目标纯度（原始料纯度不足）";
      }

      document.getElementById('maxAllowResult').textContent = maxAllowText;
    }

    window.onload = calculate;
  </script>
</body>
</html>
