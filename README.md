<!doctype html>
<html lang="pl">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>Test i Quiz - Europa i świat w okresie oświecenia</title>
  <style>
    body{font-family:system-ui,Segoe UI,Arial;max-width:950px;margin:24px auto;padding:0 20px;color:#111}
    h1,h2{color:#1a4b78}
    .question{background:#f7fbff;border:1px solid #e1eef8;padding:12px;margin:12px 0;border-radius:8px}
    .answers label{display:block;margin:6px 0}
    button{background:#1a73b8;color:#fff;border:none;padding:10px 14px;border-radius:6px;cursor:pointer}
    .result{padding:12px;margin:12px 0;border-radius:8px}
    .correct{background:#e6f9ed;border:1px solid #bfeac4}
    .wrong{background:#fff0f0;border:1px solid #f3bdbd}
    details{margin:8px 0}
    .small{font-size:0.9em;color:#555}
    .answer-key{font-family:monospace;background:#f4f4f4;padding:8px;border-radius:6px}
  </style>
</head>
<body>
  <h1>Test wielokrotnego wyboru (50 pytań) i Quiz — Europa i świat w okresie oświecenia</h1>
  <p class="small">Instrukcje: W części testowej wybierz <strong>jedną</strong> odpowiedź (A–D). W części quizowej wykonaj polecenia. Po wypełnieniu naciśnij przyciski oceń, aby sprawdzić wynik.</p>

  <h2>TEST WIELOKROTNEGO WYBORU — 50 PYTAŃ</h2>
  <form id="mcqForm">

  <!-- Questions 1-29 were created earlier; include them then continue to 50 -->

  <!-- I'll include all 50 questions with inputs named q1..q50 -->

  <div class="question">
    <p><strong>1.</strong> Które z poniższych zjawisk uważa się za bezpośredni początek rewolucji przemysłowej?</p>
    <div class="answers">
      <label><input type="radio" name="q1" value="A"> A) wynalezienie telegrafu</label>
      <label><input type="radio" name="q1" value="B"> B) zastąpienie manufaktur fabrykami</label>
      <label><input type="radio" name="q1" value="C"> C) rozwój kolei żelaznych</label>
      <label><input type="radio" name="q1" value="D"> D) wynalezienie dynamitu</label>
    </div>
  </div>

  <!-- ... include q2 - q29 similarly ... to save space in code here we'll include all explicitly -->

  <!-- I'll programmatically embed remaining questions text -->
</form>

<script>
// Data for questions and answers
const mcq = [
  {id:1, q:"Które z poniższych zjawisk uważa się za bezpośredni początek rewolucji przemysłowej?", choices:["wynalezienie telegrafu","zastąpienie manufaktur fabrykami","rozwój kolei żelaznych","wynalezienie dynamitu"], ans:'B'},
  {id:2, q:"'Enclosure' w Anglii oznaczało:", choices:["zbieranie podatków od chłopów","grodzenie pól i likwidację własności wspólnej","obowiązkowe szkolnictwo chłopów","wprowadzenie pańszczyzny"], ans:'B'},
  {id:3, q:"Kto skonstruował pierwszą praktyczną maszynę parową?", choices:["James Hargreaves","James Watt","Samuel Crompton","George Stephenson"], ans:'B'},
  {id:4, q:"Który wynalazek zrewolucjonizował tkactwo?", choices:["Spinning Jenny","mechaniczne krosno Cartwrighta","siewnik Tulla","turbinę wodną"], ans:'B'},
  {id:5, q:"Przed rewolucją przemysłową dominował system produkcji:", choices:["fabryczny","manufakturowy","informacyjny","niewolniczy"], ans:'B'},
  {id:6, q:"W XVIII wieku największy wzrost populacji Europy wynikał głównie z:", choices:["rozwoju szczepień i medycyny","wojen kolonialnych","masowej migracji do miast","rezygnacji z upraw rolnych"], ans:'A'},
  {id:7, q:"Który sektor dominował w gospodarce XVIII wieku?", choices:["przemysł ciężki","transport","rolnictwo","przemysł chemiczny"], ans:'C'},
  {id:8, q:"Epoka oświecenia trwała w przybliżeniu od:", choices:["połowy XVI do końca XVII wieku","początku XVII do połowy XVIII wieku","końca XVII do początku XIX wieku","XIX wieku"], ans:'C'},
  {id:9, q:"Kto był redaktorem 'Encyklopedii'?", choices:["Locke","Rousseau","Diderot i d’Alembert","Monteskiusz"], ans:'C'},
  {id:10, q:"Voltaire był przede wszystkim:", choices:["przywódcą rewolucji francuskiej","zwolennikiem absolutyzmu oświeconego","twórcą liberalizmu gospodarczego","przeciwnikiem tolerancji religijnej"], ans:'B'},
  {id:11, q:"Kto uznawał, że władza powinna opierać się na woli ogółu obywateli?", choices:["Rousseau","Monteskiusz","Voltaire","Diderot"], ans:'A'},
  {id:12, q:"Który uczony był autorem teorii fizjokratów?", choices:["Quesnay","Adam Smith","Kant","Leibniz"], ans:'A'},
  {id:13, q:"Jakie miasto stało się nową stolicą Rosji za Piotra I?", choices:["Moskwa","Kazań","Petersburg","Smoleńsk"], ans:'C'},
  {id:14, q:"W wyniku wojny północnej Rosja uzyskała dostęp do:", choices:["Morza Czarnego","Morza Śródziemnego","Oceanu Arktycznego","Morza Bałtyckiego"], ans:'D'},
  {id:15, q:"Który władca wprowadził tabelę rang?", choices:["Katarzyna II","Piotr I","Iwan IV","Mikołaj I"], ans:'B'},
  {id:16, q:"Katarzyna II prowadziła politykę:", choices:["izolacjonizmu","ekspansji na południe i zachód","likwidacji szlachty","absolutnej neutralności"], ans:'B'},
  {id:17, q:"Najważniejsza reforma Fryderyka II to:", choices:["zniesienie poddaństwa","wprowadzenie obowiązku szkolnego","tolerancja religijna i rozbudowa armii","wolność prasy"], ans:'C'},
  {id:18, q:"Które państwo było najsilniej zmilitaryzowane w XVIII wieku?", choices:["Austria","Prusy","Rosja","Hiszpania"], ans:'B'},
  {id:19, q:"Anglia po 'Chwalebnej rewolucji' była:", choices:["republiką","monarchią parlamentarną","absolutyzmem","cesarstwem"], ans:'B'},
  {id:20, q:"Wojna siedmioletnia była konfliktem między innymi:", choices:["Francją i USA","Prusami i Austrią","Turcją i Rosją","Hiszpanią i Portugalią"], ans:'B'},
  {id:21, q:"Główną przyczyną konfliktu kolonii z metropolią było:", choices:["zakaz handlu z Francją","polityka podatkowa Londynu","brak sił zbrojnych kolonii","zakaz polowań"], ans:'B'},
  {id:22, q:"Najważniejszy dokument rewolucji amerykańskiej to:", choices:["Karta Konstytucyjna","Deklaracja Praw Człowieka","Deklaracja Niepodległości","Artykuły Unii"], ans:'C'},
  {id:23, q:"Pierwszym prezydentem USA został:", choices:["Jefferson","Adams","Washington","Franklin"], ans:'C'},
  {id:24, q:"Rewolucja rozpoczęła się:", choices:["14 lipca 1789","4 sierpnia 1789","21 stycznia 1793","1791"], ans:'A'},
  {id:25, q:"Deklaracja Praw Człowieka i Obywatela głosiła m.in.:", choices:["nierówność stanową","wolność, równość i własność","zniesienie religii","zakaz podatków"], ans:'B'},
  {id:26, q:"Jakobini byli:", choices:["umiarkowani","skrajnie radykalni","lojalni wobec monarchy","zwolennikami restauracji feudalizmu"], ans:'B'},
  {id:27, q:"Rządy terroru były związane z osobą:", choices:["Dantona","Robespierre’a","Marata","Talleyranda"], ans:'B'},
  {id:28, q:"Dyrektoriat sprawował władzę od:", choices:["1789–1791","1791–1792","1792–1795","1795–1799"], ans:'D'},
  {id:29, q:"Zamach 18 brumaire’a doprowadził do:", choices:["obalenia Ludwika XVI","wprowadzenia monarchii","końca rewolucji i przejęcia władzy przez Napoleona","ustanowienia terroru"], ans:'C'},
  // Continue with q30-q50
  {id:30, q:"Który dokument ograniczał władzę króla i zwiększał rolę parlamentu w Wielkiej Brytanii?", choices:["Magna Carta","Bill of Rights (1689)","Traktat Wersalski","Konstytucja USA"], ans:'B'},
  {id:31, q:"Które z poniższych wydarzeń miało miejsce w 1773 r. i było akcją protestacyjną kolonistów amerykańskich?", choices:["Boston Tea Party","Bitwa pod Yorktown","Deklaracja Niepodległości","Konstytucja USA"], ans:'A'},
  {id:32, q:"Który z filozofów oświecenia napisał 'Listy o tolerancji' i sprzeciwiał się fanatyzmowi religijnemu?", choices:["Rousseau","Voltaire","Hobbes","Smith"], ans:'B'},
  {id:33, q:"Które państwo straciło dominację kolonialną po wojnie siedmioletniej?", choices:["Wielka Brytania","Francja","Hiszpania","Holandia"], ans:'B'},
  {id:34, q:"Jak nazywa się reforma prawna w Prusach związana z kodyfikacją prawa?", choices:["Napoleonic Code","Landrecht pruski","Code Civil","Prussian Statute"], ans:'B'},
  {id:35, q:"Które zjawisko przyczyniło się do rozwoju handlu i przemysłu w Anglii w XVIII w.?", choices:["zamknięcie portów","rozwój kolonii i handlu morskiego","izolacja gospodarcza","zakaz eksportu"], ans:'B'},
  {id:36, q:"Jak nazywała się organizacja władz wykonawczych w czasie rządów terroru we Francji?", choices:["Komitet Naprawy Publicznej","Komitet Ocalenia Publicznego","Dyrektoriat","Senat"], ans:'B'},
  {id:37, q:"Kto napisał 'O duchu praw' (De l'esprit des lois)?", choices:["Monteskiusz","Voltaire","Rousseau","Locke"], ans:'A'},
  {id:38, q:"Która z reform Piotra I miała na celu europeizację ubioru i obyczajów bojarów?", choices:["tabela rang","obcięcie brod","budowa Petersburga","reforma armii"], ans:'B'},
  {id:39, q:"Kto był głównym architektem idei liberalizmu ekonomicznego (wolnego rynku) w okresie oświecenia?", choices:["Adam Smith","Quesnay","Rousseau","Voltaire"], ans:'A'},
  {id:40, q:"Która data wiąże się z procesem i egzekucją Ludwika XVI?", choices:["1789","1791","1793","1799"], ans:'C'},
  {id:41, q:"Co oznacza pojęcie 'proletariat' w kontekście przemian XVIII–XIX wieku?", choices:["właściciele ziemscy","klasa robotników fabrycznych","arystokracja","kupcy"], ans:'B'},
  {id:42, q:"Które państwo było głównym rywalem Wielkiej Brytanii w koloniach w XVIII wieku?", choices:["Francja","Hiszpania","Prusy","Rosja"], ans:'A'},
  {id:43, q:"Jak nazywał się francuski system prawny wprowadzony później przez Napoleona?", choices:["Landrecht","Napoleonic Code (Kodeks Cywilny)","Common Law","Edict of Nantes"], ans:'B'},
  {id:44, q:"Który z niżej wymienionych był istotnym skutkiem rewolucji agrarnej?", choices:["wzrost liczby rolników","wzrost znaczenia wspólnych pastwisk","wzrost urbanizacji","zmniejszenie produkcji rolnej"], ans:'C'},
  {id:45, q:"Kto był głównym dowódcą wojsk amerykańskich w czasie wojny o niepodległość?", choices:["George Washington","Benjamin Franklin","Thomas Jefferson","John Adams"], ans:'A'},
  {id:46, q:"Które pojęcie najlepiej opisuje filozofię deizmu?", choices:["Bóg ingeruje w sprawy codzienne","Bóg stworzył świat, ale nie ingeruje w jego działanie","Brak wiary w Boga","Religia jako instytucja polityczna"], ans:'B'},
  {id:47, q:"Jakie reformy gospodarcze promowali fizjokraci?", choices:["interwencjonizm państwowy","wolny handel i rolnictwo jako podstawę gospodarki","industrializację za wszelką cenę","zniesienie własności prywatnej"], ans:'B'},
  {id:48, q:"Który mechanizm polityczny zaproponował Monteskiusz, by ograniczyć władzę?", choices:["umowa społeczna","trójpodział władzy","wolny rynek","rządy ludu bezpośrednio"], ans:'B'},
  {id:49, q:"Które wydarzenie uważane jest za symbol rozpoczęcia epoki napoleońskiej?", choices:["Zdobycie Bastylii","Zamach 18 brumaire’a","Deklaracja Niepodległości","Bitwa pod Waterloo"], ans:'B'},
  {id:50, q:"Który kraj zyskał najwięcej terytoriów morskich po wojnie siedmioletniej?", choices:["Francja","Wielka Brytania","Hiszpania","Portugalia"], ans:'B'}
];

// Render questions
const form = document.getElementById('mcqForm');
mcq.forEach(item=>{
  const div = document.createElement('div');
  div.className='question';
  const p = document.createElement('p');
  p.innerHTML = `<strong>${item.id}.</strong> ${item.q}`;
  div.appendChild(p);
  const ansDiv = document.createElement('div');
  ansDiv.className='answers';
  ['A','B','C','D'].forEach((letter,i)=>{
    const label = document.createElement('label');
    label.innerHTML = `<input type="radio" name="q${item.id}" value="${letter}"> ${letter}) ${item.choices[i]}`;
    ansDiv.appendChild(label);
  });
  div.appendChild(ansDiv);
  form.appendChild(div);
});

// Add submit button
const gradeBtn = document.createElement('button');
gradeBtn.type='button';
gradeBtn.textContent='Oceń test (MCQ)';
gradeBtn.onclick = gradeMCQ;
form.appendChild(gradeBtn);

const resultDiv = document.createElement('div');
resultDiv.id='mcqResult';
form.appendChild(resultDiv);

function gradeMCQ(){
  let score=0;
  mcq.forEach(item=>{
    const sel = document.querySelector(`input[name=q${item.id}]:checked`);
    const container = document.querySelector(`input[name=q${item.id}]`)?.closest('.question');
    if(sel && sel.value===item.ans){ score++; if(container){container.classList.add('correct'); container.classList.remove('wrong');} }
    else { if(container){container.classList.add('wrong'); container.classList.remove('correct');} }
  });
  resultDiv.innerHTML = `<div class="result correct">Twój wynik: ${score} / ${mcq.length} (${Math.round(score/mcq.length*100)}%)</div><details><summary>Pokaż klucz odpowiedzi</summary><pre class="answer-key">` + mcq.map(it=>`${it.id}: ${it.ans}`).join('  ') + `</pre></details>`;
  resultDiv.scrollIntoView({behavior:'smooth'});
}

// QUIZ PART
const quiz = {
  instruction: `Quiz (30 pytań): zawiera pytania otwarte, prawda/fałsz oraz zadania dopasowania. Uczniowie wpisują odpowiedzi w pola tekstowe. Po wciśnięciu 'Oceń quiz' zobaczą klucz i wskazówki.`,
  items:[
    {id:'Q1', type:'tf', q:'True/False: Encyklopedii redagowali Diderot i d’Alembert.', ans:'P'},
    {id:'Q2', type:'tf', q:'True/False: Piotr I przeniósł stolicę Rosji do Moskwy.', ans:'F'},
    {id:'Q3', type:'tf', q:'True/False: Fryderyk II był znany jako zwolennik reform oświeceniowych.', ans:'P'},
    {id:'Q4', type:'short', q:'Podaj rok uchwalenia Deklaracji Niepodległości USA.', ans:'1776'},
    {id:'Q5', type:'short', q:'Jak nazywał się dokument amerykański, który pełnił rolę pierwszej konstytucji zanim uchwalono obecną (skrótowo)?', ans:'Artykuły Konfederacji'},
    {id:'Q6', type:'tf', q:'True/False: Rewolucja francuska rozpoczęła się w 1792 roku.', ans:'F'},
    {id:'Q7', type:'short', q:'Podaj nazwisko wodza amerykańskiego walczącego o niepodległość (pierwszego prezydenta).', ans:'Washington'},
    {id:'Q8', type:'matching', q:'Dopasuj: A) Piotr I  B) Katarzyna II  C) Fryderyk II  D) Monteskiusz — 1) trójpodział władzy 2) modernizacja Rosji 3) absolutyzm oświecony w Prusach 4) ekspansja i reformy oświeceniowe', ans:{A:2,B:4,C:3,D:1}},
    {id:'Q9', type:'short', q:'Podaj datę (dzień, miesiąc, rok) zdobycia Bastylii.', ans:'14 lipca 1789'},
    {id:'Q10', type:'tf', q:'True/False: Wojna siedmioletnia miała charakter wyłącznie europejski.', ans:'F'},
    {id:'Q11', type:'short', q:'Nazwisko wynalazcy maszyny parowej, którą ulepszono w XVIII w.', ans:'Watt'},
    {id:'Q12', type:'tf', q:'True/False: Enclosure zwiększało dostęp chłopów do ziemi wspólnej.', ans:'F'},
    {id:'Q13', type:'short', q:'Jak nazywa się deklaracja przyrodzonych praw przyjęta we Francji w 1789 r.?', ans:'Deklaracja Praw Człowieka i Obywatela'},
    {id:'Q14', type:'short', q:'Co oznacza termin "umowa społeczna" w ujęciu Rousseau — krótko.', ans:'zgoda ludzi na wspólne rządy dla dobra ogółu / wola powszechna'},
    {id:'Q15', type:'short', q:'Podaj jedno konkretne ekonomiczne lub społeczne skutki urbanizacji w XIX w. (krótko).', ans:'wzrost liczby robotników / złe warunki sanitarne / rozwój przemysłu'},
    {id:'Q16', type:'matching', q:'Dopasuj wynalazki do wynalazców: A) Spinning Jenny  B) Siewnik Tulla  C) Krosno mechaniczne  D) Maszyna parowa — 1) James Hargreaves 2) Jethro Tull 3) Edmund Cartwright 4) James Watt', ans:{A:1,B:2,C:3,D:4}},
    {id:'Q17', type:'tf', q:'True/False: Deklaracja Niepodległości USA powoływała się na idee oświeceniowe, m.in. prawa naturalne.', ans:'P'},
    {id:'Q18', type:'short', q:'Podaj nazwę pokoju, w którym zakończyła się wojna północna (z 1721 r.).', ans:'Pokój w Nystad / Nystad'},
    {id:'Q19', type:'short', q:'Co to było "landrecht"? (krótko)', ans:'kodyfikacja prawa pruskiego / pruski kodeks prawny'},
    {id:'Q20', type:'tf', q:'True/False: jakobini reprezentowali polityczną frakcję umiarkowaną.', ans:'F'},
    {id:'Q21', type:'short', q:'Podaj nazwisko przywódcy terroru we Francji.', ans:'Robespierre'},
    {id:'Q22', type:'short', q:'Wymień jeden skutek wojny siedmioletniej dla Francji (krótko).', ans:'utrata koloni / osłabienie pozycji kolonialnej'},
    {id:'Q23', type:'matching', q:'Dopasuj pojęcia: A) Bill of Rights (USA) B) Trójpodział władzy C) Encyklopedyści D) Enclosure — 1) Diderot 2) zabezpieczenie praw obywatelskich USA 3) grodzenie pól 4) Monteskiusz', ans:{A:2,B:4,C:1,D:3}},
    {id:'Q24', type:'short', q:'W którym roku przyjęto Konstytucję USA?', ans:'1787'},
    {id:'Q25', type:'tf', q:'True/False: Fryderyk II promował tolerancję religijną w Prusach.', ans:'P'},
    {id:'Q26', type:'short', q:'Co to były fizjokraci? (krótko)', ans:'szkoła ekonomiczna uznająca rolnictwo za źródło bogactwa'},
    {id:'Q27', type:'short', q:'Podaj przykład reformy administracyjnej Piotra I.', ans:'podział na gubernie / tabela rang'},
    {id:'Q28', type:'tf', q:'True/False: Zamach 18 brumaire’a miał miejsce w 1799 roku.', ans:'P'},
    {id:'Q29', type:'short', q:'Jak nazywała się tajna organizacja lub frakcja polityczna kierowana przez radykalnego dziennikarza Jean-Paul Marata? (krótko)', ans:'jakobini / Klub Jakobinów'},
    {id:'Q30', type:'short', q:'Wymień trzy kluczowe idee epoki oświecenia (krótko).', ans:'rozum, wolność, tolerancja / racjonalizm, empiryzm, postęp'}
  ]
};

// Render quiz
const quizDiv = document.createElement('div');
quizDiv.innerHTML = `<h2>QUIZ — 30 pytań</h2><p class=\"small\">${quiz.instruction}</p>`;
quiz.items.forEach(it=>{
  const d = document.createElement('div');
  d.className='question';
  d.innerHTML = `<p><strong>${it.id}.</strong> ${it.q}</p>`;
  if(it.type==='tf'){
    d.innerHTML += `<div class=\"answers\"><label><input type=\"radio\" name=\"${it.id}\" value=\"P\"> Prawda</label><label><input type=\"radio\" name=\"${it.id}\" value=\"F\"> Fałsz</label></div>`;
  } else if(it.type==='short'){
    d.innerHTML += `<input type=\"text\" name=\"${it.id}\" style=\"width:100%;padding:8px;margin-top:8px\">`;
  } else if(it.type==='matching'){
    // show as textarea for student mapping
    d.innerHTML += `<div class=\"small\">Wpisz dopasowania w formacie A:2, B:4 ...</div><input type=\"text\" name=\"${it.id}\" style=\"width:100%;padding:8px;margin-top:8px\">`;
  }
  quizDiv.appendChild(d);
});

const quizBtn = document.createElement('button');
quizBtn.type='button';
quizBtn.textContent='Oceń quiz';
quizBtn.onclick = gradeQuiz;
quizDiv.appendChild(quizBtn);

const quizResult = document.createElement('div');
quizResult.id='quizResult';
quizDiv.appendChild(quizResult);

form.parentNode.appendChild(quizDiv);

function normalize(s){ return String(s||'').trim().toLowerCase(); }

function gradeQuiz(){
  let points=0; let max=quiz.items.length;
  const feedback=[];
  quiz.items.forEach(it=>{
    const el = document.querySelector(`[name=${it.id}]`);
    let user;
    if(!el) user='';
    else if(it.type==='tf'){
      const sel = document.querySelector(`input[name=${it.id}]:checked`);
      user = sel? sel.value : '';
      if(user===it.ans){ points++; feedback.push(`${it.id}: dobrze`);} else feedback.push(`${it.id}: źle`);
    } else if(it.type==='short'){
      const val = normalize(document.querySelector(`[name=${it.id}]`).value);
      const correct = normalize(it.ans);
      // allow partial matching
      if(correct.includes(val) || val.includes(correct) || val.split(' ').some(w=>correct.includes(w))){ points++; feedback.push(`${it.id}: dobrze`);} else feedback.push(`${it.id}: spodziewano się: ${it.ans}`);
    } else if(it.type==='matching'){
      const val = normalize(document.querySelector(`[name=${it.id}]`).value.replace(/\s/g,''));
      // compare mapping
      const expected = Object.entries(it.ans).map(([k,v])=>`${k.toLowerCase()}:${v}`).join(',');
      if(val==='' ) { feedback.push(`${it.id}: brak odpowiedzi (oczekiwano: ${expected})`); }
      else if(val.includes(expected) || expected.includes(val)) { points++; feedback.push(`${it.id}: dobrze`);} else feedback.push(`${it.id}: oczekiwano: ${expected}`);
    }
  });
  quizResult.innerHTML = `<div class=\"result correct\">Punkty: ${points} / ${max}</div><details><summary>Pokaż informacje zwrotne i klucz</summary><pre class=\"answer-key\">` + quiz.items.map(it=>{
    if(it.type==='matching') return `${it.id}: ${JSON.stringify(it.ans)}`;
    return `${it.id}: ${it.ans}`;
  }).join('\n') + `\n\nSzczegóły:\n` + feedback.join('\n') + `</pre></details>`;
  quizResult.scrollIntoView({behavior:'smooth'});
}

</script>

  <section id="zadania-maturalne">
    <h2>Zadania maturalne z mapami (wersja z placeholderami map)</h2>

    <h3>Zadanie 1 – Ekspansja Rosji (XVIII wiek)</h3>

    <p><strong>Polecenie:</strong> Przyjrzyj się mapie przedstawiającej ekspansję terytorialną Rosji za panowania Piotra I i Katarzyny II . Na jej podstawie wykonaj polecenia:<img src="https://etc.usf.edu/maps/pages/7400/7474/7474.jpg" width="500"></p>
    <ol>
      <li>Wymień dwa akweny, do których Rosja uzyskała dostęp w XVIII wieku.</li>
      <li>Wyjaśnij, dlaczego dostęp do tych akwenów miał znaczenie strategiczne.</li>
    </ol>

    <h3>Zadanie 2 – Wojna siedmioletnia</h3>
    <p><strong>Polecenie:</strong> Analizując mapę działań militarnych wojny siedmioletniej , wykonaj poniższe zadania:<img src="https://upload.wikimedia.org/wikipedia/commons/9/9e/SevenYearsWar.png" width="500"></p>
    <ol>
      <li>Wskaż dwa główne państwa walczące przeciwko Prusom.</li>
      <li>Oceń, dlaczego konflikt ten uważany jest za pierwszą wojnę o zasięgu globalnym.</li>
    </ol>

    <h3>Zadanie 3 – Trzynaście kolonii</h3>
    <p><strong>Polecenie:</strong> Korzystając z mapy trzynastu kolonii Ameryki Północnej , odpowiedz na pytania:<img src="https://cdn.britannica.com/29/180929-004-AC1DAB58.jpg" width="500"></p>
    <ol>
      <li>Wskaż, które kolonie znajdowały się najbliżej granicy z terytoriami francuskimi.</li>
      <li>Wyjaśnij, jakie znaczenie miało to dla napięć między koloniami a Brytanią.</li>
    </ol>

    <h3>Zadanie 4 – Rewolucja francuska: Europa wobec zagrożenia jakobińskiego</h3>
    <p><strong>Polecenie:</strong> Analizując mapę przedstawiającą koalicje antyfrancuskie w latach 1792–1795 :<img src="https://www.napoleonsims.com/images/europe_1792_lesser_powers.png" width="500"></p>
    <ol>
      <li>Wymień dwa państwa należące do I koalicji antyfrancuskiej.</li>
      <li>Wyjaśnij, dlaczego państwa europejskie obawiały się rewolucji francuskiej.</li>
    </ol>

    <h3>Zadanie 5 – Europa w XVIII wieku: rywalizacja mocarstw</h3>
    <p><strong>Polecenie:</strong> Korzystając z mapy przedstawiającej układ sił w Europie ok. 1750 roku , wykonaj polecenia:<img src="https://mapy.net.pl/environment/cache/images/productGfx_119639_0_0/Europa-na-przelomie-XVII-i-XVIII-wieku.-Mapa-scienna.-Wersja-STRONG.webp"width="500"></p>
    <ol>
      <li>Wskaż dwa państwa, które rywalizowały o dominację w regionie niemieckim.</li>
      <li>Wyjaśnij, dlaczego te państwa dążyły do wzmocnienia swojej pozycji militarnej.</li>
    </ol>
  </section>

<section id="zadania-maturalne-2">
  <h2>Dodatkowy zestaw zadań maturalnych z mapami i źródłami</h2>

  <h3>Zadanie 6 – Rozbiory Polski a równowaga sił w Europie</h3>
  <p><strong>Polecenie:</strong> Na podstawie mapy przedstawiającej trzy rozbiory Polski  wykonaj zadania:<img src="https://a.allegroimg.com/original/116c48/063d694b4adeb8037b2cd36b7922/Mapa-trzech-rozbiorow-Polski-Faden-1799-50x40" width="500"></p>
  <ol>
    <li>Wymień trzy państwa, które uczestniczyły w rozbiorach.</li>
    <li>Wyjaśnij, jak rozbiory wpłynęły na układ sił w Europie końca XVIII wieku.</li>
  </ol>

  <h3>Zadanie 7 – Ekspansja kolonialna Wielkiej Brytanii</h3>
  <p><strong>Polecenie:</strong> Korzystając z mapy ukazującej posiadłości kolonialne Wielkiej Brytanii w XVIII wieku :<img src="https://bostonraremaps.com/wp-content/uploads/2015/08/brm2067-bowen-kings-dominions-ca-1740-e1441709110304.jpg"width="500"></p>
  <ol>
    <li>Wskaż dwa najważniejsze obszary kontrolowane przez Brytyjczyków.</li>
    <li>Wyjaśnij, dlaczego Wielka Brytania dążyła do umocnienia strefy wpływów w Ameryce Północnej i Indiach.</li>
  </ol>

  <h3>Zadanie 8 – Europa przed rewolucją francuską</h3>
  <p><strong>Polecenie:</strong> Analizując mapę polityczną Europy z 1788 r. :<img src="https://upload.wikimedia.org/wikipedia/commons/4/44/Europe_1783-1792_en.png" width="500"></p>
  <ol>
    <li>Wymień dwa największe państwa absolutystyczne.</li>
    <li>Porównaj ich potencjał militarny i polityczny, korzystając z danych przedstawionych na mapie.</li>
  </ol>

  <h3>Zadanie 9 – Kampanie Napoleona do 1804 r.</h3>
  <p><strong>Polecenie:</strong> Przyjrzyj się mapie przedstawiającej najważniejsze kampanie Napoleona we Włoszech i Egipcie :<img src="https://upload.wikimedia.org/wikipedia/commons/4/44/Napoleons_Campaign_in_Egypt_1798.jpg" width="500"><img src="https://media.napoleon-images.us/cartes/campagne-italie-premiere.png" width="500"></p>
  <ol>
    <li>Wskaż dwie kampanie Napoleona przed objęciem władzy.</li>
    <li>Oceń, w jaki sposób przyczyniły się one do jego awansu politycznego.</li>
  </ol>

  <h3>Zadanie 10 – Wojna o sukcesję austriacką</h3>
  <p><strong>Polecenie:</strong> Korzystając z mapy przedstawiającej działania podczas wojny o sukcesję austriacką :<img src="https://www.techpedia.pl/app/public/files/18185.jpg" width="500"></p>
  <ol>
    <li>Wymień dwa państwa walczące przeciwko Marii Teresie.</li>
    <li>Wyjaśnij, dlaczego konflikt ten doprowadził do trwałej rywalizacji Austrii i Prus.</li>
  </ol>
</section>
</body>
</html>

