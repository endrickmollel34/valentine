<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Be My Valentine ♡</title>
  
  <style>
    body {
      font-family: Arial, sans-serif;
      background: linear-gradient(135deg, #ff4d6d, #ff758f);
      height: 100vh;
      margin: 0;
      display: flex;
      justify-content: center;
      align-items: center;
      color: white;
      text-align: center;
    }

    .card {
      background: rgba(0, 0, 0, 0.2);
      padding: 40px 30px;
      border-radius: 20px;
      max-width: 340px;
      box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
      backdrop-filter: blur(5px);
    }

    h1 {
      font-size: 2.2rem;
      margin-bottom: 10px;
    }

    p {
      font-size: 1.1rem;
      margin-bottom: 30px;
      line-height: 1.5;
    }

    button {
      font-size: 1.1rem;
      padding: 12px 28px;
      border: none;
      border-radius: 50px;
      cursor: pointer;
      margin: 12px;
      color: white;
      transition: transform 0.2s;
    }

    button:hover {
      transform: scale(1.08);
    }

    #yes {
      background: #2ecc71;
    }

    #no {
      background: #e74c3c;
      position: absolute;
      transition: all 0.3s ease;
    }
  </style>
</head>
<body>

  <div class="card" id="card">
    <h1>Hey Babe ♡</h1>
    <p>
      Will you be my Valentine?
    </p>
    <button id="yes" onclick="sayYes()">Yes</button>
    <button id="no" onmouseover="moveNo()">No</button>
  </div>

  <script>
    function sayYes() {
      document.body.innerHTML = `
        <div style="
          height: 100vh;
          display: flex;
          justify-content: center;
          align-items: center;
          flex-direction: column;
          background: linear-gradient(135deg, #ff4d6d, #ff758f);
          color: white;
          font-family: Arial, sans-serif;
          text-align: center;
        ">
          <h1 style="font-size: 3.5rem; margin: 0;">YAYYYY! 😍💖</h1>
          <p style="font-size: 1.6rem; margin-top: 20px;">
            Thank you Mama. Nakupendaa 🥰💕
          </p>
        </div>
      `;
    }

    function moveNo() {
      const noBtn = document.getElementById("no");
      
      // Get random position - keep it within viewport but away from edges
      const maxX = window.innerWidth - 140;   // button width ~120-140px
      const maxY = window.innerHeight - 100;  // button height ~50-70px
      
      const randomX = Math.floor(Math.random() * maxX);
      const randomY = Math.floor(Math.random() * maxY);
      
      noBtn.style.left = randomX + "px";
      noBtn.style.top  = randomY + "px";
    }
  </script>

</body>
</html>
