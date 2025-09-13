<!DOCTYPE html>
<html lang="ar">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="الموقع الرسمي للمحامية أسماء محمود الكحم، استشارات قانونية في قضايا الأسرة والقانون المدني.">
  <meta name="keywords" content="محامية, استشارات قانونية, قضايا أسرة, قانون مدني, سوريا, دمشق">
  <title>أسماء محمود الكحم</title>
  <link href="https://fonts.googleapis.com/css2?family=Amiri&family=Cairo:wght@400;700&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
  <style>
    * { box-sizing: border-box; scroll-behavior: smooth; }
    body {
      margin: 0;
      font-family: 'Cairo', sans-serif;
      direction: rtl;
      background: linear-gradient(to bottom, #f5f0e6, #ffffff);
      color: #3e3e3e;
    }
    header {
      background-image: url('https://i.postimg.cc/5tptVnVZ/legal-concept-themis-goddess-justice-260nw-2425181285.jpg');
      background-size: cover;
      background-position: center;
      height: 400px;
      position: relative;
    }
    .overlay {
      position: absolute;
      top: 0; left: 0;
      width: 100%; height: 100%;
      background: linear-gradient(to right, rgba(0,0,0,0.7), rgba(0,0,0,0.4));
      z-index: 0;
    }
    .header-content {
      position: absolute;
      top: 30px;
      left: 50px;
      text-align: left;
      z-index: 1;
    }
    .lawyer-name {
      font-family: 'Amiri', serif;
      font-size: 65px;
      color: #c49b6c;
      background-color: rgba(0,0,0,0.6);
      padding: 10px 20px;
      border-radius: 10px;
      display: inline-block;
      margin-bottom: 15px;
    }
    .lawyer-title {
      font-size: 20px;
      color: #c49b6c;
      background-color: rgba(0,0,0,0.5);
      padding: 6px 16px;
      border-radius: 8px;
      display: inline-block;
    }
    nav {
      background-color: #5d4037;
      padding: 15px;
      text-align: center;
      position: sticky;
      top: 0;
      z-index: 100;
    }
    nav a {
      margin: 0 20px;
      text-decoration: none;
      color: #f5f0e6;
      font-weight: bold;
      font-size: 18px;
      transition: all 0.3s ease;
    }
    nav a:hover {
      color: #ffffff;
      background-color: #8d6e63;
      padding: 8px 12px;
      border-radius: 6px;
    }
    .lang-toggle {
      margin-right: 20px;
      background-color: #c49b6c;
      color: #fff;
      border: none;
      padding: 8px 16px;
      border-radius: 6px;
      font-weight: bold;
      cursor: pointer;
    }
    .section {
      max-width: 900px;
      margin: 50px auto;
      background-color: #ffffff;
      padding: 40px;
      border-radius: 12px;
      box-shadow: 0 8px 20px rgba(0,0,0,0.05);
    }
    .section h2 {
      color: #8d6e63;
      font-size: 30px;
      margin-bottom: 20px;
      font-family: 'Amiri', serif;
      position: relative;
      padding-bottom: 10px;
    }
    .section h2:after {
      content: '';
      position: absolute;
      bottom: 0;
      right: 0;
      width: 80px;
      height: 3px;
      background-color: #c49b6c;
    }
    .section p {
      font-size: 18px;
      line-height: 1.9;
      color: #3e3e3e;
    }
    .tabs {
      display: flex;
      justify-content: center;
      gap: 10px;
      margin-bottom: 20px;
      flex-wrap: wrap;
    }
    .tab-button {
      background-color: #c49b6c;
      color: white;
      border: none;
      padding: 10px 20px;
      border-radius: 8px;
      cursor: pointer;
      font-size: 16px;
      transition: background-color 0.3s ease;
    }
    .tab-button:hover {
      background-color: #5d4037;
    }
    footer {
      background-color: #f5f0e6;
      text-align: center;
      padding: 25px;
      font-size: 14px;
      color: #5d4037;
      margin-top: 60px;
    }
    #top-button {
      position: fixed;
      bottom: 30px;
      left: 30px;
      background-color: #8d6e63;
      color: white;
      border: none;
      padding: 12px 18px;
      border-radius: 50px;
      font-size: 16px;
      cursor: pointer;
      z-index: 99;
      transition: all 0.3s ease;
    }
    #top-button:hover {
      background-color: #5d4037;
      transform: scale(1.1);
    }
    .hidden { display: none !important; }
    
    /* تحسينات جديدة */
    .services-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px;
      margin-top: 30px;
    }
    .service-card {
      background: #f9f5f0;
      padding: 20px;
      border-radius: 10px;
      text-align: center;
      transition: transform 0.3s ease;
    }
    .service-card:hover {
      transform: translateY(-5px);
      box-shadow: 0 5px 15px rgba(0,0,0,0.1);
    }
    .service-icon {
      font-size: 40px;
      color: #8d6e63;
      margin-bottom: 15px;
    }
    
    .contact-info {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px;
      margin-top: 30px;
    }
    .contact-card {
      background: #f9f5f0;
      padding: 20px;
      border-radius: 10px;
      text-align: center;
    }
    .contact-icon {
      font-size: 30px;
      color: #8d6e63;
      margin-bottom: 15px;
    }
    
    /* وسائل التواصل الاجتماعي */
    .social-links {
      display: flex;
      justify-content: center;
      gap: 15px;
      margin-top: 30px;
    }
    .social-icon {
      width: 40px;
      height: 40px;
      background: #8d6e63;
      color: white;
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      text-decoration: none;
      transition: all 0.3s ease;
    }
    .social-icon:hover {
      background: #5d4037;
      transform: translateY(-3px);
    }
    
    @media (max-width: 768px) {
      .lawyer-name {
        font-size: 40px;
      }
      nav a {
        margin: 0 10px;
        font-size: 16px;
      }
      .header-content {
        left: 20px;
      }
    }
  </style>
</head>
<body>

  <header>
    <div class="overlay"></div>
    <div class="header-content">
      <div class="lawyer-name" data-lang="ar">أسماء محمود الكحم</div>
      <div class="lawyer-name hidden" data-lang="en">Asmaa Mahmoud Al-Kahm</div><br>
      <div class="lawyer-title" data-lang="ar">محامية ومستشارة قانونية</div>
      <div class="lawyer-title hidden" data-lang="en">Lawyer & Legal Consultant</div>
    </div>
  </header>

  <nav>
    <a href="#home" data-lang="ar">الرئيسية</a>
    <a href="#home" class="hidden" data-lang="en">Home</a>

    <a href="#about" data-lang="ar">من أنا</a>
    <a href="#about" class="hidden" data-lang="en">About</a>
    
    <a href="#services" data-lang="ar">خدماتي</a>
    <a href="#services" class="hidden" data-lang="en">Services</a>

    <a href="#work" data-lang="ar">أعمالي</a>
    <a href="#work" class="hidden" data-lang="en">Work</a>

    <a href="#vision" data-lang="ar">رؤيتي القانونية</a>
    <a href="#vision" class="hidden" data-lang="en">Legal Vision</a>

    <a href="#contact" data-lang="ar">تواصل معي</a>
    <a href="#contact" class="hidden" data-lang="en">Contact</a>

    <button id="langBtn" class="lang-toggle" onclick="toggleLanguage()">🌐 English</button>
  </nav>

  <div class="section" id="home">
    <h2 data-lang="ar">الرئيسية</h2>
    <h2 class="hidden" data-lang="en">Home</h2>
    <p data-lang="ar">
      مرحبًا بكم في الموقع الرسمي للمحامية أسماء محمود الكحم.
      أشارككم هنا خبرتي القانونية، رؤيتي للعدالة، ومساهمتي في تمكين المجتمع من خلال الوعي القانوني.
    </p>
    <p class="hidden" data-lang="en">
      Welcome to the official website of lawyer Asmaa Mahmoud Al-Kahm.
      Here I share my legal expertise, my vision for justice, and my contribution to empowering society through legal awareness.
    </p>
  </div>

  <div class="section" id="about">
    <h2 data-lang="ar">من أنا</h2>
    <h2 class="hidden" data-lang="en">About</h2>
    
    <div>
      <p data-lang="ar">
        أنا أسماء، محامية متخصصة في القانون المدني وقضايا الأسرة.
        أؤمن بأن العدالة تبدأ بالوعي، وأسعى لنشر الثقافة القانونية بأسلوب مبسط وراقي.
        خبرتي تمتد عبر سنوات من العمل في المحاكم، تقديم الاستشارات، والمشاركة في ندوات قانونية تهدف إلى تمكين المرأة والأسرة.
      </p>
      <p class="hidden" data-lang="en">
        I am Asmaa, a lawyer specialized in civil law and family cases.
        I believe that justice begins with awareness, and I strive to spread legal culture in a clear and refined way.
        My experience spans years in courts, providing consultations, and participating in legal seminars aimed at empowering women and families.
      </p>
    </div>
  </div>

  <div class="section" id="services">
    <h2 data-lang="ar">خدماتي القانونية</h2>
    <h2 class="hidden" data-lang="en">Legal Services</h2>
    
    <div class="services-grid">
      <div class="service-card">
        <div class="service-icon"><i class="fas fa-balance-scale"></i></div>
        <h3 data-lang="ar">قضايا الأسرة</h3>
        <h3 class="hidden" data-lang="en">Family Cases</h3>
        <p data-lang="ar">قضايا الطلاق، النفقة، الحضانة، والميراث</p>
        <p class="hidden" data-lang="en">Divorce, alimony, custody, and inheritance cases</p>
      </div>
      
      <div class="service-card">
        <div class="service-icon"><i class="fas fa-gavel"></i></div>
        <h3 data-lang="ar">القانون المدني</h3>
        <h3 class="hidden" data-lang="en">Civil Law</h3>
        <p data-lang="ar">قضايا التعويض، العقود، المنازعات العقارية</p>
        <p class="hidden" data-lang="en">Compensation cases, contracts, real estate disputes</p>
      </div>
      
      <div class="service-card">
        <div class="service-icon"><i class="fas fa-handshake"></i></div>
        <h3 data-lang="ar">التوفيق والوساطة</h3>
        <h3 class="hidden" data-lang="en">Reconciliation & Mediation</h3>
        <p data-lang="ar">حل النزاعات خارج المحاكم بتوفير حلول منصفة</p>
        <p class="hidden" data-lang="en">Resolving disputes out of court with fair solutions</p>
      </div>
      
      <div class="service-card">
        <div class="service-icon"><i class="fas fa-book"></i></div>
        <h3 data-lang="ar">الاستشارات القانونية</h3>
        <h3 class="hidden" data-lang="en">Legal Consultations</h3>
        <p data-lang="ar">تقديم استشارات قانونية متخصصة في مختلف المجالات</p>
        <p class="hidden" data-lang="en">Providing specialized legal consultations in various fields</p>
      </div>
    </div>
  </div>

  <div class="section" id="work">
    <h2 data-lang="ar">أعمالي</h2>
    <h2 class="hidden" data-lang="en">Work</h2>
    <p data-lang="ar">
      أشارككم نماذج من كتاباتي القانونية، مشاركاتي في المؤتمرات، ومشاريعي المجتمعية التي تهدف إلى تعزيز الوعي القانوني،
      وتمكين الأفراد من فهم حقوقهم وواجباتهم بأسلوب مبسط وفعّال.
    </p>
    <p class="hidden" data-lang="en">
      I share samples of my legal writings, conference contributions, and community projects that aim to enhance legal awareness,
      and enable individuals to understand their rights and obligations in a simple and effective way.
    </p>
  </div>

  <div class="section" id="vision">
    <h2 data-lang="ar">رؤيتي القانونية</h2>
    <h2 class="hidden" data-lang="en">Legal Vision</h2>
    <p data-lang="ar">
      أؤمن أن القانون ليس مجرد نصوص جامدة، بل هو أداة لتحقيق العدالة الاجتماعية وحماية الكرامة الإنسانية.
      رؤيتي القانونية تنطلق من مبدأ أن كل فرد يستحق أن يفهم حقوقه ويطالب بها دون تعقيد أو خوف.
      أسعى إلى تقديم الاستشارات القانونية بلغة واضحة، وإلى بناء جسر بين القانون والمجتمع من خلال التوعية، والتمكين، والدفاع عن القضايا العادلة.
    </p>
    <p class="hidden" data-lang="en">
      I believe that the law is not just static texts, but a tool to achieve social justice and protect human dignity.
      My legal vision starts from the principle that every individual deserves to understand and claim their rights without complexity or fear.
      I aim to provide legal consultations in clear language, and to build a bridge between law and society through awareness, empowerment, and advocacy for just causes.
    </p>
  </div>

  <div class="section" id="contact">
    <h2 data-lang="ar">تواصل معي</h2>
    <h2 class="hidden" data-lang="en">Contact</h2>
    
    <div class="contact-info">
      <div class="contact-card">
        <div class="contact-icon"><i class="fas fa-envelope"></i></div>
        <h3 data-lang="ar">البريد الإلكتروني</h3>
        <h3 class="hidden" data-lang="en">Email</h3>
        <p>Ghazwan.rezij@gmail.com</p>
        <button class="tab-button" onclick="openEmail()">
          <span data-lang="ar">إرسال رسالة</span>
          <span class="hidden" data-lang="en">Send Message</span>
        </button>
      </div>
      
      <div class="contact-card">
        <div class="contact-icon"><i class="fab fa-whatsapp"></i></div>
        <h3 data-lang="ar">واتساب</h3>
        <h3 class="hidden" data-lang="en">WhatsApp</h3>
        <p>+963980073687</p>
        <button class="tab-button" onclick="window.open('https://wa.me/963980073687')">
          <span data-lang="ar">تواصل عبر واتساب</span>
          <span class="hidden" data-lang="en">Contact via WhatsApp</span>
        </button>
      </div>
      
      <div class="contact-card">
        <div class="contact-icon"><i class="fas fa-map-marker-alt"></i></div>
        <h3 data-lang="ar">العنوان</h3>
        <h3 class="hidden" data-lang="en">Address</h3>
        <p data-lang="ar">دمشق، سوريا</p>
        <p class="hidden" data-lang="en">Damascus, Syria</p>
      </div>
    </div>
    
    <!-- وسائل التواصل الاجتماعي -->
    <div class="social-links">
      <a href="#" class="social-icon"><i class="fab fa-facebook-f"></i></a>
      <a href="#" class="social-icon"><i class="fab fa-twitter"></i></a>
      <a href="#" class="social-icon"><i class="fab fa-linkedin-in"></i></a>
      <a href="#" class="social-icon"><i class="fab fa-instagram"></i></a>
    </div>
  </div>

  <footer>
    <div data-lang="ar">جميع الحقوق محفوظة © أسماء محمود الكحم 2025</div>
    <div class="hidden" data-lang="en">All rights reserved © Asmaa Mahmoud Al-Kahm 2025</div>
  </footer>

  <button id="top-button" onclick="window.scrollTo({top: 0, behavior: 'smooth'})">↑</button>

  <script>
    function applyLanguage(lang) {
      // إظهار/إخفاء العناصر
      document.querySelectorAll('[data-lang]').forEach(el => {
        el.classList.toggle('hidden', el.getAttribute('data-lang') !== lang);
      });

      // اتجاه الصفحة ولغة المستند
      document.body.dir = (lang === 'ar') ? 'rtl' : 'ltr';
      document.documentElement.lang = lang;

      // عنوان الصفحة والوصف
      document.title = (lang === 'ar') ? 'أسماء محمود الكحم' : 'Asmaa Mahmoud Al-Kahm';
      const metaDesc = document.querySelector('meta[name="description"]');
      if (metaDesc) {
        metaDesc.setAttribute('content',
          (lang === 'ar')
            ? 'الموقع الرسمي للمحامية أسماء محمود الكحم، استشارات قانونية في قضايا الأسرة والقانون المدني.'
            : 'Official website of lawyer Asmaa Mahmoud Al-Kahm. Legal consultations in family and civil law.'
        );
      }

      // زر التبديل
      const btn = document.getElementById('langBtn');
      if (btn) btn.textContent = (lang === 'ar') ? '🌐 English' : '🌐 العربية';

      localStorage.setItem('lang', lang);
    }

    function toggleLanguage() {
      const current = localStorage.getItem('lang') || 'ar';
      applyLanguage(current === 'ar' ? 'en' : 'ar');
    }

    function openEmail() {
      const lang = localStorage.getItem('lang') || 'ar';
      const subject = (lang === 'ar') ? 'طلب استشارة قانونية' : 'Legal Consultation Request';
      const bodyText = (lang === 'ar')
        ? 'مرحبًا أستاذة أسماء,\n\nأرغب في الحصول على استشارة قانونية بخصوص...'
        : 'Hello Ms. Asmaa,\n\nI would like to request a legal consultation about...';
      const mailto = `mailto:Ghazwan.rezij@gmail.com?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(bodyText)}`;
      window.location.href = mailto;
    }

    document.addEventListener('DOMContentLoaded', () => {
      const saved = localStorage.getItem('lang') || 'ar';
      applyLanguage(saved);
    });
  </script>

</body>
</html>