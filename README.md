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
.card-preview, .card {
  border-radius: 12px;
  padding: 15px;
  margin: 10px 0;
  color: #333;
}
button {
  background: hotpink;
  color: white;
  padding: 10px;
  border: none;
  border-radius: 8px;
  cursor: pointer;
}
</style>
</head>

<body>

<h2>💌 ออกแบบการ์ดวันวาเลนไทน์</h2>

<input id="room" placeholder="รหัสห้อง (เช่น M2-1)">
<input id="name" placeholder="ชื่อผู้ส่ง (หรือเว้นว่าง)">
<textarea id="message" placeholder="เขียนข้อความ..." rows="4"></textarea>

<label>🎨 สีการ์ด</label>
<select id="color">
  <option value="#fff">ขาว</option>
  <option value="#ffd1dc">ชมพู</option>
  <option value="#ffebcd">ครีม</option>
  <option value="#e6f7ff">ฟ้า</option>
</select>

<label>
<input type="checkbox" id="anon"> ส่งแบบไม่ระบุชื่อ
</label>

<button onclick="sendCard()">💝 ส่งการ์ด</button>

<h3>👀 ตัวอย่างการ์ด</h3>
<div class="card-preview" id="preview"></div>

<h3>💖 การ์ดจากเพื่อน ๆ</h3>
<div id="wall"></div>

<!-- Firebase -->
<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-firestore-compat.js"></script>

<script>
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_PROJECT.firebaseapp.com",
  projectId: "YOUR_PROJECT_ID"
};

firebase.initializeApp(firebaseConfig);
const db = firebase.firestore();

function updatePreview() {
  const msg = message.value;
  const name = anon.checked ? "💖 เพื่อนลับ" : nameInput.value || "ไม่ระบุชื่อ";
  preview.style.background = color.value;
  preview.innerHTML = `<b>${name}</b><br>${msg}`;
}

const nameInput = document.getElementById("name");
const message = document.getElementById("message");
const color = document.getElementById("color");
const anon = document.getElementById("anon");
const preview = document.getElementById("preview");

[nameInput, message, color, anon].forEach(el =>
  el.addEventListener("input", updatePreview)
);

function sendCard() {
  const room = document.getElementById("room").value;
  if (!room || !message.value) {
    alert("กรอกรหัสห้องและข้อความก่อนนะ 💕");
    return;
  }

  db.collection("cards").add({
    room,
    name: anon.checked ? "💖 เพื่อนลับ" : nameInput.value,
    message: message.value,
    color: color.value,
    time: Date.now()
  });

  message.value = "";
}

db.collection("cards").orderBy("time","desc")
.onSnapshot(snapshot => {
  wall.innerHTML = "";
  snapshot.forEach(doc => {
    const d = doc.data();
    if (d.room === room.value) {
      wall.innerHTML += `
      <div class="card" style="background:${d.color}">
        <b>${d.name || "💖 เพื่อนลับ"}</b><br>
        ${d.message}
      </div>`;
    }
  });
});
</script>

</body>
</html>
