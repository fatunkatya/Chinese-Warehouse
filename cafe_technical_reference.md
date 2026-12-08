# Техническая справка из family-cafe-personal-crowd.html

Ниже — выдержки из исходника, не самостоятельный модуль. Не переносить зависимости кафе.

## Сенсорное управление и drag-and-drop
Pointer Events: один активный pointerId, setPointerCapture, порог движения 12 CSS px, координаты clientX/clientY, проверка попадания через getBoundingClientRect. Ghost должен иметь pointer-events:none; touch-action:none только на интерактивных предметах, не на прокручиваемых меню. На pointercancel очищать состояние. Короткое нажатие отделять от drag.

```js
function pointerStart(e){if(drag||e.button!==0)return;if(document.documentElement.dataset.entry!=='playing'||!current||roundLocked||$('shop').classList.contains('open')||!$('overlay').classList.contains('hidden'))return;
 let wholeTray=e.target.closest('#trayZone');
 if(wholeTray&&!tray.length)return;
 let item=e.target.closest('.food, #trayItems img, .pet-hideout .pet-sprite');
 if(!item&&!wholeTray)return;e.preventDefault();let from=wholeTray&&!item?'wholeTray':item.classList.contains('pet-sprite')?'pet':item.classList.contains('food')?'stock':'tray';
 let k=from==='pet'?'pet':from==='stock'?item.dataset.key:from==='tray'?tray[+item.dataset.index]:null;
 drag={pointerId:e.pointerId,source:from==='pet'?item:null,hintSource:from==='stock'?item:null,from,key:k,index:item?+item.dataset.index:-1,x:e.clientX,y:e.clientY,moved:false};
 if(from==='wholeTray'||from==='tray'){$('trayZone').classList.add('tray-moving');$('trayZone').style.setProperty('--drag-x','0px');$('trayZone').style.setProperty('--drag-y','0px');}
 else{let ghost=$('dragGhost');ghost.src=item.src;ghost.style.display='none';ghost.style.left=e.clientX-42+'px';ghost.style.top=e.clientY-42+'px';}
 (item||wholeTray).setPointerCapture?.(e.pointerId);if(from==='pet')item.style.opacity='0'}
function pointerMove(e){if(!drag||drag.pointerId!==e.pointerId)return;e.preventDefault();let dx=e.clientX-drag.x,dy=e.clientY-drag.y;
 if(Math.hypot(dx,dy)>12){if(!drag.moved)hideProductHint();drag.moved=true;}
 if(drag.from==='wholeTray'||drag.from==='tray'){$('trayZone').style.setProperty('--drag-x',dx+'px');$('trayZone').style.setProperty('--drag-y',dy+'px');}
 else if(drag.moved){let g=$('dragGhost');g.style.display='block';g.style.left=e.clientX-42+'px';g.style.top=e.clientY-42+'px';}
 if(drag.key==='ice')showIceTarget(drag.moved?iceDropTarget(e.clientX,e.clientY):null)}
function inside(rect,x,y){return x>=rect.left&&x<=rect.right&&y>=rect.top&&y<=rect.bottom}
function clearDrag(){
 const previous=drag;
 drag=null;
 if(previous.source)previous.source.style.opacity='1';
 showIceTarget(null);
 $('dragGhost').style.display='none';$('trayZone').classList.remove('tray-moving');
 $('trayZone').style.removeProperty('--drag-x');$('trayZone').style.removeProperty('--drag-y');
 return previous;
```

## Китайская речь
Исходник использует Web Speech API, загружает голоса асинхронно, предпочитает zh-CN/cmn, допускает импорт MP3. Не гарантировать наличие китайского голоса или офлайн-доступность. Использовать пользовательский жест для запуска, отменять предыдущую реплику, обрабатывать ошибки и тайм-аут.
```js
let speechRun=0, speechPending=null, speechStatus='Ожидание проверки';
function voiceStatus(t){speechStatus=t;let x=document.getElementById('speechDiagnostic');if(x)x.textContent=t}
function say(t=$('han').textContent||current?.han,group=groupOf(),done=null){
 const run=++speechRun; if(speechPending)speechPending(); let ended=false,timer,utterance;
 const finish=()=>{if(ended)return;ended=true;clearTimeout(timer);if(speechPending===finish)speechPending=null;done?.()};speechPending=finish;
 if(!t||quiet){finish();return}if(mp3s[t]){let a=new Audio(mp3s[t]);a.onended=finish;a.onerror=finish;a.play().catch(finish);return}
 if(!('speechSynthesis' in window)||!('SpeechSynthesisUtterance' in window)){voiceStatus('Браузер не поддерживает синтез речи');finish();return}
 const synth=window.speechSynthesis; synth.cancel();synth.resume();let tried=new Set(),startedAt=Date.now(),japanese=t==='だってばよ！';
 function attempt(){if(run!==speechRun||ended)return;let all=synth.getVoices(),cn=all.filter(isChineseVoice),ja=all.filter(v=>/^ja/i.test(v.lang));let jp=japanese&&ja.length;let pool=jp?ja:cn;
 let re=group==='male'?/(male|man|yunxi|yunyang|kangkang|xiaogang|danny)/i:group==='female'?/(female|woman|xiaoxiao|huihui|tingting)/i:/(child|kid|xiaoyi|xiaobei)/i;
 pool=pool.slice().sort((a,b)=>score(b)-score(a));function score(v){return (v.voiceURI===voiceMap[group]?100:0)+(/^(zh[-_]?(CN|Hans|SG)|cmn)/i.test(v.lang)?20:0)+(/^yue|zh[-_]HK/i.test(v.lang)?-20:0)+(re.test(v.name)?5:0)+(v.localService?2:0)}
 let v=pool.find(v=>!tried.has(v.voiceURI+'|'+v.lang));if(!v&&!pool.length&&Date.now()-startedAt<1200){timer=setTimeout(attempt,150);return}let key=v?v.voiceURI+'|'+v.lang:'default';if(tried.has(key)||Date.now()-startedAt>8500){voiceStatus('Озвучка недоступна. Проверьте китайский голос и настройки звука. Последняя ошибка: '+speechStatus);finish();return}tried.add(key);
 let u=new SpeechSynthesisUtterance(japanese&&!jp?'达特巴哟！':t);utterance=u;u.lang=v?.lang||(jp?'ja-JP':'zh-CN');if(v)u.voice=v;u.rate=jp?.95:group==='child'?.83:.78;u.pitch=jp?1.2:group==='child'?1.38:group==='male'?.82:1.06;
 let settled=false;function fail(reason){if(settled||ended||run!==speechRun)return;settled=true;clearTimeout(timer);voiceStatus(reason);u.onend=u.onerror=u.onstart=null;synth.cancel();timer=setTimeout(attempt,80)}
 u.onstart=()=>{if(settled||ended)return;clearTimeout(timer);voiceStatus('Воспроизведение: '+(v?.name||u.lang));timer=setTimeout(()=>{synth.cancel();finish()},Math.max(12000,t.length*800))};u.onend=()=>{if(!settled){settled=true;finish()}};u.onerror=e=>{if(['canceled','interrupted'].includes(e.error)){finish();return}fail(e.error||'Ошибка синтеза')};timer=setTimeout(()=>fail('Нет начала воспроизведения'),2200);try{synth.speak(u)}catch(e){fail(e.message)}}attempt();
}
```

## Звуки
В исходном HTML нет встроенных аудио data URI. Эффекты синтезируются Web Audio. Следующие функции можно адаптировать; quiet, fxEnabled и fxContext — переменные состояния.
```js
function unlockFx(){try{if(!fxContext)fxContext=new (window.AudioContext||window.webkitAudioContext)();if(fxContext.state==='suspended')fxContext.resume().catch(()=>{})}catch{}}document.addEventListener('pointerdown',unlockFx,{passive:true});document.addEventListener('keydown',unlockFx);
function cafeFx(notes){if(quiet||!fxEnabled||!fxContext||fxContext.state!=='running')return;try{notes.forEach((f,i)=>{let o=fxContext.createOscillator(),g=fxContext.createGain(),t=fxContext.currentTime+i*.09;o.type='sine';o.frequency.value=f;g.gain.setValueAtTime(.001,t);g.gain.linearRampToValueAtTime(.055,t+.015);g.gain.exponentialRampToValueAtTime(.001,t+.14);o.connect(g);g.connect(fxContext.destination);o.start(t);o.stop(t+.15)})}catch{}}
const techCoin=showCoinBurst;showCoinBurst=function(...a){cafeFx([660,880]);let el=$('person');if(el&&el.animate&&!matchMedia('(prefers-reduced-motion: reduce)').matches)el.animate([{filter:'brightness(1)'},{filter:'brightness(1.13)'},{filter:'brightness(1)'}],{duration:420});return techCoin(...a)};
const techBuy=buy;buy=function(...a){let ok=techBuy(...a);if(ok)cafeFx([523,659,784]);return ok};const techToast=achToast;achToast=function(){if(!achTimer&&achQueue.length)cafeFx([784,988,1175]);return techToast()};
```

## Полноэкранный режим и планшет
В исходнике есть обработчики fullscreenchange и webkitfullscreenchange, кнопка menuFullscreen вызывает fullscreenBtn.click(). Для новой игры рекомендуется независимый обработчик requestFullscreen/exitFullscreen с проверкой поддержки и обработкой отказа; это рекомендация, не извлечённая функция. Исходник использует адаптивные CSS media queries orientation, проценты, clamp, object-fit:contain; при resize пересчитывает расположение объектов. Для словаря использует visualViewport.width/height и offsetLeft/offsetTop, подписку на resize/scroll. Не привязывать размеры новой игры к фиксированному экрану кафе.
