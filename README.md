# 💫 About Me:
👉Name : Vichuta Pipoppinyo<br>🐇Nickname : Nice<br>🎂Year Birth: 2002<br>🎨Hobby : Play Game, Listen to music, drawing<br>🎓 Education:<br>Bachelor of Science in Information Technology (Graduated: 2024),<br>School of Information Technology, KMUTT<br>🧐 Interested job positions : <br>- Frontend  Developer<br>- UX/UI designer<br>- Game Developer<br>- Graphic Designer

## 💼 Current Work: Full Stack Developer @ Speak Education
> 🔒 Source code ของบริษัทเป็น **private** จึงเปิดให้ดูไม่ได้ จึงสรุปผลงานและแนบตัวอย่างวิดีโอไว้ที่นี่แทน
> ยินดีเล่ารายละเอียดของแต่ละโปรเจคในการสัมภาษณ์ค่ะ

### 🎮 CodeVenture : แพลตฟอร์มเรียนโค้ดและ AI ผ่านเกมสำหรับเด็ก 5–15 ปี
[![CodeVenture](https://img.shields.io/badge/🌐_เว็บไซต์-codeventure.app-1867C0?style=for-the-badge)](https://codeventure.app/)
[![YouTube](https://img.shields.io/badge/▶️_วิดีโอตัวอย่างเกม-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=HSDcf-s_JaY)

<a href="https://www.youtube.com/watch?v=HSDcf-s_JaY">
  <img src="https://img.youtube.com/vi/HSDcf-s_JaY/maxresdefault.jpg" alt="ดูตัวอย่างเกม CodeVenture" width="480">
</a>

เด็กเรียนเขียนโค้ดผ่านเกมตั้งแต่ **Icon Coding → Block Coding → Text Coding (Python/JavaScript)** มีระบบสำหรับโรงเรียน และโหมดแข่งขันระดับประเทศ (Codi Arena)
**20,000+ ผู้ใช้ · 2,000+ ด่าน · 32 คอร์ส** (ตามข้อมูลบนเว็บไซต์)

ดูแล **8 โปรเจค** ในบทบาท Frontend · Game Developer · Game Designer · Tester · Event & Sales Support

**สิ่งที่รับผิดชอบ**
- 🧩 พัฒนา **Game Creator Mode (Sandbox)** เกือบทั้งระบบ และออกแบบกติกาการสร้างเกม (ทำงานร่วมกับ Backend ในส่วน Save API)
- 🕹️ รับ concept/gameplay คร่าวๆ จากหัวหน้า แล้วพัฒนาเป็นเกมที่เล่นได้จริง ตั้งแต่เงื่อนไขแพ้/ชนะ ข้อความ error, edge cases, animation ไปจนถึงเสียง
- 🎨 เขียน UI ตาม Figma/spec ให้ตรงดีไซน์
- 🧪 ทดสอบทุก case บนหลายอุปกรณ์ และบันทึก bug อย่างเป็นระบบ

**Tech ที่ใช้**

| หมวด | เครื่องมือ |
|---|---|
| Frontend | Nuxt 3 · Vue 3 · TypeScript · Tailwind CSS · Pinia |
| Game / Interactive | Phaser 3 · Blockly · CodeMirror · Skulpt (Python ในเบราว์เซอร์) · Howler |
| Data / Auth | Firebase (Auth, Firestore) · MongoDB |
| Backend (ทำงานร่วม) | Node.js/Express · Bun/Elysia |
| Testing | Cypress · Vitest · Jest |
| Tools | pnpm · Git · Docker · Figma · Linear · Notion |

<details>
### 📂 โปรเจคที่ดูแลทั้ง 8 รายการ

> 🔒 Source code ของโปรเจคเหล่านี้เป็น **private ของบริษัท** จึงไม่สามารถเปิดเผยได้
> แต่ยินดีเล่าและพูดคุยรายละเอียดของแต่ละโปรเจคในการสัมภาษณ์ค่ะ

**🧱 Core Product**

| โปรเจค | คืออะไร |
|---|---|
| **codeventure-mvp-frontend** ⭐ | เว็บหลักของผู้เรียน รวมเนื้อหาบทเรียนและเกมสอนเขียนโค้ดทั้งแบบ Icon / Block / Text (Python) รวมถึง Game Creator Mode ที่ให้ผู้เรียนสร้างเกมของตัวเอง |
| **codeventure-mvp-api** | REST API หลักของระบบ จัดการผู้ใช้ ข้อมูลบทเรียน และการบันทึกข้อมูลโปรเจคของผู้เรียน |
| **codeventure-bof** | ระบบหลังบ้าน (Back Office) สำหรับทีมงานจัดการข้อมูลและเนื้อหาในระบบ |
| **codeventure-game** | คลังเนื้อหาของเกม ได้แก่ ด่าน แผนที่ และเครื่องมือช่วยจัดการข้อมูลเกม |

**🏫 For Schools & Sales**

| โปรเจค | คืออะไร |
|---|---|
| **codeventure-school** | ระบบสำหรับครูและโรงเรียน จัดการห้องเรียน ติดตามผู้เรียน และรองรับการแข่งขัน |
| **codeventure-demo** | แอปเดโมสำหรับนำเสนอผลิตภัณฑ์ให้โรงเรียนและลูกค้า |

**🎪 Event / Booth Games**

| โปรเจค | คืออะไร |
|---|---|
| **debug-master** | เกมฝึกหาและแก้บั๊กโค้ด มีโหมดแข่งแบบ Live Race สำหรับเล่นหน้างานอีเวนต์/บูธ |
| **codeventure-ai-challenge** | เกม *Codi's Prompt Adventures* ฝึกเขียน prompt สั่งงาน AI เชื่อมกับระบบ Codi Arena |

### 🎬 ตัวอย่างผลงาน
[![Demo](ลิงก์ภาพ.gif)](ลิงก์วิดีโอหรือ Canva)

📎 [Portfolio บน Canva](ลิงก์) · 📄 [Resume](ลิงก์)

### 🌐 Public Projects : เล่นได้จริงบนเว็บ
มินิเกมการเรียนรู้ใน [Think Digital](https://think-digital.app/) ที่เปิดให้ประชาชนทั่วไปเล่นฟรี
มีผู้เข้าร่วมรวมกว่า **250,000 คน** และมีใบประกาศนียบัตรให้เมื่อทำภารกิจสำเร็จ

| เกม | เกี่ยวกับ | ลองเล่น |
|---|---|---|
| 🦸 **Digital Heroes** | ฝึกตัดสินใจรับมือสถานการณ์บนโลกออนไลน์ผ่านมินิเกม | [▶️ เล่นเลย](https://think-digital.app/minigame/digital-heroes) |
| 🤖 **Zoobot AI** | เรียนรู้พื้นฐานการทำงานของ AI ผ่านมินิเกม | [▶️ เล่นเลย](https://think-digital.app/minigame/zoo-bot-ai) |

**บทบาทของฉัน:** [เติม เช่น พัฒนา Frontend และตัวเกมทั้งหมด / ออกแบบ UI / ทดสอบ]
**Tech ที่ใช้:** [เติม เช่น Vue/Nuxt, Phaser ...]

## 🌐 Socials:
[![Discord](https://img.shields.io/badge/Discord-%237289DA.svg?logo=discord&logoColor=white)](https://discord.gg/niceza_vct) [![Facebook](https://img.shields.io/badge/Facebook-%231877F2.svg?logo=Facebook&logoColor=white)](https://facebook.com/vichuta.pipoppinyo.9) [![Instagram](https://img.shields.io/badge/Instagram-%23E4405F.svg?logo=Instagram&logoColor=white)](https://instagram.com/nn.nice_vct) [![email](https://img.shields.io/badge/Email-D14836?logo=gmail&logoColor=white)](mailto:nice17032545@gmail.com) 

# 💻 Tech Stack:

### 🗣️ Languages
![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=flat&logo=javascript&logoColor=%23F7DF1E) ![TypeScript](https://img.shields.io/badge/typescript-%23007ACC.svg?style=flat&logo=typescript&logoColor=white) ![HTML5](https://img.shields.io/badge/html5-%23E34F26.svg?style=flat&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/css3-%231572B6.svg?style=flat&logo=css3&logoColor=white) ![Python](https://img.shields.io/badge/python-3670A0?style=flat&logo=python&logoColor=ffdd54) ![Java](https://img.shields.io/badge/java-%23ED8B00.svg?style=flat&logo=openjdk&logoColor=white) ![C](https://img.shields.io/badge/c-%2300599C.svg?style=flat&logo=c&logoColor=white)

### 🎨 Frontend & Game
![Nuxt JS](https://img.shields.io/badge/Nuxt-002E3B?style=flat&logo=nuxt.js&logoColor=00DC82) ![Vue.js](https://img.shields.io/badge/vue.js-%2335495e.svg?style=flat&logo=vuedotjs&logoColor=%234FC08D) ![Vite](https://img.shields.io/badge/vite-%23646CFF.svg?style=flat&logo=vite&logoColor=white) ![Vuetify](https://img.shields.io/badge/Vuetify-1867C0?style=flat&logo=vuetify&logoColor=AEDDFF) ![WebGL](https://img.shields.io/badge/WebGL-990000?logo=webgl&logoColor=white&style=flat)

### ⚙️ Backend & Database
![NodeJS](https://img.shields.io/badge/node.js-6DA55F?style=flat&logo=node.js&logoColor=white) ![Nodemon](https://img.shields.io/badge/NODEMON-%23323330.svg?style=flat&logo=nodemon&logoColor=%BBDEAD) ![JWT](https://img.shields.io/badge/JWT-black?style=flat&logo=JSON%20web%20tokens) ![MongoDB](https://img.shields.io/badge/MongoDB-%234ea94b.svg?style=flat&logo=mongodb&logoColor=white) ![MySQL](https://img.shields.io/badge/mysql-4479A1.svg?style=flat&logo=mysql&logoColor=white) ![Firebase](https://img.shields.io/badge/firebase-%23039BE5.svg?style=flat&logo=firebase)

### ☁️ Cloud & DevOps
![Azure](https://img.shields.io/badge/azure-%230072C6.svg?style=flat&logo=microsoftazure&logoColor=white) ![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=flat&logo=docker&logoColor=white)

### 📦 Package Managers
![PNPM](https://img.shields.io/badge/pnpm-%234a4a4a.svg?style=flat&logo=pnpm&logoColor=f69220) ![NPM](https://img.shields.io/badge/NPM-%23CB3837.svg?style=flat&logo=npm&logoColor=white) ![Yarn](https://img.shields.io/badge/yarn-%232C8EBB.svg?style=flat&logo=yarn&logoColor=white)

### 🧪 Testing & API
![Cypress](https://img.shields.io/badge/-cypress-%23E5E5E5?style=flat&logo=cypress&logoColor=058a5e) ![Testing-Library](https://img.shields.io/badge/-TestingLibrary-%23E33332?style=flat&logo=testing-library&logoColor=white) ![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat&logo=postman&logoColor=white)

### 🖌️ Design & Creative
![Figma](https://img.shields.io/badge/figma-%23F24E1E.svg?style=flat&logo=figma&logoColor=white) ![Sketch](https://img.shields.io/badge/Sketch-FFB387?style=flat&logo=sketch&logoColor=black) ![Canva](https://img.shields.io/badge/Canva-%2300C4CC.svg?style=flat&logo=Canva&logoColor=white) ![Adobe](https://img.shields.io/badge/adobe-%23FF0000.svg?style=flat&logo=adobe&logoColor=white) ![Adobe Photoshop](https://img.shields.io/badge/adobe%20photoshop-%2331A8FF.svg?style=flat&logo=adobe%20photoshop&logoColor=white) ![Adobe Illustrator](https://img.shields.io/badge/adobe%20illustrator-%23FF9A00.svg?style=flat&logo=adobe%20illustrator&logoColor=white) ![Adobe InDesign](https://img.shields.io/badge/Adobe%20InDesign-49021F?style=flat&logo=adobeindesign&logoColor=FF3366) ![Adobe Premiere Pro](https://img.shields.io/badge/Adobe%20Premiere%20Pro-9999FF.svg?style=flat&logo=Adobe%20Premiere%20Pro&logoColor=white) ![Adobe Dreamweaver](https://img.shields.io/badge/Adobe%20Dreamweaver-FF61F6.svg?style=flat&logo=Adobe%20Dreamweaver&logoColor=white)

### 🤝 Version Control & Collaboration
![Git](https://img.shields.io/badge/git-%23F05033.svg?style=flat&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/github-%23121011.svg?style=flat&logo=github&logoColor=white) ![Notion](https://img.shields.io/badge/Notion-%23000000.svg?style=flat&logo=notion&logoColor=white) ![Trello](https://img.shields.io/badge/Trello-%23026AA7.svg?style=flat&logo=Trello&logoColor=white) ![AMD](https://img.shields.io/badge/AMD-%23000000.svg?style=flat&logo=amd&logoColor=white)

# 📊 GitHub Stats:
![](https://github-readme-stats.vercel.app/api?username=vichuta&theme=vue-dark&hide_border=false&include_all_commits=true&count_private=false)<br/>![vichuta's Streak](https://github-readme-streak-stats.herokuapp.com/?user=vichuta&theme=vue-dark&hide_border=true)<br/>![vichuta's Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=vichuta&theme=vue-dark&show_icons=true&hide_border=true&layout=compact)
---
[![](https://visitcount.itsvg.in/api?id=vichuta&icon=0&color=0)](https://visitcount.itsvg.in)

<!-- Proudly created with GPRM ( https://gprm.itsvg.in ) -->
