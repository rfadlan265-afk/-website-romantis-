# Index.html
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Untuk Seseorang ❤️</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;min-height:100vh;overflow:hidden;
 display:flex;align-items:center;justify-content:center;
 font-family:Georgia,serif;color:white;
 background:radial-gradient(circle at top,#57345f,#171329 65%,#090b19);
 text-align:center;padding:20px
}
.stars{position:fixed;inset:0;pointer-events:none}
.star{position:absolute;background:white;border-radius:50%;animation:twinkle 2s infinite alternate}
@keyframes twinkle{to{opacity:.2;transform:scale(.5)}}
.card{
 position:relative;width:100%;max-width:430px;
 padding:38px 25px;border:1px solid #ffffff35;
 border-radius:25px;background:#ffffff12;
 backdrop-filter:blur(12px);
 box-shadow:0 15px 60px #0005;
}
.heart{font-size:48px;animation:beat 1s infinite}
@keyframes beat{50%{transform:scale(1.2)}}
h1{font-size:29px;color:#ffc9e1}
#quote{font-size:19px;line-height:1.8;min-height:125px;margin:25px 0}
button{
 border:0;border-radius:30px;padding:13px 22px;
 margin:6px;background:#f6a9cc;color:#49233c;
 font-weight:bold;font-size:14px;cursor:pointer;
}
button:hover{background:#fff}
small{color:#e9cce0}
.floating{
 position:fixed;bottom:-30px;animation:float 7s linear forwards;
 pointer-events:none
}
@keyframes float{
 to{transform:translateY(-110vh) rotate(360deg);opacity:0}
}
</style>
</head>
<body>
<div class="stars" id="stars"></div>

<main class="card">
 <div class="heart">❤️</div>
 <h1>Untuk Seseorang</h1>
 <small>A little message from the heart</small>

 <p id="quote">Di antara banyaknya hal indah di dunia, mengenalmu adalah salah satu yang paling aku syukuri.</p>

 <button onclick="nextQuote()">Pesan berikutnya 💌</button>
 <button onclick="copyQuote()">Salin pesan 📋</button>

 <p style="margin-top:25px;color:#f6c4df">
  Made with love ✨
 </p>
</main>

<script>
const quotes=[
"Kalau dunia terasa melelahkan, semoga kamu selalu punya alasan untuk tersenyum.",
"Aku nggak butuh cerita yang sempurna, cukup cerita sederhana yang di dalamnya ada kamu.",
"Jarak mungkin memisahkan tempat, tapi kenangan selalu punya cara untuk mendekatkan.",
"Terima kasih sudah hadir. Bahkan hal kecil darimu bisa menjadi bagian indah dari hariku.",
"Jika waktu bisa berhenti, aku ingin menyimpan lebih banyak momen bahagia bersamamu.",
"Aku nggak menjanjikan semuanya mudah, tapi setiap hal baik layak diperjuangkan.",
"Di antara jutaan kemungkinan, pertemuan kita adalah cerita yang ingin selalu kuingat.",
"Semoga semua doa baik yang kamu simpan diam-diam menemukan jalannya."
];

let index=0;

function nextQuote(){
 index=(index+1)%quotes.length;
 document.getElementById("quote").textContent=quotes[index];
}

function copyQuote(){
 const text=document.getElementById("quote").textContent;
 if(navigator.clipboard && window.isSecureContext){
  navigator.clipboard.writeText(text)
   .then(()=>alert("Pesan berhasil disalin ❤️"))
   .catch(()=>alert("Gagal menyalin pesan."));
 }else{
  const el=document.createElement("textarea");
  el.value=text;document.body.appendChild(el);
  el.select();document.execCommand("copy");el.remove();
  alert("Pesan berhasil disalin ❤️");
 }
}

for(let i=0;i<100;i++){
 const s=document.createElement("i");
 s.className="star";
 s.style.left=Math.random()*100+"%";
 s.style.top=Math.random()*100+"%";
 s.style.width=s.style.height=(Math.random()*3+1)+"px";
 s.style.animationDelay=Math.random()*3+"s";
 document.getElementById("stars").appendChild(s);
}

setInterval(()=>{
 const h=document.createElement("div");
 h.className="floating";
 h.textContent=["❤️","💕","💗","✨"][Math.floor(Math.random()*4)];
 h.style.left=Math.random()*100+"%";
 h.style.fontSize=(Math.random()*20+15)+"px";
 document.body.appendChild(h);
 setTimeout(()=>h.remove(),7000);
},650);
</script>
</body>
</html>
