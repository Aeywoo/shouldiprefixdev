---
title: background-image-options
url: background-img-options
prefixed: true
---

<article id="background-image-options" class="feature prefix-{{page.prefixed}}">
	<header class="feature__header">
		<h2>background-image-options</h2>
	</header>
	<p class="feature__description">
		New properties to affect background images, including background-clip, background-origin and background-size
	</p>
<pre class="feature__code"><code>
.example {
  /* various options, see e.g. https://www.css3files.com/background */
  background: url(image1.png), url(image2.png), url(image3.png) #FFF;
  background-clip: border-box;
  /*
  For the not-yet-standard value of ‘text’ WebKit and Edge need -webkit-!
  Firefox supports ‘text’ without prefixes:
  */
  -webkit-background-clip: text;
  background-clip: text;
  background-origin: padding-box;
  background-size: cover;
}
</code></pre>
	<footer class="feature__footer">
		<a href="https://caniuse.com/background-img-opts">Browser support</a>
		<a href="https://html5please.com/#background-image options">Usage advice</a>
		<a href="https://www.css3files.com/background">More info</a>
		<a href="https://github.com/aeywoo/shouldiprefix/blob/gh-pages/_posts/{{page.date | date: "%Y-%m-%d"}}-{{page.title}}.md">Edit this</a>
		<span class="feature__prefix">{{page.prefixed}}</span>
	</footer>
</article>
