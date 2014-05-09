> **Viki**

**D3.js** veri tabanlı dökümanlarınızı değiştirmeniz için bir JavaScript kütüphanesidir. **D3** size HTML, SVG ve CSS kullanarak verileri hayata geçirmeniz için yardım eder. D3'ün web standartlarına vurgusu, güçlü görselleştirme bileşenleri ve DOM değişimine veri-güdümlü bir yaklaşımla, uğraşmanıza gerek kalmadan modern tarayıcılarla tam uyumlu tescilli bir arayüz verir.

## Resources

* [Giriş](http://d3js.org/)
* [[Örnek Galerisi|Gallery]]
* [[Eğitimler ve Tartışmalar|Tutorials]]
* [API Kaynağı - İngilizce](/mbostock/d3/wiki/API-Reference)
* [Yayım Notları](/mbostock/d3/releases)
* [Eklentiler](/d3/d3-plugins)
* [d3.js on Stack Overflow](http://stackoverflow.com/questions/tagged/d3.js)
* [d3-js Google Group](http://groups.google.com/group/d3-js)
* [API Kaynağı - TÜRKÇE](/ahmetkurnaz/d3/wiki/API-Kaynak)
* [한국어](https://github.com/zziuni/d3/wiki)
* [日本語](/mbostock/d3/wiki/JP-Home)
* [中文](/mbostock/d3/wiki/CN-Home)
* [[API Reference (русскоязычная версия)]]


## Tarayıcı Desteği
D3 "modern" tarayıcıları destekler, ki bu genellikle IE8 ver alt sürümler hariç herşeyi ifade eder. D3 Firefox, Chrome (Chromium), Safari (WebKit), Opera ve IE9 ile test edilmiştir. D3'ün parçaları eski tarayıcılarda çalışabilir, çünkü çekirdek D3 kütüphanesin asgari gereksinimleri şöyledir: JavaScript ve [W3C DOM](http://www.w3.org/DOM/) API. IE8 için, uyumluluk kütüphanesi [Aight](https://github.com/shawnbot/aight) önerilir. D3 [Selectors API](http://www.w3.org/TR/selectors-api/) Seviye 1'i kullanır, fakat siz uyumluluk için önyükleme [Sizzle](http://sizzlejs.com/) yapabilirsiniz. [SVG](http://www.w3.org/TR/SVG/) ve [CSS3 Transitions](http://www.w3.org/TR/css3-transitions/) kullanabilmek için güncel bir tarayıcıya ihtiyaç duyacaksınız. D3 bir uyumluluk katmanı değildir, dolayısıyla eğer tarayıcınız standartları desteklemezse hiç şansınız kalmamıştır. Üzgünüm!

D3 Node.js içinde de çalışır. Detaylar için bakınız <https://groups.google.com/forum/#!msg/d3-js/JyldAkWkTvI/n8thanJeGvAJ>

## Installing

Download the latest version here:

* <https://github.com/mbostock/d3/releases>

Or, to link directly to the latest release, copy this snippet:

```html
<script src="http://d3js.org/d3.v3.min.js" charset="utf-8"></script>
```

Or, if you want the full repository including tests:

* <https://github.com/mbostock/d3/zipball/master>

When developing locally, note that your browser may enforce strict permissions for reading files out of the local file system. **If you use [d3.xhr](wiki/Requests) locally (including d3.json et al.), you must have a local web server.** For example, you can run Python's built-in server:

    python -m SimpleHTTPServer 8888 &

or for Python 3+

    python -m http.server 8888 &

Once this is running, go to <http://localhost:8888/>.

D3 supports the asynchronous module definition (AMD) API. For example, if you use [RequireJS](http://requirejs.org/), you may load as follows:

```js
require.config({paths: {d3: "http://d3js.org/d3.v3.min"}});

require(["d3"], function(d3) {
  console.log(d3.version);
});
```

## Modifying

If you want to modify how D3 is implemented, click the "Fork" button in the top-right corner of this page, and then clone your fork from the command line by replacing *username* with your GitHub username:

```bash
git clone git://github.com/username/d3.git
```

The D3 repository should work out of the box if you just want to create new visualizations using D3. On the other hand, if you want to extend D3 with new features, fix bugs, or run tests, you should [fork the D3 repository](/mbostock/d3), and install [Node.js](http://nodejs.org/) (version 0.10.x or higher). From the root directory of this repository, you can then install D3's dependencies:

    npm install

To run the tests, use:

    make test

