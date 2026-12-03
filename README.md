
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Lingo: учим английский</title>
<style>
:root{--bg:#fff;--tx:#3c3c3c;--mu:#777;--ln:#e5e5e5;--card:#fff;--g:#58cc02;--gd:#46a302;--r:#ff4b4b;--rl:#ffdfe0;--gl:#d7ffb8;--b:#1cb0f6;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#131f24;--tx:#f1f7fb;--mu:#8fa3ad;--ln:#37464f;--card:#1b2b32;--rl:#40262a;--gl:#243a1c;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#131f24;--tx:#f1f7fb;--mu:#8fa3ad;--ln:#37464f;--card:#1b2b32;--rl:#40262a;--gl:#243a1c;color-scheme:dark}
*{box-sizing:border-box}
html,body{height:100%;margin:0}
body{background:var(--bg);color:var(--tx);font-family:"Nunito","Trebuchet MS",system-ui,sans-serif;font-weight:700}
#app{min-height:100%;display:flex;flex-direction:column;max-width:560px;margin:0 auto}
.wrap{padding:16px 20px;flex:1}
.top{display:flex;justify-content:space-between;padding:14px 20px;position:sticky;top:env(safe-area-inset-top,0px);background:var(--bg);border-bottom:2px solid var(--ln);font-size:18px;z-index:2}
.unit{background:var(--c);color:#fff;border-radius:18px;padding:16px;margin-bottom:18px}
.unit h2{margin:0 0 12px;font-size:22px}
.unit p{margin:12px 0 0;opacity:.9;font-size:14px}
.lv{display:flex;gap:18px;justify-content:center}
.node{width:68px;height:62px;border-radius:50%;border:0;font-size:26px;font-weight:900;color:#fff;cursor:pointer;background:#fff3;box-shadow:0 6px 0 #0003}
.node.cur{background:#fff;color:var(--c)}
.node.done{background:#ffc800;box-shadow:0 6px 0 #c79500}
.node.lock{background:#0003;cursor:default}
.node:active:not(:disabled){transform:translateY(4px);box-shadow:0 2px 0 #0003}
.lh{display:flex;align-items:center;gap:14px;padding:16px 20px}
.x{background:none;border:0;color:var(--mu);font-size:26px;cursor:pointer}
.bar{flex:1;height:16px;background:var(--ln);border-radius:9px;overflow:hidden}
.bar i{display:block;height:100%;background:var(--g);border-radius:9px;transition:width .4s}
h3{font-size:24px;margin:8px 0 18px}
.say{display:flex;align-items:center;gap:12px;margin-bottom:20px;font-size:24px}
.spk{width:56px;height:56px;border-radius:16px;border:2px solid var(--b);background:var(--card);font-size:26px;cursor:pointer;box-shadow:0 4px 0 var(--b)}
.spk.big{width:110px;height:110px;font-size:48px;border-radius:26px}
.opts{display:grid;gap:10px}
.opt,.tile{background:var(--card);color:var(--tx);border:2px solid var(--ln);border-radius:14px;padding:14px;font:inherit;font-size:18px;cursor:pointer;box-shadow:0 3px 0 var(--ln);text-align:center}
.opt.sel,.tile.sel{border-color:var(--b);background:#1cb0f622;box-shadow:0 3px 0 var(--b)}
.opt.ok{border-color:var(--g);background:var(--gl)}
.opt.no{border-color:var(--r);background:var(--rl)}
.mid{text-align:center;margin:10px 0 24px}
input{width:100%;font:inherit;font-size:20px;padding:14px;border-radius:14px;border:2px solid var(--ln);background:var(--card);color:var(--tx)}
.ans{min-height:64px;border-top:2px solid var(--ln);border-bottom:2px solid var(--ln);padding:8px 0;display:flex;flex-wrap:wrap;gap:8px;margin-bottom:22px}
.tiles{display:flex;flex-wrap:wrap;gap:8px;justify-content:center}
.tile{padding:10px 14px}.tile.used{visibility:hidden}
.ft{padding:16px 20px;border-top:2px solid var(--ln)}
.ft.ok{background:var(--gl);border-color:var(--gl)}.ft.bad{background:var(--rl);border-color:var(--rl)}
#fb{font-size:20px;margin-bottom:12px;min-height:0}
.ft.ok #fb{color:var(--gd)}.ft.bad #fb{color:var(--r)}
.go{width:100%;padding:15px;border:0;border-radius:14px;background:var(--g);color:#fff;font:inherit;font-size:18px;font-weight:900;cursor:pointer;box-shadow:0 4px 0 var(--gd)}
.go:disabled{background:var(--ln);color:var(--mu);box-shadow:none;cursor:default}
.ft.bad .go{background:var(--r);box-shadow:0 4px 0 #c33}
.end{text-align:center;padding-top:12vh}
.end .e{font-size:84px}
:focus-visible{outline:3px solid var(--b);outline-offset:2px}
.lb{background:var(--card);color:var(--tx);border:2px solid var(--ln);border-radius:12px;font:inherit;padding:4px 10px;cursor:pointer}
.note{background:var(--card);border:2px solid var(--ln);border-radius:14px;padding:12px;margin-bottom:16px;font-size:14px;color:var(--mu)}
.row{display:flex;gap:14px;align-items:center;padding:12px;border-bottom:2px solid var(--ln)}.row span:nth-child(2){flex:1}.row.me{background:var(--gl);border-radius:12px}
</style>
</head>
<body>
<div id="app"></div>
<script>
const U=[
{id:'a',n:'Основы',i:'👋',c:'#58cc02',words:[['hello','привет'],['goodbye','пока'],['yes','да'],['no','нет'],['please','пожалуйста'],['thank you','спасибо'],['sorry','извините'],['good morning','доброе утро']],
phrases:[['How are you','Как дела'],['I am fine','У меня всё хорошо'],['Thank you very much','Большое спасибо'],['Nice to meet you','Приятно познакомиться']]},
{id:'b',n:'Еда',i:'🍎',c:'#1cb0f6',words:[['apple','яблоко'],['bread','хлеб'],['water','вода'],['milk','молоко'],['coffee','кофе'],['tea','чай'],['cheese','сыр'],['rice','рис']],
phrases:[['I eat bread','Я ем хлеб'],['She drinks water','Она пьёт воду'],['We like coffee','Мы любим кофе'],['He wants an apple','Он хочет яблоко']]},
{id:'c',n:'Семья',i:'👨‍👩‍👧',c:'#ce82ff',words:[['mother','мама'],['father','папа'],['brother','брат'],['sister','сестра'],['son','сын'],['daughter','дочь'],['grandmother','бабушка'],['friend','друг']],
phrases:[['This is my mother','Это моя мама'],['I have a brother','У меня есть брат'],['My sister is small','Моя сестра маленькая'],['We are good friends','Мы хорошие друзья']]},
{id:'d',n:'Животные',i:'🐶',c:'#ff9600',words:[['cat','кошка'],['dog','собака'],['bird','птица'],['fish','рыба'],['horse','лошадь'],['cow','корова'],['rabbit','кролик'],['bear','медведь']],
phrases:[['The cat is black','Кошка чёрная'],['I see a dog','Я вижу собаку'],['The bird can fly','Птица умеет летать'],['Fish live in water','Рыбы живут в воде']]},
{id:'e',n:'Числа',i:'🔢',c:'#ff4b4b',words:[['one','один'],['two','два'],['three','три'],['four','четыре'],['five','пять'],['six','шесть'],['seven','семь'],['ten','десять']],
phrases:[['I have two cats','У меня два кота'],['There are five apples','Там пять яблок'],['She is ten years old','Ей десять лет'],['I need three books','Мне нужны три книги']]},
{id:'f',n:'Цвета',i:'🎨',c:'#2b70c9',words:[['red','красный'],['blue','синий'],['green','зелёный'],['yellow','жёлтый'],['black','чёрный'],['white','белый'],['pink','розовый'],['orange','оранжевый']],
phrases:[['The sky is blue','Небо голубое'],['I like red apples','Я люблю красные яблоки'],['My car is white','Моя машина белая'],['She has green eyes','У неё зелёные глаза']]},
{id:'g',n:'Путешествия',i:'✈️',c:'#00b894',words:[['airport','аэропорт'],['ticket','билет'],['hotel','отель'],['train','поезд'],['map','карта'],['passport','паспорт'],['beach','пляж'],['city','город']],
phrases:[['Where is the hotel','Где отель'],['I need a ticket','Мне нужен билет'],['The train is late','Поезд опаздывает'],['We love the beach','Мы любим пляж']]},
{id:'h',n:'Дом',i:'🏠',c:'#8e5ce6',words:[['house','дом'],['door','дверь'],['window','окно'],['table','стол'],['chair','стул'],['bed','кровать'],['kitchen','кухня'],['key','ключ']],
phrases:[['Open the door','Открой дверь'],['The key is on the table','Ключ на столе'],['I am in the kitchen','Я на кухне'],['She sleeps in bed','Она спит в кровати']]},
{id:'i',n:'Время',i:'⏰',c:'#e5a000',words:[['today','сегодня'],['tomorrow','завтра'],['yesterday','вчера'],['morning','утро'],['night','ночь'],['week','неделя'],['year','год'],['now','сейчас']],
phrases:[['See you tomorrow','Увидимся завтра'],['I work every day','Я работаю каждый день'],['It is late now','Сейчас поздно'],['We meet on Monday','Мы встречаемся в понедельник']]}
];
const TY=[['tr','tr','tr','tr','rv','tr','rv','ls','rv','ls'],['tr','rv','ty','ls','rv','ty','tr','ls','ty','rv'],['bd','rv','ty','bd','ls','ty','bd','rv','bd','ty']];
const AW=U.flatMap(u=>u.words);
const $=s=>document.querySelector(s);
const sh=a=>a.map(x=>[Math.random(),x]).sort((p,q)=>p[0]-q[0]).map(x=>x[1]);
const norm=s=>s.toLowerCase().replace(/[^a-z0-9 ]/g,'').replace(/\s+/g,' ').trim();
let S={xp:0,streak:0,last:'',prog:{}},L=null,AC=null;
try{const r=localStorage.getItem('lingo');if(r)S=Object.assign(S,JSON.parse(r))}catch(e){}
const save=()=>{try{localStorage.setItem('lingo',JSON.stringify(S))}catch(e){}cloudSave()};
function speak(t,slow){try{speechSynthesis.cancel();const u=new SpeechSynthesisUtterance(t);u.lang='en-US';u.rate=slow?.5:.9;speechSynthesis.speak(u)}catch(e){}}
function say(slow){if(L&&L.q[0])speak(L.q[0].en,slow)}
function tone(f,d,t){try{AC=AC||new(window.AudioContext||window.webkitAudioContext)();const o=AC.createOscillator(),g=AC.createGain();o.type='triangle';o.frequency.value=f;g.gain.value=.12;o.connect(g);g.connect(AC.destination);o.start(t||AC.currentTime);o.stop((t||AC.currentTime)+d)}catch(e){}}
function snd(ok){if(ok){tone(660,.12);setTimeout(()=>tone(880,.2),110)}else{tone(220,.3)}}
function home(){L=null;let h=`<div class=top><b>🔥 ${S.streak}</b><b>⭐ ${S.xp} XP</b><button class=lb onclick="board()">🏆 Рейтинг</button></div><div class=wrap>${DB?'':'<div class=note>Войди в аккаунт claude.ai, чтобы прогресс сохранялся в облаке и ты попал в рейтинг. Пока всё хранится на этом устройстве.</div>'}`;
U.forEach((u,i)=>{const p=S.prog[u.id]||0,open=i==0||(S.prog[U[i-1].id]||0)>=3;
h+=`<section class=unit style="--c:${u.c}"><h2>${u.i} ${u.n}</h2><div class=lv>`;
for(let l=1;l<=3;l++){const st=!open||l>p+1?'lock':l<=p?'done':'cur';h+=`<button class="node ${st}" ${st=='lock'?'disabled':''} onclick="start(${i},${l})" aria-label="Уровень ${l}">${st=='done'?'✓':st=='lock'?'🔒':'★'}</button>`}
h+=`</div><p>${u.words.slice(0,4).map(w=>w[0]).join(', ')}…</p></section>`});
$('#app').innerHTML=h+'</div>'}
const oth=(it,k)=>sh(AW.filter(x=>x[0]!=it[0])).slice(0,3).map(x=>x[k]);
function mk(t,it){const e={t,en:it[0],ru:it[1]};
if(t=='tr')e.o=sh([it[1],...oth(it,1)]);
if(t=='rv'||t=='ls')e.o=sh([it[0],...oth(it,0)]);
if(t=='bd'){const ex=sh(U.flatMap(u=>u.phrases).filter(p=>p[0]!=it[0]).flatMap(p=>p[0].split(' '))).slice(0,2);e.tl=sh([...it[0].split(' '),...ex])}
return e}
function start(i,l){const u=U[i],w=sh(u.words),ph=sh(u.phrases);let a=0,b=0;
const q=TY[l-1].map(t=>t=='bd'?mk(t,ph[b++%ph.length]):mk(t,w[a++%w.length]));
L={i,l,q,done:0,total:q.length,h:5};step()}
const opts=o=>'<div class=opts>'+o.map((x,i)=>`<button class=opt onclick="pick(${i})">${x}</button>`).join('')+'</div>';
function step(){if(L.h<=0)return end(false);if(!L.q.length)return end(true);
const e=L.q[0];L.sel=null;L.ck=false;L.bd=[];let b='';
if(e.t=='tr')b=`<h3>Выбери перевод</h3><div class=say><button class=spk onclick="say()" aria-label="Слушать">🔊</button><span>${e.en}</span></div>`+opts(e.o);
if(e.t=='rv')b=`<h3>Как это по-английски?</h3><div class=say><span>${e.ru}</span></div>`+opts(e.o);
if(e.t=='ls')b=`<h3>Что ты слышишь?</h3><div class=mid><button class="spk big" onclick="say()" aria-label="Слушать">🔊</button> <button class=spk onclick="say(1)" aria-label="Медленно">🐢</button></div>`+opts(e.o);
if(e.t=='ty')b=`<h3>Напиши по-английски, что слышишь</h3><div class=mid><button class="spk big" onclick="say()" aria-label="Слушать">🔊</button> <button class=spk onclick="say(1)" aria-label="Медленно">🐢</button></div><input id=inp autocomplete=off autocapitalize=off spellcheck=false placeholder="Пиши здесь" oninput="upd()" onkeydown="if(event.key=='Enter')go()">`;
if(e.t=='bd')b=`<h3>Переведи на английский</h3><div class=say><button class=spk onclick="say()" aria-label="Слушать">🔊</button><span>${e.ru}</span></div><div class=ans id=ans></div><div class=tiles id=tl></div>`;
$('#app').innerHTML=`<div class=lh><button class=x onclick="home()" aria-label="Выйти">✕</button><div class=bar><i style="width:${L.done/L.total*100}%"></i></div><b>❤️ ${L.h}</b></div><div class=wrap>${b}</div><div class=ft id=ft><div id=fb></div><button class=go id=go disabled onclick="go()">Проверить</button></div>`;
if(e.t=='bd')draw();
if(e.t=='tr'||e.t=='ls'||e.t=='ty')setTimeout(()=>say(),350);
if(e.t=='ty')$('#inp').focus()}
function pick(i){if(L.ck)return;L.sel=i;document.querySelectorAll('.opt').forEach((b,j)=>b.classList.toggle('sel',j==i));$('#go').disabled=false}
function upd(){$('#go').disabled=!$('#inp').value.trim()}
function draw(){const e=L.q[0];$('#ans').innerHTML=L.bd.map((k,j)=>`<button class=tile onclick="unt(${j})">${e.tl[k]}</button>`).join('');
$('#tl').innerHTML=e.tl.map((w,k)=>`<button class="tile ${L.bd.includes(k)?'used':''}" onclick="tap(${k})">${w}</button>`).join('');$('#go').disabled=!L.bd.length}
function tap(k){if(L.ck)return;L.bd.push(k);draw()}
function unt(j){if(L.ck)return;L.bd.splice(j,1);draw()}
function go(){const e=L.q[0];
if(L.ck){L.q.length&&step();return}
if($('#go').disabled)return;
let ok,cor=e.en;
if(e.t=='tr'){ok=e.o[L.sel]==e.ru;cor=e.ru}
else if(e.t=='rv'||e.t=='ls')ok=e.o[L.sel]==e.en;
else if(e.t=='ty')ok=norm($('#inp').value)==norm(e.en);
else ok=norm(L.bd.map(k=>e.tl[k]).join(' '))==norm(e.en);
L.ck=true;snd(ok);
if(ok){L.done++;L.q.shift()}else{L.h--;L.q.push(L.q.shift())}
document.querySelectorAll('.opt').forEach((b,j)=>{const t=b.textContent;if(t==cor)b.classList.add('ok');else if(j==L.sel)b.classList.add('no');b.disabled=true});
const inp=$('#inp');if(inp)inp.disabled=true;
$('#ft').className='ft '+(ok?'ok':'bad');
$('#fb').textContent=ok?['Верно! 🎉','Отлично! 👏','Так держать! 🔥'][Math.floor(Math.random()*3)]:'Правильный ответ: '+cor;
if(ok&&e.t!='rv'&&e.t!='tr')setTimeout(()=>say(),200);
const g=$('#go');g.textContent='Продолжить';g.disabled=false;g.focus()}
function end(win){const u=U[L.i];let h;
if(win){const day=new Date().toDateString(),y=new Date(Date.now()-864e5).toDateString();
if(S.last!=day){S.streak=S.last==y?S.streak+1:1;S.last=day}
S.xp+=10+(L.h==5?5:0);if(L.l>(S.prog[u.id]||0))S.prog[u.id]=L.l;save();tone(523,.15);setTimeout(()=>tone(659,.15),150);setTimeout(()=>tone(784,.3),300);
h=`<div class=end><div class=e>🏆</div><h3>Урок пройден!</h3><p>+${10+(L.h==5?5:0)} XP${L.h==5?' (без ошибок!)':''}<br>🔥 Серия: ${S.streak} дн.</p></div>`}
else h=`<div class=end><div class=e>💔</div><h3>Жизни закончились</h3><p>Не страшно, повтори слова и попробуй снова.</p></div>`;
$('#app').innerHTML=`<div class=wrap>${h}</div><div class=ft><button class=go onclick="${win?'home()':`start(${L.i},${L.l})`}">${win?'Продолжить':'Попробовать снова'}</button></div>`}
const esc=s=>String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
let DB=null,UID=null,UR=null;
function cloudSave(){if(!DB||!UID)return;
DB.doc('data/users/'+UID+'/lingo').set({xp:S.xp,streak:S.streak,last:S.last,prog:S.prog}).catch(()=>{});
DB.doc('board/'+UID).set({xp:S.xp,streak:S.streak}).catch(()=>{})}
async function cloudInit(){try{
const u=await claude.use('user'),d=await claude.use('db');
if(!u||!d)return;
const id=await u.id();if(!id)return;
const s=await d.doc('data/users/'+id+'/lingo').get();
UR=u;DB=d;UID=id;
if(s.exists){const c=s.data()||{};
if((c.xp||0)>S.xp){S.xp=c.xp;S.streak=c.streak||0;S.last=c.last||''}
const p=c.prog||{};Object.keys(p).forEach(k=>{S.prog[k]=Math.max(S.prog[k]||0,p[k])})}
try{localStorage.setItem('lingo',JSON.stringify(S))}catch(e){}
cloudSave();if(!L)home()
}catch(e){DB=null}}
async function board(){
$('#app').innerHTML='<div class=lh><button class=x onclick="home()" aria-label="Назад">←</button><h3 style="margin:0">🏆 Рейтинг</h3></div><div class=wrap id=bl>Загрузка…</div>';
if(!DB){$('#bl').textContent='Рейтинг доступен после входа в аккаунт claude.ai.';return}
try{const q=await DB.collection('board').orderBy('xp','desc').limit(20).get();
const pr=q.docs.length?await UR.profiles(q.docs.map(d=>d.id)):{};
$('#bl').innerHTML=q.docs.length?q.docs.map((d,i)=>{const v=d.data()||{},n=(pr[d.id]&&pr[d.id].name)||'Ученик';
return `<div class="row${d.id==UID?' me':''}"><span>${i+1}</span><span>${esc(n)}</span><b>⭐ ${esc(v.xp||0)} · 🔥 ${esc(v.streak||0)}</b></div>`}).join(''):'Пока никого нет. Пройди урок первым!'
}catch(e){$('#bl').textContent='Не удалось загрузить рейтинг.'}}
home();cloudInit();
</script>
</body>
</html>
