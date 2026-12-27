<!doctype html>
<html lang="ko">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Lapfi</title>
<meta name="claude:search" content="Lapfi, AI와 두는 오목(Gomoku) 게임. 15×15부터 50×50까지 고를 수 있는 바둑판에서 흑백을 고르고 생각 시간을 조절해 대국한다. 금지수 없음, 무르기 지원.">
<style>
:root{--bg:#e8ece6;--ink:#17231d;--line:#5a4520;--wood:#d9b36c;color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#15201b;--ink:#e6eee8;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#15201b;--ink:#e6eee8;color-scheme:dark}
body{display:flex;flex-wrap:wrap;justify-content:center;align-items:flex-start;margin:0;background:var(--bg);color:var(--ink);font-family:system-ui,"Apple SD Gothic Neo","Malgun Gothic",sans-serif}
main{width:min(600px,100%);box-sizing:border-box;padding:16px}
aside{width:min(340px,100%);box-sizing:border-box;padding:16px}#z{width:100%}
h1{font-family:"Nanum Myeongjo",AppleMyungjo,serif;margin:0 0 8px}
#v{display:block;overflow:auto;max-height:75vh}canvas{display:block;width:100%;aspect-ratio:1;background:var(--wood);border-radius:4px;touch-action:manipulation}
div{display:flex;flex-wrap:wrap;gap:8px;margin:10px 0}
button,select{font:inherit;padding:8px 12px;background:transparent;color:var(--ink);border:1px solid;border-radius:6px}
p{min-height:1.5em;margin:8px 0}
</style>
</head>
<body>
<main>
<h1>Lapfi</h1>
<p id="s" aria-live="polite"></p>
<div id="v"><canvas id="c" width="1500" height="1500" aria-label="오목판"></canvas></div>
<div>
<button id="b">흑으로 새 게임</button><button id="w">백으로 새 게임</button><button id="u">무르기</button><button id="f">학습 지우기</button>
<select id="n" aria-label="판 크기"><option value="15">15×15</option><option value="19">19×19</option><option value="30">30×30</option><option value="50">50×50</option></select>
<select id="t" aria-label="Lapfi 생각 시간"><option value="1000">생각 1초</option><option value="3000" selected>생각 3초</option><option value="10000">생각 10초</option><option value="20000">생각 20초</option></select>
</div>
<p>규칙: 다섯 개 이상 이으면 승리, 금지수 없음.</p>
<div><button id="lo">로그인 화면</button><span id="who"></span></div>
</main>
<section id="lg" style="position:fixed;inset:0;z-index:20;background:var(--bg);display:flex;align-items:center;justify-content:center"><section style="display:flex;flex-direction:column;gap:10px;width:min(280px,85%)"><h2>Lapfi 로그인</h2><input id="lid" placeholder="아이디" autocomplete="username" autocapitalize="off" style="font:inherit;padding:8px"><input id="lpw" type="password" placeholder="비밀번호" autocomplete="current-password" style="font:inherit;padding:8px"><button id="lb">로그인</button><button type="button" id="sb">계정 만들기</button><button type="button" id="gb">손님으로 하기</button><div id="ex" style="display:none;flex-direction:column"><label>성별 <select id="gd"><option value="">선택</option><option>남성</option><option>여성</option><option>밝히지 않음</option></select></label><label>생일 <input id="bd" type="date" style="font:inherit;padding:8px"></label></div><p id="lm" aria-live="polite"></p></section></section>
<aside><h2>inqerd의 훈수</h2><p id="cr"></p><div><button id="ab">출석하기</button><button id="hb">훈수 받기 (10크램)</button></div><p id="q" aria-live="polite"></p><h2>Lapfi 혼자 연습</h2><canvas id="z" width="600" height="600" aria-label="자가 대국 판"></canvas><p id="zs"></p><div><button id="za">연습 멈추기</button></div></aside>
<script>
let K=[],mem={};try{mem=JSON.parse(localStorage.getItem('lapfi'))||{}}catch(e){}
const save=()=>{try{localStorage.setItem('lapfi',JSON.stringify(mem))}catch(e){}};
/* 돌 배치+둔 수를 위치와 무관한 키로 */
function key(m,c){const a=hist.map((p,i)=>[p%N,p/N|0,i%2+1]).concat([[m%N,m/N|0,c+2]]),x=Math.min(...a.map(q=>q[0])),y=Math.min(...a.map(q=>q[1]));let h=0;for(const ch of a.map(q=>[q[0]-x,q[1]-y,q[2]]).sort().join(';'))h=(h*131+ch.charCodeAt(0))%68719476731;return h}
let N,M,W,at,Z;
function build(n){N=n;M=n*n;W=[];at=Array.from({length:M},()=>[]);
for(let y=0;y<N;y++)for(let x=0;x<N;x++)for(const[dx,dy]of[[1,0],[0,1],[1,1],[1,-1]]){
 const ex=x+4*dx,ey=y+4*dy;if(ex<0||ex>=N||ey<0||ey>=N)continue;
 const c=[0,1,2,3,4].map(i=>(y+i*dy)*N+x+i*dx);c.forEach(p=>at[p].push(W.length));W.push(c)}
Z=[1,2,3].map(()=>Array.from({length:M},()=>Math.floor(Math.random()*2**41)))}
build(15);
const V=[0,1,12,150,2000,1e7];
let F,T,B,C,score,hash,hist,me=1,turn,over,busy,game=0,end,TT=new Map;
function reset(){B=Array(M).fill(0);C=[0,Array(W.length).fill(0),Array(W.length).fill(0)];F=[0,new Set,new Set];T=[0,new Set,new Set];score=0;hash=0;hist=[];K=[];turn=1;over=busy=false;TT.clear()}
const val=i=>C[2][i]?(C[1][i]?0:-V[C[2][i]]):V[C[1][i]];
function set(p,c,d){B[p]=d>0?c:0;hash+=d*Z[c][p];for(const i of at[p]){score-=val(i);C[c][i]+=d;score+=val(i);for(const k of[1,2]){const n=C[k][i],free=!C[3-k][i];free&&n==4?F[k].add(i):F[k].delete(i);free&&n==3?T[k].add(i):T[k].delete(i)}}}
function fives(c){const s=new Set;for(const i of F[c])s.add(W[i].find(p=>!B[p]));return[...s]}
function get(x,y){return x<0||y<0||x>=N||y>=N?3:B[y*N+x]}
function isThree(p,c,dx,dy){
 const x=p%N,y=p/N|0;let s="";for(let i=-5;i<=5;i++){const v=i?get(x+i*dx,y+i*dy):c;s+=v==0?".":v==c?"X":"O"}
 for(let k=1;k<10;k++){if(s[k]!=".")continue;const t=s.slice(0,k)+"X"+s.slice(k+1);
  for(let a=Math.max(0,Math.min(k,5)-4);a<=5;a++)if(t.substr(a,6)==".XXXX."&&k>a&&k<a+5&&5>a&&5<a+5)return true}
 return false}
const banned=()=>false; // 금지수 없음
function near(p){const x=p%N,y=p/N|0;for(let j=-2;j<=2;j++)for(let i=-2;i<=2;i++){const v=get(x+i,y+j);if(v==1||v==2)return true}return false}
function gen(c,n){const a=[];for(let p=0;p<M;p++){if(B[p]||!near(p))continue;let s=0;
 for(const i of at[p]){const m=C[c][i],o=C[3-c][i];if(!o)s+=V[m+1];if(!m)s+=V[o+1]*.8}a.push([s,p])}
 a.sort((a,b)=>b[0]-a[0]);const r=[];for(const[,p]of a){if(!banned(p,c))r.push(p);if(r.length==n)break}return r}
const check=()=>{if(performance.now()>end)throw 0};
/* 연속 4(VCF)로 이기는 수 찾기 */
function vcf(c,d){check();const f=fives(c);if(f.length)return f[0];if(!d)return-1;
 const o=fives(3-c);if(o.length>1)return-1;
 const cand=new Set;for(const i of T[c])for(const p of W[i])if(!B[p])cand.add(p);
 for(const p of cand){if(o.length&&p!=o[0]||banned(p,c))continue;set(p,c,1);let ok=false;
  try{const g=fives(c);if(g.length&&!fives(3-c).length){if(g.length>1||banned(g[0],3-c))ok=true;else{set(g[0],3-c,1);try{ok=vcf(c,d-1)>=0}finally{set(g[0],3-c,-1)}}}}finally{set(p,c,-1)}
  if(ok)return p}
 return-1}
function search(c,d,a,b,ply){check();
 if(fives(c).length)return 1e9-ply;
 const must=fives(3-c);
 if(!d&&!must.length)return(c==1?score:-score);
 if(ply>50)return c==1?score:-score;
 const key=hash+c,e=TT.get(key);
 if(e&&e.d>=d){if(e.f==0||e.f>0&&e.v>=b||e.f<0&&e.v<=a)return e.v}
 let ms=must.length?[must[0]]:gen(c,ply<2?14:ply<6?10:7);
 if(e&&ms.includes(e.m))ms=[e.m,...ms.filter(m=>m!=e.m)];
 if(!ms.length)return 0;
 const a0=a;let best=-Infinity,bm=ms[0];
 for(const m of ms){set(m,c,1);let v;try{v=-search(3-c,must.length?Math.max(d-1,0):d-1,-b,-a,ply+1)}finally{set(m,c,-1)}
  if(v>best){best=v;bm=m}a=Math.max(a,v);if(a>=b)break}
 TT.set(key,{d,v:best,m:bm,f:best>=b?1:best<=a0?-1:0});return best}
function think(c,total=+t.value){
 if(!hist.length)return (N>>1)*N+(N>>1);
 const start=performance.now();
 let f=fives(c);if(f.length)return f[0];f=fives(3-c);if(f.length)return f[0];
 let root=gen(c,18);if(!root.length)return B.indexOf(0);
 end=start+total*.3;try{const v=vcf(c,25);if(v>=0)return v}catch(e){}
 end=start+total*.6;const safe=[];
 try{for(const m of root){set(m,c,1);try{if(vcf(3-c,16)<0)safe.push(m)}finally{set(m,c,-1)}}if(safe.length)root=safe}catch(e){if(safe.length)root=safe}
 const exp=m=>mem[key(m,c)]||0,good=root.filter(m=>exp(m)>0).sort((a,b)=>exp(b)-exp(a));if(good.length)return good[0];
 const ok=root.filter(m=>exp(m)>=0);if(ok.length)root=ok;
 end=start+total;let best=root[0];TT.clear();
 try{for(let d=2;d<=50;d+=2){let a=-Infinity,bm=best;
  for(const m of[best,...root.filter(x=>x!=best)]){set(m,c,1);let v;try{v=-search(3-c,d-1,-Infinity,-a,1)}finally{set(m,c,-1)}if(v>a){a=v;bm=m}}
  best=bm;if(Math.abs(a)>1e8)break}}catch(e){if(e!==0)throw e}
 return best}
const g=c.getContext("2d"),xy=i=>S/2+i*S;let S;
function draw(){S=1500/N;g.clearRect(0,0,1500,1500);g.strokeStyle="#5a4520";g.lineWidth=2;
 for(let i=0;i<N;i++){g.beginPath();g.moveTo(xy(0),xy(i));g.lineTo(xy(N-1),xy(i));g.moveTo(xy(i),xy(0));g.lineTo(xy(i),xy(N-1));g.stroke()}
 const dot=(p,r,col)=>{g.fillStyle=col;g.beginPath();g.arc(xy(p%N),xy(p/N|0),r,0,7);g.fill()};
 [(N>>1)*N+(N>>1)].forEach(p=>dot(p,6,"#5a4520"));
 B.forEach((v,p)=>v&&dot(p,S*.45,v==1?"#111":"#fafafa"));
 if(hist.length)dot(hist.at(-1),7,"#d32f2f");
 if(hint!=null&&!B[hint]){g.strokeStyle="#1565c0";g.lineWidth=S*.12;g.beginPath();g.arc(xy(hint%N),xy(hint/N|0),S*.4,0,7);g.stroke()}}
let paid=0,hint=null,purse={c:0,day:''};try{purse=JSON.parse(localStorage.getItem('lapfi-cram'))||purse}catch(e){}
if(!purse.r1&&purse.c>100)purse.c=100;purse.r1=1; // 한 번만 100크램으로 조정
function wallet(){const d=new Date().toLocaleDateString('sv');const u=lg.dataset.u;if(u=='lapfi')purse.c=9999999999;try{if(u&&u!='guest')localStorage.setItem('lapfi-cram:'+u,JSON.stringify(purse))}catch(e){}cr.textContent=`내 크램: ${purse.c} (출석 100크램, 승리 100크램)`;const done=purse.day>=d;const g0=lg.dataset.u=='guest';ab.disabled=g0||done;ab.textContent=g0?'손님은 크램을 못 받아요':done?'오늘 출석 완료':'출석하기 (+100크램)'}
function attend(){if(lg.dataset.u=='guest')return;const d=new Date().toLocaleDateString('sv');if(purse.day<d){purse.day=d;purse.c+=100}wallet()}
function enter(name){ex.style.display='none';gd.value=bd.value='';lg.dataset.u=name;purse={c:0,day:''};try{if(name!='guest')purse=JSON.parse(localStorage.getItem('lapfi-cram:'+name))||purse}catch(e){}if(name!='guest'&&!purse.start){purse.c+=100;purse.start=1}hint=null;q.textContent='';if(B)draw();wallet();who.textContent=name=='lapfi'?'개발자 lapfi':name=='guest'?'손님':name;lg.style.display='none';lpw.value='';lm.textContent='';try{sessionStorage.setItem('lapfi-user',name)}catch(e){}}
const users=()=>{try{return JSON.parse(localStorage.getItem('lapfi-accounts'))||{}}catch(e){return{}}};
const sha=async t=>[...new Uint8Array(await crypto.subtle.digest('SHA-256',new TextEncoder().encode(t)))].map(b=>b.toString(16).padStart(2,'0')).join('');
sb.onclick=async()=>{const id=lid.value.trim(),pw=lpw.value.normalize(),all=users();
 if(!/^[\w가-힣]{2,20}$/.test(id)||pw.length<4){lm.textContent='아이디는 2~20자, 비밀번호는 4자 이상으로 입력하세요.';return}
 if(['lapfi','guest'].includes(id.toLowerCase())||Object.hasOwn(all,id)){lm.textContent='이미 사용 중인 아이디예요.';return}
 if(ex.style.display=='none'){ex.style.display='flex';bd.max=new Date().toLocaleDateString('sv');lm.textContent='성별과 생일을 고른 뒤 계정 만들기를 한 번 더 누르세요.';return}
 if(!gd.value||!bd.value||bd.value>bd.max){lm.textContent='성별과 생일을 확인해 주세요.';return}
 try{all[id]=await sha(id+':'+pw);localStorage.setItem('lapfi-profile:'+id,JSON.stringify({gender:gd.value,birth:bd.value}));localStorage.setItem('lapfi-accounts',JSON.stringify(all));enter(id)}catch(e){lm.textContent='계정을 저장하지 못했어요.'}};
lb.onclick=async()=>{const id=lid.value.trim(),pw=lpw.value.normalize(),all=users();
 if(id=='lapfi'&&['이메랴','dlapfi'].includes(pw))enter('lapfi');else if(Object.hasOwn(all,id)&&all[id]==await sha(id+':'+pw))enter(id);else lm.textContent='아이디 또는 비밀번호가 틀렸어요.'};
lpw.onkeydown=e=>{if(e.key=='Enter'&&!e.isComposing)lb.onclick()};
gb.onclick=()=>enter('guest');
lo.onclick=()=>{lg.style.display='flex';try{sessionStorage.removeItem('lapfi-user')}catch(e){}};
try{const n=sessionStorage.getItem('lapfi-user');if(n)enter(n)}catch(e){}
ab.onclick=attend;
hb.onclick=()=>{wallet();if(over||busy||turn!=me){q.textContent="지금은 훈수 둘 때가 아니야.";return}if(hint!=null)return;if(purse.c<10){q.textContent="크램이 모자라. 출석하거나 이겨서 모아!";return}advise()};
wallet();
function advise(){if(over||busy||turn!=me)return;const id=game,h=hist.length;q.textContent="음, 잠깐만…";
 setTimeout(()=>{if(id!=game||h!=hist.length||busy||over||hint!=null)return;purse.c-=10;wallet();
  const win=fives(me),block=fives(3-me);hint=think(me,500);
  const where=`가로 ${hint%N+1}, 세로 ${(hint/N|0)+1}`;
  q.textContent=win.length?`야, ${where}! 두면 바로 이겨!`:block.length?`${where} 막아! 안 막으면 져.`:!h?"처음엔 가운데가 국룰이지.":`나라면 파란 동그라미(${where})에 둔다.`;
  draw()},80)}
function move(p){hint=null;q.textContent="";const col=turn;K.push(key(p,col));set(p,col,1);hist.push(p);turn=3-col;
 if(at[p].some(i=>C[col][i]==5)){over=true;s.textContent=col==me?"당신이 이겼습니다. Lapfi가 이 판을 기억했어요.":"Lapfi가 이겼습니다.";
  learn(col);if(col==me&&paid!=game&&lg.dataset.u!='guest'){paid=game;purse.c+=100;wallet();s.textContent+=" 100크램 획득!"}}
 else if(hist.length==M){over=true;s.textContent="무승부입니다."}
 draw()}
function ai(){if(over||turn==me)return;busy=true;s.textContent="Lapfi가 생각하는 중…";const id=game;
 setTimeout(()=>{if(id!=game)return;move(think(turn));busy=false;if(!over){s.textContent="당신 차례입니다.";}},60)}
function start(col){game++;me=col;reset();draw();c.style.width=N>19?N*24+"px":"100%";v.scrollLeft=(v.scrollWidth-v.clientWidth)/2;v.scrollTop=(v.scrollHeight-v.clientHeight)/2;s.textContent="당신 차례입니다.";q.textContent="";hint=null;draw();ai()}
c.onclick=e=>{if(over||busy||turn!=me)return;const r=c.getBoundingClientRect(),x=(e.clientX-r.left)/r.width*N|0,y=(e.clientY-r.top)/r.height*N|0,p=y*N+x;
 if(x>=N||y>=N||B[p])return;if(banned(p,me)){s.textContent="쌍삼 자리에는 둘 수 없습니다.";return}move(p);ai()};
b.onclick=()=>start(1);w.onclick=()=>start(2);
u.onclick=()=>{if(busy||!hist.some((_,i)=>i%2==me-1))return;do{const p=hist.pop();K.pop();turn=3-turn;set(p,turn,-1)}while(turn!=me);over=false;TT.clear();hint=null;q.textContent="";draw();s.textContent="당신 차례입니다."};
f.onclick=()=>{mem={};save();s.textContent="학습 기록을 지웠습니다."};
function learn(win){K.forEach((k,i)=>{if(i>=K.length-16)mem[k]=(mem[k]||0)+(i%2+1==win?1:-1)});save()}
/* 자가 대국: 엔진 상태를 잠시 바꿔 한 수씩 둔다 */
const snap=()=>[B,C,score,hash,hist,K,F,T,turn,over,busy],load=a=>{[B,C,score,hash,hist,K,F,T,turn,over,busy]=a};
let other=null,on=true,games=0,wins=[0,0,0];const zg=z.getContext('2d');
function practice(){
 if(on&&!busy&&!document.hidden){const mine=snap();let done=false;
  try{if(other)load(other);else reset();
   let p;if(hist.length<4){do{p=((N>>1)-2+Math.random()*5|0)*N+((N>>1)-2+Math.random()*5|0)}while(B[p])}else p=think(turn,200);
   const col=turn;K.push(key(p,col));set(p,col,1);hist.push(p);turn=3-col;
   const won=at[p].some(i=>C[col][i]==5);done=won||hist.length>=200;
   zg.clearRect(0,0,600,600);hist.forEach((q,i)=>{zg.fillStyle=i%2?'#fafafa':'#111';zg.beginPath();zg.arc((q%N+.5)*600/N,((q/N|0)+.5)*600/N,276/N,0,7);zg.fill()});
   if(done){games++;if(won){wins[col]++;learn(col)}}
   zs.textContent=`${games}판 완료 (흑 ${wins[1]}승, 백 ${wins[2]}승) · 기억한 수 ${Object.keys(mem).length}개`;
   other=done?null:snap();
  }finally{load(mine)}
  setTimeout(practice,done?2000:250);return}
 setTimeout(practice,500)}
za.onclick=()=>{on=!on;za.textContent=on?'연습 멈추기':'연습 시작'};
n.onchange=()=>{build(+n.value);other=null;zg.clearRect(0,0,600,600);start(me)};
n.value="15";start(1);practice();
</script>
<select id="ln" aria-label="Language" style="position:fixed;right:8px;top:calc(8px + env(safe-area-inset-top,0px));z-index:30"><option value="ko">한국어</option><option value="en">English</option><option value="zh">中文</option><option value="ja">日本語</option></select>
<script>
(()=>{
const T=`성별과 생일을 고른 뒤 계정 만들기를 한 번 더 누르세요.|Choose gender and birthday, then press Create account again.|请选择性别和生日，然后再按一次“创建账号”。|性別と誕生日を選んで、もう一度「アカウント作成」を押してください。
아이디는 2~20자, 비밀번호는 4자 이상으로 입력하세요.|ID: 2–20 characters. Password: 4 or more.|账号2~20个字符，密码至少4个字符。|IDは2～20文字、パスワードは4文字以上です。
성별과 생일을 확인해 주세요.|Please check gender and birthday.|请确认性别和生日。|性別と誕生日を確認してください。
아이디 또는 비밀번호가 틀렸어요.|Wrong ID or password.|账号或密码错误。|IDかパスワードが違います。
이미 사용 중인 아이디예요.|That ID is taken.|该账号已被使用。|そのIDは使われています。
계정을 저장하지 못했어요.|Could not save the account.|无法保存账号。|アカウントを保存できませんでした。
크램이 모자라. 출석하거나 이겨서 모아!|Not enough Cram. Check in or win!|克拉姆不够。签到或赢棋来攒吧！|クラムが足りない。出席か勝利で貯めて！
규칙: 다섯 개 이상 이으면 승리, 금지수 없음.|Rules: five or more in a row wins. No forbidden moves.|规则：连成五子以上获胜，无禁手。|ルール：5つ以上並べたら勝ち。禁じ手なし。
당신이 이겼습니다. Lapfi가 이 판을 기억했어요.|You win. Lapfi will remember this game.|你赢了。Lapfi记住了这一局。|あなたの勝ち。Lapfiはこの対局を覚えました。
지금은 훈수 둘 때가 아니야.|Not the time for a hint.|现在不是支招的时候。|今はアドバイスの時じゃないよ。
처음엔 가운데가 국룰이지.|Start in the center, of course.|第一手当然下中间。|最初は真ん中が定番だよ。
야, *! 두면 바로 이겨!|Hey, {1}! Play there and you win!|嘿，{1}！下这里就赢了！|ねえ、{1}！そこで勝ちだよ！
* 막아! 안 막으면 져.|Block {1}, or you lose.|快堵{1}！不堵就输了。|{1}を止めて！止めないと負けるよ。
나라면 파란 동그라미(*)에 둔다.|I'd play the blue circle ({1}).|要是我，就下蓝圈处（{1}）。|私なら青い丸（{1}）に打つ。
가로 *, 세로 #|column {1}, row {2}|第{1}列第{2}行|横{1}、縦{2}
#판 완료 (흑 #승, 백 #승) · 기억한 수 #개|{1} games (Black {2}, White {3}) · {4} moves remembered|已完成{1}局（黑胜{2}，白胜{3}）· 记住{4}手|{1}局終了（黒{2}勝、白{3}勝）・記憶した手{4}
내 크램: # (출석 100크램, 승리 100크램)|My Cram: {1} (check-in 100, win 100)|我的克拉姆：{1}（签到100，获胜100）|マイクラム：{1}（出席100、勝利100）
 100크램 획득!| +100 Cram!| 获得100克拉姆！| 100クラム獲得！
손님은 크램을 못 받아요|Guests can't earn Cram|游客无法获得克拉姆|ゲストはクラムをもらえません
출석하기 (+100크램)|Check in (+100 Cram)|签到（+100克拉姆）|出席する（+100クラム）
오늘 출석 완료|Checked in today|今日已签到|今日は出席済み
출석하기|Check in|签到|出席する
훈수 받기 (10크램)|Get a hint (10 Cram)|求支招（10克拉姆）|アドバイス（10クラム）
당신 차례입니다.|Your turn.|轮到你了。|あなたの番です。
Lapfi가 생각하는 중…|Lapfi is thinking…|Lapfi思考中…|Lapfiが考え中…
Lapfi가 이겼습니다.|Lapfi wins.|Lapfi赢了。|Lapfiの勝ちです。
무승부입니다.|Draw.|平局。|引き分けです。
음, 잠깐만…|Hmm, one sec…|嗯，等一下…|うーん、ちょっと待って…
학습 기록을 지웠습니다.|Learning data cleared.|学习记录已清除。|学習記録を消しました。
inqerd의 훈수|inqerd's hints|inqerd的支招|inqerdのアドバイス
Lapfi 혼자 연습|Lapfi self-practice|Lapfi自我练习|Lapfiの自主練習
연습 멈추기|Stop practice|停止练习|練習を止める
연습 시작|Start practice|开始练习|練習を始める
흑으로 새 게임|New game as Black|执黑新局|黒で新しい対局
백으로 새 게임|New game as White|执白新局|白で新しい対局
무르기|Undo|悔棋|待った
학습 지우기|Clear learning|清除学习|学習を消す
생각 #초|Think {1}s|思考{1}秒|思考{1}秒
Lapfi 로그인|Lapfi login|Lapfi登录|Lapfiログイン
로그인 화면|Login screen|登录界面|ログイン画面
로그인|Log in|登录|ログイン
계정 만들기|Create account|创建账号|アカウント作成
손님으로 하기|Play as guest|游客试玩|ゲストで遊ぶ
개발자 lapfi|Developer lapfi|开发者 lapfi|開発者 lapfi
손님|Guest|游客|ゲスト
아이디|ID|账号|ID
비밀번호|Password|密码|パスワード
밝히지 않음|Prefer not to say|不愿透露|回答しない
성별|Gender|性别|性別
생일|Birthday|生日|誕生日
선택|Select|请选择|選択
남성|Male|男|男性
여성|Female|女|女性`.split('\n').map(l=>{const[k,...v]=l.split('|');return[new RegExp(k.replace(/[.*+?^${}()|[\]\\]/g,'\\$&').replace(/\\\*/g,'(.+?)').replace(/#/g,'(\\d+)'),'g'),v]});
let lang='ko';try{lang=localStorage.getItem('lapfi-lang')||'ko'}catch(e){}
const i=()=>['en','zh','ja'].indexOf(lang);
const tr=t=>i()<0?t:T.reduce((a,[r,v])=>a.replace(r,(...m)=>v[i()].replace(/\{(\d)\}/g,(_,n)=>m[n])),t);
function text(n){if(n.parentNode.closest('script,style,#ln'))return;
 if(n.nodeValue!==n.out)n.ko=n.out&&n.nodeValue.startsWith(n.out)?n.ko+n.nodeValue.slice(n.out.length):n.nodeValue;
 const o=tr(n.ko);n.out=o;if(n.nodeValue!==o)n.nodeValue=o}
function walk(root){if(root.nodeType==3)return text(root);const w=document.createTreeWalker(root,4);let n;while(n=w.nextNode())text(n)}
function all(){walk(document.body);document.querySelectorAll('[placeholder]').forEach(e=>{e.dataset.ko??=e.placeholder;e.placeholder=tr(e.dataset.ko)});document.documentElement.lang=lang}
new MutationObserver(ms=>ms.forEach(m=>m.type=='characterData'?text(m.target):m.addedNodes.forEach(walk))).observe(document.body,{subtree:true,childList:true,characterData:true});
ln.value=lang;ln.onchange=()=>{lang=ln.value;try{localStorage.setItem('lapfi-lang',lang)}catch(e){}all()};all();
})();
</script>
</body>
</html>
