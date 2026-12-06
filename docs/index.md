
# VSCI Laboratory CRAG: Architecture of Transactional Technorealism

# VSCI Laboratory CRAG

Independent research repository and digital garden by **Vivien Yor** (*Independent Strategic Expert • Systems Analyst • Author* | ORCID: [0009-0009-7030-8151](https://orcid.org)).

---
## 📝 Published Analyses & Chronological Papers

Chronological analytical notes & completed papers within the pragmatic techno‑realism paradigm

<!-- 📅 Laboratory Chronicle (Stream) -->
<div class="language-filter" style="margin: 20px 0; padding: 12px 0; border-bottom: 1px solid var(--md-typeset-color--light); display: flex; gap: 25px; font-size: 0.85em; align-items: center; -webkit-user-select:none; user-select:none;"> 
    <span style="color: #757575; font-weight: 500; text-transform: uppercase; letter-spacing: 0.05em;">Circuit:</span> 
    <span onclick="filterLang('all', this)" class="lang-btn" style="cursor:pointer; color: #000000; font-weight: 700; transition: all 0.2s;">All</span> 
    <span onclick="filterLang('en', this)" class="lang-btn" style="cursor:pointer; color: #757575; font-weight: 400; transition: all 0.2s;">EN</span> 
    <span onclick="filterLang('ru', this)" class="lang-btn" style="cursor:pointer; color: #757575; font-weight: 400; transition: all 0.2s;">RU</span> 
    <span onclick="filterLang('fr', this)" class="lang-btn" style="cursor:pointer; color: #757575; font-weight: 400; transition: all 0.2s;">FR</span> 
    <span onclick="filterLang('es', this)" class="lang-btn" style="cursor:pointer; color: #757575; font-weight: 400; transition: all 0.2s;">ES</span> 
</div>

<ul id="stream-list" style="list-style: none; padding-left: 0;">
    <li id="loading-status" style="color: #757575; font-style: italic;">Loading chronicle stream...</li>
</ul>

<script>
const flags = { 'ru': '🇷🇺', 'en': '🇬🇧', 'fr': '🇫🇷', 'es': '🇪🇸' };

async function loadChronicleAutomatically() {
    const listElement = document.getElementById('stream-list');
    let articlesData = [];
    
    try {
        // Принудительно запрашиваем свежий индекс без кэша браузера
        const responseIndex = await fetch('search/search_index.json?t=' + new Date().getTime());
        if (!responseIndex.ok) throw new Error("Search index not found");
        const searchData = await responseIndex.json();
        
        // Фильтруем только страницы из папки articles/
        const articles = searchData.docs.filter(doc => doc.location.includes('articles/') && !doc.location.includes('#'));
        
        articles.forEach(art => {
            const segments = art.location.split('/').filter(Boolean);
            if (segments.length === 0 || segments[segments.length - 1] === 'articles') return;

            // Вытаскиваем имя файла/последний сегмент пути (например: "ru_2026-09-05_moya-statya/")
            const fileSegment = segments[segments.length - 1].toLowerCase();
            
            // Настройки по умолчанию
            let artLang = "en";
            let artDate = "2026-01-01";

            // 1. ИЗВЛЕКАЕМ ЯЗЫК ИЗ СИСТЕМНОГО ПУТИ (Ищет маркер в начале имени файла: ru_, en_, es_, fr_)
            const langMatch = fileSegment.match(/^(ru|en|es|fr)_/);
            if (langMatch) {
                artLang = langMatch[1];
            }

            // 2. ИЗВЛЕКАЕМ ДАТУ ИЗ СИСТЕМНОГО ПУТИ (Ищет ГГГГ-ММ-ДД)
            const dateMatch = fileSegment.match(/([0-9]{4}-[0-9]{2}-[0-9]{2})/);
            if (dateMatch) {
                artDate = dateMatch[1];
            }

            // Заголовок берем из индекса. Если он там сломан/отсутствует, берем имя файла
            let displayTitle = art.title || segments[segments.length - 1];

            articlesData.push({
                date: artDate,
                lang: artLang,
                title: displayTitle,
                link: art.location
            });
        });
        
        // Сортировка: самые свежие даты сверху
        articlesData.sort((a, b) => b.date.localeCompare(a.date));
        
        listElement.innerHTML = '';
        if (articlesData.length === 0) {
            listElement.innerHTML = '<li style="color: #757575; font-style: italic;">No articles found.</li>';
            return;
        }
        
        // Отрисовка элементов на странице
        articlesData.forEach(item => {
            const flag = flags[item.lang] || '🌐';
            const li = document.createElement('li');
            li.className = `stream-item ${item.lang}`;
            li.style = "margin-bottom: 16px; padding-bottom: 10px; border-bottom: 1px dashed var(--md-typeset-color--light); display: flex; flex-direction: column; gap: 4px;";
            
            li.innerHTML = `
                <div style="font-size: 0.85em; display: flex; gap: 8px; align-items: center;">
                    <code>${item.date}</code> — ${flag}
                </div>
                <div style="font-size: 0.92em; line-height: 1.4;">
                    <a href="${item.link}" style="font-weight: bold; text-decoration: none;">${item.title}</a>
                </div>
            `;
            listElement.appendChild(li);
        });
        
        // Включаем отображение вкладки All
        filterLang('all', document.querySelector('.lang-btn'));
        
    } catch (error) {
        console.error("Global auto-fetch error:", error);
        listElement.innerHTML = '<li style="color: #757575; font-style: italic;">Error loading chronicle stream.</li>';
    }
}

function filterLang(lang, btn) {
    if (!btn) return;
    document.querySelectorAll('.lang-btn').forEach(b => {
        b.style.color = '#757575';
        b.style.fontWeight = '400';
    });
    btn.style.color = '#000000';
    btn.style.fontWeight = '700';
    
    document.querySelectorAll('.stream-item').forEach(item => {
        if (lang === 'all' || item.classList.contains(lang)) {
            item.style.display = 'flex';
        } else {
            item.style.display = 'none';
        }
    });
}

document.addEventListener("DOMContentLoaded", loadChronicleAutomatically);
</script>


---

## 🗺️ Navigating the Laboratory

*   [📐 Concepts & VSCI Matrix](concepts.md) — The structured terminology, mathematical balance equations, and core infrastructural vectors.
*   [👤 About the Author](about.md) — Formal academic biography, executive profile and cryptographic keys.

<p style="font-size: 0.85em; font-style: italic; opacity: 0.8; text-align: center; margin-top: 2rem;">
All formal texts and manuscripts are systematically timestamped and deposited under international DOI registries via Zenodo (CERN) within the repository infrastructure, ensuring absolute copyright sovereignty.
</p>

<script>
function filterLang(lang, element) {
  const isDark = document.body.getAttribute('data-md-color-scheme') === 'slate';
  
  const buttons = document.querySelectorAll('.language-filter .lang-btn');
  buttons.forEach(btn => {
    btn.style.color = '#757575';
    btn.style.fontWeight = '400';
  });
  
  if (element) {
    element.style.color = isDark ? '#ffffff' : '#000000';
    element.style.fontWeight = '700';
  }

  const items = document.querySelectorAll('.stream-item');
  items.forEach(item => {
    if (lang === 'all' || item.classList.contains(lang)) {
      item.style.display = 'list-item';
    } else {
      item.style.display = 'none';
    }
  });
}
</script>
