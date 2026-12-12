<!DOCTYPE html>
<html lang="mn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>10В Ангийн Портал</title>
<style>
*{box-sizing:border-box;font-family:sans-serif}
body{margin:0;min-height:100vh;background:linear-gradient(135deg,#1e1b4b,#4c1d95);display:flex;justify-content:center;align-items:center;padding:14px}
.app{background:#fff;width:100%;max-width:420px;border-radius:18px;padding:18px;box-shadow:0 12px 25px rgba(0,0,0,.3);text-align:center}
h1{margin:0 0 6px;font-size:21px;color:#4f46e5}
.sub{color:#6b7280;font-size:13px;margin-bottom:12px}
.card{background:#f5f3ff;border:2px solid #ddd6fe;border-radius:12px;padding:12px;margin-bottom:9px;text-align:left;cursor:pointer}
.card b{font-size:14px;color:#1e1b4b;display:block}
.card span{font-size:12px;color:#6b7280}
.btn{width:100%;padding:10px;border:none;border-radius:10px;font-size:13px;font-weight:700;cursor:pointer;margin-top:8px}
.pri{background:#4f46e5;color:#fff}
.sec{background:#eef2ff;color:#4f46e5;border:1px solid #c7d2fe}
.back{background:#e5e7eb;color:#374151;margin-top:12px}
.hidden{display:none}
.opt{width:100%;padding:10px;margin-top:7px;border:2px solid #e5e7eb;border-radius:10px;background:#f9fafb;font-size:14px;font-weight:600;cursor:pointer}
.ok{background:#dcfce7;border-color:#22c55e;color:#15803d}
.no{background:#fee2e2;border-color:#ef4444;color:#b91c1c}
.tap{width:100%;height:140px;border-radius:12px;display:flex;justify-content:center;align-items:center;font-size:18px;font-weight:800;color:#fff;cursor:pointer;margin-top:10px}
.clock{background:#eef2ff;border-radius:10px;padding:9px;margin-bottom:10px;font-weight:700;color:#312e81;font-size:13px;line-height:1.4}
.tabs{display:flex;gap:4px;margin-bottom:8px}
.tab{flex:1;padding:7px 2px;border:1px solid #c7d2fe;border-radius:7px;background:#f5f3ff;font-size:12px;font-weight:700;cursor:pointer}
.tab.active{background:#4f46e5;color:#fff}
.list{text-align:left;background:#f9fafb;border:1px solid #e5e7eb;border-radius:10px;padding:8px 10px;margin-bottom:10px;font-size:12px}
.row{display:flex;justify-content:space-between;align-items:center;gap:8px;padding:6px 0;border-bottom:1px dashed #e5e7eb}
.row:last-child{border-bottom:none}
.box{text-align:left;background:#f5f3ff;border-radius:10px;padding:10px;margin-top:8px}
.reg{display:flex;gap:6px;margin-top:6px}
.reg input,.reg select{flex:1;padding:8px;border:1px solid #c7d2fe;border-radius:8px;font-size:13px;min-width:0}
.reg button{padding:8px 12px;border:none;border-radius:8px;background:#4f46e5;color:#fff;font-weight:700;font-size:13px;cursor:pointer;white-space:nowrap}
.chips{display:flex;flex-wrap:wrap;gap:5px;max-height:110px;overflow-y:auto;margin-top:8px}
.chip{background:#fff;border:1px solid #ddd6fe;border-radius:6px;padding:4px 8px;font-size:12px;font-weight:600;cursor:pointer}
.team{background:#fff;border:1px solid #ddd6fe;border-radius:8px;padding:7px;margin-top:6px;font-size:12px}
.qbox{background:#fef3c7;border:2px solid #f59e0b;border-radius:12px;padding:14px;font-size:16px;font-weight:800;color:#92400e;margin:10px 0}
.cnt-badge{background:#eef2ff;color:#4f46e5;font-weight:800;padding:3px 8px;border-radius:999px;font-size:11px}
.mini-btn{border:none;border-radius:6px;padding:4px 7px;font-size:11px;font-weight:700;cursor:pointer}
</style>
</head>
<body>
<div class="app">
  <div id="m">
    <h1>🎮 10В Ангийн Портал</h1>
    <p class="sub">Хуваарь, даалгавар, баг хуваагч, тоглоомууд</p>
    <div class="card" onclick="go('s')"><b>📅 Хуваарь, Тоолуур & Бүртгэл</b><span>Үлдсэн цаг тоолуур, нэр бүртгэх, баг хуваах</span></div>
    <div class="card" onclick="go('h')"><b>📝 Гэрийн Даалгавар</b><span>Өөрсдөө хичээлийн даалгавар бичиж нэмэх</span></div>
    <div class="card" onclick="go('q')"><b>🧠 Өнөөдрийн АХА Асуулт</b><span>Өдөр бүр өөр 10 асуулт гарч ирнэ</span></div>
    <div class="card" onclick="go('w')"><b>🏆 Хамгийн... Хамгийн...</b><span>Хариултаа өөрсдөө бичиж тоолж харуулах</span></div>
    <div class="card" onclick="go('r')"><b>⚡ Рефлекс Шалгах</b><span>Ногоон болонгуут хамгийн хурдан дар!</span></div>
  </div>

  <div id="s" class="hidden">
    <h1>📅 Хуваарь & Бүртгэл</h1>
    <div class="clock" id="clk">🕒 Тоолуур...</div>
    <div class="tabs">
      <button class="tab active" onclick="day(0,this)">Дав</button>
      <button class="tab" onclick="day(1,this)">Мяг</button>
      <button class="tab" onclick="day(2,this)">Лха</button>
      <button class="tab" onclick="day(3,this)">Пүр</button>
      <button class="tab" onclick="day(4,this)">Баа</button>
    </div>
    <div class="list" id="sl"></div>
    <div class="box">
      <b style="font-size:13px" id="st">👥 Бүртгүүлсэн сурагчид (0)</b>
      <div class="reg">
        <input type="text" id="nm" placeholder="Нэрээ бичнэ үү..." />
        <button onclick="addKid()">+ Бүртгэх</button>
      </div>
      <div class="chips" id="sg"></div>
      <button class="btn pri" onclick="rnd()">🎲 Санамсаргүй сурагч</button>
      <div id="pk" style="margin-top:6px;font-weight:700;font-size:13px;color:#15803d"></div>
      <div class="reg" style="margin-top:8px">
        <select id="tc">
          <option value="2">2 баг болгох</option>
          <option value="3">3 баг болгох</option>
          <option value="4">4 баг болгох</option>
        </select>
        <button onclick="mkTeams()">⚔️ Баг хуваах</button>
      </div>
      <div id="tmOut"></div>
    </div>
    <button class="btn back" onclick="go('m')">⬅ Буцах</button>
  </div>

  <div id="h" class="hidden">
    <h1>📝 Гэрийн Даалгавар</h1>
    <p class="sub">Өөрсдөө хичээл ба даалгавраа бичиж нэмээрэй</p>
    <div class="box">
      <div class="reg">
        <input type="text" id="hs" placeholder="Хичээл..." style="max-width:115px" />
        <input type="text" id="ht" placeholder="Даалгавраа энд бич..." />
        <button onclick="addHw()">+ Нэмэх</button>
      </div>
    </div>
    <div class="list" id="hl" style="margin-top:10px"></div>
    <button class="btn back" onclick="go('m')">⬅ Буцах</button>
  </div>

  <div id="q" class="hidden">
    <h1>🧠 АХА Асуулт</h1>
    <p class="sub" id="qp"></p>
    <h3 id="qt" style="font-size:16px"></h3>
    <div id="qo"></div>
    <p id="qs" style="font-weight:700;color:#4f46e5"></p>
    <button class="btn back" onclick="go('m')">⬅ Буцах</button>
  </div>

  <div id="w" class="hidden">
    <h1>🏆 Хамгийн... Хамгийн...</h1>
    <p class="sub">Хариултаа өөрсдөө бичиж оруулаад хэдэн удаа сонгогдсоныг тоолъё!</p>
    <div class="qbox" id="wq">Асуулт...</div>
    <button class="btn sec" onclick="nextW()">🔄 Өөр асуулт гаргах</button>
    <div class="box">
      <b style="font-size:13px">✍️ Хариултаа бичих</b>
      <div class="reg">
        <input type="text" id="wa" placeholder="Хэний нэр вэ? (жишээ: Болд)" />
        <button onclick="addWAns()">Нэмэх</button>
      </div>
    </div>
    <div class="list" id="wList" style="margin-top:10px"></div>
    <button class="btn back" onclick="go('m')">⬅ Буцах</button>
  </div>

  <div id="r" class="hidden">
    <h1>⚡ Рефлекс Шалгах</h1>
    <p class="sub">НОГООН болонгуут шууд дар!</p>
    <div id="tb" class="tap" style="background:#4f46e5" onclick="tap()">Эхлүүлэх бол дар 👆</div>
    <p id="rr" style="font-weight:700"></p>
    <button class="btn back" onclick="go('m')">⬅ Буцах</button>
  </div>
</div>

<script>
var tm=null,ci=null,rs="idle",st0=0,qi=0,sc=0,dq=[],wi=0;
var slots=[
  ["08:00","08:40"],["08:45","09:25"],["09:30","10:10"],
  ["10:15","10:55"],["11:00","11:40"],["11:45","12:25"],["12:30","13:10"]
];
var sch=[
  ["Нийгэм","Физик","Физик","Математик","Математик","Англи хэл","Англи хэл"],
  ["Биеийн тамир","Уран зохиол","Газар зүй","Газар зүй","Түүх","Англи хэл","Мэдээлэл зүй/Т"],
  ["Биеийн тамир","Иргэний/б","Иргэний/б","Математик","Үндэсний/б","Үндэсний/б","Эрүүл мэнд"],
  ["Монгол/Х","М/Х/Би/Хи/Сонгон","Англи хэл сонгон","Мат сонгон","Мат сонгон","Ни/Хи сонгон","—"],
  ["Биологи","Биологи","Хими","Хими","Нийгэм","Дизайн/Т","Дизайн/Т"]
];
var kids=[],hws=[],wVotes={};
try{kids=JSON.parse(localStorage.getItem("10v_kids"))||[];}catch(e){}
try{hws=JSON.parse(localStorage.getItem("10v_hws"))||[];}catch(e){}
try{wVotes=JSON.parse(localStorage.getItem("10v_wvotes"))||{};}catch(e){}

var hamgiin=[
  "Хамгийн их унтдаг нь хэн бэ? 😴",
  "Хамгийн хөгжилтэй, анги инээлгэдэг нь хэн бэ? 😂",
  "Хамгийн их хичээлээс хоцордог нь хэн бэ? 🏃",
  "Хамгийн их юм иддэг нь хэн бэ? 🍔",
  "Хамгийн сайн зөвлөгөө өгдөг нь хэн бэ? 🧠",
  "Хамгийн их утсаа оролддог нь хэн бэ? 📱",
  "Хамгийн хурдан гүйдэг нь хэн бэ? ⚡",
  "Хамгийн гоё дуулдаг нь хэн бэ? 🎤",
  "Хамгийн их асуулт асуудаг нь хэн бэ? 🙋",
  "Хамгийн цэвэрч нямбай нь хэн бэ? ✨",
  "Хамгийн их ном уншдаг нь хэн бэ? 📚",
  "Хамгийн олон найзтай нь хэн бэ? 🤝",
  "Хамгийн дуугүй, даруухан нь хэн бэ? 🤫",
  "Хамгийн сайн зураг зурдаг нь хэн бэ? 🎨",
  "Хамгийн түрүүнд даалгавраа хийдэг нь хэн бэ? ✅"
];

var qs=[
  ["Цэнхэр, шар өнгөний дундаас ямар өнгө гардаг вэ?","Ягаан","Ногоон","Улбар шар",1],
  ["МУ-ын Үндсэн хууль хэдэн бүлэгтэй вэ?","6","5","7",0],
  ["Бачим гэж ямар утгатай вэ?","Удаан","Тайван","Яаралтай",2],
  ["Ямар амьтныг монгол бичигт мэнэхэй гэдэг вэ?","Гүрвэл","Мэлхий","Хэрэм",1],
  ["Хүргэний хүүхэд юу вэ?","Ач","Зээ","Гуч",1],
  ["Үнэгний зулзага юу вэ?","Бэлтрэг","Гавар","Унага",1],
  ["Монголын хамгийн сүүлчийн хааны хатан хэн бэ?","Мандухай","Бөртэ","Дондогдулам",2],
  ["Дэлхийн хэдэн хувийг ус эзэлдэг вэ?","71%","50%","85%",0],
  ["Хүний биеийн хэдэн хувийг ус эзэлдэг вэ?","40%","70%","90%",1],
  ["МУ-ын төв цэг аль аймагт байдаг вэ?","Төв","Архангай","Өвөрхангай",2],
  ["Цаглавар гэж юуг хэлдэг вэ?","Цаг тооны бичиг","Цаг агаар","Судар",0],
  ["Хүн амьтны дүрстэй хүүхдийн тоглоомын ерөнхий нэр?","Шагай","Хүүхэлдэй","Оньс",1],
  ["Маш нарийн зөөлөн ноос?","Хялгас","Эсгий","Ноолуур",2],
  ["Дэлхийн төв цэг байдаг улс?","Экватор, Кито хот","Бразил","Перу",0],
  ["Шатарт хүний хэдэн дүрс байдаг вэ?","2 (ноён, хүү)","3 (ноён, хүү, бэрс)","4 дүрс",1],
  ["МНТ-д гардаг улсын гоо ван хэн бэ?","Зэлмэ","Мухулай","Боорчи",1],
  ["Шавьжны нэртэй орд?","Мэлхий","Хилэнц","Загас",1],
  ["Дэлхийн хамгийн жижиг хот улс?","Монако","Ватикан","Сан-Марино",1],
  ["МНТ-д гардаг Торголжин баяны гэргий?","Алунгоо","Монголжингуа","Өэлүн",1],
  ["Ван ханы хөвгүүний нэр?","Жамуха","Сэнгүм","Хасар",1],
  ["Чингис хааны бага хатны нэр?","Есүй","Хулан","Есүгэн",1],
  ["Монголын хамгийн өндөрт оршдог сум?","Эрдэнэбүрэн","Дуут","Мөнххайрхан",1],
  ["Ёлын ам аль аймагт байдаг вэ?","Баянхонгор","Өмнөговь","Дундговь",1],
  ["Архангай аймгийн төв?","Булган","Цэцэрлэг","Мөрөн",1],
  ["Шилийг юунаас гарган авдаг вэ?","Шохойн чулуу","Элс","Шавар",1],
  ["Өмнөговь аймгийн төв?","Мандалговь","Даланзадгад","Сайншанд",1],
  ["Чингис хаан хамгийн сүүлд ямар улстай байлдсан бэ?","Алтан улс","Тангуд","Сартуул",1],
  ["Тэмээ усаа хаанаа нөөцөлдөг вэ?","Гэдэс","Бөх","Хүзүү",1],
  ["Тод бичгийг хэн зохиосон бэ?","Занабазар","Намхайжамц","Чойжи-Одсэр",1],
  ["Анаашны хэл хэдэн см урттай вэ?","30 см","60 см","90 см",1],
  ["Адууны цөсний уут нь хаанаа байдаг вэ?","Элгэндээ","Уутгүй","Ходоодонд",1],
  ["Агаарын хэдэн хувийг O2 эзэлдэг вэ?","78%","20.95%","10%",1],
  ["Анхны зар сурталчилгаа хаана, хэдийд үүссэн бэ?","Франц, 1500","Англи, 1472","АНУ, 1620",1],
  ["Аалз хэдэн хөлтэй вэ?","6","8","10",1],
  ["Алуурчин халим цагт хэдэн км хурдалдаг вэ?","35 км/ц","56 км/ц","80 км/ц",1],
  ["Богдхан уул хэдэн амтай вэ?","28","32","36",1],
  ["Бодон шувуу нэг удаа өндөглөхдөө хэдийг гаргадаг вэ?","10","25","15",1],
  ["Бөхөнгийн эрийг юу гэж нэрлэдэг вэ?","Ухна","Гирээ","Хуц",1],
  ["Гахайн үр төл?","Борлон","Торой","Ишиг",1],
  ["Говьд цэцэглэж ургадаг бэлчээрийн ургамал?","Хялгана","Таана","Ерхөг",1],
  ["Данзанравжаа Саран хөхөө жүжгээ хэдэн онд бичсэн бэ?","1810","1830","1850",1],
  ["Да хүрээг 1911 оноос эхлэн юу гэж нэрлэх болсон бэ?","Улаанбаатар","Нийслэл хүрээ","Өргөө",1],
  ["Далайн уур амьсгалаар хүнийг эмчилдэг эмчилгээ?","Усан засал","Нүүр засал","Агаар засал",1],
  ["Эрийг бүү бас, юуг бүү янд гэдэг вэ?","Уулыг","Далайг","Голыг",1],
  ["Мануухайг өөрөөр юу гэж нэрлэдэг вэ?","Хадны мангаа","Өлзийхүү","Сүүдэр",1],
  ["Хамгийн том газар нутагтай аймаг?","Хөвсгөл","Өмнөговь","Ховд",1],
  ["Ганцхан Австралид байдаг амьтан?","Панда","Кенгуру","Анааш",1],
  ["Дэлхийн хамгийн том мөрөн?","Нил","Амазонк","Миссисипи",1],
  ["Мэлмий гэж юуг хэлж байна вэ?","Чих","Нүд","Ам",1],
  ["Монгол орны хамгийн богино нэртэй гол?","Орхон","Эг","Туул",1],
  ["Цагаан хэрэм аль улсад байдаг вэ?","Япон","Хятад","Солонгос",1],
  ["10 сая хэдэн оронтой тоо вэ?","7","8","9",1],
  ["Цагаан толгойн 11 дэх үсэг?","И","Й","К",1],
  ["Солонгосын нийслэл?","Пусан","Сөүл","Инчон",1],
  ["Хурдан морь уядаг хүнийг юу гэдэг вэ?","Адуучин","Уяач","Морьтон",1],
  ["Миний нутаг шүлгийг хэн зохиосон бэ?","Б.Явуухулан","Д.Нацагдорж","Ц.Дамдинсүрэн",1],
  ["Хамгийн хурдан тээврийн хэрэгсэл?","Галт тэрэг","Онгоц","Усан онгоц",1],
  ["Хамгийн том шувуу?","Бүргэд","Тас","Хун",1],
  ["Эвтэй 4 амьтанд ямар амьтад байдаг вэ?","Арслан, бар, буга, чоно","Тагтаа, туулай, сармагчин, заан","Хэрээ, үнэг, баавгай, туулай",1],
  ["Хэвлээр явагч хамгийн том амьтан?","Анаконда","Матар","Гүрвэл",1],
  ["Зүг чигийг олдог багаж?","Дуран","Луужин","Цаг",1],
  ["Говьд ургадаг мод?","Хус","Заг","Нарс",1],
  ["Хонины төлийг юу гэдэг вэ?","Ишиг","Хурга","Тугал",1],
  ["Голд ямар чулуу байдаггүй вэ?","Нойтон","Хуурай","Бөөрөнхий",1],
  ["Төрөхдөө хар, үхэхдээ цагаан хүн?","Элвис Пресли","Майкл Жексон","Боб Марли",1],
  ["Монгол улсын тэргүүн хатагтай?","Хатан","Цолмон","Гүнж",1],
  ["А, В, С, Д үсгээр эхэлсэн ямар хоолны нэр бүтэх вэ?","Бууз","Давс","Шөл",1],
  ["Толгой гэдэг үгийн хүндэтгэсэн нэр?","Магнай","Тэргүүн","Орой",1],
  ["Хүнд ясгүй бөгөөд ямар зүйл байдаг вэ?","Хумс","Үс","Шүд",1],
  ["Монголын хамгийн гүн нуур?","Увс","Хөвсгөл","Буйр",1],
  ["24 цагт хэдэн минут байдаг вэ?","1200","1440","1000",1],
  ["Цагаан толгойн 9 дэх үсэг?","Ж","З","И",1],
  ["Залтай адууг юу гэдэг вэ?","Азарга","Даага","Үрээ",1],
  ["Ямаан сүргийн тэргүүн?","Хуц","Ухна","Бух",1],
  ["Ринчен бямбынхны эрэг эмэгтэй?","Ямаа","Хонь","Үхэр",1],
  ["Улаанбаатарын хамгийн өндөр цэг?","Зайсан","Богд уул","Чингэлтэй",1],
  ["Тэгш өнцөгт хэдэн диагональтай вэ?","4","2","1",1],
  ["Эхэлбэл төгсдөггүй зүйл?","Зам","Тойрог","Цаг",1],
  ["Голын дунд юу байдаг вэ?","Ус","Л үсэг","Чулуу",1],
  ["Хамгийн жижиг аймаг?","Дархан-Уул","Орхон","Говьсүмбэр",1],
  ["Хонины эцэг юу вэ?","Ухна","Хуц","Бух",1],
  ["Солонго хэдэн өнгөөс бүрддэг вэ?","6","7","8",1],
  ["Орхон аймаг хэдэн сумтай вэ?","3","2","4",1],
  ["Хамгийн том хөхтөн амьтан?","Заан","Хөх халим","Анааш",1],
  ["Зүрхийг тэтгэгч гол шингэн?","Ус","Цус","Агаар",1],
  ["Гүнжийн зоогой гэж юу вэ?","Бууз","Хуушуур","Банш",1],
  ["Жилийн 4 улирал яагаад солигддог вэ?","Сар дэлхийг тойрдог","Дэлхий нарыг тойрдог","Нар хөдөлдөг",1],
  ["Арьс ширийг урт зүсэж хийсэн зүйл?","Утас","Сур","Дээс",1],
  ["Түргэн хэллэг ямар зорилготой вэ?","Дуулах","Хэл зүгшрүүлэх","Унших",1],
  ["2 настай үхэр?","Тугал","Бяруу","Шүдлэн",1],
  ["Уралдаанд хамгийн сүүлд ирсэн даага?","Түрүү магнай","Баян ходоод","Аман хүзүү",1],
  ["Үнэн худал хоёрын хооронд хэдий хэр зай байдаг вэ?","Нэг алхам","4 хуруу","Нэг төө",1],
  ["Мануухайг өөрөөр юу гэж нэрлэдэг вэ?","Хадны мангаа","Өлзийхүү","Сүүдэр",1],
  ["Ямаа 10 нас хүрээд юу болох вэ?","12 нас хүрнэ","11 нас хүрнэ","Хөгширнө",1],
  ["Монгол улсын төрийн далбааны харьцаа?","2:3","1:2","3:4",1],
  ["Хамгийн өндөрт нисдэг шувуу?","Бүргэд","Ангир","Тас",1],
  ["Домогт хэн хараацайн сүүлийг 2 салаа болгосон бэ?","Бүргэд","Эрхий мэргэн","Хэрээ",1],
  ["Юмыг 2 хуруугаараа хавчих?","Барах","Чимхэх","Барих",1],
  ["Адуу, үхэр, тэмээг нийтэд нь юу гэдэг вэ?","Бог","Бод","Сүрэг",1],
  ["Алтан загас өвгөний хэдэн хүслийг биелүүлсэн бэ?","2","3","5",1],
  ["Шувууг өөрөөр юу гэж нэрлэдэг вэ?","Араатан","Жигүүртэн","Хэвлээр явагч",1],
  ["Шөлтэй хоолыг ямар хоол гэж гэдэг вэ?","2-р хоол","1-р хоол","Зууш",1],
  ["Г-ээр эхэлсэн хэдэн аймаг байдаг вэ?","1","2 (Говьсүмбэр, Говь-Алтай)","3",1],
  ["Алтан загасны үлгэрийг хэн зохиосон бэ?","Л.Толстой","А.С.Пушкин","Х.Андерсен",1]
];

function go(id){
  clearTimeout(tm);clearInterval(ci);
  ["m","s","h","q","w","r"].forEach(function(x){document.getElementById(x).classList.add("hidden")});
  document.getElementById(id).classList.remove("hidden");
  if(id==="s"){
    updClk();ci=setInterval(updClk,1000);renderKids();
    var wd=new Date().getDay()-1;if(wd<0||wd>4)wd=0;
    day(wd,document.querySelectorAll(".tab")[wd]);
  }
  if(id==="h")renderHw();
  if(id==="q"){
    var d=new Date(),seed=d.getFullYear()*1000+d.getMonth()*50+d.getDate();
    dq=[];
    for(var i=0;i<10;i++){
      var raw=qs[(seed*10+i*7)%qs.length];
      var ans=raw[raw[4]+1];
      var opts=[raw[1],raw[2],raw[3]].sort(function(){return Math.random()-0.5;});
      dq.push([raw[0],opts[0],opts[1],opts[2],opts.indexOf(ans)]);
    }
    qi=0;sc=0;document.getElementById("qs").textContent="";loadQ();
  }
  if(id==="w"){
    wi=Math.floor(Math.random()*hamgiin.length);
    document.getElementById("wq").textContent=hamgiin[wi];
    renderWList();
  }
  if(id==="r"){rs="idle";var b=document.getElementById("tb");b.style.background="#4f46e5";b.textContent="Эхлүүлэх бол дар 👆";document.getElementById("rr").textContent="";}
}

function toMin(s){var p=s.split(":");return parseInt(p[0])*60+parseInt(p[1]);}
function updClk(){
  var n=new Date(),cur=n.getHours()*60+n.getMinutes(),sec=n.getSeconds();
  var hm=String(n.getHours()).padStart(2,"0")+":"+String(n.getMinutes()).padStart(2,"0")+":"+String(sec).padStart(2,"0");
  var msg="Хичээлийн бус цаг";
  for(var i=0;i<slots.length;i++){
    var a=toMin(slots[i][0]),b=toMin(slots[i][1]);
    if(cur>=a&&cur<b){
      var rem=(b-cur)*60-sec;
      msg=(i+1)+"-р цаг орж байна • Дуусахад "+Math.floor(rem/60)+" мин "+String(rem%60).padStart(2,"0")+" сек";
      break;
    }
    if(i<6){
      var nx=toMin(slots[i+1][0]);
      if(cur>=b&&cur<nx){
        var rem2=(nx-cur)*60-sec;
        msg="5 мин завсарлагаа • Дараагийн цаг хүртэл "+Math.floor(rem2/60)+" мин "+String(rem2%60).padStart(2,"0")+" сек";
        break;
      }
    }
  }
  document.getElementById("clk").innerHTML="🕒 "+hm+"<br><span style='color:#4f46e5'>⏱️ "+msg+"</span>";
}

function day(d,el){
  document.querySelectorAll(".tab").forEach(function(b){b.classList.remove("active")});
  if(el)el.classList.add("active");
  document.getElementById("sl").innerHTML=slots.map(function(s,i){
    return'<div class="row"><span><b>'+(i+1)+'-р цаг</b> ('+s[0]+'-'+s[1]+')</span><span>'+sch[d][i]+'</span></div>';
  }).join("");
}

function saveKids(){try{localStorage.setItem("10v_kids",JSON.stringify(kids));}catch(e){}}
function renderKids(){
  document.getElementById("st").textContent="👥 Бүртгүүлсэн сурагчид ("+kids.length+")";
  document.getElementById("sg").innerHTML=kids.length===0
    ?'<span style="font-size:12px;color:#6b7280">Одоогоор нэр алга. Дээр нэрээ бичиж бүртгүүлнэ үү.</span>'
    :kids.map(function(k,i){return'<div class="chip" onclick="delKid('+i+')">'+(i+1)+'. '+k+' ✕</div>';}).join("");
}
function addKid(){var inp=document.getElementById("nm"),v=inp.value.trim();if(!v)return;kids.push(v);saveKids();inp.value="";renderKids();}
function delKid(i){kids.splice(i,1);saveKids();renderKids();document.getElementById("pk").textContent="";}
function rnd(){
  if(kids.length===0){document.getElementById("pk").textContent="Эхлээд нэрээ бүртгүүлнэ үү!";return;}
  document.getElementById("pk").textContent="🎯 "+kids[Math.floor(Math.random()*kids.length)];
}
function mkTeams(){
  var out=document.getElementById("tmOut"),cnt=parseInt(document.getElementById("tc").value);
  if(kids.length<cnt){out.innerHTML='<div class="team" style="color:#b91c1c">Хамгийн багадаа '+cnt+' сурагч бүртгүүлнэ үү!</div>';return;}
  var arr=kids.slice().sort(function(){return Math.random()-0.5;});
  var teams=[];for(var i=0;i<cnt;i++)teams.push([]);
  arr.forEach(function(k,idx){teams[idx%cnt].push(k);});
  out.innerHTML=teams.map(function(t,i){return'<div class="team"><b>'+(i+1)+'-р баг:</b> '+t.join(", ")+'</div>';}).join("");
}

function saveHw(){try{localStorage.setItem("10v_hws",JSON.stringify(hws));}catch(e){}}
function renderHw(){
  document.getElementById("hl").innerHTML=hws.length===0
    ?'<span style="color:#6b7280">Одоогоор бичигдсэн гэрийн даалгавар алга. Дээрээс өөрсдөө нэмж бичээрэй.</span>'
    :hws.map(function(x,i){return'<div class="row"><span><b>'+x[0]+':</b> '+x[1]+'</span><button onclick="delHw('+i+')" class="mini-btn" style="background:#fee2e2;color:#b91c1c">✕</button></div>';}).join("");
}
function addHw(){
  var s=document.getElementById("hs"),t=document.getElementById("ht");
  if(!t.value.trim())return;
  hws.push([s.value.trim()||"Даалгавар",t.value.trim()]);
  saveHw();s.value="";t.value="";renderHw();
}
function delHw(i){hws.splice(i,1);saveHw();renderHw();}

function saveWVotes(){try{localStorage.setItem("10v_wvotes",JSON.stringify(wVotes));}catch(e){}}
function getCurMap(){
  if(!wVotes[wi])wVotes[wi]={};
  return wVotes[wi];
}
function addWAns(){
  var inp=document.getElementById("wa"),name=inp.value.trim();
  if(!name)return;
  var m=getCurMap();
  m[name]=(m[name]||0)+1;
  saveWVotes();inp.value="";renderWList();
}
function incW(name){
  var m=getCurMap();
  m[name]=(m[name]||0)+1;
  saveWVotes();renderWList();
}
function delW(name){
  var m=getCurMap();
  delete m[name];
  saveWVotes();renderWList();
}
function renderWList(){
  var m=getCurMap();
  var keys=Object.keys(m).sort(function(a,b){return m[b]-m[a];});
  if(keys.length===0){
    document.getElementById("wList").innerHTML='<span style="color:#6b7280">Одоогоор бичсэн хариулт алга. Дээр нэрээ бичиж нэмээрэй!</span>';
    return;
  }
  document.getElementById("wList").innerHTML=keys.map(function(k,idx){
    return'<div class="row">'
      +'<span><b>'+(idx+1)+'. '+k+'</b></span>'
      +'<span style="display:flex;align-items:center;gap:6px">'
      +'<span class="cnt-badge">'+m[k]+' удаа</span>'
      +'<button onclick="incW(\''+k.replace(/'/g,"\\'")+'\')" class="mini-btn" style="background:#dcfce7;color:#15803d">+1</button>'
      +'<button onclick="delW(\''+k.replace(/'/g,"\\'")+'\')" class="mini-btn" style="background:#fee2e2;color:#b91c1c">✕</button>'
      +'</span></div>';
  }).join("");
}
function nextW(){
  wi=(wi+1)%hamgiin.length;
  document.getElementById("wq").textContent=hamgiin[wi];
  renderWList();
}

function loadQ(){
  var it=dq[qi];
  document.getElementById("qp").textContent="Асуулт "+(qi+1)+" / 10";
  document.getElementById("qt").textContent=it[0];
  var box=document.getElementById("qo");box.innerHTML="";
  [1,2,3].forEach(function(idx,i){
    var b=document.createElement("button");b.className="opt";b.textContent=it[idx];
    b.onclick=function(){
      var all=document.querySelectorAll(".opt");all.forEach(function(x){x.disabled=true});
      if(i===it[4]){b.classList.add("ok");sc++;}else{b.classList.add("no");all[it[4]].classList.add("ok");}
      setTimeout(function(){qi++;if(qi<10)loadQ();else{box.innerHTML="";document.getElementById("qt").textContent="Дууслаа! 🎉";document.getElementById("qs").textContent="Оноо: "+sc+" / 10";}},800);
    };
    box.appendChild(b);
  });
}

function tap(){
  var b=document.getElementById("tb"),r=document.getElementById("rr");
  if(rs==="idle"){rs="wait";b.style.background="#ef4444";b.textContent="Хүлээгээрэй... ✋";r.textContent="";tm=setTimeout(function(){rs="go";b.style.background="#22c55e";b.textContent="ОДОО ДАР! ⚡";st0=Date.now();},Math.floor(Math.random()*2500)+1500);}
  else if(rs==="wait"){clearTimeout(tm);rs="idle";b.style.background="#f59e0b";b.textContent="Эрт дарчихлаа! Дахин дар";}
  else if(rs==="go"){var ms=Date.now()-st0;rs="idle";b.style.background="#4f46e5";b.textContent="Дахин тоглох 🔄";r.textContent="Хурд: "+ms+" мс! 🚀";}
}
</script>
</body>
</html>
