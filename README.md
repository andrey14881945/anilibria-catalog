<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AniLibria — Каталог</title>

<style>
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #111;
  color: #fff;
}

header {
  padding: 12px;
  background: #1c1c1c;
  text-align: center;
  font-size: 20px;
}

.controls {
  display: flex;
  gap: 8px;
  padding: 10px;
  flex-wrap: wrap;
}

input, select, button {
  padding: 10px;
  border-radius: 8px;
  border: none;
  font-size: 14px;
}

button {
  background: #333;
  color: #fff;
  cursor: pointer;
}

#grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(160px, 1fr));
  gap: 12px;
  padding: 12px;
}

.card {
  background: #1e1e1e;
  border-radius: 10px;
  overflow: hidden;
}

.card img {
  width: 100%;
}

.info {
  padding: 8px;
}

.title {
  font-size: 14px;
  font-weight: bold;
}

.meta {
  font-size: 12px;
  opacity: 0.8;
}

a {
  color: #6ab7ff;
  text-decoration: none;
  font-size: 13px;
}

/* 📱 мобільна версія */
@media (max-width: 600px) {
  .controls {
    flex-direction: column;
  }
}
</style>
</head>

<body>

<header id="title">Каталог аніме AniLibria</header>

<div class="controls">
  <input type="text" id="search">
  <select id="genre"></select>
  <button onclick="setLang('ua')">UA</button>
  <button onclick="setLang('ru')">RU</button>
</div>

<div id="grid"></div>

<script>
let animeList = [];
let currentLang = "ru";

const translations = {
  ru: {
    title: "Каталог аниме AniLibria",
    search: "Поиск по названию",
    allGenres: "Все жанры",
    open: "Перейти"
  },
  ua: {
    title: "Каталог аніме AniLibria",
    search: "Пошук за назвою",
    allGenres: "Усі жанри",
    open: "Перейти"
  }
};

function setLang(lang) {
  currentLang = lang;
  document.getElementById("title").textContent = translations[lang].title;
  document.getElementById("search").placeholder = translations[lang].search;

  const genreSelect = document.getElementById("genre");
  genreSelect.options[0].textContent = translations[lang].allGenres;

  render(filterList());
}

fetch("https://api.anilibria.tv/v3/title/search?limit=50")
  .then(r => r.json())
  .then(data => {
    animeList = data.list;
    loadGenres(animeList);
    setLang("ru");
  });

function loadGenres(list) {
  const select = document.getElementById("genre");
  select.innerHTML = `<option value="">${translations[currentLang].allGenres}</option>`;
  const genres = new Set();
  list.forEach(a => a.genres.forEach(g => genres.add(g)));
  genres.forEach(g => {
    const o = document.createElement("option");
    o.value = g;
    o.textContent = g;
    select.appendChild(o);
  });
}

function render(list) {
  const grid = document.getElementById("grid");
  grid.innerHTML = "";
  list.forEach(a => {
    const card = document.createElement("div");
    card.className = "card";
    card.innerHTML = `
      <img src="https://static.anilibria.tv${a.posters.small.url}">
      <div class="info">
        <div class="title">${a.names.ru || a.names.en}</div>
        <div class="meta">${a.season.year}</div>
        <a href="https://anilibria.tv/release/${a.code}.html" target="_blank">
          ${translations[currentLang].open}
        </a>
      </div>
    `;
    grid.appendChild(card);
  });
}

function filterList() {
  const text = document.getElementById("search").value.toLowerCase();
  const genre = document.getElementById("genre").value;
  return animeList.filter(a =>
    a.names.ru.toLowerCase().includes(text) &&
    (!genre || a.genres.includes(genre))
  );
}

document.getElementById("search").addEventListener("input", () => render(filterList()));
document.getElementById("genre").addEventListener("change", () => render(filterList()));
</script>

</body>
</html>
