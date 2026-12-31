<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Hearth &amp; Trail | Local tourism in Karnataka</title>
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.9.4/leaflet.min.css">
<script src="https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.9.4/leaflet.min.js"></script>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Baloo+Tamma+2:wght@600;700&display=swap">
<style>
:root{--bg:#f2f5f4;--card:#fff;--alt:#e8eeec;--ink:#10231e;--mut:#55675f;--line:#d9e2df;--red:#b3122d;--yellow:#ffc60a;--link:#b3122d;color-scheme:light}
@media(prefers-color-scheme:dark){:root{--bg:#0d1715;--card:#16231f;--alt:#1d2d28;--ink:#eef5f2;--mut:#9fb3ab;--line:#2a3d37;--link:#ff8a98;color-scheme:dark}}
*{box-sizing:border-box;margin:0}
body{background:var(--bg);color:var(--ink);font:15px/1.5 system-ui,sans-serif;padding-bottom:84px}
a{color:inherit;text-decoration:none}
h1,h2,h3,header b{font-family:'Baloo Tamma 2',system-ui,sans-serif;line-height:1.2}
h1{font-size:30px}h2{font-size:23px;margin:18px 0 10px}h3{font-size:18px}
header{display:flex;justify-content:space-between;align-items:center;padding:8px 16px;background:var(--yellow);color:#10231e;border-bottom:5px solid var(--red)}
header b{font-size:22px}header span{background:var(--red);color:#fff;border-radius:99px;padding:2px 12px;font-weight:700}
#nav{position:fixed;z-index:1200;left:10px;right:10px;bottom:10px;max-width:520px;margin:auto;display:flex;gap:4px;background:#10231e;color:#cfe0da;border-radius:24px;padding:6px}
#nav a{flex:1;text-align:center;font-size:11px;font-weight:600;padding:5px 2px;border-radius:18px}
#nav i{display:block;font-style:normal;font-size:19px}
#nav a[aria-current]{background:var(--yellow);color:#10231e}
section,.page{padding:18px 16px;max-width:1100px;margin:auto}
input,select,textarea,button,.btn{font:inherit;padding:10px 14px;border:1px solid var(--line);border-radius:14px;background:var(--card);color:var(--ink);width:100%}
button,.btn{width:auto;background:var(--red);color:#fff;border:0;border-radius:99px;font-weight:700;cursor:pointer;display:inline-block}
button.ghost,.btn.ghost{background:transparent;color:var(--link);border:1.5px solid currentColor}
:focus-visible{outline:3px solid #2563eb;outline-offset:2px}
label{display:block;font-size:12px;font-weight:600}
form.stack{display:grid;gap:10px;align-content:start}
.bar{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:10px}
.grid{display:grid;gap:14px;grid-template-columns:repeat(auto-fill,minmax(min(320px,100%),1fr))}
.box{background:var(--card);border:1px solid var(--line);border-radius:20px;padding:16px}
.card{display:grid;grid-template-columns:112px minmax(0,1fr);padding:0;overflow:hidden}
.card>a,.card .pic{display:block;height:100%;aspect-ratio:auto;border-radius:0}
.card .in{padding:12px}.card button{padding:0 12px}
.pic{display:block;aspect-ratio:4/3;background:linear-gradient(135deg,#ffc60a,#b3122d);overflow:hidden;border-radius:16px}
.pic img{width:100%;height:100%;object-fit:cover}
.grid:has(>.pic){display:flex;overflow-x:auto;scroll-snap-type:x mandatory}
.grid>.pic{flex:0 0 85%;max-width:420px;scroll-snap-align:start}
.row{display:flex;flex-wrap:wrap;gap:8px;align-items:center;justify-content:space-between}
.mut{color:var(--mut);font-size:13px}
.tag{font-size:12px;font-weight:600;background:var(--alt);border-radius:99px;padding:3px 10px}
.two{display:grid;gap:20px;grid-template-columns:repeat(auto-fit,minmax(min(290px,100%),1fr))}
.cal{display:grid;grid-template-columns:repeat(7,1fr);gap:4px;text-align:center;font-size:12px;margin:8px 0 20px}
.cal span{padding:6px 0;border-radius:99px;background:#2f8a6533}.cal .no{background:#b3122d55;text-decoration:line-through}
.chart{display:flex;gap:12px;align-items:end;height:160px}.chart div{flex:1;text-align:center;font-size:12px}.chart i{display:block;background:var(--red);border-radius:8px 8px 0 0}
dialog{margin:auto;background:var(--card);color:var(--ink);border:0;border-radius:24px;padding:22px;max-width:360px;width:92%}
#toast{position:fixed;bottom:92px;left:50%;transform:translateX(-50%);background:#000;color:#fff;padding:10px 18px;border-radius:99px;z-index:1300}#toast:empty{display:none}
footer{padding:20px 16px;color:var(--mut);font-size:13px;text-align:center}
.browse{display:grid;gap:16px}.browse>*{min-width:0}.browse .bar{grid-template-columns:1fr 1fr;margin-top:8px}summary{cursor:pointer;font-weight:700}
#map{height:50vh;min-height:300px;position:relative;z-index:0;background:var(--alt)}
.sheet{position:relative;z-index:1;margin-top:-24px;background:var(--bg);border-radius:24px 24px 0 0;padding:16px}
.loc{display:grid;gap:10px;border:2px solid var(--yellow)}.loc .row{justify-content:flex-start}
.find{display:flex;gap:8px;margin:14px 0 10px}
.chips{display:flex;gap:8px;overflow-x:auto;padding-bottom:4px}
.chips>*{flex:none}
.chips button{background:var(--card);color:var(--ink);border:1px solid var(--line);padding:5px 14px}
.chips button[aria-pressed=true]{background:#10231e;color:var(--yellow)}
.swipe{display:flex;gap:12px;overflow-x:auto;scroll-snap-type:x mandatory;padding-bottom:6px}
.swipe>a{flex:0 0 72%;max-width:250px;scroll-snap-align:start;background:var(--card);border:1px solid var(--line);border-radius:20px;overflow:hidden}
.swipe .pic{border-radius:0}.swipe div{padding:10px 12px}
.km{display:inline-block;background:var(--yellow);color:#10231e;border-radius:99px;padding:1px 9px;font-weight:700;font-size:12px}
.fest{display:flex;gap:14px;align-items:center;margin-bottom:10px}.fest b{flex:0 0 66px;text-align:center;color:var(--link)}
.leaflet-popup-content{color:#10231e}.leaflet-popup-content a{color:#b3122d;text-decoration:underline}
@media(min-width:900px){
.home{display:grid;grid-template-columns:420px 1fr;align-items:start}
.sheet{grid-column:1;grid-row:1;margin:0;border-radius:0}
.mapwrap{grid-column:2;grid-row:1;position:sticky;top:0}#map{height:100vh}
.swipe{display:grid;grid-template-columns:1fr 1fr;overflow:visible}
[data-f=book]{position:sticky;top:16px;align-self:start}
}
.gallery{display:grid;gap:8px;grid-template-columns:1fr 1fr;margin-bottom:14px}.gallery>.pic:first-child{grid-column:1/-1;aspect-ratio:16/9}
.hotel{display:grid;gap:16px;grid-template-columns:minmax(0,1fr)}
.hsec{margin:0 0 14px;max-width:none;scroll-margin-top:12px}.hsec h2{margin-top:0}
.amen{display:flex;flex-wrap:wrap;gap:8px;margin-top:10px}.room{padding:10px 0;border-top:1px solid var(--line)}ul{padding-left:20px}
@media(min-width:900px){.gallery{grid-template-columns:2fr 1fr;grid-template-rows:170px 170px}.gallery>.pic{aspect-ratio:auto}.gallery>.pic:first-child{grid-column:1;grid-row:span 2;aspect-ratio:auto}.hotel{grid-template-columns:minmax(0,1fr) 340px;align-items:start}}
.pic{position:relative}.pic::before{content:attr(data-i);position:absolute;inset:0;display:grid;place-items:center;font-size:40px}.pic img{position:relative;display:block}
.rimg{width:100%;height:160px;object-fit:cover;border-radius:14px}
.pic{background:url("data:image/svg+xml,%3Csvg%20xmlns%3D%27http%3A//www.w3.org/2000/svg%27%20viewBox%3D%270%200%20400%20300%27%20preserveAspectRatio%3D%27xMidYMid%20slice%27%3E%3ClinearGradient%20id%3D%27s%27%20x2%3D%270%27%20y2%3D%271%27%3E%3Cstop%20stop-color%3D%27%232b4c7e%27/%3E%3Cstop%20offset%3D%27.55%27%20stop-color%3D%27%23f08a4b%27/%3E%3Cstop%20offset%3D%271%27%20stop-color%3D%27%23ffd27a%27/%3E%3C/linearGradient%3E%3Crect%20width%3D%27400%27%20height%3D%27300%27%20fill%3D%27url%28%23s%29%27/%3E%3Ccircle%20cx%3D%27265%27%20cy%3D%27140%27%20r%3D%2736%27%20fill%3D%27%23ffe9a8%27/%3E%3Cpath%20d%3D%27M0%20190L80%20120L150%20185L230%20135L320%20200L400%20150V300H0Z%27%20fill%3D%27%235b6e8c%27/%3E%3Cpath%20d%3D%27M0%20230L110%20165L200%20235L290%20190L400%20240V300H0Z%27%20fill%3D%27%232f5d50%27/%3E%3Cpath%20d%3D%27M0%20265Q120%20220%20230%20268T400%20255V300H0Z%27%20fill%3D%27%23173b31%27/%3E%3C/svg%3E") center/cover}.pic::before{content:none}.grid>.pic:only-child{flex-basis:100%;max-width:none;max-height:360px}
</style>
</head>
<body>
<header><b>Hearth &amp; Trail</b><span>ಕರ್ನಾಟಕ</span></header>
<nav id="nav"></nav>
<main id="app"></main>
<footer><b>Hearth &amp; Trail</b><p>Community-first local tourism across Karnataka. Demo Payment mode: no money is charged. Photos: Unsplash and Wikipedia.</p></footer>
<dialog id="dlg"></dialog>
<div id="toast" role="status"></div>
<script>
const CATS=['Homestay','Guide','Cultural Experience','Local Business'];
const KW=['hotel,room','forest,trail','mexican,food','pottery,craft'];
const today=new Date().toLocaleDateString('en-CA');
const add=(d,n)=>{const x=new Date(d+'T00:00:00Z');x.setUTCDate(x.getUTCDate()+n);return x.toISOString().slice(0,10)};
const $=s=>document.querySelector(s);
const esc=s=>String(s??'').replace(/[&<>"']/g,c=>'&#'+c.charCodeAt(0)+';');

function seed(){
 const users=['Admin:admin:admin','Lakshmi Gowda:lakshmi:provider','Manjunath Hegde:manju:provider','Farah Khan:farah:provider','Ana:ana:tourist','Ben:ben:tourist','Carla:carla:tourist','Dev:dev:tourist','Emi:emi:tourist'].map((s,i)=>{const[name,e,role]=s.split(':');return{id:i+1,name,email:e+'@demo.com',pass:'demo123',role,off:false}});
 const listings=`Coffee Estate Homestay|Kodagu (Coorg)|3200|4|Rooms inside a working coffee and pepper estate.|Breakfast, Kannada, English|coffee,plantation
Heritage Courtyard Home|Mysuru|2400|3|A family home with a courtyard near Mysuru Palace.|Breakfast, Wi-Fi|mysore
Hillside Cottage Stay|Chikkamagaluru|2800|5|Quiet cottage with views of the coffee hills.|Parking, Campfire|chikmagalur
Paddy Field Village Stay|Hampi|1800|4|Simple rooms among paddy fields near the river.|Meals, Kannada, Hindi|paddy
Hampi Ruins Walking Tour|Hampi|800|10|Virupaksha Temple, the stone chariot and the royal enclosure.|Kannada, English, Hindi|hampi
Mullayanagiri Sunrise Trek|Chikkamagaluru|900|8|Morning climb up the highest peak in Karnataka.|Kannada, English|mountain,trek
Badami Cave Temples Walk|Badami|700|10|Rock-cut cave temples above Agastya lake.|Kannada, English|badami
Gokarna Beach Trail|Gokarna|600|8|Cliff walk linking Kudle and Om beaches.|Hindi, English|gokarna,beach
Mysore Pak and Thali Class|Mysuru|1200|8|Cook a Karnataka meal and finish with Mysore pak.|Meals, English|indian,food
Channapatna Toy Workshop|Channapatna|650|6|See lacquered wooden toys made and paint your own.|Materials, Kannada|wooden,toys
Coorg Coffee Tasting|Kodagu (Coorg)|500|12|Follow the bean from bush to cup.|Tasting, English|coffee,beans
Udupi Food Trail|Udupi|450|10|Temple town walk with classic Udupi dishes.|Meals, Kannada|dosa
Mysore Silk Weaving Visit|Mysuru|300|10|See silk sarees woven and buy direct.|Shop, English|silk,saree
Bidriware Artisan Studio|Bidar|400|8|Silver inlay metal craft in a family workshop.|Materials, Shop|handicraft
Ilkal Saree Weavers|Ilkal|200|10|Meet handloom weavers and shop at the source.|Shop, Kannada|handloom
Coorg Spice Shop|Kodagu (Coorg)|150|6|Choose and pack your own pepper and cardamom.|Shop, Kannada|spices`.split('\n').map((s,i)=>{const[title,loc,price,max,desc,tags,kw]=s.split('|');return{id:i+1,cat:CATS[i/4|0],title,loc,price:+price,max:+max,desc,tags,kw,pid:2+i%3,status:i==15?'pending':'approved',blocked:[],img:''}});
 const bookings=[],reviews=[];
 [[1,5,5,'Warm family and fresh filter coffee every morning.'],[5,6,5,'Our guide brought every ruin to life.'],[9,7,5,'Best meal of the trip.'],[10,8,4,'Lovely, patient teachers.'],[2,9,4,'Great location.'],[11,5,4,'Generous tasting.']].forEach(([lid,uid,stars,text],i)=>{const from=add(today,-20-i);bookings.push({id:i+1,lid,uid,from,to:add(from,1),guests:1,total:listings[lid-1].price,status:'completed'});reviews.push({lid,uid,bid:i+1,stars,text})});
 bookings.push({id:7,lid:1,uid:6,from:add(today,4),to:add(today,7),guests:2,total:9600,status:'confirmed'},{id:8,lid:5,uid:5,from:add(today,6),to:add(today,7),guests:2,total:1600,status:'pending'});
 return{users,listings,bookings,reviews,favs:[],session:0};
}
let db;try{db=JSON.parse(localStorage.ht2)}catch{}
db=db||seed();
const save=()=>{try{localStorage.ht2=JSON.stringify(db)}catch{}};
/* Room types used by every stay: price multiplier and guest limit */
const ROOMS={Standard:{x:1,cap:2,note:'Comfortable and simple'},Deluxe:{x:1.35,cap:3,note:'More space'},Family:{x:1.8,cap:6,note:'For families and groups'}};
const cap=(l,r)=>Math.min(l.max,ROOMS[r].cap);
const price=(l,r)=>Math.round(l.price*(ROOMS[r]?.x||1));
/* Sample hotels, added once, including to data already saved in the browser */
if(!db.hotels){
 'Gokarna Shore Inn|Gokarna|2100|4|Airy rooms a short walk from the beach.|Wi-Fi, Breakfast, Parking~Badami Rock View Hotel|Badami|1900|4|Stay close to the cave temples.|Parking, Restaurant, Hot water~Udupi Temple Lodge|Udupi|1500|3|Clean rooms in the temple town.|Wi-Fi, Veg meals~Bidar Fort Residency|Bidar|1700|4|A calm base for exploring the fort.|Parking, Breakfast'.split('~').forEach(h=>{
  const[title,loc,p,max,desc,tags]=h.split('|');
  db.listings.push({id:db.listings.length+1,cat:CATS[0],title,loc,price:+p,max:+max,desc,tags,kw:'hotel,room',pid:2,status:'approved',blocked:[],img:''});
 });
 db.hotels=1;
}
const me=()=>db.users.find(u=>u.id===db.session);
const L=id=>db.listings.find(l=>l.id===id);
const U=id=>db.users.find(u=>u.id===id);
const unit=l=>l.cat===CATS[0]?'night':'person';
const rating=id=>{const r=db.reviews.filter(x=>x.lid===id);return{n:r.length,avg:r.length?r.reduce((s,x)=>s+x.stars,0)/r.length:0}};
const stars=id=>{const r=rating(id);return r.n?`★ ${r.avg.toFixed(1)} (${r.n})`:'New'};
let timer;const toast=m=>{$('#toast').textContent=m;clearTimeout(timer);timer=setTimeout(()=>$('#toast').textContent='',3000)};

/* One availability rule, used by search, calendar and booking */
function check(l,from,to,g,room){
 if(!from||from<today)return'Pick a date from today onward.';
 const stay=l.cat===CATS[0];
 if(stay&&(!to||to<=from))return'Check-out must be after check-in.';
 if(stay&&to>add(from,30))return'The longest stay is 30 nights.';
 if(!(Number.isInteger(g)&&g>=1&&g<=l.max))return`Guests must be between 1 and ${l.max}.`;
 const live=db.bookings.filter(b=>b.lid===l.id&&!['cancelled','rejected'].includes(b.status));
 if(stay)return l.blocked.some(d=>d>=from&&d<to)||live.some(b=>(!room||!b.room||b.room===room)&&from<b.to&&b.from<to)?'Those dates are already taken.':'';
 if(l.blocked.includes(from))return'The host is not available that day.';
 const left=l.max-live.filter(b=>b.from===from).reduce((s,b)=>s+b.guests,0);
 return g>left?`Only ${left} spots left that day.`:'';
}
/* Free Unsplash photos: 8 resort views and 6 rooms */
const shot=id=>`https://images.unsplash.com/photo-${id}?auto=format&fit=crop&w=800&q=70`;
const OUTSIDE='1520250497591-112f2f40a3f4 1566073771259-6a8506099945 1549294413-26f195200c16 1540541338287-41700207dee6 1445019980597-93fa8acb246c 1610641818989-c2051b5e2cfd 1614506660579-c6c478e2f349 1602002418816-5c0aeef426aa'.split(' ');
const ROOMPICS='1611892440504-42a792e24d32 1582719478250-c89cae4dc85b 1689729738817-fb1f4256769d 1689729739836-7fcc2c84d788 1668435528344-b70cedd6df88 1662385930165-49ebaa03b152'.split(' ');
const ICON=['🏨','🧭','🍲','🛍️'];
const WIKI={'Hampi Ruins Walking Tour':'Hampi','Mullayanagiri Sunrise Trek':'Mullayanagiri','Badami Cave Temples Walk':'Badami cave temples','Gokarna Beach Trail':'Gokarna, Karnataka','Mysore Pak and Thali Class':'Mysore pak','Channapatna Toy Workshop':'Channapatna toys','Coorg Coffee Tasting':'Coffee bean','Udupi Food Trail':'Udupi cuisine','Mysore Silk Weaving Visit':'Mysore silk','Bidriware Artisan Studio':'Bidriware','Ilkal Saree Weavers':'Ilkal saree','Coorg Spice Shop':'Black pepper'};
const wiki={};
const pic=(l,n=0)=>{
 const k=Math.max(0,db.listings.filter(x=>x.cat===CATS[0]).indexOf(l));
 const w=WIKI[l.title]||'';
 const src=!n&&l.img||(l.cat===CATS[0]?shot(n?ROOMPICS[(k+n*3)%ROOMPICS.length]:OUTSIDE[k%OUTSIDE.length]):wiki[w]);
 return`<span class="pic" data-w="${esc(w)}">${src?`<img loading="lazy" alt="${esc(l.title)}" src="${esc(src)}" onerror="this.remove()">`:''}</span>`;
};
const card=l=>`<article class="box card"><a href="#item/${l.id}">${pic(l)}</a><div class="in"><div class="row mut"><span>📍 ${esc(l.loc)}</span><b>${stars(l.id)}</b></div><h3><a href="#item/${l.id}">${esc(l.title)}</a></h3><p class="mut">${esc(l.desc)}</p><div class="row"><span class="tag">${l.cat}</span><b>₹${l.price} / ${unit(l)}</b><button class="ghost" data-a="fav" data-id="${l.id}" aria-label="Save to wishlist">${db.favs.includes(db.session+':'+l.id)?'♥':'♡'}</button></div></div></article>`;
const grid=(a,empty)=>a.length?`<div class="grid">${a.map(card).join('')}</div>`:`<p class="box">${empty}</p>`;
const opts=(a,v,all)=>(all?`<option value="">${all}</option>`:'')+a.map(x=>`<option ${x===v?'selected':''}>${esc(x)}</option>`).join('');
const locs=()=>[...new Set(db.listings.map(l=>l.loc))];
const field=(label,name,val='',type='text',extra='required')=>`<label>${label}<input name="${name}" type="${type}" value="${esc(val)}" ${extra}></label>`;
const approved=()=>db.listings.filter(l=>l.status==='approved');

/* Page template for every hotel and homestay */
function hotelPage(l){
 const revs=db.reviews.filter(r=>r.lid===l.id),d=pos&&GEO[l.loc]?fmt(km(pos.at,GEO[l.loc])):null,where=l.address||l.loc+', Karnataka';
 const sec=(k,t,body)=>`<section class="box hsec" id="h-${k}"><h2>${t}</h2>${body}</section>`;
 return`<div class="page"><div class="gallery">${[0,1,2].map(n=>pic(l,n)).join('')}</div>
<h1>${esc(l.title)}</h1><p class="mut">📍 ${esc(l.loc)}${d?`, ${d} km from you`:''} · ${stars(l.id)} · Hosted by ${esc(U(l.pid).name)}</p>
<div class="chips" style="margin:12px 0">${[['about','Overview'],['rooms','Rooms'],['rules','Rules'],['where','Location'],['reviews','Reviews'],['book','Book']].map(([k,t])=>`<button data-a="jump" data-s="h-${k}">${t}</button>`).join('')}</div>
<div class="hotel"><div>
${sec('about','Overview',`<p>${esc(l.desc)}</p><div class="amen">${l.tags.split(',').filter(Boolean).map(t=>`<span class="tag">✓ ${esc(t.trim())}</span>`).join('')}</div>`)}
${sec('rooms','Rooms',Object.entries(ROOMS).map(([n,o],i)=>`<div class="room row"><img class="rimg" loading="lazy" alt="${n} room" src="${shot(ROOMPICS[(l.id+i)%ROOMPICS.length])}" onerror="this.remove()"><div><h3>${n}</h3><p class="mut">${o.note}, up to ${cap(l,n)} guests</p></div><div><b>₹${price(l,n)}</b> <span class="mut">/ night</span> <button data-a="room" data-s="${n}">Choose</button></div></div>`).join(''))}
${sec('rules','Stay rules',`<p>Check-in ${esc(l.checkin||'12:00')}, check-out ${esc(l.checkout||'11:00')}</p><ul>${(l.rules||'Carry a photo ID;No smoking indoors;Quiet after 10 PM').split(';').map(x=>`<li>${esc(x.trim())}</li>`).join('')}</ul>`)}
${sec('where','Location',`<p>${esc(where)}</p><a class="btn" target="_blank" rel="noopener" href="https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(where)}">Get directions</a>`)}
${sec('reviews','Reviews',revs.map(r=>`<p><b>${'★'.repeat(r.stars)}</b> ${esc(r.text)} <span class="mut">${esc(U(r.uid).name)}</span></p>`).join('')||'<p class="mut">No reviews yet.</p>')}
</div><form class="stack box" data-f="book" data-id="${l.id}" id="h-book"><h3>Book your stay</h3><label>Room<select name="room">${opts(Object.keys(ROOMS),'Standard')}</select></label>${field('Check-in','from','','date',`required min="${today}"`)}${field('Check-out','to','','date',`required min="${add(today,1)}"`)}${field('Guests','guests',1,'number',`min="1" max="${l.max}" required`)}<button>Book now</button></form></div></div>`;
}

const views={
hotels(_,q){
 const town=q.get('loc')||'',stays=approved().filter(l=>l.cat===CATS[0]);
 return`<div class="page"><h2>Hotels and homestays</h2><div class="chips" style="margin-bottom:14px">${['',...new Set(stays.map(l=>l.loc))].map(t=>`<a class="tag" href="#hotels${t?'?loc='+encodeURIComponent(t):''}">${esc(t||'All towns')}</a>`).join('')}</div>${grid(stays.filter(l=>!town||l.loc===town),'No stays here yet.')}</div>`},

home(){return`<div class="home"><div class="mapwrap"><div id="map" aria-label="Map of Karnataka"></div></div><div class="sheet">
<div class="box loc"><div><h3 id="where"></h3><p class="mut" id="geo" role="status"></p></div><div class="row"><button data-a="live" id="live">Show my location</button><button class="ghost" data-a="recenter">Center on me</button></div></div>
<form class="find" data-f="search"><input name="q" type="search" placeholder="Search stays, treks, food" aria-label="Search"><button>Search</button></form>
<div class="chips">${['',...CATS].map(c=>`<button data-a="cat" data-s="${c}">${c||'All'}</button>`).join('')}</div>
<h2 id="listhead">Places in Karnataka</h2><div id="near" class="swipe"></div>
<h2>Destinations</h2><div class="chips">${locs().map(x=>`<a class="tag" href="#browse?loc=${encodeURIComponent(x)}">${esc(x)}</a>`).join('')}</div>
<h2>Festivals</h2>${[['Mysuru Dasara','Sep or Oct','Illuminated palace and the Jumboo Savari procession.'],['Hampi Utsav','Dates vary','Music and dance among the Vijayanagara ruins.'],['Kambala','Nov to Mar','Buffalo races through flooded fields on the coast.']].map(e=>`<div class="box fest"><b>${e[1]}</b><div><h3>${e[0]}</h3><p class="mut">${e[2]}</p></div></div>`).join('')}</div></div>`},

browse(_,q){
 const g=k=>q.get(k)||'';
 let a=approved().filter(l=>(!g('q')||(l.title+l.desc+l.tags).toLowerCase().includes(g('q').toLowerCase()))&&(!g('cat')||l.cat===g('cat'))&&(!g('loc')||l.loc===g('loc'))&&(!g('min')||l.price>=+g('min'))&&(!g('price')||l.price<=+g('price'))&&rating(l.id).avg>=+g('rate')&&(!g('date')||!check(l,g('date'),add(g('date'),1),1)));
 const s=g('sort');a.sort((x,y)=>s==='low'?x.price-y.price:s==='high'?y.price-x.price:s==='new'?y.id-x.id:rating(y.id).avg-rating(x.id).avg);
 const pages=Math.max(1,Math.ceil(a.length/6)),p=Math.min(pages,Math.max(1,+g('p')||1));
 const link=n=>{const c=new URLSearchParams(q);c.set('p',n);return'#browse?'+c};
 return`<div class="page"><h2>${a.length} places to discover</h2><div class="browse"><details ${matchMedia('(min-width:900px)').matches?'open':''}><summary>Filters</summary><form class="bar box" data-f="search">${field('Keyword','q',g('q'),'search','')}<label>Category<select name="cat">${opts(CATS,g('cat'),'All')}</select></label><label>Location<select name="loc">${opts(locs(),g('loc'),'Anywhere')}</select></label>${field('Date','date',g('date'),'date',`min="${today}"`)}${field('Min price ₹','min',g('min'),'number','min="0"')}${field('Max price ₹','price',g('price'),'number','min="0"')}<label>Rating<select name="rate"><option value="">Any</option>${[3,4,5].map(n=>`<option value="${n}" ${g('rate')==n?'selected':''}>${n}+ stars</option>`).join('')}</select></label><label>Sort<select name="sort">${[['','Top rated'],['low','Price: low'],['high','Price: high'],['new','Newest']].map(([v,t])=>`<option value="${v}" ${s===v?'selected':''}>${t}</option>`).join('')}</select></label><button>Apply filters</button></form></details><div>${grid(a.slice((p-1)*6,p*6),'Nothing matches. <a href="#browse">Clear all filters</a>.')}<p class="row" style="justify-content:center;margin-top:20px">${p>1?`<a class="btn ghost" href="${link(p-1)}">Previous</a>`:''}Page ${p} of ${pages}${p<pages?`<a class="btn ghost" href="${link(p+1)}">Next</a>`:''}</p></div></div></div>`},

item(id){
 const l=L(+id),u=me();
 if(!l||(l.status!=='approved'&&u?.role!=='admin'&&u?.id!==l.pid))return views.missing();
 const stay=l.cat===CATS[0];
 if(stay)return hotelPage(l);
 return`<div class="page"><h1>${esc(l.title)}</h1><p class="mut">📍 ${esc(l.loc)} · ${stars(l.id)} · Hosted by ${esc(U(l.pid).name)} · <a target="_blank" rel="noopener" href="https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(l.loc+', Karnataka')}"><u>Open map</u></a></p>
<div class="grid" style="margin:16px 0">${pic(l)}</div><div class="two"><div><p>${esc(l.desc)}</p><p class="mut">${esc(l.tags)} · up to ${l.max} guests</p><h3 style="margin-top:18px">Next 28 days (struck out = full)</h3><div class="cal">${Array.from({length:28},(_,i)=>{const d=add(today,i);return`<span class="${check(l,d,add(d,1),1)?'no':''}" title="${d}">${+d.slice(8)}</span>`}).join('')}</div><h3>Reviews</h3>${db.reviews.filter(r=>r.lid===l.id).map(r=>`<p><b>${'★'.repeat(r.stars)}</b> ${esc(r.text)} <span class="mut">${esc(U(r.uid).name)}</span></p>`).join('')||'<p class="mut">No reviews yet.</p>'}</div>
<form class="stack box" data-f="book" data-id="${l.id}"><h3>₹${l.price} / ${unit(l)}</h3>${field(stay?'Check-in':'Date','from','','date',`required min="${today}"`)}${stay?field('Check-out','to','','date',`required min="${add(today,1)}"`):''}${field('Guests','guests',1,'number',`min="1" max="${l.max}" required`)}<button>Book now</button></form></div></div>`},

account(){
 const u=me();
 if(u)return`<div class="page"><form class="stack box" data-f="profile" style="max-width:420px"><h2>Your profile</h2><p class="mut">${esc(u.email)} · ${u.role}</p>${field('Name','name',u.name)}<button>Save profile</button><button type="button" class="ghost" data-a="logout">Log out</button></form></div>`;
 return`<div class="page two"><form class="stack box" data-f="login"><h2>Log in</h2>${field('Email','email','','email')}${field('Password','pass','','password')}<button>Log in</button><p class="mut">Demo password <b>demo123</b>: ana@demo.com (tourist), lakshmi@demo.com (provider), admin@demo.com (admin)</p></form><form class="stack box" data-f="register"><h2>Join free</h2>${field('Name','name')}${field('Email','email','','email')}${field('Password (6+ characters)','pass','','password','required minlength="6"')}<label>I am a<select name="role"><option value="tourist">Tourist</option><option value="provider">Provider</option></select></label><button>Create account</button></form></div>`},

bookings(){
 const a=db.bookings.filter(b=>b.uid===db.session).reverse();
 return`<div class="page"><h2>My bookings</h2>${a.map(b=>`<div class="box" style="margin-bottom:12px"><div class="row"><h3><a href="#item/${b.lid}">${esc(L(b.lid).title)}</a></h3><span class="tag">${b.status}</span></div><p class="mut">Ref HT-${b.id} · ${b.from}${L(b.lid).cat===CATS[0]?' to '+b.to:''} · ${b.guests} guest(s)${b.room?' · '+b.room+' room':''} · ₹${b.total}</p>${['pending','confirmed'].includes(b.status)?`<button class="ghost" data-a="status" data-s="cancelled" data-id="${b.id}">Cancel booking</button>`:''}${b.status==='completed'&&!db.reviews.some(r=>r.bid===b.id)?`<form class="row" data-f="review" data-id="${b.id}"><select name="stars" style="width:auto" aria-label="Stars">${[5,4,3,2,1].map(n=>`<option>${n}</option>`).join('')}</select><input name="text" required maxlength="300" placeholder="How was it?" style="flex:1"><button>Post review</button></form>`:''}</div>`).join('')||'<p class="box">No bookings yet. <a href="#browse"><u>Find an experience</u></a>.</p>'}</div>`},

saved(){return`<div class="page"><h2>Wishlist</h2>${grid(approved().filter(l=>db.favs.includes(db.session+':'+l.id)),'Tap ♡ on a listing to save it here.')}</div>`},

provider(){
 const mine=db.listings.filter(l=>l.pid===db.session),a=db.bookings.filter(b=>L(b.lid).pid===db.session).reverse();
 const btn=(b,s,t)=>`<button data-a="status" data-s="${s}" data-id="${b.id}">${t}</button>`;
 return`<div class="page"><div class="row"><h2>Provider dashboard</h2><a class="btn" href="#edit/0">Add listing</a></div><p class="box">Earnings from confirmed and completed bookings: <b>₹${a.filter(b=>['confirmed','completed'].includes(b.status)).reduce((s,b)=>s+b.total,0)}</b></p><h3 style="margin:18px 0 8px">Incoming bookings</h3>${a.map(b=>`<div class="box row" style="margin-bottom:8px"><span>${esc(L(b.lid).title)}<br><span class="mut">${esc(U(b.uid).name)} · ${b.from} · ${b.guests} guest(s) · ₹${b.total}</span></span><span class="tag">${b.status}</span><span>${b.status==='pending'?btn(b,'confirmed','Accept')+' '+btn(b,'rejected','Reject'):b.status==='confirmed'?btn(b,'completed','Mark completed (demo)'):''}</span></div>`).join('')||'<p class="mut">No bookings yet.</p>'}<h3 style="margin:18px 0 8px">Your listings</h3>${mine.map(l=>`<div class="box row" style="margin-bottom:8px"><a href="#item/${l.id}">${esc(l.title)}</a><span class="tag">${l.status}</span><a class="btn ghost" href="#edit/${l.id}">Edit</a></div>`).join('')||'<p class="mut">Add your first listing.</p>'}</div>`},

edit(id){
 const l=+id?L(+id):{title:'',loc:'',price:1000,max:4,desc:'',tags:'',img:'',blocked:[],cat:CATS[0]};
 if(!l||(+id&&l.pid!==db.session))return views.missing();
 return`<div class="page"><form class="stack box" data-f="listing" data-id="${+id}" style="max-width:600px"><h2>${+id?'Edit':'Add'} listing</h2>${field('Title','title',l.title)}<label>Category<select name="cat">${opts(CATS,l.cat)}</select></label>${field('Location','loc',l.loc)}${field('Price (₹)','price',l.price,'number','min="1" required')}${field('Maximum guests','max',l.max,'number','min="1" max="50" required')}<label>Description<textarea name="desc" required>${esc(l.desc)}</textarea></label>${field('Amenities or languages','tags',l.tags)}<p class="mut">For hotels and homestays (optional)</p>${field('Check-in time','checkin',l.checkin||'12:00','time','')}${field('Check-out time','checkout',l.checkout||'11:00','time','')}${field('Address','address',l.address,'text','')}${field('House rules (separate with ;)','rules',l.rules,'text','')}${field('Image URL (optional)','img',l.img,'url','')}${field('Blocked dates (YYYY-MM-DD, comma separated)','blocked',l.blocked.join(', '),'text','')}<button>Save listing</button></form></div>`},

admin(){
 const paid=db.bookings.filter(b=>['confirmed','completed'].includes(b.status)),n=CATS.map(c=>db.bookings.filter(b=>L(b.lid).cat===c).length),top=Math.max(1,...n);
 return`<div class="page"><h2>Admin dashboard</h2><div class="grid">${[['Users',db.users.length],['Bookings',db.bookings.length],['Booking value','₹'+paid.reduce((s,b)=>s+b.total,0)]].map(x=>`<div class="box">${x[0]}<h2>${x[1]}</h2></div>`).join('')}</div><h3 style="margin:20px 0 8px">Bookings by category</h3><div class="chart box">${CATS.map((c,i)=>`<div>${n[i]}<i style="height:${n[i]/top*90}px"></i>${c}</div>`).join('')}</div><h3 style="margin:20px 0 8px">Pending approvals</h3>${db.listings.filter(l=>l.status==='pending').map(l=>`<div class="box row"><a href="#item/${l.id}">${esc(l.title)}</a><span><button data-a="approve" data-s="approved" data-id="${l.id}">Approve</button> <button class="ghost" data-a="approve" data-s="rejected" data-id="${l.id}">Reject</button></span></div>`).join('')||'<p class="mut">Nothing is waiting.</p>'}<h3 style="margin:20px 0 8px">Users</h3>${db.users.map(u=>`<div class="box row"><span>${esc(u.name)} <span class="mut">${esc(u.email)} · ${u.role}</span></span>${u.role==='admin'?'':`<button class="ghost" data-a="toggle" data-id="${u.id}">${u.off?'Enable':'Disable'}</button>`}</div>`).join('')}</div>`},

missing(){return`<div class="page"><h1>404: page not found</h1><p><a href="#home"><u>Back to Discover</u></a></p></div>`}
};

/* Live location, Karnataka only */
const KA=[[18.435,77.337],[18.448,77.37],[18.401,77.37],[18.389,77.41],[18.308,77.363],[18.306,77.436],[18.26,77.465],[18.278,77.51],[18.307,77.51],[18.278,77.603],[18.201,77.564],[18.152,77.598],[18.084,77.597],[18.054,77.546],[17.969,77.653],[17.946,77.644],[17.958,77.624],[17.903,77.617],[17.908,77.585],[17.87,77.597],[17.873,77.573],[17.818,77.55],[17.827,77.526],[17.801,77.511],[17.783,77.504],[17.764,77.566],[17.747,77.562],[17.691,77.45],[17.581,77.44],[17.541,77.502],[17.573,77.527],[17.549,77.548],[17.563,77.59],[17.533,77.592],[17.499,77.688],[17.473,77.684],[17.481,77.648],[17.503,77.653],[17.444,77.611],[17.454,77.573],[17.43,77.573],[17.427,77.51],[17.404,77.536],[17.372,77.528],[17.354,77.499],[17.37,77.452],[17.288,77.434],[17.276,77.455],[17.22,77.38],[17.209,77.399],[17.162,77.36],[17.104,77.463],[17.007,77.499],[16.909,77.453],[16.779,77.471],[16.783,77.438],[16.715,77.423],[16.712,77.467],[16.678,77.465],[16.663,77.417],[16.638,77.433],[16.647,77.469],[16.584,77.464],[16.565,77.391],[16.518,77.415],[16.484,77.366],[16.491,77.297],[16.474,77.292],[16.468,77.235],[16.403,77.285],[16.38,77.343],[16.363,77.412],[16.376,77.494],[16.338,77.592],[16.29,77.592],[16.298,77.565],[16.25,77.488],[16.217,77.511],[16.159,77.484],[16.116,77.487],[16.104,77.509],[16.031,77.491],[15.921,77.509],[15.95,77.181],[15.91,77.077],[15.832,77.022],[15.823,77.064],[15.725,77.047],[15.721,77.076],[15.691,77.076],[15.659,77.125],[15.625,77.116],[15.653,77.081],[15.634,77.029],[15.5,77.027],[15.491,76.97],[15.435,77.027],[15.322,77.062],[15.327,77.11],[15.29,77.115],[15.259,77.164],[15.221,77.121],[15.208,77.15],[15.161,77.163],[15.143,77.132],[15.121,77.154],[15.0,77.079],[15.005,77.041],[15.029,77.047],[15.01,76.982],[15.029,76.877],[15.091,76.797],[15.071,76.774],[15.017,76.785],[14.97,76.764],[14.951,76.828],[14.964,76.864],[14.938,76.865],[14.886,76.844],[14.804,76.849],[14.779,76.78],[14.735,76.798],[14.596,76.761],[14.528,76.8],[14.468,76.87],[14.478,76.973],[14.445,76.944],[14.4,76.942],[14.414,76.913],[14.39,76.883],[14.346,76.879],[14.294,76.95],[14.272,76.925],[14.236,76.943],[14.24,77.05],[14.209,77.075],[14.213,77.105],[14.288,77.112],[14.338,77.152],[14.311,77.232],[14.331,77.281],[14.276,77.28],[14.269,77.359],[14.23,77.355],[14.192,77.384],[14.212,77.416],[14.295,77.375],[14.325,77.386],[14.321,77.426],[14.278,77.444],[14.285,77.479],[14.261,77.499],[14.151,77.5],[14.17,77.41],[14.124,77.348],[14.096,77.345],[14.119,77.39],[14.103,77.395],[14.023,77.326],[14.007,77.383],[13.969,77.376],[13.969,77.431],[13.936,77.408],[13.902,77.426],[13.881,77.397],[13.897,77.348],[13.982,77.354],[14.025,77.313],[13.992,77.147],[14.042,77.121],[14.053,77.024],[14.173,77.02],[14.189,76.942],[14.166,76.937],[14.159,76.891],[14.131,76.884],[14.127,76.927],[14.065,76.975],[14.023,76.931],[13.926,77.036],[13.897,77.041],[13.893,77.017],[13.814,76.968],[13.742,76.994],[13.733,77.011],[13.771,77.026],[13.739,77.06],[13.761,77.095],[13.755,77.167],[13.821,77.162],[13.849,77.124],[13.857,77.162],[13.9,77.156],[13.917,77.177],[13.86,77.179],[13.881,77.205],[13.861,77.212],[13.895,77.234],[13.839,77.25],[13.857,77.307],[13.826,77.32],[13.846,77.359],[13.835,77.425],[13.799,77.409],[13.797,77.457],[13.696,77.445],[13.678,77.476],[13.707,77.487],[13.688,77.522],[13.744,77.52],[13.716,77.556],[13.744,77.596],[13.727,77.621],[13.735,77.637],[13.755,77.61],[13.776,77.649],[13.777,77.67],[13.752,77.664],[13.761,77.696],[13.733,77.709],[13.791,77.713],[13.813,77.778],[13.836,77.776],[13.861,77.828],[13.909,77.806],[13.935,77.818],[13.931,77.887],[13.897,77.912],[13.951,77.966],[13.893,77.978],[13.88,77.942],[13.82,77.945],[13.82,77.966],[13.862,77.985],[13.853,78.038],[13.887,78.041],[13.841,78.114],[13.777,78.118],[13.733,78.085],[13.684,78.105],[13.688,78.064],[13.667,78.058],[13.635,78.081],[13.649,78.156],[13.623,78.161],[13.616,78.194],[13.556,78.183],[13.587,78.228],[13.578,78.391],[13.355,78.355],[13.332,78.397],[13.32,78.367],[13.308,78.472],[13.256,78.521],[13.299,78.556],[13.262,78.577],[13.204,78.569],[13.187,78.541],[13.156,78.569],[13.12,78.509],[13.097,78.528],[13.082,78.502],[13.053,78.505],[13.032,78.452],[12.963,78.458],[12.969,78.423],[12.853,78.454],[12.901,78.436],[12.895,78.378],[12.928,78.345],[12.847,78.303],[12.847,78.241],[12.753,78.221],[12.77,78.121],[12.842,78.047],[12.846,78.015],[12.795,78.001],[12.849,77.946],[12.813,77.933],[12.82,77.91],[12.878,77.924],[12.839,77.789],[12.787,77.799],[12.664,77.731],[12.658,77.59],[12.558,77.57],[12.507,77.579],[12.5,77.606],[12.468,77.575],[12.477,77.625],[12.36,77.606],[12.284,77.543],[12.27,77.478],[12.244,77.464],[12.19,77.482],[12.172,77.72],[12.109,77.767],[12.01,77.689],[11.94,77.665],[11.932,77.484],[11.751,77.419],[11.779,77.359],[11.759,77.326],[11.798,77.285],[11.802,77.242],[11.763,77.103],[11.713,77.109],[11.725,77.072],[11.777,77.057],[11.762,77.028],[11.795,77.023],[11.801,76.973],[11.765,76.96],[11.777,76.893],[11.644,76.828],[11.602,76.851],[11.574,76.837],[11.611,76.746],[11.606,76.575],[11.698,76.504],[11.655,76.451],[11.665,76.41],[11.753,76.408],[11.731,76.335],[11.804,76.272],[11.8,76.219],[11.864,76.184],[11.843,76.117],[11.971,76.108],[11.924,75.998],[11.941,75.877],[11.978,75.827],[12.074,75.795],[12.062,75.717],[12.1,75.702],[12.094,75.658],[12.142,75.635],[12.151,75.577],[12.286,75.483],[12.286,75.419],[12.367,75.421],[12.407,75.366],[12.452,75.367],[12.46,75.423],[12.497,75.414],[12.456,75.341],[12.49,75.335],[12.518,75.281],[12.559,75.273],[12.585,75.328],[12.612,75.277],[12.563,75.223],[12.625,75.201],[12.633,75.143],[12.676,75.151],[12.698,75.086],[12.666,75.083],[12.66,75.048],[12.715,75.05],[12.709,75.007],[12.73,74.985],[12.76,75.009],[12.79,74.992],[12.754,74.867],[12.852,74.821],[12.929,74.821],[12.931,74.802],[13.078,74.775],[13.059,74.785],[13.099,74.79],[13.084,74.773],[13.348,74.69],[13.279,74.724],[13.29,74.736],[13.348,74.695],[13.634,74.671],[13.866,74.607],[13.849,74.633],[13.951,74.548],[14.023,74.502],[14.027,74.518],[14.093,74.48],[14.183,74.471],[14.503,74.354],[14.537,74.373],[14.529,74.393],[14.554,74.365],[14.572,74.378],[14.543,74.354],[14.565,74.335],[14.522,74.356],[14.521,74.31],[14.74,74.25],[14.738,74.207],[14.718,74.205],[14.767,74.167],[14.746,74.153],[14.778,74.143],[14.803,74.093],[14.802,74.121],[14.84,74.13],[14.904,74.104],[14.909,74.175],[14.953,74.18],[14.921,74.212],[14.967,74.27],[14.991,74.262],[15.04,74.302],[15.096,74.278],[15.143,74.29],[15.184,74.322],[15.258,74.258],[15.293,74.342],[15.367,74.328],[15.389,74.283],[15.49,74.256],[15.526,74.287],[15.566,74.254],[15.654,74.255],[15.667,74.232],[15.649,74.213],[15.681,74.19],[15.649,74.163],[15.671,74.097],[15.678,74.134],[15.718,74.131],[15.786,74.227],[15.741,74.25],[15.774,74.365],[15.844,74.389],[15.852,74.345],[15.892,74.374],[15.853,74.412],[15.901,74.392],[16.041,74.47],[16.057,74.44],[16.035,74.39],[16.053,74.368],[16.111,74.435],[16.087,74.489],[16.147,74.486],[16.188,74.513],[16.231,74.503],[16.257,74.423],[16.281,74.421],[16.292,74.353],[16.268,74.334],[16.291,74.349],[16.325,74.323],[16.379,74.325],[16.391,74.343],[16.365,74.362],[16.394,74.369],[16.4,74.343],[16.452,74.339],[16.459,74.296],[16.503,74.3],[16.476,74.269],[16.495,74.253],[16.503,74.286],[16.539,74.272],[16.529,74.307],[16.502,74.314],[16.553,74.329],[16.557,74.366],[16.528,74.39],[16.579,74.403],[16.605,74.472],[16.661,74.477],[16.627,74.498],[16.633,74.551],[16.552,74.574],[16.576,74.636],[16.607,74.643],[16.604,74.69],[16.638,74.661],[16.675,74.696],[16.715,74.698],[16.771,74.855],[16.77,74.924],[16.856,74.912],[16.878,74.964],[16.905,74.967],[16.926,74.927],[16.941,74.938],[16.942,75.03],[16.926,75.032],[16.949,75.09],[16.874,75.141],[16.874,75.19],[16.842,75.183],[16.84,75.216],[16.874,75.283],[16.955,75.288],[16.976,75.395],[16.963,75.431],[16.985,75.468],[16.943,75.492],[16.964,75.57],[17.008,75.576],[17.003,75.61],[16.97,75.611],[16.951,75.645],[16.96,75.675],[17.036,75.672],[17.036,75.644],[17.063,75.678],[17.094,75.678],[17.17,75.628],[17.208,75.662],[17.261,75.66],[17.303,75.606],[17.342,75.613],[17.35,75.585],[17.383,75.579],[17.392,75.616],[17.478,75.636],[17.458,75.678],[17.413,75.691],[17.422,75.737],[17.37,75.802],[17.423,75.825],[17.386,75.862],[17.417,75.887],[17.354,75.894],[17.324,75.931],[17.354,76.055],[17.33,76.079],[17.366,76.121],[17.341,76.163],[17.297,76.176],[17.349,76.172],[17.375,76.244],[17.331,76.276],[17.35,76.344],[17.311,76.352],[17.312,76.382],[17.369,76.408],[17.375,76.362],[17.434,76.373],[17.432,76.334],[17.469,76.331],[17.494,76.375],[17.494,76.343],[17.522,76.366],[17.595,76.332],[17.604,76.416],[17.644,76.429],[17.661,76.489],[17.714,76.486],[17.715,76.524],[17.759,76.524],[17.76,76.573],[17.702,76.573],[17.768,76.614],[17.688,76.663],[17.68,76.691],[17.726,76.698],[17.737,76.728],[17.782,76.716],[17.787,76.763],[17.826,76.788],[17.857,76.737],[17.898,76.741],[17.868,76.803],[17.915,76.916],[18.033,76.918],[18.04,76.955],[18.074,76.947],[18.097,76.968],[18.116,76.923],[18.185,76.954],[18.153,77.109],[18.195,77.096],[18.217,77.15],[18.281,77.171],[18.278,77.206],[18.313,77.195],[18.371,77.245],[18.409,77.24],[18.454,77.317],[18.435,77.337]];
const TOWNS='Bagalkot,16.18,75.70|Ballari,15.14,76.92|Belagavi,15.85,74.50|Bengaluru,12.97,77.59|Bidar,17.91,77.52|Chamarajanagar,11.93,76.94|Chikkaballapur,13.44,77.73|Chikkamagaluru,13.32,75.77|Chitradurga,14.23,76.40|Mangaluru,12.91,74.86|Davanagere,14.46,75.92|Dharwad,15.46,75.01|Gadag,15.43,75.63|Hassan,13.01,76.10|Haveri,14.80,75.40|Hosapete,15.27,76.39|Kalaburagi,17.33,76.83|Karwar,14.81,74.13|Kolar,13.14,78.13|Koppal,15.35,76.15|Madikeri,12.42,75.74|Mandya,12.52,76.90|Mysuru,12.30,76.64|Raichur,16.21,77.34|Ramanagara,12.72,77.28|Shivamogga,13.93,75.57|Tumakuru,13.34,77.12|Udupi,13.34,74.74|Vijayapura,16.83,75.71|Yadgir,16.77,77.14'.split('|').map(t=>{const[n,a,b]=t.split(',');return[n,[+a,+b]]});
const GEO={'Kodagu (Coorg)':[12.4244,75.7382],Mysuru:[12.3052,76.6552],Chikkamagaluru:[13.3161,75.772],Hampi:[15.335,76.46],Badami:[15.9186,75.6761],Gokarna:[14.5479,74.3188],Channapatna:[12.6518,77.2067],Udupi:[13.3409,74.7421],Bidar:[17.9149,77.5199],Ilkal:[15.9591,76.1135]};
let map,pins,meDot,meRing,watch=null,poll,pos=null,painted=null,nearCat='',follow=true,zoomed=false;
let place='Where are you?',status='Turn on live location to see what’s close. Works inside Karnataka only.';
const km=(a,b)=>{const r=Math.PI/180,h=Math.sin((b[0]-a[0])*r/2)**2+Math.cos(a[0]*r)*Math.cos(b[0]*r)*Math.sin((b[1]-a[1])*r/2)**2;return 12742*Math.asin(Math.sqrt(h))};
const fmt=d=>d<10?d.toFixed(1):Math.round(d);
const inKA=([y,x])=>KA.reduce((c,[a,b],i)=>{const[d,e]=KA[(i+1)%KA.length];return (a>y)!==(d>y)&&x<(e-b)*(y-a)/(d-a)+b?!c:c},false);
const shown=()=>approved().filter(l=>!nearCat||l.cat===nearCat);
function paintLoc(){
 if(!$('#geo'))return;
 $('#where').textContent=place;$('#geo').textContent=status;
 $('#live').textContent=watch===null?'Show my location':'Stop sharing';
}
function paintList(){
 if(!$('#near'))return;
 const a=shown().map(l=>[l,pos&&GEO[l.loc]?km(pos.at,GEO[l.loc]):null]).sort((x,y)=>(x[1]??1e9)-(y[1]??1e9)||rating(y[0].id).avg-rating(x[0].id).avg);
 $('#listhead').textContent=pos?'Closest to you':'Places in Karnataka';
 $('#near').innerHTML=a.map(([l,d])=>`<a href="#item/${l.id}">${pic(l)}<div>${d===null?'':`<span class="km">${fmt(d)} km</span>`}<h3>${esc(l.title)}</h3><p class="mut">${esc(l.loc)}, ₹${l.price} / ${unit(l)}</p></div></a>`).join('')||'<p class="mut">Nothing in this category yet.</p>';
 document.querySelectorAll('[data-a=cat]').forEach(b=>b.setAttribute('aria-pressed',b.dataset.s===nearCat));
}
function drawPins(){
 if(!map)return;pins.clearLayers();
 for(const[town,at]of Object.entries(GEO)){
  const a=shown().filter(l=>l.loc===town);
  if(a.length)window.L.circleMarker(at,{radius:8,color:'#10231e',weight:2,fillColor:'#ffc60a',fillOpacity:1}).bindPopup(`<b>${esc(town)}</b><br>`+a.map(l=>`<a href="#item/${l.id}">${esc(l.title)}</a>`).join('<br>')).addTo(pins);
 }
}
function removeMe(){if(meDot){meDot.remove();meRing.remove();meDot=meRing=null}}
function drawMe(){
 if(!map||!pos)return;
 if(!meDot){
  meRing=window.L.circle(pos.at,{radius:pos.acc,color:'#2563eb',weight:1,fillOpacity:.15,interactive:false}).addTo(map);
  meDot=window.L.circleMarker(pos.at,{radius:9,color:'#fff',weight:3,fillColor:'#2563eb',fillOpacity:1}).bindTooltip('You',{permanent:true,direction:'top'}).addTo(map);
  if(!zoomed){zoomed=true;map.setView(pos.at,11)}else if(follow)map.panTo(pos.at);
 }else{meDot.setLatLng(pos.at);meRing.setLatLng(pos.at).setRadius(pos.acc);if(follow)map.panTo(pos.at)}
}
function stopLive(msg){
 if(watch!==null)navigator.geolocation.clearWatch(watch);
 watch=pos=painted=null;clearInterval(poll);removeMe();
 place='Where are you?';status=msg;paintLoc();paintList();
}
function toggleLive(){
 if(watch!==null)return stopLive('Location sharing is off.');
 if(!navigator.geolocation||!isSecureContext){status='Location can’t run here. Open this page from an https:// link in Chrome or Safari.';return paintLoc()}
 follow=true;zoomed=false;place='Finding you…';status='Allow location access when your browser asks.';
 const fix=p=>{
  if(watch===null)return;
  const at=[p.coords.latitude,p.coords.longitude];
  if(!inKA(at)){pos=painted=null;removeMe();place='You’re outside Karnataka';status='Live location updates only inside Karnataka.';paintLoc();return paintList()}
  pos={at,acc:p.coords.accuracy};
  const[n,t]=TOWNS.reduce((m,t)=>km(at,t[1])<km(at,m[1])?t:m);
  place=km(at,t)<8?`You’re in ${n}`:`${fmt(km(at,t))} km from ${n}`;
  status=`Live: ${at[0].toFixed(5)}, ${at[1].toFixed(5)} (±${Math.round(pos.acc)} m), updated ${new Date().toLocaleTimeString()}`+(pos.acc>1000?'. This is a rough fix: turn on GPS / precise location.':'');
  drawMe();paintLoc();
  if(!painted||km(painted,at)>.1){painted=at;paintList()}
 };
 watch=navigator.geolocation.watchPosition(fix,e=>{
  if(e.code===1)return stopLive('Location is blocked. Allow it in browser settings. In an in-app preview, open the page in Chrome or Safari.');
  if(!pos){status='No location fix yet. Check that location is turned on.';paintLoc()}
 },{enableHighAccuracy:true,maximumAge:0,timeout:20000});
 /* Some phones stall watchPosition, so also ask every 5 seconds */
 poll=setInterval(()=>navigator.geolocation.getCurrentPosition(fix,()=>{},{enableHighAccuracy:true,maximumAge:0,timeout:10000}),5000);
 paintLoc();
}
function initMap(){
 if(map){map.remove();map=meDot=meRing=null}
 const el=$('#map');if(!el)return;
 paintLoc();paintList();
 const LF=window.L;
 if(!LF){el.innerHTML='<p class="box">The map needs an internet connection.</p>';return}
 const bounds=LF.latLngBounds(KA);
 map=LF.map(el,{maxBounds:bounds.pad(.2),maxBoundsViscosity:1,minZoom:6}).fitBounds(bounds);
 LF.tileLayer('https://tile.openstreetmap.org/{z}/{x}/{y}.png',{maxZoom:19,attribution:'© OpenStreetMap contributors'}).addTo(map);
 LF.polygon([[[-85,-180],[85,-180],[85,180],[-85,180]],KA],{stroke:false,fillColor:'#10231e',fillOpacity:.55,interactive:false}).addTo(map);
 LF.polygon(KA,{color:'#b3122d',weight:3,fill:false,interactive:false}).addTo(map);
 pins=LF.layerGroup().addTo(map);drawPins();drawMe();
 map.on('dragstart',()=>follow=false);
}

const GUARD={bookings:'tourist',saved:'tourist',provider:'provider',edit:'provider',admin:'admin'};
function render(scroll){
 const[path,qs]=location.hash.slice(1).split('?');let[page,arg]=(path||'home').split('/');
 const u=me();
 const nl=(h,i,t)=>`<a href="#${h}" ${(path||'home').split('/')[0]===h?'aria-current="page"':''}><i aria-hidden="true">${i}</i>${t}</a>`;
 $('#nav').innerHTML=nl('home','🗺️','Map')+nl('hotels','🏨','Hotels')+nl('browse','🔍','Explore')+(u?.role==='tourist'?nl('bookings','🎒','Trips')+nl('saved','❤️','Saved'):u?.role==='provider'?nl('provider','📋','Dashboard'):u?.role==='admin'?nl('admin','⚙️','Admin'):'')+nl('account','👤',u?'Profile':'Log in');
 $('#app').innerHTML=!Object.hasOwn(views,page)?views.missing():GUARD[page]&&u?.role!==GUARD[page]?`<div class="page"><h2>Log in as a ${GUARD[page]} to see this page</h2><a class="btn" href="#account">Go to account</a></div>`:views[page](arg,new URLSearchParams(qs));
 if(scroll){scrollTo(0,0);if(page==='home'&&arg)document.getElementById(arg)?.scrollIntoView()}
 initMap();
}

let draft;
document.addEventListener('submit',e=>{
 e.preventDefault();
 const f=e.target,d=Object.fromEntries(new FormData(f)),id=+f.dataset.id,u=me();
 switch(f.dataset.f){
  case'search':location.hash='browse?'+new URLSearchParams(Object.entries(d).filter(x=>x[1]));return;
  case'login':{const x=db.users.find(x=>x.email===d.email.toLowerCase()&&x.pass===d.pass);if(!x||x.off)return toast(x?'This account is disabled.':'Wrong email or password.');db.session=x.id;location.hash=x.role==='tourist'?'home':x.role;break}
  case'register':{const email=d.email.toLowerCase();if(db.users.some(x=>x.email===email))return toast('That email is already registered.');const n={id:db.users.length+1,name:d.name.trim(),email,pass:d.pass,role:d.role==='provider'?'provider':'tourist',off:false};db.users.push(n);db.session=n.id;toast('Account created');location.hash='home';break}
  case'profile':if(!d.name.trim())return toast('Enter your name.');u.name=d.name.trim();toast('Profile saved');break;
  case'book':{
   if(u?.role!=='tourist'){toast('Log in as a tourist to book.');location.hash='account';return}
   const l=L(id),stay=l.cat===CATS[0],from=d.from,to=stay?d.to:add(from,1),guests=+d.guests,room=stay?d.room:undefined,err=room&&guests>cap(l,room)?`${room} rooms take up to ${cap(l,room)} guests.`:check(l,from,to,guests,room);
   if(err)return toast(err);
   const total=price(l,room)*(stay?(Date.parse(to)-Date.parse(from))/864e5:guests);
   draft={lid:id,uid:u.id,from,to,guests,room,total,status:'pending'};
   $('#dlg').innerHTML=`<form class="stack" data-f="pay"><h3>Demo Payment</h3><p>${esc(l.title)}<br><b>Total ₹${total}</b></p><p class="mut">Simulated step. Do not enter real card details.</p><button>Pay ₹${total} (demo)</button><button type="button" class="ghost" data-a="close">Go back</button></form>`;
   $('#dlg').showModal();return}
  case'pay':{const err=check(L(draft.lid),draft.from,draft.to,draft.guests,draft.room);$('#dlg').close();if(err)return toast(err);db.bookings.push({id:db.bookings.length+1,...draft});toast('Booking requested. Waiting for the host to confirm.');location.hash='bookings';break}
  case'review':{const b=db.bookings.find(b=>b.id===id&&b.uid===u.id&&b.status==='completed');if(!b||db.reviews.some(r=>r.bid===id)||!d.text.trim())return toast('Write a short review first.');db.reviews.push({bid:id,lid:b.lid,uid:u.id,stars:+d.stars,text:d.text.trim()});toast('Review posted');break}
  case'listing':{
   const blocked=d.blocked.split(',').map(s=>s.trim()).filter(Boolean);
   if(blocked.some(x=>!/^\d{4}-\d\d-\d\d$/.test(x)))return toast('Write blocked dates as YYYY-MM-DD.');
   if(![d.title,d.loc,d.desc].every(x=>x.trim()))return toast('Title, location and description are required.');
   const data={...d,price:+d.price,max:+d.max,blocked};
   if(id){const l=L(id);Object.assign(l,data);if(l.status==='rejected')l.status='pending'}else db.listings.push({id:db.listings.length+1,pid:u.id,status:'pending',...data});
   toast('Listing saved');location.hash='provider';break}
 }
 save();render();
});
document.addEventListener('click',e=>{
 const t=e.target.closest('[data-a]');if(!t)return;
 const a=t.dataset.a,id=+t.dataset.id,s=t.dataset.s;
 if(a==='close')return $('#dlg').close();
 if(a==='jump')return document.getElementById(s)?.scrollIntoView({behavior:'smooth'});
 if(a==='room'){const f=$('#h-book');f.elements.room.value=s;return f.scrollIntoView({behavior:'smooth'})}
 if(a==='live')return toggleLive();
 if(a==='cat'){nearCat=s;drawPins();return paintList()}
 if(a==='recenter'){if(!pos||!map){status='Turn on location first, then tap Center on me.';return paintLoc()}follow=true;return map.setView(pos.at,Math.max(map.getZoom(),11))}
 if(a==='logout'){db.session=0;location.hash='home'}
 if(a==='fav'){if(me()?.role!=='tourist')return toast('Log in as a tourist to save places.');const k=db.session+':'+id;db.favs=db.favs.includes(k)?db.favs.filter(x=>x!==k):[...db.favs,k]}
 if(a==='status'){db.bookings.find(b=>b.id===id).status=s;toast('Booking '+s)}
 if(a==='approve'){L(id).status=s;toast('Listing '+s)}
 if(a==='toggle'){U(id).off=!U(id).off}
 save();render();
});
addEventListener('hashchange',()=>render(true));
render(true);
/* Fetch all the place photos in one request, then fill the empty boxes */
fetch('https://en.wikipedia.org/w/api.php?action=query&format=json&origin=*&redirects=1&prop=pageimages&piprop=thumbnail&pithumbsize=960&pilimit=50&titles='+encodeURIComponent(Object.values(WIKI).join('|'))).then(r=>r.json()).then(({query:q})=>{
 const moved=Object.fromEntries([...(q.normalized||[]),...(q.redirects||[])].map(x=>[x.from,x.to]));
 Object.values(WIKI).forEach(t=>{let n=moved[t]||t;n=moved[n]||n;wiki[t]=Object.values(q.pages).find(p=>p.title===n)?.thumbnail?.source});
 document.querySelectorAll('.pic[data-w]').forEach(el=>{const u=wiki[el.dataset.w];if(u&&!el.firstChild)el.innerHTML=`<img alt="${esc(el.dataset.w)}" src="${esc(u)}" onerror="this.remove()">`});
}).catch(()=>{});
/* Start straight away if location was already allowed */
navigator.permissions?.query({name:'geolocation'}).then(p=>{if(p.state==='granted'&&watch===null)toggleLive()}).catch(()=>{});
</script>
</body>
</html>

