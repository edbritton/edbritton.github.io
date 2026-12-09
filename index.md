{% if site.github.owner.bio %}
  <p>Ed is a bright and silly comedian. Gleefully ignoring everything he has learned in life, because laughing <em>at</em> him is as good as laughing with him.</p>
  <p>Hailing from a distant unknown land, he remains in Australia due to Stockholm syndrome and some common sense.</p>
  <p>His comedy style is best described as methodical and adequit.</p>
  <!-- {{ site.github.owner.bio }} -->
{% endif %}

{% assign pinned = site.github.public_repositories |
  sort: "stargazers_count" |
  reverse |
  where_exp: "pinned", "pinned.homepage" |
  where_exp: "pinned", "pinned.homepage != ''" |
  where_exp: "code", "code.language != 'SCAD'"
%}

{% assign remaining = site.github.public_repositories |
  sort: "pushed_at" |
  reverse |
  where_exp: "remaining", "remaining.has_pages == false"
%}

<!-- 
<hr/>

{% for repo in pinned %}
{% if forloop.first %}
<details>
  <summary>
    <strong>{% octicon squirrel height:22 aria-label:"Pinned icon" fill:currentcolor %}&nbsp;Code</strong>
  </summary>
  {% if site.github.owner.bio %}<p>{{ site.github.owner.bio }}</p>{% endif %}
  <dl>
    <dt></dt>
    <dd>
      <ul>
{% endif %}
        <li>
          <a href="{{ repo.homepage }}">
            <strong>
            {% if repo.fork %}
              {% octicon repo-forked height:16 aria-label:"Forked repo: " fill:currentcolor %}&nbsp;
            {% endif %}
            {{ repo.name }}
            </strong>
          <br/>
            <span>{% octicon info height:16 aria-label:"Pinned icon" fill:GrayText %}&nbsp;{{ repo.description }}</span>
          </a>
        </li>
{% if forloop.last %}
      </ul>
    </dd>
  </dl>
</details>
{% endif %}
{% endfor %}
 -->

<!-- <dl>{% for repo in remaining %}{% if forloop.first %}<dt>{% octicon repo height:16 aria-label:"Pinned repos" fill:currentcolor %}</dt>{% endif %}<dd> -->
<!-- <a href="{{ repo.homepage }}">{% if repo.archived %}{% octicon archive height:16 aria-label:"Archived repo: " fill:currentcolor %}&nbsp;{% endif %}{% if repo.fork %}{% octicon repo-forked height:16 aria-label:"Forked repo: " fill:currentcolor %}&nbsp;{% endif %}{{ repo.name }}</a> -->
<!-- </dd>{% endfor %}</dl> -->
