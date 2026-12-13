
<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>HugHeart | พื้นที่รับฟังหัวใจ</title>

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #fff5f8;
    color: #59434d;
}

header {
    background: #f6a9c5;
    padding: 22px;
    text-align: center;
    color: white;
}

header h1 {
    margin: 0;
    font-size: 30px;
}

header p {
    margin-bottom: 0;
}

.container {
    max-width: 750px;
    margin: 25px auto;
    padding: 15px;
}

.card {
    background: white;
    padding: 22px;
    border-radius: 20px;
    box-shadow: 0 4px 15px #eacbd6;
}

.chat-box {
    height: 350px;
    overflow-y: auto;
    padding: 15px;
    background: #fff8fb;
    border-radius: 15px;
    margin-bottom: 15px;
}

.message {
    padding: 12px 16px;
    margin: 10px 0;
    border-radius: 15px;
    max-width: 85%;
    line-height: 1.6;
    white-space: pre-wrap;
}

.user {
    background: #f8c2d5;
    margin-left: auto;
}

.bot {
    background: #f0e6f5;
    margin-right: auto;
}

.input-area {
    display: flex;
    gap: 8px;
}

input {
    flex: 1;
    padding: 14px;
    border: 1px solid #e9b8ca;
    border-radius: 12px;
    outline: none;
    min-width: 0;
}

button {
    border: none;
    background: #e987ae;
    color: white;
    padding: 12px 18px;
    border-radius: 12px;
    cursor: pointer;
}

button:hover {
    background: #d96d99;
}

.options {
    display: flex;
    gap: 8px;
    flex-wrap: wrap;
    margin-bottom: 15px;
}

.options button {
    background: #fce1eb;
    color: #92516d;
}

footer {
    text-align: center;
    padding: 20px;
    color: #b47b92;
}
</style>
</head>

<body>

<header>
    <h1>💗 HugHeart</h1>
    <p>พื้นที่เล็ก ๆ สำหรับรับฟังทุกความรู้สึก</p>
</header>

<div class="container">
<div class="card">

    <h2>💌 สวัสดี ยินดีต้อนรับ</h2>
    <p>วันนี้มีเรื่องอะไรอยากเล่าให้เราฟังไหม?</p>

    <div class="options">
        <button onclick="quickMessage('วันนี้รู้สึกเครียด')">
            😔 เครียด
        </button>

        <button onclick="quickMessage('วันนี้รู้สึกเศร้า')">
            💧 เศร้า
        </button>

        <button onclick="quickMessage('มีปัญหาความรัก')">
            💗 ความรัก
        </button>

        <button onclick="quickMessage('รู้สึกเหนื่อยกับการเรียน')">
            📚 การเรียน
        </button>
    </div>

    <div class="chat-box" id="chatBox">
        <div class="message bot">
            สวัสดีค่ะ 💗 HugHeart พร้อมรับฟังคุณเสมอ
            ไม่ว่าจะเป็นเรื่องเล็กหรือเรื่องใหญ่
            คุณสามารถเล่าให้เราฟังได้เลยนะ
        </div>
    </div>

    <div class="input-area">
        <input
            type="text"
            id="userInput"
            placeholder="พิมพ์สิ่งที่อยากระบาย..."
            onkeydown="if(event.key==='Enter') sendMessage()"
        >

        <button onclick="sendMessage()">ส่ง 💌</button>
    </div>

    <p style="font-size:12px;color:#b47b92">
        HugHeart เป็นระบบให้กำลังใจเบื้องต้น
        ไม่ใช่บริการวินิจฉัยหรือรักษาทางการแพทย์
    </p>

</div>
</div>

<footer>
    Made with 💗 HugHeart AI
</footer>

<script>

const chatBox = document.getElementById("chatBox");

function addMessage(text, type) {
    const div = document.createElement("div");
    div.className = "message " + type;
    div.textContent = text;
    chatBox.appendChild(div);
    chatBox.scrollTop = chatBox.scrollHeight;
}

function quickMessage(text) {
    document.getElementById("userInput").value = text;
    sendMessage();
}

function getAIResponse(message) {

    const text = message.toLowerCase();

    if (text.includes("เครียด")) {
        return "เราเข้าใจนะว่าความเครียดอาจทำให้รู้สึกเหนื่อยได้มากเลย 💗 ลองค่อย ๆ พักและจัดการทีละเรื่องก็ได้นะ อยากเล่าไหมว่าอะไรทำให้คุณเครียด?";
    }

    if (text.includes("เศร้า") || text.includes("เสียใจ")) {
        return "ไม่เป็นไรเลยนะที่จะรู้สึกเศร้า คุณไม่จำเป็นต้องฝืนทำเป็นเข้มแข็งตลอดเวลาก็ได้ เราพร้อมรับฟังนะ เกิดอะไรขึ้นเหรอ?";
    }

    if (text.includes("รัก") || text.includes("แฟน")) {
        return "เรื่องความรักบางครั้งก็ทำให้เราสับสนได้เหมือนกันนะ 💗 ลองเล่าให้เราฟังได้นะว่าเกิดอะไรขึ้น เราจะช่วยคิดหาทางออกไปด้วยกัน";
    }

    if (text.includes("เรียน") || text.includes("สอบ")) {
        return "เรื่องเรียนอาจมีหลายอย่างให้ต้องรับผิดชอบนะ อย่ากดดันตัวเองมากเกินไป ลองแบ่งสิ่งที่ต้องทำออกเป็นเรื่องเล็ก ๆ ก่อนนะ ตอนนี้กังวลเรื่องไหนมากที่สุด?";
    }

    if (text.includes("เหนื่อย")) {
        return "คุณพยายามมามากแล้วนะ 💗 การพักบ้างไม่ใช่เรื่องผิดเลย อยากเล่าไหมว่าอะไรทำให้รู้สึกเหนื่อยในช่วงนี้?";
    }

    if (text.includes("เหงา")) {
        return "บางครั้งความเหงาก็เกิดขึ้นได้ แม้จะมีคนอยู่รอบตัวก็ตามนะ คุณอยากเล่าให้เราฟังไหมว่าช่วงนี้กำลังรู้สึกอย่างไร?";
    }

    if (text.includes("ขอบคุณ")) {
        return "ยินดีเสมอเลยนะ 💗 ขอให้วันนี้เป็นวันที่ใจดีกับคุณมากขึ้น";
    }

    return "ขอบคุณที่ไว้วางใจเล่าให้ HugHeart ฟังนะ 💗 เราอยากเข้าใจเรื่องราวของคุณมากขึ้น ช่วยเล่าเพิ่มเติมได้ไหมว่าเกิดอะไรขึ้น และตอนนี้คุณรู้สึกอย่างไร?";
}

function sendMessage() {

    const input = document.getElementById("userInput");
    const message = input.value.trim();

    if (message === "") {
        alert("กรุณาพิมพ์ข้อความก่อนส่ง");
        return;
    }

    addMessage(message, "user");

    input.value = "";

    setTimeout(() => {
        const response = getAIResponse(message);
        addMessage(response, "bot");
    }, 500);
}

</script>

</body>
</html>
