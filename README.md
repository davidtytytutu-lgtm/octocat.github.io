# octocat.github.io
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<title>Navigateur Windows98/XP - NeoSitei</title>
<style>
body, html { margin:0; padding:0; font-family:Tahoma,sans-serif; background:#008080; height:100%; }
.window { display:flex; flex-direction:column; height:90vh; width:90vw; border:2px solid #000; box-shadow:4px 4px 0 #000; background:#c0c0c0; position:absolute; top:5vh; left:5vw; }
.titlebar { background:linear-gradient(#000080,#0033aa); color:white; font-weight:bold; padding:4px; display:flex; justify-content:space-between; align-items:center; cursor:move; }
.titlebar .buttons div { width:18px; height:18px; border:2px outset #fff; margin-left:2px; display:flex; align-items:center; justify-content:center; cursor:pointer; user-select:none; }
#controls { display:flex; gap:4px; padding:4px; background:#ddd; }
#searchInput { flex:1; padding:4px; border:2px inset #fff; }
#browserContent { flex:1; display:flex; overflow:hidden; border-top:2px solid #000; }
#tabs { display:flex; flex-direction:column; width:200px; background:#f0f0f0; border-right:2px solid #000; overflow:auto; }
.tab { padding:4px; border-bottom:1px dashed #888; cursor:pointer; }
.tab.active { background:#ddd; font-weight:bold; }
#mainContent { flex:1; display:flex; flex-direction:column; overflow:auto; padding:8px; background:white; }
a { color:blue; text-decoration:underline; cursor:pointer; }
</style>
</head>
<body>

<div class="window" id="window">
    <div class="titlebar" id="titlebar">
        <span>Navigateur Windows98/XP</span>
        <div class="buttons"><div onclick="closeWindow()">X</div></div>
    </div>

    <div id="controls">
        <input id="searchInput" placeholder="Recherche Wikipedia..." >
        <button onclick="goSearch()">Go</button>
    </div>

    <div id="browserContent">
        <div id="tabs"></div>
        <div id="mainContent">Bienvenue ! Tapez une recherche.</div>
    </div>
</div>

<script>
const windowDiv = document.getElementById("window");
const titlebar = document.getElementById("titlebar");
const searchInput = document.getElementById("searchInput");
const tabsDiv = document.getElementById("tabs");
const mainContent = document.getElementById("mainContent");

// --- Drag fenêtre ---
let drag = null;
titlebar.addEventListener('pointerdown', e => {
    drag = { x:e.clientX, y:e.clientY, left: windowDiv.offsetLeft, top: windowDiv.offsetTop };
    document.addEventListener('pointermove', doDrag);
    document.addEventListener('pointerup', endDrag);
});
function doDrag(e){
    if(!drag) return;
    windowDiv.style.left = (drag.left + e.clientX - drag.x) + 'px';
    windowDiv.style.top = (drag.top + e.clientY - drag.y) + 'px';
}
function endDrag(){
    drag = null;
    document.removeEventListener('pointermove', doDrag);
    document.removeEventListener('pointerup', endDrag);
}

// --- Fermer fenêtre ---
function closeWindow() { windowDiv.style.display = 'none'; }

// --- Onglets ---
let tabs = [];
let currentTab = null;

function addTab(title, contentHtml){
    const tab = { title, contentHtml };
    tabs.unshift(tab);
    renderTabs();
    selectTab(tab);
}

function renderTabs(){
    tabsDiv.innerHTML = "";
    tabs.forEach(tab => {
        const div = document.createElement("div");
        div.className = "tab" + (tab===currentTab?" active":"");
        div.textContent = tab.title;
        div.addEventListener("click",()=> selectTab(tab));
        tabsDiv.appendChild(div);
    });
}

function selectTab(tab){
    currentTab = tab;
    mainContent.innerHTML = tab.contentHtml;
    renderTabs();
}

// --- Contenu Wikipedia préchargé ---
const wikiData = {
    "Chat": "<h2>Chat</h2><p>Le chat est un mammifère carnivore domestique de la famille des félidés.</p><p>Voir aussi : <a href='#' onclick=\"goSearchLink('Chien')\">Chien</a></p>",
    "Chien": "<h2>Chien</h2><p>Le chien est un mammifère domestique, compagnon de l'homme.</p><p>Voir aussi : <a href='#' onclick=\"goSearchLink('Chat')\">Chat</a></p>",
    "Salut": "<h2>Salut</h2><p>Salut est une expression de salutation en français.</p><p>Voir aussi : <a href='#' onclick=\"goSearchLink('Chat')\">Chat</a></p>"
};

// --- Recherche ---
function goSearch(){
    let query = searchInput.value.trim();
    if(!query) return;
    if(wikiData[query]){
        addTab(query, wikiData[query]);
    } else {
        addTab(query, "<p>Aucun résultat trouvé.</p>");
    }
}

// --- Clic sur lien interne ---
function goSearchLink(title){
    searchInput.value = title;
    goSearch();
}

// --- Enter pour recherche ---
searchInput.addEventListener('keydown', e => { if(e.key==='Enter') goSearch(); });

</script>

</body>
</html>
