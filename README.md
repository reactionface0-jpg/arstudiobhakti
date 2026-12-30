# arstudiobhakti
.

<!doctype html><html lang="en"><meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>Darbuka Studio</title>
<meta name="claude:search" content="A music production app with drum pads, a step sequencer, chord builder, piano roll, mixer and song arranger. Play Indian and Arabic percussion, build loops and export WAV.">
<style>
:root{color-scheme:dark;--bg:#14132b;--s:#22204a;--l:#3b3870;--t:#f4efe2;--br:#e2ad4f;--tq:#41c7b9;box-sizing:border-box;padding:env(safe-area-inset-top,0) 0 env(safe-area-inset-bottom,0)}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--t);font:15px system-ui,sans-serif}
header{position:sticky;top:env(safe-area-inset-top,0);background:var(--bg);padding:8px;z-index:2;border-bottom:2px solid var(--br)}
.r{display:flex;gap:6px;flex-wrap:wrap;align-items:center;margin:6px 0}
button,select,input{font:inherit;color:var(--t);background:var(--s);border:1px solid var(--l);border-radius:8px;padding:8px 10px;min-height:38px;max-width:100%}
button.on{background:var(--br);color:var(--bg)}input[type=range]{padding:0;width:110px}
main{padding:8px}.x{overflow-x:auto}.g{display:grid;grid-template-columns:repeat(2,1fr);gap:10px}
.g button{min-height:90px;font-size:18px;text-align:left;border-left:6px solid var(--tq)}
.st{display:flex;gap:2px;margin:2px 0;width:max-content}.st b{width:92px;font-size:12px;position:sticky;left:0;background:var(--bg);overflow:hidden;white-space:nowrap}
.st i{width:24px;height:28px;background:var(--s);border-radius:4px;flex:none}.st i:nth-of-type(4n+1){border-left:2px solid var(--l)}
.st i.a{background:var(--br)}.st i.sc{background:var(--l)}.st i.a.sc{background:var(--tq)}.st i.now{outline:2px solid var(--t)}
.pad{aspect-ratio:1;border-radius:50%;border:6px solid var(--br);background:radial-gradient(#f4efe2 0 20%,#cbb994 70%);color:#14132b;display:grid;place-items:center;text-align:center;touch-action:none;user-select:none;font-weight:700}
.pad{box-shadow:0 0 0 7px #6b3f22,0 10px 18px #000a;margin:8px}[data-a^=k]{background:linear-gradient(#fff,#d9d4c7);color:#111;height:110px;width:44px;align-self:flex-end;padding:70px 0 0;border-radius:0 0 7px 7px;box-shadow:0 4px #777}.pad:active{transform:scale(.95);border-color:var(--tq)}
</style>
<header><div class="r"><button data-v="home">Home</button><button id="play">Play</button><label>BPM <input id="bpm" type="range" min="40" max="240"> <span id="bv"></span></label><button id="tap">Tap</button><button id="met">Click</button></div></header>
<main id="m"></main>
<script>
const $=s=>document.querySelector(s),R=(n,f)=>Array.from({length:n},(_,i)=>f(i));
// name:engine:freq:decay  (m=skin, n=noise, t=tone, b=bass, w=sweep). Swap in samples via SAMPLES[name]=AudioBuffer
const BEAT={"Hand drums":"Darbuka Dum:m:90:.4,Darbuka Tek:m:520:.08,Darbuka Slap:n:2500:.12,Darbuka Roll:n:3000:.4,Tabla Na:t:430:.25,Tabla Tin:t:370:.4,Tabla Tun:t:220:.5,Tabla Ge:m:75:.5,Dholak Bass:m:100:.35,Dholak Treble:m:300:.15,Djembe Bass:m:80:.35,Djembe Tone:m:240:.2,Djembe Slap:n:1800:.1,Bongo High:m:400:.1,Bongo Low:m:280:.14,Conga Open:m:200:.3,Cajon:m:120:.18,Riq:n:7000:.2,Bendir:m:110:.6,Ghatam:t:300:.15",
"Drum kits":"Kick:m:55:.35,Rock Kick:m:65:.3,808 Kick:m:45:.8,EDM Kick:m:52:.45,Arabic Kick:m:70:.3,Snare:n:1800:.18,Rock Snare:n:1400:.25,Trap Snare:n:2600:.14,Rimshot:t:800:.05,Clap:n:1200:.15,Closed Hat:n:8000:.05,Open Hat:n:8000:.35,Pedal Hat:n:6000:.07,Low Tom:m:100:.35,Mid Tom:m:150:.3,High Tom:m:220:.25,Floor Tom:m:75:.45,Crash:n:5000:1.4,Ride:n:9500:.8,China:n:3500:.9",
"Bass hits":"Sub Bass:b:41:.6,808 Bass:b:36:1,Slap Bass:b:65:.2,Synth Bass:b:55:.3,Upright Bass:b:49:.5,Fretless Bass:b:58:.6,Dholak Boom:m:60:.6,Funk Bass:b:73:.18,Picked Bass:b:82:.25,Acid Bass:b:62:.3",
"Plucked":"Sitar Pluck:t:294:.9,Sitar Meend:w:294:.8,Chikari:t:587:.3,Guitar Strum:t:196:.7,Muted Guitar:t:196:.08,Electric Rhythm:t:147:.4,Electric Mute:t:147:.07,Nylon Guitar:t:220:.6,Oud:t:147:.6,Qanun:t:440:.7,Saz:t:330:.4,Mandolin:t:523:.25,Ukulele:t:392:.3,Harp:t:349:1.1,Banjo:t:262:.2",
"Bowed":"Violin Staccato:t:440:.12,Violin Pizzicato:t:523:.09,Violin Legato:t:392:1,Viola:t:294:.8,Cello:t:131:1,Double Bass:b:55:.9,String Ensemble:t:262:1.2,Spiccato:t:330:.1,Low Spiccato:t:165:.1,Tremolo Stab:t:349:.5",
"Keys":"Grand Piano:t:262:.9,Upright Piano:t:262:.6,Rhodes:t:220:1,Wurlitzer:t:196:.7,Santoor:t:587:.8,Dulcimer:t:494:.7,Harpsichord:t:392:.4,Clavinet:t:196:.15,Celesta:t:1047:.8,Toy Piano:t:784:.3",
"Winds":"Bansuri:t:587:.7,Pan Flute:t:523:.6,Flute:t:784:.6,Kawala:t:440:.7,Ney:t:494:.9,Recorder:t:880:.4,Clarinet:t:233:.6,Saxophone:t:311:.6,Brass Stab:t:233:.2,Ululation:w:600:.7",
"FX":"Riser:w:100:2,Impact:m:40:1.6,Reverse Cymbal:w:4000:1,Vinyl Scratch:w:900:.2,Shaker:n:6500:.09"};
const INST={};for(const c in BEAT)for(const s of BEAT[c].split(',')){const[n,e,f,d]=s.split(':');INST[n]={c,e,f:+f,d:+d}}
// family: [wave, attack, decay, filter] 
const FAM={Strings:['sawtooth',.004,.9,2600],Bowed:['sawtooth',.12,1,1900],Keys:['triangle',.004,1,4000],Reeds:['square',.05,.7,1800],Winds:['sine',.07,.7,3000],Brass:['sawtooth',.05,.6,1400],Synth:['square',.02,.7,2200]};
const MEL={Strings:"Santoor,Hammered Dulcimer,Sitar,Sarod,Tanpura,Qanun,Oud,Saz,Harp,Steel Guitar,Nylon Guitar,Clean Guitar,Jazz Guitar,Lead Guitar,Mandolin,Ukulele,Koto",Bowed:"Violin,Violin Ensemble,Viola,Cello,Contrabass,Legato Strings,Tremolo Strings,String Pad",Keys:"Grand Piano,Bright Piano,Upright,Rhodes,Wurlitzer,FM Piano,Clavi,Harpsi,Celeste,Pipe Organ,Hammond",Reeds:"Harmonica,Melodica,Accordion,Harmonium",Winds:"Bansuri Flute,Concert Flute,Piccolo,Pan Pipes,Shakuhachi,Ney Flute,Tin Whistle,Clarinet B♭,Oboe,Bassoon,English Horn,Alto Sax,Tenor Sax",Brass:"Trumpet,Muted Trumpet,French Horn,Trombone,Tuba,Brass Ensemble",Synth:"Analog Lead,Saw Lead,Square Lead,Synthwave Brass,Lush Pad,Choir Pad,Pluck Synth,Arp Synth,Retro Bell,Mono Lead,Wavetable Pad,Atmosphere"};
const MF={};for(const f in MEL)for(const n of MEL[f].split(','))MF[n]=f;
const SCALES={Major:[0,2,4,5,7,9,11],Minor:[0,2,3,5,7,8,10],"Harmonic minor":[0,2,3,5,7,8,11],Dorian:[0,2,3,5,7,9,10],Phrygian:[0,1,3,5,7,8,10],Mixolydian:[0,2,4,5,7,9,10],Hijaz:[0,1,4,5,7,8,10],Yaman:[0,2,4,6,7,9,11],Bhairav:[0,1,4,5,7,8,11]};
const NOTES="C,C♯,D,E♭,E,F,F♯,G,A♭,A,B♭,B".split(',');
// rhythm presets per 16 steps: D=dum, T=tek
const RH={Maksum:"D.T...T.D...T...",Baladi:"D.D...T.D...T...",Malfuf:"D..T..T.D..T..T.",Keherwa:"D.T.T.D.D.T.T.D.","Four on floor":"D...D...D...D...","Boom bap":"D...T..D..D.T..."};
const trk=(n,s='')=>({n,v:.8,pan:0,pt:0,m:0,so:0,s:R(64,i=>s&&s[i%16]!='.'?1:0)});
const pat=r=>[trk('Kick',RH[r].replace(/T/g,'.')),trk('Snare',RH[r].replace(/D/g,'.')),trk('Closed Hat','x.x.x.x.x.x.x.x.')];
const fresh=()=>({name:'My song',bpm:100,root:2,scale:'Hijaz',len:16,swing:0,P:{A:pat('Maksum'),B:pat('Baladi'),C:pat('Malfuf')},cur:'A',prog:[0,1,0,6],seventh:0,cin:'Electric Piano 1',notes:{},min:'Sitar',mix:{Beat:[.9,0],Chords:[.4,0],Melody:[.6,0]},rev:.2,del:.15,cut:18000,song:['A','A','B','A','C','A']});
let P=fresh(),view='home',ctx,rig,SAMPLES={},playing=0,click=0,step=0,next=0,songMode=0,taps=[];
try{P={...P,...JSON.parse(localStorage.ds2)}}catch(e){}
const save=()=>{try{localStorage.ds2=JSON.stringify(P)}catch(e){}};
function mkRig(c){const out=c.createDynamicsCompressor(),lp=c.createBiquadFilter(),rv=c.createConvolver(),rg=c.createGain(),d=c.createDelay(2),fb=c.createGain(),dg=c.createGain(),nz=c.createBuffer(1,c.sampleRate*2,c.sampleRate);
nz.getChannelData(0).forEach((_,i,a)=>a[i]=Math.random()*2-1);const ir=c.createBuffer(2,c.sampleRate*1.6,c.sampleRate);for(let h=0;h<2;h++){const a=ir.getChannelData(h);a.forEach((_,i)=>a[i]=(Math.random()*2-1)*(1-i/a.length)**3*.4)}
rv.buffer=ir;lp.connect(out).connect(c.destination);lp.connect(rv).connect(rg).connect(out);lp.connect(d).connect(dg).connect(out);d.connect(fb).connect(d);fb.gain.value=.35;
const r={c,nz,lp,rg,dg,d,bus:{}};for(const k in P.mix){const g=c.createGain(),p=c.createStereoPanner();g.connect(p).connect(lp);r.bus[k]={g,p}}mix(r);return r}
function mix(r){if(!r)return;for(const k in P.mix){r.bus[k].g.gain.value=P.mix[k][0];r.bus[k].p.pan.value=P.mix[k][1]}r.rg.gain.value=P.rev;r.dg.gain.value=P.del;r.lp.frequency.value=P.cut;r.d.delayTime.value=45/P.bpm}
function init(){if(!ctx){ctx=new AudioContext({latencyHint:'interactive'});rig=mkRig(ctx)}ctx.resume()}
function env(r,dest,t,v,a,d,pan=0){const g=r.c.createGain(),p=r.c.createStereoPanner();p.pan.value=pan;g.gain.setValueAtTime(0,t);g.gain.linearRampToValueAtTime(v,t+a);g.gain.exponentialRampToValueAtTime(.001,t+a+d);g.connect(p).connect(dest);return g}
function osc(r,type,f,t,d,to){const o=r.c.createOscillator();o.type=type;o.frequency.setValueAtTime(f,t);o.start(t);o.stop(t+d+.2);o.connect(to);return o}
function hit(r,n,t,v=.8,pan=0,pt=0){const I=INST[n],k=2**(pt/12),f=I.f*k,d=I.d,out=r.bus.Beat.g,g=env(r,out,t,v*.6,.002,d,pan);
if(SAMPLES[n]){const s=r.c.createBufferSource();s.buffer=SAMPLES[n];s.playbackRate.value=k;s.connect(g);s.start(t);return}
if(I.e=='n'){const s=r.c.createBufferSource(),b=r.c.createBiquadFilter();s.buffer=r.nz;s.loop=true;b.type='bandpass';b.frequency.value=f;s.connect(b).connect(g);s.start(t);s.stop(t+d+.1)}
else if(I.e=='m')osc(r,'sine',f*2,t,d,g).frequency.exponentialRampToValueAtTime(f,t+.04);
else if(I.e=='w')osc(r,'sawtooth',f,t,d,g).frequency.exponentialRampToValueAtTime(f*2.5,t+d);
else{osc(r,I.e=='b'?'sawtooth':'triangle',f,t,d,g);osc(r,'sine',f*(I.e=='b'?.5:2),t,d,g)}}
function note(r,bus,inst,midi,t,len,v=.3){const[w,a,d,fc]=FAM[MF[inst]],b=r.c.createBiquadFilter(),dur=Math.max(len,d*.5),g=env(r,r.bus[bus].g,t,v,a,dur);b.frequency.value=fc;b.connect(g);const f=440*2**((midi-69)/12);osc(r,w,f,t,a+dur,b);osc(r,w,f*1.004,t,a+dur,b)}
const sc=(deg,oct=48)=>{const s=SCALES[P.scale];return oct+P.root+s[deg%7]+12*Math.floor(deg/7)};
const chord=d=>(P.seventh?[0,2,4,6]:[0,2,4]).map(i=>sc(d+i));
const chName=d=>{const c=chord(d),a=c[1]-c[0],b=c[2]-c[0];return NOTES[c[0]%12]+(a==3?(b==6?'dim':'m'):b==8?'aug':a==4?'':'sus')+(P.seventh?'7':'')};
function sched(r,i,t){const sp=60/P.bpm/4,bar=Math.floor(i/16),key=songMode?P.song[bar%P.song.length]:P.cur,len=songMode?16:P.len,s=i%len;if(i%2)t+=sp*P.swing;
const tr=P.P[key],solo=tr.some(x=>x.so);for(const x of tr)if(x.s[s]&&!x.m&&(!solo||x.so))hit(r,x.n,t,x.v,x.pan,x.pt);
if((view=='chords'||songMode)&&i%16==0){const d=P.prog[bar%P.prog.length];if(d!=null){chord(d).forEach((m,j)=>note(r,'Chords',P.cin,m,t+j*.02,sp*14,.12));note(r,'Chords',P.cin,chord(d)[0]-12,t,sp*7,.25)}}
if(view=='melody'||songMode)for(let row=0;row<15;row++)if(P.notes[row+'_'+i%32])note(r,'Melody',P.min,sc(row,60),t,sp);
if(click&&i%4==0&&r.c==ctx){const g=env(r,ctx.destination,t,.3,.001,.04);osc(r,'square',i%16?1000:1500,t,.04,g)}}
function loop(){if(!playing)return;while(next<ctx.currentTime+.12){sched(rig,step,next);const s=step;setTimeout(()=>mark(s),Math.max(0,(next-ctx.currentTime)*1000));next+=15/P.bpm;step++;if(songMode&&step>=P.song.length*16)step=0}setTimeout(loop,25)}
function mark(i){document.querySelectorAll('.now').forEach(e=>e.classList.remove('now'));if(playing)document.querySelectorAll(`[data-s="${i%(view=='melody'?32:P.len)}"]`).forEach(e=>e.classList.add('now'))}
function toggle(song=0){init();playing=!playing;songMode=song;if(playing){step=0;next=ctx.currentTime+.05;loop()}else mark(0);$('#play').textContent=playing?'Stop':'Play'}
function wav(b){const n=b.length,v=new DataView(new ArrayBuffer(44+n*4)),w=(o,s)=>[...s].forEach((c,i)=>v.setUint8(o+i,c.charCodeAt(0)));w(0,'RIFF');v.setUint32(4,36+n*4,true);w(8,'WAVEfmt ');v.setUint32(16,16,true);v.setUint16(20,1,true);v.setUint16(22,2,true);v.setUint32(24,b.sampleRate,true);v.setUint32(28,b.sampleRate*4,true);v.setUint16(32,4,true);v.setUint16(34,16,true);w(36,'data');v.setUint32(40,n*4,true);
for(let c=0;c<2;c++){const a=b.getChannelData(c);for(let i=0;i<n;i++)v.setInt16(44+i*4+c*2,Math.max(-1,Math.min(1,a[i]))*32767,true)}return new Blob([v],{type:'audio/wav'})}
function give(filename,data){const u=URL.createObjectURL(new Blob([data])),a=document.createElement('a');a.href=u;a.download=filename;document.body.append(a);a.click();a.remove();setTimeout(()=>URL.revokeObjectURL(u),10000)}
const alertMsg=t=>{const e=$('#msg');if(e)e.textContent=t};
async function exportWav(){alertMsg('Rendering…');const sp=15/P.bpm,n=P.song.length*16,c=new OfflineAudioContext(2,Math.ceil((n*sp+2)*44100),44100),r=mkRig(c),was=songMode;songMode=1;R(n,i=>sched(r,i,i*sp+.02));songMode=was;const b=await c.startRendering();alertMsg('');give('song.wav',wav(b))}
const opts=(a,sel)=>a.map(x=>`<option ${x==sel?'selected':''}>${x}</option>`).join('');
const sel=(id,a,v)=>`<select id="${id}" aria-label="${id}">${opts(a,v)}</select>`;
const rng=(k,l,min,max,v)=>`<label>${l} <input type="range" data-k="${k}" min="${min}" max="${max}" step="any" value="${v}"></label>`;
const btn=(a,l,on)=>`<button data-a="${a}" class="${on?'on':''}">${l}</button>`;
const keyRow=()=>`<div class="r">${sel('root',NOTES,NOTES[P.root])}${sel('scale',Object.keys(SCALES),P.scale)}</div>`;
let pads=['Darbuka Dum','Darbuka Tek','Kick','Snare','Closed Hat','Mid Tom'],edit=0;
const V={
home:()=>`<h1>Darbuka Studio</h1><div class="r"><input id="name" aria-label="Project name"></div><div class="g">${[['new','New project'],['beat','Create beat'],['chords','Chord progression'],['melody','Create melody'],['mix','Full mixing'],['song','Complete song']].map(([a,l])=>`<button data-v="${a}">${l}</button>`).join('')}</div>`,
beat:()=>`<div class="r">${['A','B','C'].map(k=>btn('pat'+k,'Pattern '+k,P.cur==k)).join('')}${sel('len',[16,32,64],P.len)}${btn('live',edit?'Sequencer':'Live pads')}</div><div class="r">${sel('rhythm',['Load rhythm…',...Object.keys(RH)])}${rng('swing','Swing',0,.5,P.swing)}</div>`+(edit?`<div class="g">${pads.map((n,i)=>`<div class="pad" data-p="${i}">${n}</div>`).join('')}</div>`:
`<div class="x">${P.P[P.cur].map((x,t)=>`<div class="st"><b>${x.n}</b>${R(P.len,i=>`<i data-t="${t}" data-s="${i}" class="${x.s[i]==1?'a':x.s[i]?'a sc':''}"></i>`).join('')}</div>`).join('')}</div>${P.P[P.cur].map((x,t)=>`<details><summary>${x.n}</summary><div class="r">${rng(t+'.v','Volume',0,1,x.v)}${rng(t+'.pan','Pan',-1,1,x.pan)}${rng(t+'.pt','Pitch',-12,12,x.pt)}${btn('m'+t,'Mute',x.m)}${btn('s'+t,'Solo',x.so)}${btn('d'+t,'Remove')}</div></details>`).join('')}`)+`<p>Add or audition any of ${Object.keys(INST).length} sounds</p><div class="r"><input id="find" placeholder="Search sounds or category"></div><div class="r" id="lib"></div>`,
chords:()=>keyRow()+`<div class="r">${R(7,d=>btn('c'+d,chName(d)+'<br><small>'+['I','II','III','IV','V','VI','VII'][d]+'</small>')).join('')}</div><p>Progression, one bar each: ${P.prog.map(chName).join(', ')||'tap chords above'}</p><div class="r">${btn('cclr','Clear')}${btn('t1','Pop: I V vi IV')}${btn('t2','Minor: i VI III VII')}${btn('seven','7ths',P.seventh)}${sel('cin',Object.keys(MF),P.cin)}</div>`,
melody:()=>keyRow()+`<div class="r">${sel('min',Object.keys(MF),P.min)}${btn('nclr','Clear notes')}</div><div class="x">${R(15,k=>{const row=14-k;return`<div class="st"><b>${NOTES[sc(row,60)%12]}</b>${R(32,i=>`<i data-n="${row}_${i}" data-s="${i}" class="${P.notes[row+'_'+i]?'a':row%7?'':'sc'}"></i>`).join('')}</div>`}).join('')}</div><p>Keyboard (in scale)</p><div class="r">${R(15,i=>btn('k'+i,NOTES[sc(i,60)%12])).join('')}</div>`,
mix:()=>Object.keys(P.mix).map(k=>`<div class="r"><b>${k}</b>${rng(k+'.0','Volume',0,1.2,P.mix[k][0])}${rng(k+'.1','Pan',-1,1,P.mix[k][1])}</div>`).join('')+`<p>Master</p><div class="r">${rng('rev','Reverb',0,1,P.rev)}${rng('del','Delay',0,.8,P.del)}${rng('cut','Low-pass',300,18000,P.cut)}</div>`,
song:()=>`<p>Tap a section to change its pattern.</p><div class="r">${P.song.map((k,i)=>btn('x'+i,'Bar '+(i+1)+': '+k)).join('')}${btn('add','Add bar')}${btn('cut1','Remove last')}</div><div class="r">${btn('sp',playing&&songMode?'Stop song':'Play song')}${btn('wav','Export WAV')}${btn('json','Save project file')}<label>Open project <input type="file" id="file" accept=".json"></label></div><p id="msg"></p>`};
function show(){$('#m').innerHTML=V[view]();$('#bpm').value=P.bpm;$('#bv').textContent=P.bpm;if(view=='home')$('#name').value=P.name;if(view=='beat')lib('')}
function lib(q){q=q.toLowerCase();$('#lib').innerHTML=Object.keys(INST).filter(n=>(n+INST[n].c).toLowerCase().includes(q)).map(n=>`<button data-add="${n}">${n}</button>`).join('')}
document.addEventListener('pointerdown',e=>{const p=e.target.closest('.pad');if(!p)return;init();const b=p.getBoundingClientRect(),d=Math.hypot(e.clientX-b.x-b.width/2,e.clientY-b.y-b.height/2)/(b.width/2);hit(rig,pads[p.dataset.p],ctx.currentTime,Math.max(.3,1.1-d*.7));navigator.vibrate?.(15)});
document.addEventListener('click',e=>{const q=e.target.closest('button,i');if(!q)return;const D=q.dataset,tr=P.P[P.cur];
if(q.id=='play')return toggle();if(q.id=='met'){click=!click;q.classList.toggle('on');return}
if(q.id=='tap'){const n=performance.now();taps=taps.filter(x=>n-x<3000).concat(n);if(taps.length>1)P.bpm=Math.max(40,Math.min(240,Math.round(60000*(taps.length-1)/(n-taps[0]))));mix(rig);save();return show()}
if(D.v){if(D.v=='new'){if(q.dataset.sure){P=fresh();view='beat'}else{q.dataset.sure=1;q.textContent='Tap again to replace project';return}}else view=D.v;if(playing)toggle();return show()}
if(D.t!=null){const s=tr[D.t].s;s[D.s]=(s[D.s]+1)%2;q.className=s[D.s]?'a':'';return save()}
if(D.n){P.notes[D.n]=!P.notes[D.n];if(P.notes[D.n]){init();note(rig,'Melody',P.min,sc(+D.n.split('_')[0],60),ctx.currentTime,.2)}save();return show2(q,P.notes[D.n])}
if(D.add){init();hit(rig,D.add,ctx.currentTime);if(edit){pads.shift();pads.push(D.add)}else if(!tr.some(x=>x.n==D.add))tr.push(trk(D.add));save();const f=$('#find').value;show();$('#find').value=f;return lib(f)}
const a=D.a;if(!a)return;const n=+a.slice(1);
if(a.startsWith('pat'))P.cur=a[3];else if(a=='live')edit=!edit;else if(a=='cclr')P.prog=[];else if(a=='t1'){P.scale='Major';P.prog=[0,4,5,3]}else if(a=='t2'){P.scale='Minor';P.prog=[0,5,2,6]}else if(a=='seven')P.seventh=!P.seventh;else if(a=='nclr')P.notes={};else if(a=='add')P.song.push(P.cur);else if(a=='cut1'){if(P.song.length>1)P.song.pop()}else if(a=='sp')toggle(1);else if(a=='wav')return exportWav();else if(a=='json')return give('project.json',JSON.stringify(P));
else if(a[0]=='c'){init();P.prog.push(n);chord(n).forEach(m=>note(rig,'Chords',P.cin,m,ctx.currentTime,.6,.15))}else if(a[0]=='k'){init();return note(rig,'Melody',P.min,sc(n,60),ctx.currentTime,.4)}else if(a[0]=='m')tr[n].m=!tr[n].m;else if(a[0]=='s')tr[n].so=!tr[n].so;else if(a[0]=='d')tr.splice(n,1);else if(a[0]=='x')P.song[n]={A:'B',B:'C',C:'A'}[P.song[n]];
save();show()});
const show2=(q,on)=>q.className=on?'a':q.dataset.n.split('_')[0]%7?'':'sc';
document.addEventListener('input',e=>{const q=e.target,k=q.dataset.k;if(q.id=='find')return lib(q.value);if(q.id=='bpm'){P.bpm=+q.value;$('#bv').textContent=q.value}else if(q.id=='name')P.name=q.value;else if(k){const[a,b]=k.split('.');if(b==null)P[a]=+q.value;else if(P.mix[a])P.mix[a][b]=+q.value;else P.P[P.cur][a][b]=+q.value}else return;mix(rig);save()});
document.addEventListener('change',async e=>{const q=e.target,v=q.value;if(q.id=='file'){try{const j=JSON.parse(await q.files[0].text());if(!j.P||!j.mix)throw 0;P={...fresh(),...j};save();show()}catch(x){alertMsg('That file isn’t a Darbuka Studio project.')}return}
if(q.tagName!='SELECT'||q.id=='impn')return;if(q.id=='root')P.root=NOTES.indexOf(v);else if(q.id=='len')P.len=+v;else if(q.id=='rhythm'){if(!RH[v])return;P.P[P.cur]=pat(v)}else P[q.id]=v;save();show()});
show();
// ---- recorded samples only ----
const GM='https://gleitz.github.io/midi-js-soundfonts/',KIT='https://tonejs.github.io/audio/drum-samples/acoustic-kit/',dec=new OfflineAudioContext(2,1,44100),BANK={};
const NN='C,Db,D,Eb,E,F,Gb,G,Ab,A,Bb,B'.split(','),nn=m=>NN[m%12]+(Math.floor(m/12)-1),status=t=>$('#st').textContent=t;
$('header').insertAdjacentHTML('beforeend','<small id="st"></small>');
for(const k in MF)delete MF[k];
'acoustic_grand_piano,bright_acoustic_piano,electric_piano_1,electric_piano_2,harpsichord,clavinet,celesta,dulcimer,drawbar_organ,church_organ,reed_organ,accordion,harmonica,acoustic_guitar_nylon,acoustic_guitar_steel,electric_guitar_jazz,electric_guitar_clean,electric_guitar_muted,sitar,koto,banjo,shamisen,orchestral_harp,violin,viola,cello,contrabass,tremolo_strings,pizzicato_strings,string_ensemble_1,trumpet,muted_trumpet,trombone,tuba,french_horn,brass_section,alto_sax,tenor_sax,oboe,english_horn,bassoon,clarinet,piccolo,flute,recorder,pan_flute,shakuhachi,whistle,shanai,kalimba'.split(',').forEach(g=>MF[g.split('_').map(w=>w[0].toUpperCase()+w.slice(1)).join(' ')]=g);
if(!MF[P.cin])P.cin='Electric Piano 1';if(!MF[P.min])P.min='Sitar';
const decode=b64=>dec.decodeAudioData(Uint8Array.from(atob(b64),c=>c.charCodeAt(0)).buffer);
function font(url){return BANK[url]||(BANK[url]=(async()=>{status('Loading sounds…');const t=await(await fetch(url)).text(),o={};await Promise.all([...t.matchAll(/"([A-G]b?\d)"\s*:\s*"data:audio\/\w+;base64,([^"]+)"/g)].map(async m=>o[m[1]]=await decode(m[2])));status('Sounds ready');return o})().catch(e=>{delete BANK[url];status('Sound download failed. Check your internet and tap again.');return{}}))}
const BUF={};async function load(name){const g=MF[name];if(!BUF[g])BUF[g]=await font(GM+'FluidR3_GM/'+g+'-mp3.js')}
function play(r,b,t,dest,vol,pan=0,rate=1,len){const s=r.c.createBufferSource(),g=r.c.createGain(),p=r.c.createStereoPanner();s.buffer=b;s.playbackRate.value=rate;p.pan.value=pan;g.gain.setValueAtTime(vol,t);if(len){g.gain.setValueAtTime(vol,t+len);g.gain.linearRampToValueAtTime(0,t+len+.25);s.stop(t+len+.3)}s.connect(g).connect(p).connect(dest);s.start(t)}
hit=(r,n,t,v=.8,pan=0,pt=0)=>{if(SAMPLES[n])play(r,SAMPLES[n],t,r.bus.Beat.g,v,pan,2**(pt/12));else if(r.c==ctx)status('No recording for '+n+' yet. Import one in Create beat.')};
note=(r,bus,inst,m,t,len,v=.3)=>{const go=at=>{const b=BUF[MF[inst]]?.[nn(m)];if(b)play(r,b,at,r.bus[bus].g,Math.min(1,v*3),0,1,Math.max(len,.3))};if(BUF[MF[inst]])go(t);else load(inst).then(()=>r.c==ctx&&go(ctx.currentTime))};
// your own recordings, kept in this browser
const DB=new Promise(ok=>{const q=indexedDB.open('ds-samples');q.onupgradeneeded=()=>q.result.createObjectStore('s');q.onsuccess=()=>ok(q.result);q.onerror=()=>ok(null)});
DB.then(db=>{if(!db)return;db.transaction('s').objectStore('s').openCursor().onsuccess=async e=>{const c=e.target.result;if(!c)return;const k=c.key,v=c.value.slice(0);c.continue();SAMPLES[k]=await dec.decodeAudioData(v)}});
document.addEventListener('change',async e=>{if(e.target.id!='imp'||!e.target.files[0])return;const n=$('#impn').value,raw=await e.target.files[0].arrayBuffer();try{SAMPLES[n]=await dec.decodeAudioData(raw.slice(0))}catch(x){return status('That audio file could not be read.')}const db=await DB;db?.transaction('s','readwrite').objectStore('s').put(raw,n);status(n+' is ready')});
const oldShow=show;show=()=>{oldShow();if(view=='beat')$('#m').insertAdjacentHTML('afterbegin',`<div class="r">Import a recording for ${sel('impn',Object.keys(INST),'Darbuka Dum')}<input type="file" id="imp" accept="audio/*"></div>`);if(view=='home')$('#m').insertAdjacentHTML('beforeend','<p><small>Instrument samples: FluidR3 GM (CC BY 3.0) and Tabla from midi-js-soundfonts; drum kit from the Tone.js examples.</small></p>')};
const jobs=Object.entries({Kick:'kick',Snare:'snare','Closed Hat':'hihat','High Tom':'tom1','Mid Tom':'tom2','Low Tom':'tom3'}).map(async([n,f])=>{try{SAMPLES[n]=await dec.decodeAudioData(await(await fetch(KIT+f+'.mp3')).arrayBuffer())}catch(e){status('Drum kit download failed.')}});
for(const[n,g]of[['Upright Bass','acoustic_bass'],['Fretless Bass','fretless_bass'],['Slap Bass','slap_bass_1'],['Picked Bass','electric_bass_pick']])font(GM+'FluidR3_GM/'+g+'-mp3.js').then(o=>SAMPLES[n]=o.C2);
font(GM+'Tabla/synth_drum-mp3.js').then(o=>{Object.keys(o).filter(k=>/[456]$/.test(k)&&o[k].getChannelData(0).some(x=>Math.abs(x)>.05)).slice(0,12).forEach((k,i)=>{const n='Tabla stroke '+(i+1);INST[n]={c:'Real tabla'};SAMPLES[n]=o[k]});if(view=='beat')show()});
load(P.cin);load(P.min);show();
</script></html>
