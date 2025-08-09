# Swqs<!doctype html>
<html lang="de">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Meine Website</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #0f1724;
      color: #e6eef8;
      margin: 0;
      padding: 20px;
    }
    header {
      background: #1c2a42;
      padding: 10px 20px;
      border-radius: 8px;
      margin-bottom: 20px;
      text-align: center;
    }
    h1 {
      margin: 0;
      font-size: 2rem;
      color: #6ee7b7;
    }
    p {
      max-width: 600px;
      line-height: 1.5;
      margin: 0 auto 20px;
      color: #94a3b8;
    }
    a {
      color: #6ee7b7;
      text-decoration: none;
      font-weight: bold;
    }
    a:hover {
      text-decoration: underline;
    }
    footer {
      text-align: center;
      margin-top: 40px;
      font-size: 0.9rem;
      color: #94a3b8;
    }
  </style>
</head>
<body>

<header>
  <h1>Willkommen auf meiner Website</h1>
</header>

<p>Hallo! Das ist eine einfache Beispiel-Webseite, die du direkt lokal im Browser öffnen kannst.</p>

<p>Hier kannst du deinen eigenen Text einfügen, z.B. etwas über dich, deine Projekte oder Kontaktinfos.</p>

<p>Kontakt: <a href="mailto:deine@mail.de">deine@mail.de</a></p>

<footer>
  &copy; <span id="year"></span> Dein Name
</footer>

<script>
  document.getElementById('year').textContent = new Date().getFullYear();
</script>

</body>
</html>
