---
name: zerdeli-tariffs-boxes
description: Тарифы и сундуки (treasure box) на тренингах Zerdeli и таблица «Zbox range». Для «расставь сундуки», «тариф и сундуки», ссылок zerdeli.app/admin/trainings, «обнови реестр».
---

# Zerdeli: тарифы, сундуки и таблица «Zbox range»

Пользователь — Дамир, админ Zerdeli. Пишет коротко по-русски, обычно присылает ссылку на тренинг `https://zerdeli.app/admin/trainings/{uuid}/chapter` и фразу вроде «расставь сундуки», «тариф и сундуки расставить», «обнови реестр». Отвечай по-русски, коротко: что сделал, цифры, что проверил.

Работа идёт через браузер пользователя (Claude in Chrome; если расширение не отвечает — встроенный браузер чата, где админка уже открыта). JS запускай во вкладке админки: только там есть токен.

---

## 1. Жёсткие правила (нарушать нельзя)

- Пароли и данные для входа не вводить никогда. Если сессия разлогинилась — сказать пользователю, самому не входить.
- Токен (`localStorage['auth-token']`) не выводить и никуда не копировать. Почту пользователя не светить.
- Не публиковать и не снимать с публикации без прямой просьбы (`PUT /trainings/{uuid}/publish` — только по просьбе).
- Ничего не удалять самому: ни сундуки, ни планеты, ни тренинги, ни тарифы. Сказать пользователю, что удалить (со ссылкой), он удалит сам.
- `award-statistics` содержит имена и телефоны учеников — никогда их не выводить, только количество.
- Сундуки не пересоздавать: у нового сундука новый ID, и ученики соберут награды второй раз. Менять можно награды (`PATCH`, ID тот же) и порядок внутри главы.
- Тарифы не пересоздавать: у нового тарифа новый ID, награды в сундуках пропадут. Править существующий с тем же `id`. Дублей не создавать.
- Описание тарифа (`details`) не трогать без просьбы (кроме копирования из шаблона при создании нового тарифа).
- Не трогать:
  - Алтын сақа (все тренинги, тариф «50 Күндік»);
  - 184 «Ежелгі Қазақстан»;
  - 166 Іргетас — Күндік не трогать; остальные сундуки поставят позже (награды рассчитаны на 16 сундуков);
  - 57, 58 Get Ready — сундуки не трогать;
  - скрытые тарифы «НЕ ТРОГАТЬ, НЕ ДАВАЙТЕ ДОСТУП» — их награды в сундуках сохранять как есть;
  - скрытые листы истории кэшбэка в «Zbox range» — не открывать, не переименовывать, не показывать.
- Перед правкой существующего тренинга сохранить копию в `localStorage` (`__<что>_backup_<id>`).
- Сначала пилот на одном тренинге, потом остальные. Каждый шаг проверять через API.

---

## 2. Где ставить сундуки

Номера планет сквозные по всему тренингу. P — число планет.

**Обязательно для любой схемы:**
- Последним в тренинге всегда идёт планета, иначе последний сундук не откроется.
- Сундук никогда не стоит первым в главе (сразу после начала главы) — такой сундук не откроется. Сундук всегда ставится сразу после планеты своей главы.
- Два сундука подряд не ставить.

**Новая схема** — новые тренинги и тренинги, где сундуки ещё не открывали (математика, 1–2 сынып, Мега, II–IV тоқсан):
- сундуки после 1-й, 3-й, 5-й… планеты;
- после последней планеты сундука нет;
- если P нечётное, последний сундук — после планеты P−1;
- n = ceil(P/2). Пример: P=17 → после 1,3,5,7,9,11,13,15,16 → 9 сундуков.

**Старые тренинги, где ученики уже открывали сундуки** — позиции не двигать. Если последним стоит сундук, добавить в конец пустую планету без тестов: «Қорытынды» (казахский), «Итог» (русский: в названии «класс»/«четверть»), «Finish» (английский). Если открывал только тестировщик и везде 0 zp — считать, что не открывали.

**Английский** — по одному сундуку в конце каждой главы; в последней главе сундук стоит перед последней планетой. n = число глав.

**Іргетас (166)** — как старая математика, награды на 16 сундуков; не трогать без просьбы.

Как понять, открывали ли: `GET /trainings/{uuid}/award-statistics?page=1` → `meta.total`. 0 — не открывали. Если >0, проверить, что все записи `z_point === 0` (тестировщик) — тогда тоже «не открывали». Имена/телефоны не выводить.

---

## 3. Сколько наград

На каждый тариф с галочкой сундуков (`treasureBoxEnabled`), включая Күндік:
- всего = round(20% × `discountedPrice`);
- полная = ceil(всего / n), половина = ceil(полная / 2), четверть = ceil(полная / 4).

| Тариф | Цена со скидкой | Всего zp |
|---|---|---|
| Тоқсандық (14400 −50%, 90 дн.) | 7200 | 1440 |
| Жылдық (24000 −50%, 365 дн.) | 12000 | 2400 |
| 3 Айлық / Тоқсандық (английский) | 7200 | 1440 |
| Жылдық Іргетас | 2970 | 594 |
| Күндік (1 день) | 990 | 198 |
| «3 Күндік» (только 139 «1-сынып») | 100 | ровно 100 |
| Basic, PRO, Free (0 ₸) | — | наград нет |

«3 Күндік» (139): база floor(100/n), последние (100 − база·n) сундуков получают +1.

**Диапазоны.** M — сумма XP всех планет от начала тренинга до этого сундука. На каждый тариф три строки (`rewardType: 3`):

| min | max | zp |
|---|---|---|
| round(0,5·M)+1 | round(0,8·M) | четверть |
| round(0,8·M)+1 | round(0,9·M) | половина |
| round(0,9·M)+1 | M | полная |

Пример (239, P=17, n=9): Тоқсандық 40/80/160, Күндік 6/11/22; первый сундук M=296 → 149–237 / 238–266 / 267–296.

**Когда пересчитывать:** изменились тесты (XP) → диапазоны; добавили/убрали планеты или главы → число сундуков, награды, диапазоны; изменилась цена → награды; пересоздали тариф → внести награды заново. Планета без тестов даёт 0 XP: когда тесты добавят, диапазоны сундуков после неё пересчитать.

---

## 4. Тарифы для нового тренинга

Если тарифов нет — создать по шаблону (оба с `treasureBoxEnabled: true`, `isPublished: true`, `isForCentres: false`):

| Тренинг | Тарифы |
|---|---|
| Математика по четвертям (I/III… четверть/тоқсан, уровень A/B) | Копия тарифов 197 (uuid `a31ae5c5-1d0a-4cb9-a223-69f91685fead`): Күндік 990, 1 день + Тоқсандық 14400 −50% = 7200, 90 дней; `details` копировать из 197 |
| Годовые «I–IV тоқсан» / Мега, уровень B/А | Жылдық 24000 −50% = 12000, 365 дней, без `details` + Күндік 990, 1 день |
| Английский | 3 Айлық 7200 (уточнить у пользователя) |

`hasFreePlan` брать из тренинга (по умолчанию не включать). Включение `hasFreePlan` само создаёт тариф «Free» (0 ₸, 28 дней, без сундуков).

Если тарифы уже есть: не создавать новые. Нужна галочка — `POST` со всеми тарифами с их `id` и всеми полями, меняя только `treasureBoxEnabled`. Цена, название, дни не те — спросить, потом править существующий тариф с тем же `id`.

---

## 5. Порядок работы с одним тренингом

1. **Осмотр** (скрипт A): название, опубликован, класс, предмет, главы, P, XP, планеты с 0 XP, сундуки, тарифы.
2. **Тарифы** (скрипт B): создать по шаблону или включить галочку. Проверить ID, цены, `details`.
3. **Сундуки.**
   - Нет сундуков → создать по схеме из раздела 2 (скрипт C), пауза 400 мс между запросами.
   - Сундуки есть и их не открывали → переставить внутри главы через `POST /trainings/{uuid}/chapters` (ID сохраняются), недостающие создать, лишние — попросить пользователя удалить. Если сундук нужно перенести в другую главу — так нельзя (500); ставь его после первой планеты своей главы или создай новый в нужном месте, а старый пусть удалит пользователь.
   - Сундуки открывали → позиции не трогать, только награды (`PATCH`) и при необходимости финальная пустая планета.
4. **Проверка через API** (скрипт D): позиции, награды по всем тарифам, нет сундука в начале главы, последний элемент — планета.
5. **Проверка в админке:** перезагрузить страницу, `find` «first Treasure box» → `scroll_to` → карандаш у сундука (≈ x 1302–1320 при кадре 1438×832) → подождать 7 секунд (награды грузятся медленно) → скриншот → закрыть ✕ (≈ 1008,78), ничего не сохраняя.
6. **Отчёт** (по-русски, 3–6 строк): тарифы с ID и ценами; сколько сундуков и после каких планет; награды ¼/½/полная по тарифам; что проверено. Не публиковать. Предложить обновить «Реестр тренингов».

---

## 6. API

База `https://backend.zerdeli.app/api`, заголовки `Accept: application/json`, `Content-Type: application/json`, `Authorization: Bearer <токен>`.

**Тренинги**
- `GET /trainings?perPage=100&page=N` — список (≈193, `meta.last_page`).
- `GET /trainings/{uuid}?withChaptersSubchapters=true&withTariffs=true` — `id, name, isPublished, hasFreePlan, grades[{name}], subjects, chapters[{order, subchapters[{id, uuid, name, type, order, xp, quizzesCount}]}]`. `type`: 1 — планета, 2 — сундук. Сортировать главы по `order`, подглавы внутри по `order`.
- `PUT /trainings/{uuid}` — полный объект тренинга (настройки энергии и т. п.). **Баг:** публикует скрытые тарифы. Перед `PUT` снять копию тарифов, после — сравнить и восстановить через `POST /tariffs/training/{uuid}`.
- `PUT /trainings/{uuid}/publish` — переключает публикацию. Только по просьбе.
- `GET /trainings/{uuid}/award-statistics?page=N` — открытия сундуков; `meta.total`. Персональные данные — не выводить. `box_id` ≠ ID подглавы.

**Сундуки**
- `POST /training-treasures {rewards, prevId}` — создаёт сундук сразу после подглавы `prevId` (в её главе). Имя «<планета> Treasure».
- `GET /training-treasures/{uuid}` — `rewards[{tariff_id, min, max, zp, reward_type}]`.
- `PATCH /training-treasures/{uuid} {rewards:[{tariffId, rewardType:3, min, max, zp}]}` — **заменяет все награды** сундука: передавать по всем тарифам сразу (включая «НЕ ТРОГАТЬ» как есть). `prevId` игнорирует. 422 — у тарифа нет галочки сундуков.

**Тарифы**
- `GET /tariffs/training/{uuid}` — `id, name, price, discount, discountedPrice, days, type, treasureBoxEnabled, isPublished, isForCentres, centreDiscount, centerIds, details`.
- `POST /tariffs/training/{uuid} {hasFreePlan, tariffs:[…]}` — синхронизирует весь список: тариф с `id` правится, без `id` создаётся, пропущенный, скорее всего, удалится. `details: null` и `[]` — одно и то же.

**Главы**
- `POST /trainings/{uuid}/chapters {chapters}` — полная структура из `GET`. Новая подглава `{name, order}` без `id` = новая планета. Перенумеровать `order` подряд с 1: глава, её подглавы, следующая глава… Перестановка внутри главы сохраняет ID. Перенос подглавы в другую главу → 500, невозможно.

---

## 7. Код (вставлять во вкладку админки)

После любой навигации `window.*` пропадают — определить заново.

```js
window.__tok=()=>{let t=localStorage.getItem('auth-token');try{const p=JSON.parse(t);if(typeof p==='string')t=p;}catch(e){}return t;};
window.__raw=async(method,path,body)=>{const r=await fetch('https://backend.zerdeli.app/api'+path,{method,headers:{Accept:'application/json','Content-Type':'application/json',Authorization:'Bearer '+__tok()},body:body?JSON.stringify(body):undefined});let d=null,tx='';try{tx=await r.text();d=JSON.parse(tx);}catch(e){}return{status:r.status,data:d,text:tx.slice(0,300)};};
window.__GET=async(path)=>{for(let a=0;a<8;a++){try{const r=await __raw('GET',path);if(r.status===200&&r.data)return r.data.data!==undefined?r.data.data:r.data;}catch(e){}await new Promise(res=>setTimeout(res,1500*(a+1)));}throw new Error('GET failed '+path);};
window.__seq=det=>{const out=[];[...det.chapters].sort((a,b)=>(a.order-b.order)||(a.id-b.id)).forEach((c,ci)=>[...(c.subchapters||[])].sort((a,b)=>(a.order-b.order)||(a.id-b.id)).forEach(s=>out.push({...s,ci})));return out;};
window.__tiers=(M,f,tid)=>[{tariffId:tid,rewardType:3,min:Math.round(.5*M)+1,max:Math.round(.8*M),zp:Math.ceil(f/4)},{tariffId:tid,rewardType:3,min:Math.round(.8*M)+1,max:Math.round(.9*M),zp:Math.ceil(f/2)},{tariffId:tid,rewardType:3,min:Math.round(.9*M)+1,max:M,zp:f}];
window.__U=location.pathname.split('/')[3];
```

**A. Осмотр**
```js
const det=await __GET('/trainings/'+__U+'?withChaptersSubchapters=true&withTariffs=true');
const tf=await __GET('/tariffs/training/'+__U); const seq=__seq(det);
let P=0,xp=0,zero=0; seq.forEach(s=>{if(s.type===1){P++;xp+=s.xp||0;if(!s.xp)zero++;}});
const st=await __raw('GET','/trainings/'+__U+'/award-statistics?page=1');
(det.id+' «'+det.name+'» pub:'+det.isPublished+' free:'+det.hasFreePlan+' grade:'+det.grades.map(g=>g.name)+' subj:'+(det.subjects||[]).map(s=>s.name)
+' | главы '+det.chapters.map(c=>(c.subchapters||[]).length).join('/')+' | P '+P+' xp '+xp+' 0xp '+zero
+' | сундуков '+seq.filter(s=>s.type===2).length+' открытий '+(st.data&&st.data.meta?st.data.meta.total:'?')
+' | тарифы: '+tf.map(t=>t.id+':'+t.name+':'+t.discountedPrice+':'+t.days+'d:tb'+t.treasureBoxEnabled+':pub'+t.isPublished).join(', ')).replace(/[=&?]/g,'~')
```

**B. Тарифы по шаблону 197 (только если тарифов нет)**
```js
const tpl=(await __GET('/tariffs/training/a31ae5c5-1d0a-4cb9-a223-69f91685fead')).filter(x=>/^(Күндік|Тоқсандық)$/.test(x.name));
const r=await __raw('POST','/tariffs/training/'+__U,{hasFreePlan:false,tariffs:tpl.map(x=>({name:x.name,price:x.price,discount:x.discount,days:x.days,type:x.type,treasureBoxEnabled:true,isPublished:true,isForCentres:false,centreDiscount:null,centerIds:[],details:x.details}))});
// для «I–IV тоқсан»: Күндік из шаблона + {name:'Жылдық',price:24000,discount:50,days:365,type:<как у Тоқсандық из шаблона>,treasureBoxEnabled:true,isPublished:true,isForCentres:false,centreDiscount:null,centerIds:[],details:[]}
// после POST: GET тарифов → проверить названия, цены со скидкой, дни, tb, details
```

**C. Сундуки по новой схеме (если сундуков нет)**
```js
const seq=__seq(await __GET('/trainings/'+__U+'?withChaptersSubchapters=true'));
const planets=[];let cum=0;seq.forEach(s=>{if(s.type===1){cum+=s.xp||0;planets.push({id:s.id,M:cum});}});
const P=planets.length,S=[];for(let i=1;i<P;i+=2)S.push(i);if(P%2===1&&P>1)S.push(P-1);const n=S.length;
const tb=(await __GET('/tariffs/training/'+__U)).filter(x=>x.treasureBoxEnabled&&x.isPublished&&x.discountedPrice>0);
const plan=S.map(i=>{const p=planets[i-1];return{prevId:p.id,rewards:tb.flatMap(t=>__tiers(p.M,Math.ceil(Math.round(t.discountedPrice*0.2)/n),t.id))};});
const st=[];for(const b of plan){const r=await __raw('POST','/training-treasures',b);st.push(r.status);await new Promise(z=>setTimeout(z,400));}
```
Для английского вместо S — последняя планета каждой главы, в последней главе — предпоследняя планета.

**D. Проверка**
```js
const det2=await __GET('/trainings/'+__U+'?withChaptersSubchapters=true');const seq2=__seq(det2);
let k=0;const pos=[],boxes=[];seq2.forEach((s,i)=>{if(s.type===1)k++;else if(s.type===2){pos.push(k);boxes.push({...s,first:!seq2[i-1]||seq2[i-1].ci!==s.ci});}});
// сравнить награды каждого сундука (GET /training-treasures/{uuid}) с plan; вывести:
// pos, число несовпадений, boxes.filter(b=>b.first).length (должно быть 0), seq2.at(-1).type (должно быть 1)
```

---

## 8. Особенности браузера

- Вывод JS обрезается ≈1000 символов; символы `= & ?` заменять: `.replace(/[=&?]/g,'~')`.
- Ожидание дольше ≈35 с в одном вызове роняет инструмент: долгие задачи запускать в фоне `(async()=>{…})()` с прогрессом в `window.*`, опрашивать по 25–30 с.
- Не больше 3 параллельных потоков (иначе 429), между записями пауза 400 мс.
- «failed in the extension» — сначала проверить, что уже сделано, потом повторять (иначе дубли сундуков).
- Вкладку пользователя использовать; новую открывать только когда нужны две страницы (админка + таблица).

---

## 9. Таблица «Zbox range»

https://docs.google.com/spreadsheets/d/1L-8jgU3X_ALuKQqX7SYjYNklp-efffDMaj1wJVHOwT0/edit

Видимые листы: «Правила», «Реестр тренингов», «Калькулятор», «Казна» (старый, не трогать). Скрыты 7 листов «СТАРОЕ_…» и 13 листов истории кэшбэка/челленджей — не трогать.

**«Правила»** — правила из разделов 2–4 этого скилла. При изменении правил обновлять лист (дата в A2).

**«Реестр тренингов»** — по строке на каждый тренинг с сундуками, только данные с платформы, руками не правят.
- A1 заголовок, A2 пояснение с датой, A3 сводка статусов, шапка в строке 5, данные с 6-й.
- Колонки A–Q: ID · Тренинг (ссылка на админку) · Класс · Опубликован · Тарифы с наградами · Цена со скидкой · Всего наград · Схема (с 1-й планеты / каждые 2 / по главам / своя) · Планет («21 + финал») · Сундуков · XP · Награды ¼ / ½ / полная (через « + » по тарифам) · Планет с 0 XP · Статус (ОК / проверить / ждёт тестов / частично) · Что не так · Проверено · Открытий сундуков.
- Порядок: опубликованные, потом неопубликованные; внутри — математика, потом английский; затем класс и название.
- Статус «проверить»: последним стоит сундук; сундук в начале главы; два сундука подряд; нет наград у тарифа с галочкой; награды не по формуле; диапазоны устарели (XP изменился); награды на тарифе без галочки или на Basic/PRO; нет тарифа с галочкой. «ждёт тестов» — всё верно, но есть планеты с 0 XP. «частично» — 166.

**«Обнови реестр»** (≈6 минут на 193 тренинга):
1. Во вкладке админки запустить сборщик в фоне (код ниже), опрашивать `__REGP` раз в 25–30 с до `fin:true`.
2. Собрать HTML-таблицу (шапка + строки, ссылки `<a href>`, цвет статуса: ОК `#d9ead3`, проверить `#f4cccc` жирный, ждёт тестов `#fff2cc`, частично `#fce5cd`; рамки `#cccccc`, Arial 10). Отдельно текст для A2 (дата, число тренингов) и A3 (сводка статусов).
3. Перенос: во вкладке админки вставить фиксированную кнопку (`position:fixed; left:500px; top:300px; 300×120`), по клику — `navigator.clipboard.write([new ClipboardItem({'text/html':…,'text/plain':…})])`. Кликнуть её инструментом (≈650,360). Во вкладке таблицы: поле имени (слева вверху) → `A5` → Enter → `key ctrl+v`. A2 и A3 вставить отдельно (см. ниже).
4. После вставки HTML перенос строк сбрасывается: при ещё выделенном диапазоне нажать на панели «Перенос текста» → «Переносить по словам».
5. Если строк стало меньше, чем было, очистить хвост (вставить пустые строки).
6. Проверить: `fetch('/spreadsheets/d/<ID>/gviz/tq?tqx=out:csv&headers=0&sheet=Реестр тренингов&range=A6:Q200')` — число строк и счётчики статусов. Кнопку из админки удалить, свою вкладку таблицы закрыть.

**Запись отдельных ячеек** (тексты в «Правила», A2/A3 реестра) — только вставкой, не набором (автодополнение портит кириллицу): поле имени → адрес → Enter, затем во вкладке таблицы:
```js
window.__paste=t=>{const dt=new DataTransfer();dt.setData('text/plain',t);(document.querySelector('#waffle-rich-text-editor')||document.activeElement).dispatchEvent(new ClipboardEvent('paste',{clipboardData:dt,bubbles:true,cancelable:true}));};
```
Новые строки — правый клик по номеру строки → «Вставить строки выше». Перед кликами по координатам делать свежий скриншот: размер окна может меняться.

**Сборщик для реестра** (во вкладке админки, после помощников из раздела 7):
```js
window.__REG={};window.__REGP={done:0,err:[]};
window.__analyze=async(tr)=>{
 const det=await __GET('/trainings/'+tr.uuid+'?withChaptersSubchapters=true');const seq=__seq(det);
 if(!seq.some(s=>s.type===2))return{id:tr.id,noBoxes:true,pub:tr.isPublished,name:tr.name};
 const chs=[...det.chapters].sort((a,b)=>(a.order-b.order)||(a.id-b.id));
 let P=0,cum=0;const boxes=[],planets=[],issues=[];
 seq.forEach((s,i)=>{if(s.type===1){P++;cum+=s.xp||0;planets.push(s);}else if(s.type===2){const pv=seq[i-1];boxes.push({uuid:s.uuid,pos:P,M:cum,ci:s.ci,first:!pv||pv.ci!==s.ci,afterBox:pv&&pv.type===2,idx:i});}});
 const last=seq[seq.length-1],lp=planets[planets.length-1];
 const fin=last.type===1&&!(lp.xp>0)&&!(lp.quizzesCount>0)&&/^(итог|қорытынды|finish)/i.test((lp.name||'').trim());
 const Preal=fin?P-1:P,zero=planets.filter((p,i)=>!(p.xp>0)&&!(fin&&i===planets.length-1)).length;
 if(last.type===2)issues.push('последним стоит сундук');
 const fb=boxes.filter(b=>b.first).map(b=>b.ci+1);if(fb.length)issues.push('сундук в начале главы '+fb.join(', '));
 if(boxes.some(b=>b.afterBox))issues.push('два сундука подряд');
 const pos=boxes.map(b=>b.pos).join(',');
 const sNew=[];for(let i=1;i<P;i+=2)sNew.push(i);if(P%2===1&&P>1)sNew.push(P-1);
 const sOld=[];for(let i=2;i<=Preal;i+=2)sOld.push(i);if(Preal%2===1)sOld.push(Preal);
 const byCh=boxes.length===chs.length&&boxes.every(b=>{const nx=seq[b.idx+1];return !nx||nx.ci!==b.ci||(b.ci===chs.length-1&&seq.length===b.idx+2);});
 const scheme=pos===sNew.join(',')?'с 1-й планеты':pos===sOld.join(',')?'каждые 2':byCh?'по главам':'своя: после '+pos;
 const tf=await __GET('/tariffs/training/'+tr.uuid);const n=boxes.length,nExp=tr.id===166?16:n;
 const rw=[];for(const b of boxes){const t=await __GET('/training-treasures/'+b.uuid);rw.push(t.rewards||[]);}
 const tb=tf.filter(t=>t.treasureBoxEnabled),keep=t=>/не трогать/i.test(t.name),noRw=t=>/^(basic|pro)$/i.test(t.name.trim())||!(t.discountedPrice>0);
 const tIds=new Set(tb.map(t=>t.id)),extra=new Set();rw.forEach(r=>r.forEach(w=>{if(!tIds.has(w.tariff_id))extra.add(w.tariff_id);}));
 if(extra.size)issues.push('награды на тарифе без галочки ('+[...extra].map(id=>{const t=tf.find(x=>x.id===id);return t?t.name:'id'+id;}).join(', ')+')');
 const cols={names:[],prices:[],totals:[],tiers:[]};
 for(const t of tb){cols.names.push(t.name.trim()+(t.isPublished?'':' (скрыт)'));cols.prices.push(t.discountedPrice);
  const sp=/^3\s*к[үу]нд/i.test(t.name.trim())&&t.discountedPrice===100,total=sp?100:Math.round(t.discountedPrice*0.2);cols.totals.push(noRw(t)?0:total);
  const trip=[...new Set(rw.map(r=>r.filter(w=>w.tariff_id===t.id).sort((a,b)=>a.min-b.min).map(w=>w.zp).join(' / ')).filter(Boolean))];
  cols.tiers.push(trip.length===0?'нет':trip.length<=2?trip.join(' | '):'разные');
  if(keep(t)||tr.id===166)continue;
  if(noRw(t)){if(rw.some(r=>r.some(w=>w.tariff_id===t.id)))issues.push('награды на '+t.name.trim());continue;}
  let miss=0,zpBad=0,rngBad=0;const base=Math.floor(100/nExp),plus=100-base*nExp;
  boxes.forEach((b,j)=>{const f=sp?base+(j>=nExp-plus?1:0):Math.ceil(total/nExp);
   const exp=[[Math.round(.5*b.M)+1,Math.round(.8*b.M),Math.ceil(f/4)],[Math.round(.8*b.M)+1,Math.round(.9*b.M),Math.ceil(f/2)],[Math.round(.9*b.M)+1,b.M,f]];
   const got=rw[j].filter(w=>w.tariff_id===t.id).sort((a,b)=>a.min-b.min);if(!got.length){miss++;return;}
   if(got.map(w=>w.zp).join()!==exp.map(e=>e[2]).join())zpBad++;
   if(got.map(w=>w.min+'-'+w.max).join()!==exp.map(e=>e[0]+'-'+e[1]).join())rngBad++;});
  const nm=t.name.trim();if(miss)issues.push(nm+': нет наград в '+miss+' из '+n);if(zpBad)issues.push(nm+': награды не по формуле в '+zpBad+' из '+n);if(rngBad)issues.push(nm+': диапазоны устарели в '+rngBad+' из '+n);}
 if(!tb.length)issues.push('нет тарифа с галочкой сундуков');
 let opened=0;try{const a=await __raw('GET','/trainings/'+tr.uuid+'/award-statistics?page=1');opened=a.data&&a.data.meta?a.data.meta.total:0;}catch(e){}
 return{id:tr.id,uuid:tr.uuid,name:det.name,pub:det.isPublished,grade:(det.grades||[]).map(g=>g.name).join(', '),scheme,P,fin,n,xp:cum,zero,cols,issues,opened};};
window.__status=x=>x.id===166?'частично':x.issues.length?'проверить':x.zero>0?'ждёт тестов':'ОК';
(async()=>{const all=[];for(let p=1;p<=2;p++){const r=await __raw('GET','/trainings?perPage=100&page='+p);all.push(...r.data.data);}
 const q=[...all];const w=async()=>{while(q.length){const tr=q.shift();try{__REG[tr.id]=await __analyze(tr);}catch(e){__REGP.err.push(tr.id+':'+e.message);}__REGP.done++;}};
 await Promise.all([w(),w(),w()]);__REGP.fin=true;})();
```
Строки реестра: только `!noBoxes`. Сортировка: опубликованные → неопубликованные; внутри математика, потом английский («по главам» или в названии English/GRADE/ағылшын); затем класс и название. В «Тарифы с наградами» основной тариф первым, Күндік вторым, «НЕ ТРОГАТЬ» последним (писать как «НЕ ТРОГАТЬ» (скрыт)). Для 23, 67, 77, 103, 187, 188, 192, 197 схема — «с 1-й планеты, сдвиг по главам: после …». «Что не так»: `issues` + пояснения (166 — «награды рассчитаны на 16 сундуков, поставлено N»; 139 — «"3 Күндік" (100 ₸): максимум 100 zp»; «последним стоит сундук» — что делать по открытиям; планеты с 0 XP — «после добавления тестов пересчитать диапазоны»).

---

## 10. Справка по состоянию (на 01.12.2026)

Источник правды — платформа. Если справка расходится с платформой, верь платформе и скажи пользователю.

- Реестр обновлён 01.12.2026: 93 тренинга с сундуками (44 опубликованных). ОК 46, проверить 45 (опубликованных 10), ждёт тестов 1, частично 1 (166).
- Опубликованные «проверить» на 01.12: диапазоны устарели (менялись тесты) в 54, 72, 76, 131, 132, 187, 199, 205, 234; в 86 «6-сынып. II тоқсан. B деңгейі» последним стоит сундук, его открывали 8 раз → нужна пустая финальная планета «Қорытынды». Пересчитывать/исправлять только после «да» пользователя (разрешение «везде, где устарели, можешь поменять» было, но если тесты сейчас правят — спросить).
- 234 (английский, пример по энергии): тесты в «Welcome back» добавлены — диапазоны сундуков 5–18 устарели, ждёт пересчёта.
- Опубликованы без сундуков: Алтын сақа, 184, NIS ағылшын, Алтын тұғыр/түлек, а также 238 «4 сынып математика C деңгейі» и GRADE 1–4 English II (211, 223, 228, 233) — сундуки там не ставили; спросить, если нужно.
- 139 «1-сынып»: тариф Күндік (994) больше не существует; сейчас Тоқсандық (834) + «3 Күндік» (998).
- 239 «5-класс. III четверть. Уровень B»: тарифы Күндік (1200) и Тоқсандық (1201), 9 сундуков после планет 1,3,5,7,9,11,13,15,16. Не опубликован.
- Энергия убрана со всех тренингов из списка пользователя (69 шт.); осталась только на 234 (15 / 86400) — не трогать без просьбы. Бесплатный план и интервал сердец 0 сохранены.
- Пустые финальные планеты в 197, 187, 188, 67, 103 пользователь удалил (проверено 01.12).
- 66: Basic 47500 — возможно опечатка, не трогали.
