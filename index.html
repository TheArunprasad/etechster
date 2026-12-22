<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>eTechster</title>
<style>
  body { font-family: Arial, sans-serif; max-width: 900px; margin: 0 auto; padding: 0 12px 30px; background: #eef1f5; }
  header { background: #0b3d91; color: #fff; text-align: center; padding: 18px; margin: 0 -12px 16px; }
  header h1 { margin: 0; font-size: 26px; }
  header p { margin: 4px 0 0; font-size: 14px; opacity: .85; }
  .tabs { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 16px; }
  .tabs button { padding: 8px 14px; border: none; border-radius: 20px; background: #fff; cursor: pointer; font-size: 15px; box-shadow: 0 1px 2px rgba(0,0,0,.2); }
  .tabs button.active { background: #0b3d91; color: #fff; }
  .card { background: #fff; padding: 14px; margin-bottom: 12px; border-radius: 8px; box-shadow: 0 1px 3px rgba(0,0,0,.15); }
  .card a { font-size: 18px; font-weight: bold; text-decoration: none; color: #0b3d91; }
  .card a:hover { text-decoration: underline; }
  .meta { font-size: 13px; color: #777; margin-top: 6px; }
</style>
</head>
<body>
<header>
  <h1>eTechster</h1>
  <p>Electronics &amp; Communication Engineering - Latest Related News</p>
</header>

<div class="tabs" id="tabs"></div>
<div id="results"></div>

<script>
var topics = {
  "All": "electronics communication engineering",
  "VLSI / Chip": "VLSI semiconductor chip",
  "5G / 6G": "5G 6G telecom",
  "IoT": "internet of things IoT",
  "Embedded": "embedded systems microcontroller",
  "Satellite": "satellite communication ISRO",
  "Signal Processing": "signal processing"
};

var tabsDiv = document.getElementById('tabs');
var box = document.getElementById('results');

Object.keys(topics).forEach(function(name, i) {
  var b = document.createElement('button');
  b.textContent = name;
  if (i === 0) b.className = 'active';
  b.onclick = function() {
    document.querySelectorAll('.tabs button').forEach(function(x){ x.className = ''; });
    b.className = 'active';
    loadNews(topics[name]);
  };
  tabsDiv.appendChild(b);
});

async function loadNews(query) {
  box.innerHTML = '<p>Loading...</p>';
  var rss = 'https://news.google.com/rss/search?q=' + encodeURIComponent(query) + '&hl=en-IN&gl=IN&ceid=IN:en';
  var api = 'https://api.rss2json.com/v1/api.json?rss_url=' + encodeURIComponent(rss);
  try {
    var res = await fetch(api);
    var data = await res.json();
    if (!data.items || data.items.length === 0) {
      box.innerHTML = '<p>No news found.</p>';
      return;
    }
    box.innerHTML = data.items.map(function(item) {
      return '<div class="card">' +
        '<a href="' + item.link + '" target="_blank">' + item.title + '</a>' +
        '<div class="meta">' + new Date(item.pubDate).toLocaleString() + '</div>' +
        '</div>';
    }).join('');
  } catch (e) {
    box.innerHTML = '<p>Something went wrong. Please check your internet connection and try again.</p>';
  }
}

loadNews(topics["All"]);
</script>
</body>
</html>
