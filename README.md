# Hi love
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For Dipss 💜</title>

<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@500;700&family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  background: radial-gradient(circle at top, #1a001f, #0b0012);
  color: white;
  font-family: 'Poppins', sans-serif;
  overflow-x: hidden;
}

section {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-direction: column;
  padding: 30px;
  text-align: center;
}

h1 {
  font-family: 'Playfair Display', serif;
  font-size: 3rem;
  background: linear-gradient(45deg, #ff6ec4, #b86bff);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  animation: glow 2s infinite alternate;
}

p {
  font-size: 1.1rem;
  max-width: 720px;
  line-height: 1.9;
  opacity: 0.95;
}

button {
  margin-top: 35px;
  padding: 15px 38px;
  border-radius: 50px;
  border: none;
  background: linear-gradient(45deg, #ff6ec4, #8a4fff);
  color: white;
  font-size: 1rem;
  cursor: pointer;
  box-shadow: 0 0 25px rgba(255,110,196,0.6);
  transition: transform 0.3s, box-shadow 0.3s;
}

button:hover {
  transform: scale(1.08);
  box-shadow: 0 0 45px rgba(255,110,196,0.9);
}

.hidden {
  display: none;
}

.heart {
  position: fixed;
  bottom: -20px;
  font-size: 24px;
  animation: floatUp 6s linear infinite;
  opacity: 0.85;
}

@keyframes floatUp {
  0% { transform: translateY(0) scale(1); opacity: 1; }
  100% { transform: translateY(-110vh) scale(1.9); opacity: 0; }
}

@keyframes glow {
  from { text-shadow: 0 0 12px #ff6ec4; }
  to { text-shadow: 0 0 35px #b86bff; }
}

.card {
  background: rgba(255,255,255,0.07);
  border-radius: 28px;
  padding: 38px;
  margin-top: 45px;
  backdrop-filter: blur(12px);
  box-shadow: 0 0 35px rgba(186,104,255,0.28);
  animation: fadeIn 1.5s ease;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(45px); }
  to { opacity: 1; transform: translateY(0); }
}

.counter {
  margin-top: 25px;
  font-size: 1.2rem;
  color: #ffb3ff;
}

audio {
  display: none;
}
</style>
</head>

<body>

<section id="intro">
  <h1>Hey Dipss… 💜</h1>
  <p>
    I made this slowly.  
    Thoughtfully.  
    With you in mind the entire time.
    <br><br>
    This isn’t just code.  
    It’s a feeling I didn’t want to leave unsaid.
  </p>
  <button onclick="nextSection()">Tap softly ✨</button>
</section>

<section id="love" class="hidden">
  <h1>Dipss, You Matter</h1>
  <div class="card">
    <p>
      There’s something about you that feels safe.  
      Something that makes the world slow down.
      <br><br>
      When you smile, it stays with me.  
      When you’re quiet, I still feel you.
      <br><br>
      I don’t just care about you…  
      I *choose* you.
    </p>
  </div>
  <button onclick="revealSecret()">There’s something more 💗</button>
</section>

<section id="secret" class="hidden">
  <h1>From Me, To You</h1>
  <div class="card">
    <p>
      Dipss, loving you isn’t loud.  
      It’s steady.  
      It’s intentional.
      <br><br>
      On good days, I’m grateful.  
      On hard days, I’m still here.
      <br><br>
      If love had a quiet truth…  
      it would sound like your name.
    </p>
    <div class="counter" id="timeCounter"></div>
  </div>
</section>

<audio id="music" autoplay loop>
  <source src="https://cdn.pixabay.com/download/audio/2022/10/03/audio_9fa64c9d4d.mp3" type="audio/mpeg">
</audio>

<script>
function nextSection() {
  document.getElementById("intro").classList.add("hidden");
  document.getElementById("love").classList.remove("hidden");
}

function revealSecret() {
  document.getElementById("love").classList.add("hidden");
  document.getElementById("secret").classList.remove("hidden");
  startCounter();
}

function startCounter() {
  const startDate = new Date("2024-01-01");
  setInterval(() => {
    const now = new Date();
    const diff = now - startDate;
    const days = Math.floor(diff / (1000 * 60 * 60 * 24));
    document.getElementById("timeCounter").innerText =
      `Time I’ve carried you in my thoughts: ${days} days 💞`;
  }, 1000);
}

setInterval(() => {
  const heart = document.createElement("div");
  heart.className = "heart";
  heart.innerText = ["💜","💖","💞","💘","💕"][Math.floor(Math.random()*5)];
  heart.style.left = Math.random() * 100 + "vw";
  heart.style.fontSize = Math.random() * 32 + 18 + "px";
  document.body.appendChild(heart);
  setTimeout(() => heart.remove(), 6000);
}, 350);
</script>

</body>
</html>
