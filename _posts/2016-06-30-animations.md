---
title: animations
url: animations
prefixed: true
---

<article id="animations" class="feature prefix-{{page.prefixed}}">
	<header class="feature__header">
		<h2>Animations</h2>
	</header>
	<p class="feature__description">
		Complex method of animating certain properties of an element
	</p>
<pre class="feature__code"><code>
@-webkit-keyframes MyAnimation {
    0% { left: 0; }
   50% { left: 200px; }
  100% { left: 20px; }
}
@keyframes MyAnimation {
    0% { left: 0; }
   50% { left: 200px; }
  100% { left: 20px; }
}

.example.is-animating {
  ...
  -webkit-animation: MyAnimation 2s; /* Chr, Saf */
          animation: MyAnimation 2s; /* IE >9, Fx >15, Op >12.0 */
}
</code></pre>
	<footer class="feature__footer">
		<a href="https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/animation">MDN docs</a>
		<a href="https://caniuse.com/?search=animations">Browser support</a>
		<a href="https://html5please.com/#animations">Usage advice</a>
		<a href="https://web.archive.org/web/20240124104514/https://www.css3files.com/">More info</a>
		<a href="https://github.com/aeywoo/shouldiprefix/blob/gh-pages/_posts/{{page.date | date: "%Y-%m-%d"}}-{{page.title}}.md">Edit this</a>
		<span class="feature__prefix">{{page.prefixed}}</span>
	</footer>
</article>
