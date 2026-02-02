# Valentine
Valentine's Day 2026
<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<title>Valentine Card Wall 💖</title>

<style>
body {
  font-family: sans-serif;
  background: #ffe6f0;
  padding: 20px;
}
input, textarea, select {
  width: 100%;
  padding: 8px;
  margin: 6px 0;
}
button {
  background: hotpink;
  color: white;
  padding: 10px;
  border: none;
  border-radius: 8px;
  cursor: pointer;
}
.card, .preview {
  margin-top: 10px;
  padding: 15px;
  border-radius: 12px;
}
.wall {
  margin-top: 20px;
}
</style>
</head>

<body>

<h2>💌 ออกแบบการ์ดวันวาเลนไทน์</h2>

<input id="name" placeholder="ชื่อผู้ส่ง (หรือเว้นว่าง)">
<textarea id="message" placeholder="เขียนข้อความ..." rows="4"></textarea>

<label>🎨 สีการ์ด</label>
<select id="color">
  <option value="#ffffff">ขาว</option>
  <option value="#ffd1dc">ชมพู</option>
  <option value="#ffebcd">ครีม</option>
  <option value="#e6f7ff">ฟ้า</option>
</select>

<label>
  <input type="checkbox" id="anon"> ส่งแบบไม่ระบุชื่อ
</label>

<button onclick="sendCard()">💝 ส่งการ์ด</button>

<h3>👀 ตัวอย่างการ์ด</h3>
<div class="preview" id="preview"></div>

<h3>💖 การ์ดของฉัน</h3>
<div class="wall" id="wall"></div>

<script>
const nameInput = document.getElementById("name");
const messageInput = document.getElementById("message");
const colorInput = document.getElementById("color");
const anonInput = document.getElementById("anon");
const preview = document.getElementById("preview");
const wall = document.getElementById("wall");

function updatePreview() {
  const name = anonInput.checked ? "💖 เพื่อนลับ" : (nameInput.value || "ไม่ระบุชื่อ");
  preview.style.background = colorInput.value;
  preview.innerHTML = `<b>${name}</b><br>${messageInput.value}`;
}

[nameInput, messageInput, colorInput, anonInput].forEach(el =>
  el.addEventListener("input", updatePreview)
);

function sendCard() {
  if (!messageInput.value) {
    alert("กรุณาเขียนข้อความก่อน 💕");
    return;
  }

  const cards = JSON.parse(localStorage.getItem("cards") || "[]");

  cards.push({
    name: anonInput.checked ? "💖 เพื่อนลับ" : (nameInput.value || "ไม่ระบุชื่อ"),
    message: messageInput.value,
    color: colorInput.value
  });

  localStorage.setItem("cards", JSON.stringify(cards));
  messageInput.value = "";
  renderWall();
}

function renderWall() {
  const cards = JSON.parse(localStorage.getItem("cards") || "[]");
  wall.innerHTML = "";

  cards.forEach(card => {
    wall.innerHTML += `
      <div class="card" style="background:${card.color}">
        <b>${card.name}</b><br>
        ${card.message}
      </div>
    `;
  });
}

renderWall();
</script>

</body>
</html>
