---
---

<div class="home-hero">
  <h1 class="home-hero-title">木藤研 - Kidou Lab</h1>
  <p class="home-hero-subtitle">植物分子生理学研究室 - Plant Physiology and Molecular Biology</p>
</div>

{% include section.html %}

## 木藤研究室へようこそ - Welcome to Kidou Lab

遺伝子やタンパク質の機能解析を通じて、あなたも美しい生命現象の謎解きに参加しませんか？
<br>
Join us in unraveling the beautiful mysteries of life phenomena through the functional analysis of genes and proteins.
<br><br>
オオムギは、ビールやウイスキーの主原料として利用されているだけでなく、日本では麦茶や麦ご飯としても利用されています。また、食物繊維であるβ-グルカンを豊富に含むことから、健康食品としても着目されています。また、オオムギは低温をはじめとする環境ストレスに耐性を持つことから、コムギの栽培に適さない寒冷地である北欧でも栽培できるという特徴を持っています。私たちの研究室では、このオオムギが持つ低温耐性の仕組みとβ-グルカンを合成する仕組みを分子レベルで解き明かす研究に着手しています。また、モデル植物であるシロイヌナズナを用いて、花芽形成の研究にも挑んでいます。教員が一人しかいない小さな研究室ですが、地道に植物の生理機構を分子レベルで解き明かす研究に取り組んでいます。植物に興味がある方は、是非私たちの研究室のメンバーに加わって下さい。
<br><br>
Barley is not only used as a main ingredient in beer and whiskey, but is also enjoyed in Japan as barley tea and barley rice. Additionally, because it is rich in the dietary fiber β-glucan, it is attracting attention as a health food. Barley is also highly tolerant to environmental stresses, particularly cold temperatures, allowing it to be cultivated in cold regions like Northern Europe where wheat cannot thrive. In our laboratory, we are working to unravel the molecular mechanisms behind barley's cold tolerance and β-glucan synthesis. We are also conducting research on floral bud formation using the model plant *Arabidopsis thaliana*. Although we are a small laboratory, we are working to elucidate the physiological mechanisms of plants at the molecular level. If you have an interest in plants, we warmly invite you to join our team!

<br>
<img src="{{ '/images/Home.jpg' | relative_url }}" alt="Kidou Laboratory" class="home-photo">

{% include section.html %}

<div class="home-blocks">

  <!-- ============ latest news ============ -->
  <section class="home-block">
    <div class="home-block-head">
      <h3>
        {% include icon.html icon="fa-solid fa-satellite-dish" %}
        研究室ニュース / Lab News
      </h3>
    </div>

    <div class="home-block-body home-news-scroll">
      {% assign recent_posts = site.posts | limit: 10 %}
      {% if recent_posts.size > 0 %}
        <ul class="home-news">
          {% for post in recent_posts %}
            <li class="home-news-item">
              <span class="home-news-date">
                <span class="home-news-year">{{ post.date | date: "%Y年" }}</span>
                <span class="home-news-day">{{ post.date | date: "%m/%d" }}</span>
              </span>
              <a class="home-news-title" href="{{ post.url | relative_url }}">
                {{ post.title }}
              </a>
            </li>
          {% endfor %}
        </ul>
      {% else %}
        <p class="home-empty">
          現在、新しいニュースはありません。<br>
          <em>There are currently no new announcements.</em>
        </p>
      {% endif %}
    </div>

    <div class="home-block-foot">
      <a href="{{ '/blog/' | relative_url }}">
        すべての投稿を見る / See all posts
        {% include icon.html icon="fa-solid fa-angles-right" %}
      </a>
    </div>
  </section>

  <!-- ============ featured publications ============ -->
  {% assign dated_pubs = site.data.citations | where_exp: "c", "c.date" | sort: "date" | reverse %}
  {% if dated_pubs.size > 0 %}
    <section class="home-block">
      <div class="home-block-head">
        <h3>
          {% include icon.html icon="fa-solid fa-file-signature" %}
          最新の論文 / Recent Publications
        </h3>
      </div>

      <div class="home-block-body">
        <ul class="home-pubs">
          {% for pub in dated_pubs limit: 4 %}
            <li class="home-pub-item">
              <span class="home-pub-date">{{ pub.date | date: "%Y" }}</span>
              <span class="home-pub-main">
                {% if pub.link and pub.link != "" %}<a class="home-pub-title" href="{{ pub.link }}">{{ pub.title }}</a>{% else %}<span class="home-pub-title">{{ pub.title }}</span>{% endif %}
                <span class="home-pub-meta">
                  {{ pub.authors | array_carve: 2 | join: ", " }}
                  {% if pub.publisher %}·&nbsp;<em>{{ pub.publisher }}</em>{% endif %}
                </span>
              </span>
            </li>
          {% endfor %}
        </ul>
      </div>

      <div class="home-block-foot">
        <a href="{{ '/projects/' | relative_url }}">
          業績一覧を見る / See all publications
          {% include icon.html icon="fa-solid fa-angles-right" %}
        </a>
      </div>
    </section>
  {% endif %}

</div>
