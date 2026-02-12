
<sanvalentin.html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>San Valentín 💖</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <style>
    body {
      background: linear-gradient(to bottom right, #fecdd3, #f87171);
    }
  </style>
</head>
<body class="min-h-screen flex items-center justify-center">

  <div class="bg-white shadow-2xl rounded-2xl p-10 text-center max-w-xl w-full">
    <div id="questionSection">
      <h1 class="text-3xl font-bold text-red-600 mb-8">
        ¿Quieres ser mi San Valentín? 💘
      </h1>

      <div class="flex justify-center gap-6">
        <button onclick="sayYes()"
          class="bg-pink-500 hover:bg-pink-600 text-white text-lg px-6 py-3 rounded-2xl transition">
          💖 Sí
        </button>

        <button id="noBtn" onclick="growNo()"
          class="bg-gray-400 hover:bg-gray-500 text-white text-lg px-6 py-3 rounded-2xl transition">
          No 😢
        </button>
      </div>
    </div>

    <div id="invitationSection" class="hidden">
      <h2 class="text-2xl font-bold text-red-700 mb-4">
        💌 Invitación Especial 💌
      </h2>
      <p class="text-lg text-gray-700">
        Desde ahora serás mi San Valentín por siempre ❤️
      </p>
    </div>
  </div>

  <script>
    let scale = 1;

    function growNo() {
      scale += 0.2;
      const btn = document.getElementById("noBtn");
      btn.style.transform = `scale(${scale})`;
    }

    function sayYes() {
      document.getElementById("questionSection").classList.add("hidden");
      document.getElementById("invitationSection").classList.remove("hidden");
    }
  </script>

</body>
</html>