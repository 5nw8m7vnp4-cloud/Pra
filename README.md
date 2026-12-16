# Pra
Практична робота Рябухи Христини
<!DOCTYPE html>
<html lang="uk">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Біологія: Будова клітини</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: Arial, sans-serif;
      background-color: #f0f4f8;
      color: #1e293b;
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
    }

    .main-container {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 30px;
      padding: 40px 20px;
      max-width: 1000px;
      width: 100%;
    }

    .main-title {
      font-size: 2.8rem;
      font-weight: bold;
      text-transform: uppercase;
      letter-spacing: 3px;
      color: #0284c7;
    }

    .subtitle {
      font-size: 1.2rem;
      color: #475569;
      text-align: center;
    }

    .box-wrapper {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 20px;
      width: 100%;
    }

    .box {
      background-color: #00b4d8;
      color: #ffffff;
      width: 290px;
      min-height: 210px;
      padding: 25px;
      border-radius: 15px;
      box-shadow: 0 8px 20px rgba(0, 180, 216, 0.3);
      display: flex;
      flex-direction: column;
      gap: 12px;
      word-break: break-word;
      transition: transform 0.3s ease;
    }

    .box:hover {
      transform: translateY(-5px);
    }

    .box h2 {
      font-size: 1.4rem;
      border-bottom: 2px solid rgba(255, 255, 255, 0.4);
      padding-bottom: 8px;
    }

    .box p {
      font-size: 1rem;
      line-height: 1.5;
    }

    footer {
      margin-top: 20px;
      font-size: 0.9rem;
      color: #64748b;
    }
  </style>
</head>
<body>

  <div class="main-container">
    <h1 class="main-title">Клітина 🔬</h1>
    <p class="subtitle">Основні органели еукаріотичної клітини та їхні функції</p>

    <div class="box-wrapper">
      <div class="box">
        <h2>Мітохондрія</h2>
        <p>Двомембранна органела, головною функцією якої є синтез молекул АТФ — енергетична станція клітини.</p>
      </div>

      <div class="box">
        <h2>Рибосома</h2>
        <p>Немембранна органела, що складається з рРНК та білків і відповідає за біосинтез білка.</p>
      </div>

      <div class="box">
        <h2>Хлоропласт</h2>
        <p>Зелена пластида рослинних клітин, у якій відбувається процес фотосинтезу завдяки хлорофілу.</p>
      </div>
    </div>

    <footer>Мій сайт успішно опубліковано на GitHub Pages 🚀</footer>
  </div>

</body>
</html>
