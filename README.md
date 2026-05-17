<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Windots Wiki</title>
  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: linear-gradient(135deg, #0f172a, #1e293b, #312e81);
      color: #e2e8f0;
    }

    header {
      padding: 30px;
      text-align: center;
      background: rgba(255, 255, 255, 0.05);
      backdrop-filter: blur(10px);
    }

    header h1 {
      margin: 0;
      font-size: 3rem;
    }

    nav {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 10px;
      padding: 15px;
      background: rgba(255, 255, 255, 0.05);
      position: sticky;
      top: 0;
    }

    .nav-buttons {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 10px;
    }

    nav button {
      background: transparent;
      border: 1px solid rgba(255,255,255,0.2);
      color: #e2e8f0;
      padding: 8px 12px;
      border-radius: 10px;
      cursor: pointer;
      transition: 0.2s;
    }

    nav button:hover {
      background: rgba(255,255,255,0.1);
    }

    .search-bar {
      width: 90%;
      max-width: 400px;
      padding: 8px 12px;
      border-radius: 10px;
      border: 1px solid rgba(255,255,255,0.2);
      background: rgba(0,0,0,0.2);
      color: #e2e8f0;
      outline: none;
    }

    section {
      display: none;
      max-width: 900px;
      margin: 40px auto;
      padding: 20px;
      background: rgba(255, 255, 255, 0.05);
      border-radius: 16px;
      backdrop-filter: blur(10px);
    }

    section.active {
      display: block;
    }

    h2 {
      border-bottom: 1px solid rgba(255,255,255,0.1);
      padding-bottom: 10px;
    }

    ul {
      line-height: 1.8;
    }

    .hidden {
      display: none !important;
    }

    footer {
      text-align: center;
      padding: 30px;
      opacity: 0.6;
    }
  </style>
</head>
<body>

<header>
  <h1>Windots Wiki</h1>
  <p>Fan-made archive of the Windots OS universe (Roblox)</p>
</header>

<nav>
  <input class="search-bar" id="search" placeholder="Search wiki articles..." oninput="searchWiki()" />
  <div class="nav-buttons">
    <button onclick="showPage('overview')">Overview</button>
    <button onclick="showPage('xp')">Windots XP</button>
    <button onclick="showPage('longhorn')">Longhorn</button>
    <button onclick="showPage('windots9')">Windots 9</button>
  </div>
</nav>

<section id="overview" class="active wiki-page">
  <h2>Overview</h2>
  <p>
    Windots is a fictional OS universe inside Roblox experiences, featuring multiple versions,
    interactive apps, music systems, and customizable desktops.
  </p>
</section>

<section id="xp" class="wiki-page">
  <h2>Windots XP</h2>
  <p>
    The early era of Windots, inspired by classic early-2000s operating systems.
    Known for its simple UI, nostalgic design, and foundational features.
  </p>
  <ul>
    <li>Classic desktop layout</li>
    <li>Simple app system</li>
    <li>Early UI framework</li>
  </ul>
</section>

<section id="longhorn" class="wiki-page">
  <h2>Windots Longhorn</h2>
  <p>
    An experimental phase inspired by early Vista development concepts.
    Focused on glass-like UI and evolving system structure.
  </p>
  <ul>
    <li>Translucent UI elements</li>
    <li>Prototype system apps</li>
    <li>Experimental design language</li>
  </ul>
</section>

<section id="windots9" class="wiki-page">
  <h2>Windots 9</h2>
  <p>
    Considered the most stable and polished version by many users.
    Combines modern UI design with functional system features.
  </p>
  <ul>
    <li>Improved performance</li>
    <li>Music player + playlists</li>
    <li>AI assistant (experimental)</li>
    <li>Highly customizable interface</li>
  </ul>
</section>

<footer>
  <p>Fan-made wiki. Not affiliated with Roblox or Microsoft.</p>
</footer>

<script>
function showPage(id) {
  document.querySelectorAll('.wiki-page').forEach(sec => {
    sec.classList.remove('active');
  });
  document.getElementById(id).classList.add('active');
}

function searchWiki() {
  const query = document.getElementById('search').value.toLowerCase();
  const pages = document.querySelectorAll('.wiki-page');

  let found = false;

  pages.forEach(page => {
    const text = page.innerText.toLowerCase();

    if (text.includes(query) && query.trim() !== '') {
      page.classList.add('active');
      found = true;
    } else if (query.trim() === '') {
      // default: only show overview
      if (page.id === 'overview') {
        page.classList.add('active');
      } else {
        page.classList.remove('active');
      }
    } else {
      page.classList.remove('active');
    }
  });
}
</script>

</body>
</html>
