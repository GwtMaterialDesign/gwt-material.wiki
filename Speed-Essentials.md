### 1.  Avoid using GIF, Use Video instead
```html
<video autoplay look muted playsinline>
     <source src="dog.mp4" type="videp/mp4" />
</video>
```

### 2. AV1 - Video format 
- 45-50% better than x264(MPEG64) (NEW)

### 3. Make use of WEBP
```html
<picture>
	<source type="image/webp" srcset="flower.webp" />
	<source type="image/jpeg" srcset="flower.jpg" />
	<img src="flower.jpg" />
</picture>
```

### 4. Serve Multiple Sizes
```html
<img srcset="flower-small.jpg 480w, flower-large.jpg 1080w"
	sizes="50vw"
	src="flower-large.jpg">
```

### 5. Lazy Loading Images (Native Lazy loading will come to chrome)
#### Tools 
- [lazysizes](https://github.com/aFarkas/lazysizes)
```html
<head>
	<script src="lazysizes.min.js" async></script>
</head>
<body>
	<img data-src="flower.jpg" class="lazyload">
</body>	
```
- [lozad](https://apoorv.pro/lozad.js/demo/)

#### Native Lazy Loading
- ` lazyload="auto" `
	- Browser decides whether to lazy load resource
- ` lazyload="on" `
	- Always lazy load resource
- ` lazyload="off" `
	- Never lazy load resource

### 6. Fonts

#### Display text immediately
```css
@font-face {
	....
	font-display: swap;
}
```

### 7. Minimized Data usage for Data Saver users
#### Use the Network Information API
```javascript
navigator.connection.saveData; // true
navigator.connection.effectiveType; // 4g
```

