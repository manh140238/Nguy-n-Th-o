# Nguy-n-Th-o
<!DOCTYPE html>
<html lang="vi">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Giới thiệu bản thân - Nguyễn Thị Phương Thảo</title>
    <style>
      :root {
        --main-color: #f9e79f;
        --accent-color: #f6d776;
        --text-color: #4a4a4a;
        --bg-color: #fffbea;
        --card-color: #fffdf4;
        --highlight: #f4c86a;
      }

      * {
        box-sizing: border-box;
        font-family: "Poppins", sans-serif;
      }

      body {
        margin: 0;
        background-color: var(--bg-color);
        color: var(--text-color);
      }

      header {
        background-color: var(--main-color);
        text-align: center;
        padding: 40px 20px;
        border-bottom: 2px solid #f3d46b;
      }

      header h1 {
        margin: 0;
        font-size: 2em;
      }

      header p {
        font-size: 1.1em;
        color: #555;
      }

      main {
        max-width: 950px;
        margin: 40px auto;
        background: var(--card-color);
        border-radius: 15px;
        padding: 35px;
        box-shadow: 0 4px 10px rgba(0, 0, 0, 0.05);
      }

      section {
        margin-bottom: 35px;
      }

      h2 {
        color: #d4a017;
        border-left: 5px solid var(--accent-color);
        padding-left: 10px;
        margin-bottom: 10px;
      }

      .about {
        display: flex;
        flex-wrap: wrap;
        align-items: center;
        gap: 20px;
      }

      .about img {
        width: 180px;
        height: 180px;
        border-radius: 50%;
        object-fit: cover;
        border: 4px solid var(--accent-color);
      }

      .about-text {
        flex: 1;
        min-width: 250px;
      }

      ul.skills {
        list-style: none;
        padding: 0;
        display: flex;
        flex-wrap: wrap;
        gap: 10px;
      }

      ul.skills li {
        background-color: var(--main-color);
        padding: 8px 14px;
        border-radius: 20px;
        font-size: 0.95em;
      }

      .projects {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
        gap: 15px;
      }

      .project {
        background: #fffdf4;
        border: 1px solid #f5e0a6;
        border-radius: 12px;
        padding: 15px;
        text-align: center;
        transition: transform 0.2s;
      }

      .project:hover {
        transform: translateY(-4px);
      }

      a.button {
        display: inline-block;
        background-color: var(--accent-color);
        color: #333;
        padding: 10px 20px;
        border-radius: 25px;
        text-decoration: none;
        font-weight: 600;
        transition: background-color 0.3s;
      }

      a.button:hover {
        background-color: var(--highlight);
      }

      .social-links {
        text-align: center;
        margin-top: 10px;
      }

      .social-links a {
        margin: 0 10px;
        text-decoration: none;
        color: #555;
        font-weight: 600;
        transition: color 0.3s;
      }

      .social-links a:hover {
        color: #d4a017;
      }

      footer {
        text-align: center;
        padding: 20px;
        font-size: 0.9em;
        color: #777;
      }

      /* responsive */
      @media (max-width: 700px) {
        .about {
          flex-direction: column;
          text-align: center;
        }
      }
    </style>
  </head>
  <body>
    <header>
      <h1>Nguyễn Thị Phương Thảo</h1>
      <p>Trùm mafia internet 🎨💻</p>
    </header>

    <main>
      <section class="about">
        <img
          src="c:\Users\dong1_ti2y4ru\Downloads\b77838f7-f8ed-4f6f-8575-4b34398fac07.jpg"
          alt="Ảnh cá nhân"
        />
        <div class="about-text">
          <h2>Giới thiệu</h2>
          <p>
            Hí mọi người hehe. Mình là Thảo (biệt danh tự đặt: Thor) - một con
            người yêu thích cái đẹp, đầy tham vọng ❤️‍🔥
          </p>
        </div>
      </section>

      <section>
        <h2>Sở thích</h2>
        <p>🌻 Thích nghe nhạc chill🎧, làm những thứ handmade zui zui🧶</p>
        <p>📚 Thích được tặng thư hay thiệp hehe💌.</p>
        <p>💵 Thích TIỀN</p>
      </section>

      <section>
        <h2>My gu</h2>
        <p>Thích nấu ăn</p>
        <p>Ưa nhìn, cao hơn là oke 🫶</p>
      </section>

      <section>
        <h2>Kỹ năng</h2>
        <ul class="skills">
          <li>🖍Vẽ tranh ở mức medium</li>
          <li>🧠Khá sáng tạo</li>
          <li>🤡Hơi hài một xíu</li>
        </ul>
      </section>

      <section>
        <h2>Liên hệ</h2>
        <p>
          📩 Email:
          <a href="nguyenthaopig.20@gmail.com">nguyenthaopig.20@gmail.com</a>
        </p>
        <p>📞 Điện thoại: 0*******22</p>
        <p><a href="nguyenthaopig.20@gmail.com" class="button">Gửi Email</a></p>

        <div class="social-links">
          <p>Theo dõi mình tại:</p>
          <a href="https://www.tiktok.com/@nguynthor24?_r=1&_t=ZS-910szdVKsAU" target="_blank">TikTok</a> |
          <a href="https://www.instagram.com/thiphuongthao5?igsh=MWRkbGRoemY4NWtjcQ==" target="_blank">Instagram</a> |
          <a href="https://www.facebook.com/share/1BEQTXyLpT/" target="_blank">Facebook</a>
        </div>
      </section>
    </main>

  </body>
</html>
