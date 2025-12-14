<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <title>森の動物スタンプラリー</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <style>
    body {
      font-family: "Arial", sans-serif;
      background-color: #f0f8f0;
      padding: 20px;
    }
    h1 {
      text-align: center;
      color: #2e5c2e;
    }
    .stamp-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 15px;
      margin-top: 20px;
    }
    .stamp {
      border: 2px dashed #aaa;
      border-radius: 10px;
      padding: 10px;
      text-align: center;
      background-color: #fff;
    }
    .collected {
      background-color: #d4f4dd;
      border-color: #4caf50;
    }
  </style>
</head>
<body>
  <h1>森の動物スタンプラリー</h1>
  <p>森を歩いて、動物たちのQRコードを見つけよう！スマホで読み取るとスタンプが集まるよ。</p>

  <div class="stamp-grid" id="stampGrid">
    <!-- スタンプがここに表示される -->
  </div>

  <script>
    const animals = [
      "アナグマ", "シカ", "イノシシ", "クマ", "キツネ",
      "ウサギ", "イタチ", "ムササビ", "ヤマネ"
    ];

    const stampGrid = document.getElementById("stampGrid");

    animals.forEach(animal => {
      const key = `stamp_${animal}`;
      const collected = localStorage.getItem(key) === "true";

      const div = document.createElement("div");
      div.className = "stamp" + (collected ? " collected" : "");
      div.innerHTML = `<strong>${animal}</strong><br>${collected ? "✅ ゲット！" : "❓ 未発見"}`;
      stampGrid.appendChild(div);
    });

    // QRコードからアクセスされたときにスタンプを記録
    const urlParams = new URLSearchParams(window.location.search);
    const found = urlParams.get("animal");
    if (found && animals.includes(found)) {
      localStorage.setItem(`stamp_${found}`, "true");
      location.href = location.pathname; // ページをリロードして反映
    }
  </script>
</body>
</html>
