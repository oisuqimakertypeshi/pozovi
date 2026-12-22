<!doctype html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Позови меня — приглашение на свидание по ссылке</title>
<style>
:root{color-scheme:light dark;--bg:#fff3ee;--card:#fff;--text:#3a2230;--accent:#d63d66;--line:#e8cbd2}
@media(prefers-color-scheme:dark){:root{--bg:#1f141a;--card:#2c1d26;--text:#f8e9ee;--accent:#e85c82;--line:#553845}}
*{box-sizing:border-box}
body{margin:0;min-height:100vh;display:grid;place-items:center;padding:16px;background:var(--bg);color:var(--text);font:16px/1.5 system-ui,sans-serif}
main{width:100%;max-width:420px;background:var(--card);border-radius:24px;padding:28px;text-align:center}
h1{font-size:1.6rem;margin:0 0 12px}
label{display:block;text-align:left;margin:12px 0 4px}
input,select,textarea,button{width:100%;font:inherit;color:inherit;background:var(--card);border:1px solid var(--line);border-radius:12px;padding:10px}
button{margin-top:14px;background:var(--accent);border-color:var(--accent);color:#fff;cursor:pointer}
.ghost{background:none;color:var(--text)}
.big{font-size:3rem}
</style>
</head>
<body>
<main id="app"></main>
<script>
const app=document.getElementById('app');
function el(tag,text,props={}){const e=Object.assign(document.createElement(tag),props);if(text)e.textContent=text;app.append(e);return e}
function field(name,tag,props){el('label',name);return el(tag,'',props)}
function share(text,box){box.value=text;box.hidden=false;box.select();navigator.clipboard?.writeText(text).catch(()=>{})}

function create(){
  el('div','💌',{className:'big'});
  el('h1','Позови на свидание');
  const to=field('Кого приглашаем?','input',{maxLength:40});
  const from=field('Ваше имя','input',{maxLength:40});
  const msg=field('Пара тёплых слов','textarea',{maxLength:200,value:'Хочу провести с тобой вечер ❤️'});
  const style=field('Стиль одежды','select');
  ['Любой','Повседневный','Нарядный','Спортивный','Всё в чёрном'].forEach(v=>style.add(new Option(v)));
  const act=field('Чем займёмся?','select');
  ['Сюрприз','Кафе','Кино','Прогулка','Ресторан','Боулинг','Каток'].forEach(v=>act.add(new Option(v)));
  const btn=el('button','Создать ссылку');
  const out=el('textarea','',{readOnly:true,hidden:true,rows:4});
  const note=el('p');
  btn.onclick=()=>{
    if(!to.value.trim()||!from.value.trim()){note.textContent='Заполните оба имени';return}
    const data=encodeURIComponent(JSON.stringify([to.value,from.value,msg.value,style.value,act.value]));
    share(location.href.split('#')[0]+'#'+data,out);
    note.textContent='Скопируйте ссылку и отправьте';
  };
}

function invite([to,from,msg,style='Любой',act='Сюрприз']){
  el('div','🌷',{className:'big'});
  el('h1',to+', пойдёшь со мной на свидание?');
  el('p',msg);
  el('p','Чем займёмся: '+act);
  el('p','Стиль одежды: '+style);
  el('p','— '+from);
  const yes=el('button','Да!');
  const no=el('button','Нет',{className:'ghost'});
  let tries=0;
  no.onclick=()=>{
    const lines=['Точно?','Подумай ещё 🥺','Тогда в другой раз'];
    if(tries<2){no.textContent=lines[tries++];return}
    answer(from+', в этот раз не получится, но спасибо за приглашение.');
  };
  yes.onclick=()=>details(from,act);
}

function details(from,act){
  app.replaceChildren();
  el('h1','Ура! Выбери дату и время');
  const date=field('Дата','input',{type:'date'});
  const time=field('Время','input',{type:'time',value:'19:00'});
  const btn=el('button','Готово');
  const note=el('p');
  btn.onclick=()=>{
    if(!date.value){note.textContent='Выбери дату';return}
    const d=date.value.split('-').reverse().join('.');
    answer(`${from}, я согласен(на)! ${d} в ${time.value}. Идём: ${act} ❤️`);
  };
}

function answer(text){
  app.replaceChildren();
  el('h1','Отправь ответ');
  el('p','Скопируй и пришли в мессенджере:');
  const box=el('textarea','',{readOnly:true,rows:4,value:text});
  el('button','Скопировать').onclick=()=>share(text,box);
}

function render(){
  app.replaceChildren();
  try{
    if(location.hash)invite(JSON.parse(decodeURIComponent(location.hash.slice(1))));
    else create();
  }catch{app.replaceChildren();create()}
}
onhashchange=render;
render();
</script>
</body>
</html>
