i am 偉晟
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>角色圖片與音效互動網頁</title>
  <style>
    :root {
      --bg-color: #f4f7fb;
      --card-bg: #ffffff;
      --text-color: #2c3e50;
      --accent: #4a90e2;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Noto Sans TC", sans-serif;
      background-color: var(--bg-color);
      color: var(--text-color);
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 20px;
    }

    .container {
      background: var(--card-bg);
      width: 100%;
      max-width: 520px;
      border-radius: 20px;
      box-shadow: 0 12px 32px rgba(0, 0, 0, 0.08);
      padding: 32px 24px;
      text-align: center;
    }

    h1 {
      font-size: 1.5rem;
      margin-bottom: 20px;
      color: #1f2937;
    }

    .button-group {
      display: flex;
      gap: 12px;
      justify-content: center;
      flex-wrap: wrap;
      margin-bottom: 24px;
    }

    button {
      flex: 1;
      min-width: 120px;
      padding: 12px 16px;
      font-size: 1rem;
      font-weight: 600;
      color: #ffffff;
      border: none;
      border-radius: 12px;
      cursor: pointer;
      transition: transform 0.15s ease, opacity 0.2s ease, box-shadow 0.2s ease;
    }

    button:hover {
      transform: translateY(-2px);
      box-shadow: 0 6px 14px rgba(0, 0, 0, 0.12);
    }

    button:active {
      transform: translateY(0);
    }

    #btn-1 { background-color: #0093E9; }
    #btn-2 { background-color: #FF6B9D; }
    #btn-3 { background-color: #F26419; }

    .display-area {
      min-height: 280px;
      border: 2px dashed #dbe4ee;
      border-radius: 16px;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      padding: 16px;
      background-color: #fafcff;
    }

    #character-name {
      font-size: 1.25rem;
      font-weight: 700;
      margin-bottom: 12px;
      min-height: 1.5em;
    }

    #character-img {
      max-width: 100%;
      max-height: 260px;
      border-radius: 12px;
      display: none;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
    }

    #status-text {
      color: #6b7280;
      font-size: 0.95rem;
    }

    .audio-controls {
      margin-top: 16px;
      display: none;
      flex-direction: column;
      align-items: center;
      gap: 6px;
    }

    .audio-label {
      font-size: 0.85rem;
      color: #6b7280;
    }

    audio {
      width: 100%;
      max-width: 320px;
      height: 36px;
    }
  </style>
</head>
<body>
  <div class="container">
    <h1>選擇角色播放圖片與音效</h1>

    <div class="button-group">
      <button id="btn-1" onclick="loadCharacter('1')">按鈕 1：哆啦A夢</button>
      <button id="btn-2" onclick="loadCharacter('2')">按鈕 2：Hello Kitty</button>
      <button id="btn-3" onclick="loadCharacter('3')">按鈕 3：櫻桃小丸子</button>
    </div>

    <div class="display-area" id="display-area">
      <div id="character-name"></div>
      <p id="status-text">請點擊上方任一按鈕開始</p>
      <img id="character-img" alt="角色圖片" />
      <div class="audio-controls" id="audio-controls">
        <span class="audio-label" id="audio-label"></span>
        <audio id="audio-player" controls></audio>
      </div>
    </div>
  </div>

  <script>
    // 請將下方網址替換為您部署完成的 Google Apps Script 網頁應用程式網址
    const GAS_API_URL = "https://script.google.com/macros/s/請替換成您的部署ID/exec";

    // 為三個按鈕定義不同的音符頻率（Hz）與時長（秒），用來即時產生 WAV 音效
    const MELODY_PRESETS = {
      "1": [ // 1.wav：活潑上揚音效（哆啦A夢）
        { freq: 523.25, dur: 0.12 },
        { freq: 659.25, dur: 0.12 },
        { freq: 783.99, dur: 0.12 },
        { freq: 1046.50, dur: 0.28 }
      ],
      "2": [ // 2.wav：輕快可愛音效（Hello Kitty）
        { freq: 659.25, dur: 0.14 },
        { freq: 783.99, dur: 0.14 },
        { freq: 880.00, dur: 0.14 },
        { freq: 783.99, dur: 0.25 }
      ],
      "3": [ // 3.wav：俏皮跳躍音效（櫻桃小丸子）
        { freq: 587.33, dur: 0.12 },
        { freq: 698.46, dur: 0.12 },
        { freq: 880.00, dur: 0.12 },
        { freq: 1174.66, dur: 0.25 }
      ]
    };

    /**
     * 純前端產生標準 16-bit PCM WAV 檔案（Blob URL）
     */
    function generateWavUrl(notes) {
      const sampleRate = 44100;
      const totalDuration = notes.reduce((sum, n) => sum + n.dur, 0);
      const numSamples = Math.floor(sampleRate * totalDuration);
      const buffer = new ArrayBuffer(44 + numSamples * 2);
      const view = new DataView(buffer);

      const writeString = (offset, str) => {
        for (let i = 0; i < str.length; i++) {
          view.setUint8(offset + i, str.charCodeAt(i));
        }
      };

      // WAV Header
      writeString(0, "RIFF");
      view.setUint32(4, 36 + numSamples * 2, true);
      writeString(8, "WAVE");
      writeString(12, "fmt ");
      view.setUint32(16, 16, true);
      view.setUint16(20, 1, true); // PCM
      view.setUint16(22, 1, true); // Mono
      view.setUint32(24, sampleRate, true);
      view.setUint32(28, sampleRate * 2, true);
      view.setUint16(32, 2, true);
      view.setUint16(34, 16, true);
      writeString(36, "data");
      view.setUint32(40, numSamples * 2, true);

      // 寫入波形資料
      let offset = 44;
      for (const note of notes) {
        const noteSamples = Math.floor(sampleRate * note.dur);
        for (let i = 0; i < noteSamples; i++) {
          const t = i / sampleRate;
          // 簡單的淡入淡出包絡線，避免爆音
          const envelope = Math.min(1, i / 400) * Math.min(1, (noteSamples - i) / 800);
          const sample = Math.sin(2 * Math.PI * note.freq * t) * 0.4 * envelope;
          view.setInt16(offset, sample * 32767, true);
          offset += 2;
        }
      }

      const blob = new Blob([view], { type: "audio/wav" });
      return URL.createObjectURL(blob);
    }

    // 預先產生三個 WAV 音訊 URL
    const generatedSounds = {
      "1": generateWavUrl(MELODY_PRESETS["1"]),
      "2": generateWavUrl(MELODY_PRESETS["2"]),
      "3": generateWavUrl(MELODY_PRESETS["3"])
    };

    /**
     * 呼叫 GAS 後端 API 並更新畫面與音效
     */
    async function loadCharacter(id) {
      const nameEl = document.getElementById("character-name");
      const statusEl = document.getElementById("status-text");
      const imgEl = document.getElementById("character-img");
      const audioControls = document.getElementById("audio-controls");
      const audioLabel = document.getElementById("audio-label");
      const audioPlayer = document.getElementById("audio-player");
      const displayArea = document.getElementById("display-area");

      statusEl.style.display = "block";
      statusEl.textContent = "正在從 Google Apps Script 讀取資料...";
      imgEl.style.display = "none";
      nameEl.textContent = "";

      try {
        const response = await fetch(`${GAS_API_URL}?id=${encodeURIComponent(id)}`);
        if (!response.ok) throw new Error("API 回應失敗");

        const result = await response.json();
        if (result.status !== "success" || !result.data) {
          throw new Error("找不到對應的角色資料");
        }

        const character = result.data;

        // 更新標題與邊框主題色
        nameEl.textContent = character.name;
        nameEl.style.color = character.themeColor;
        displayArea.style.borderColor = character.themeColor;

        // 載入圖片
        imgEl.onload = () => {
          statusEl.style.display = "none";
          imgEl.style.display = "block";
        };
        imgEl.onerror = () => {
          statusEl.textContent = "圖片載入失敗，請確認 Google Drive 檔案權限已設為「知道連結的任何人皆可檢視」。";
        };
        imgEl.src = character.imageUrl;

        // 播放音效（優先使用前端即時產生的 WAV；若要改用 GitHub 上的真實音檔，可改為 character.soundFile）
        audioLabel.textContent = `目前播放音效：${character.soundFile}`;
        audioPlayer.src = generatedSounds[id];
        audioControls.style.display = "flex";
        audioPlayer.currentTime = 0;
        await audioPlayer.play().catch(() => {
          // 若瀏覽器阻擋自動播放，使用者可點擊播放器手動播放
        });

      } catch (err) {
        statusEl.textContent = `發生錯誤：${err.message}（請確認 GAS_API_URL 是否已正確替換並設為「任何人」可存取）`;
        audioControls.style.display = "none";
      }
    }
  </script>
</body>
</html>
