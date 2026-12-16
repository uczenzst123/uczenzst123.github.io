<!DOCTYPE html>
<html lang="pl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Wirtualna Wizytówka</title>
<style>
* {
 box-sizing: border-box;
 margin: 0;
 padding: 0;
 }
 body {
 font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
 background: linear-gradient(135deg, #0f172a, #1e293b);
 color: #1e293b;
 min-height: 100vh;
 display: flex;
 justify-content: center;
 align-items: center;
 padding: 20px;
 }
 .karta {
 background-color: #ffffff;
 width: 100%;
 max-width: 400px;
 border-radius: 20px;
 padding: 36px 28px;
 text-align: center;
 box-shadow: 0 20px 40px rgba(0, 0, 0, 0.35);
 }
.awatar {
 width: 88px;
 height: 88px;
 margin: 0 auto 18px;
 border-radius: 50%;
 background: linear-gradient(135deg, #2563eb, #06b6d4);
 color: #ffffff;
 font-size: 30px;
 font-weight: bold;
 display: flex;
 justify-content: center;
 align-items: center;
 letter-spacing: 1px;
 }
 h1 {
 font-size: 24px;
 margin-bottom: 6px;
 color: #0f172a;
 }
 .stanowisko {
 font-size: 14px;
 font-weight: 600;
 color: #2563eb;
 margin-bottom: 16px;
 }
 .opis {
 font-size: 15px;
 line-height: 1.5;
 color: #475569;
 margin-bottom: 22px;
 }
 .tagi {
 display: flex;
 justify-content: center;
 flex-wrap: wrap;
 gap: 8px;
 margin-bottom: 26px;
 }
 .tag {
 background-color: #f1f5f9;
 color: #334155;
 font-size: 13px;
 font-weight: 600;
 padding: 6px 12px;
 border-radius: 999px;
 }
.linki {
 display: flex;
 flex-direction: column;
 gap: 10px;
 }
 .btn {
 display: block;
 text-decoration: none;
 background-color: #0f172a;
 color: #ffffff;
 padding: 12px;
 border-radius: 10px;
 font-weight: 600;
 font-size: 15px;
 transition: background-color 0.2s, transform 0.1s;
 }
 .btn:hover {
 background-color: #2563eb;
 transform: translateY(-2px);
 }
 .btn-drugi {
 background-color: #f1f5f9;
 color: #0f172a;
 }
 .btn-drugi:hover {
 background-color: #e2e8f0;
 color: #0f172a;
 }
</style>
</head>

<body>
<main class="karta">
 <!-- Wpisz swoje inicjały -->
 <div class="awatar">SC</div>
 <!-- Wpisz swoje imię i nazwisko lub pseudonim -->
 <h1>Sebastian Czerwony</h1>
 <p class="stanowisko">Uczeń Technikum Informatycznego</p>
 <!-- Krótki opis o sobie -->
 <p class="opis">
 Tworzę nowoczesne strony internetowe i uczę się JavaScriptu.
 Po lekcjach interesuję się sieciami komputerowymi i grafiką.
 </p>
 <!-- Twoje umiejętności -->
 <div class="tagi">
 <span class="tag">HTML5</span>
 <span class="tag">CSS3</span>
 <span class="tag">JavaScript</span>
 <span class="tag">PHP</span>
 </div>
 <!-- Twoje przyciski kontaktowe -->
 <div class="linki">
 <a href="https://github.com" target="_blank" class="btn">
 Mój profil GitHub
 </a>
 <a href="mailto:sebastian.czerwony@zsttarnow.pl" class="btn btn-drugi">
 Napisz wiadomość e-mail
 </a>
 </div>
</main>
</body>
</html>
