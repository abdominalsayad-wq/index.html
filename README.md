<!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="UTF-8">
<title>هدية لسلسبيل 💖</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Cairo:wght@400;700&display=swap');
body{
  margin:0;
  font-family:'Cairo', sans-serif;
  text-align:center;
  overflow:hidden;
  color:black; /* الكلام بالأسود */
  transition:0.5s;
}
.hidden{display:none;}
h1, h2, #name{
  font-size:50px;
  margin-top:50px;
  color:black; /* العناوين بالأسود */
}
button{
  margin-top:50px;
  background:linear-gradient(45deg,#ff0080,#8000ff);
  border:none;
  padding:15px 40px;
  color:white; /* الأزرار باللون الأبيض */
  border-radius:15px;
  font-size:22px;
  cursor:pointer;
  transition:0.3s;
}
.heart{
  position:absolute;
  width:20px;
  height:20px;
  background:red;
  transform:rotate(45deg);
  animation:float 5s linear infinite;
  z-index:-1;
}
.heart::before,
.heart::after{
  content:"";
  position:absolute;
  width:20px;
  height:20px;
  background:red;
  border-radius:50%;
}
.heart::before{top:-10px;left:0;}
.heart::after{left:10px;top:0;}
@keyframes float{
0%{transform:translateY(0) rotate(45deg);}
100%{transform:translateY(-1200px) rotate(45deg);}
}
.section{
  display:none;
  padding:50px 20px;
  min-height:100vh;
  transition:all 0.5s;
  color:black; /* كل النصوص بالأسود */
}
.active{display:block;}
#days{
  font-size:22px;
  margin-top:10px;
  color:black;
}
img{
  max-width:80%;
  border-radius:20px;
  margin-top:20px;
  box-shadow:0 0 20px #ff0080;
}
p{
  line-height:1.6;
  font-size:20px;
  color:black;
}
input{
  padding:12px;
  border-radius:10px;
  border:none;
  margin-top:20px;
  font-size:18px;
  text-align:center;
}
</style>
</head>
<body>

<!-- واجهة الهديّة -->
<div id="giftInterface">
<h1>هدية ليكي يا نور عيني سلسبيل 💖</h1>
<button onclick="enterGift()">أفتحي الهديّة 🎁</button>
</div>

<!-- صفحات الهدايا الداخلية -->
<div class="section" id="step1">
<h2>❤️ بوابة حبنا</h2>
<input type="password" id="pass" placeholder="كلمة السر">
<br>
<button onclick="checkPass()">فتح 💌</button>
</div>

<div class="section" id="step2">
<h1>بحر 💙</h1>
<p>أيوه إنتي يا سلسبيل… بحر الحنية والضحكة والأمان.</p>
<button onclick="nextStep(3)">التالي</button>
</div>

<div class="section" id="step3">
<div id="name">سلسبيل 💜</div>
<p id="days"></p>
<p>
سلسبيل… أنا مش بحبك عشان يوم 14/2 وبس،  
أنا حبيتك عشان كل يوم معاكي بيبقى عيد.  

بحب فيكي الطيبة اللي في قلبك،  
والهدوء اللي بيطمني،  
والجنون البسيط اللي بيضحكني.  

وجودك خلّى الدنيا أهدى،  
وصوتك بقى أمان،  
وإسمك بقى حاجة بترسم ابتسامة لوحدها.  

أنا حبيتك بصدق…  
وحبيتك براحة…  
وحبيتك عشان إنتي إنتي يا سلسبيل 💕
</p>
<button onclick="nextStep(4)">التالي</button>
</div>

<div class="section" id="step4">
<h2>🎶 أغنية تامر حسني</h2>
<iframe width="0" height="0" 
src="https://www.youtube.com/embed/ZmkdNnrXcMg?autoplay=1&loop=1&playlist=ZmkdNnrXcMg" 
frameborder="0" allow="autoplay; encrypted-media" allowfullscreen></iframe>
<p>🎵 أغنية "كثير حبوني" ❤️</p>
<button onclick="nextStep(5)">التالي</button>
</div>

<div class="section" id="step5">
<h2>💑 يوم مميز جدا</h2>
<img src="https://images.unsplash.com/photo-1517841905240-472988babdf9?auto=format&fit=crop&w=800&q=80" alt="حب">
<button onclick="nextStep(6)">التالي</button>
</div>

<div class="section" id="step6">
<h2>حبيتك ليه؟ ❤️</h2>
<button onclick="showAnswer()">قولي</button>
<p id="answer" style="display:none; margin-top:20px; font-size:20px;">
عشان عينك ضحكت فقلبي قبل ما تضحك بشفايفك…  
عشان طريقتك مختلفة…  
عشان فيكي حتة سلام مش بلاقيها في حد…  
عشان لما بتزعلي بزعل، ولما بتفرحي بفرح أضعاف…  
وعشان ببساطة، لقيت نفسي جنبك من غير ما أدور 💖
</p>
</div>

<script>
/* القلوب المتحركة */
for(var i=0;i<40;i++){
var heart = document.createElement("div");
heart.className="heart";
heart.style.left=Math.random()*100+"%";
heart.style.animationDuration=(3+Math.random()*5)+"s";
heart.style.opacity=Math.random();
document.body.appendChild(heart);
}

/* الدخول للصفحة الداخلية */
function enterGift(){
document.getElementById("giftInterface").style.display="none";
document.getElementById("step1").classList.add("active");
}

/* الباسورد */
function checkPass(){
var password = "14/2";
if(document.getElementById("pass").value == password){
nextStep(2);
}else{
alert("كلمة السر غلط 😢");
}
}

function nextStep(step){
document.querySelectorAll('.section').forEach(sec => sec.classList.remove('active'));
document.getElementById("step"+step).classList.add('active');
}

function showAnswer(){
document.getElementById("answer").style.display="block";
}

/* عداد الأيام */
function calcDays(){
var start = new Date("2025-02-14"); 
var now = new Date();
var diff = now - start;
var days = Math.floor(diff/(1000*60*60*24));
document.getElementById("days").innerText = "من يوم ما اتقابلنا: " + days + " يوم ❤️";
}
calcDays();
</script>

</body>
</html>
