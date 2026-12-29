---
title: transitions
url: transitions
prefixed: false
---

<article id="transitions" class="feature prefix-{{page.prefixed}}">
  <header class="feature__header">
  	<h2>transitions</h2>
	</header>
	<p class="feature__description">
		Transitions on css properties. E.g. on hover transition opacity.
	</p>
<pre class="feature__code"><code>
.example {
          transition: width 1s linear .2s; /* IE 10, Fx 16+, Op 12.1+ */
}
</code></pre>
	<footer class="feature__footer">
		<a href="https://caniuse.com/transitions">Browser support</a> 
		<a href="https://html5please.com/#transitions">Usage advice</a> 
		<a href="https://www.css3files.com/transition">More info</a> 
		<a href="https://github.com/aeywoo/shouldiprefix/blob/gh-pages/_posts/{{page.date | date: "%Y-%m-%d"}}-{{page.title}}.md">Edit this</a> 
		<span class="feature__prefix">{{page.prefixed}}</span>
	</footer>
</article>
