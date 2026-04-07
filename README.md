```html
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <title>Евгений Шелковый — лендинг-визитка</title>
  <meta name="viewport" content="width=device-width, initial-scale=1" />

  <!-- Фото использует загруженный вами файл-аватар [file:2]. -->

  <!-- Подключение шрифта Inter -->
  //fonts.googleapis.com">
  //fonts.gstatic.com" crossorigin>
  //fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">

  <style>
    :root {
      --bg: #f5f5f5;
      --card-bg: #ffffff;
      --text-main: #111111;
      --text-muted: #555555;
      --button-bg: #000000;
      --button-text: #ffffff;
      --button-bg-hover: #111111;
      --border-radius: 16px;
      --transition-fast: 0.18s ease-out;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html, body {
      height: 100%;
    }

    body {
      font-family: "Inter", system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      background-color: var(--bg);
      color: var(--text-main);
      -webkit-font-smoothing: antialiased;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 16px;
    }

    .page {
      width: 100%;
      max-width: 480px;
      background-color: var(--card-bg);
      border-radius: 24px;
      box-shadow: 0 18px 45px rgba(0, 0, 0, 0.08);
      padding: 32px 24px 28px;
      text-align: center;
      position: relative;
      overflow: hidden;
      opacity: 0;
      transform: translateY(12px);
      animation: fadeInUp 0.7s var(--transition-fast) forwards;
    }

    .avatar-wrapper {
      width: 132px;
      height: 132px;
      border-radius: 50%;
      margin: 0 auto 24px;
      overflow: hidden;
      border: 2px solid rgba(0, 0, 0, 0.06);
      background-color: #f0f0f0;
      opacity: 0;
      transform: translateY(10px);
      animation: fadeInUp 0.7s var(--transition-fast) forwards;
      animation-delay: 0.12s;
    }

    .avatar-wrapper img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
    }

    .name {
      font-size: 22px;
      font-weight: 700;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      margin-bottom: 16px;
      opacity: 0;
      transform: translateY(8px);
      animation: fadeInUp 0.7s var(--transition-fast) forwards;
      animation-delay: 0.18s;
    }

    .subtitle {
      font-size: 15px;
      line-height: 1.55;
      color: var(--text-muted);
      white-space: pre-line;
      margin-bottom: 28px;
      opacity: 0;
      transform: translateY(8px);
      animation: fadeInUp 0.7s var(--transition-fast) forwards;
      animation-delay: 0.24s;
    }

    .buttons {
      display: flex;
      flex-direction: column;
      gap: 12px;
      opacity: 0;
      transform: translateY(8px);
      animation: fadeInUp 0.7s var(--transition-fast) forwards;
      animation-delay: 0.3s;
    }

    .btn {
      display: block;
      width: 100%;
      padding: 14px 18px;
      border-radius: 12px;
      border: none;
      background-color: var(--button-bg);
      color: var(--button-text);
      text-decoration: none;
      font-size: 15px;
      font-weight: 500;
      letter-spacing: 0.04em;
      text-transform: none;
      cursor: pointer;
      transition:
        background-color var(--transition-fast),
        transform var(--transition-fast),
        box-shadow var(--transition-fast);
      box-shadow: 0 10px 22px rgba(0, 0, 0, 0.18);
    }

    .btn:hover,
    .btn:focus-visible {
      background-color: var(--button-bg-hover);
      transform: translateY(-2px);
      box-shadow: 0 14px 28px rgba(0, 0, 0, 0.22);
      outline: none;
    }

    .btn:active {
      transform: translateY(0px);
      box-shadow: 0 8px 16px rgba(0, 0, 0, 0.18);
    }

    @keyframes fadeInUp {
      from {
        opacity: 0;
        transform: translateY(16px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    @media (min-width: 768px) {
      body {
        padding: 32px;
      }

      .page {
        padding: 40px 40px 32px;
      }

      .name {
        font-size: 24px;
      }

      .subtitle {
        font-size: 16px;
      }

      .btn {
        font-size: 15px;
      }
    }
  </style>
</head>
<body>
  <main class="page">
    <div class="avatar-wrapper">
      <img src="https://agi-prod-file-upload-public-main-use1.s3.amazonaws.com/94ae2ad1-55f9-4542-b461-ce33a71161f3"
           alt="Фото Евгения Шелкового" />
    </div>

    <h1 class="name">ЕВГЕНИЙ ШЕЛКОВЫЙ</h1>

    <p class="subtitle">
Серийный предприниматель
30+ проектов
Эксперт по созданию экстра-команд
IT-владелец GetProfi.me
    </p>

    <div class="buttons">
      <a
        class="btn"
        href="https://t.me/Evgenii_Shelkoviy"
        target="_blank"
        rel="noopener noreferrer"
      >
        Telegram
      </a>

      <a
        class="btn"
        href="https://getprofi.lovable.app/"
        target="_blank"
        rel="noopener noreferrer"
      >
        GetProFi.me
      </a>
    </div>
  </main>
</body>
</html>
```
