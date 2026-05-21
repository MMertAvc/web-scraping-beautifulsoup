# Web Scraping with Python — BeautifulSoup & Requests

A practical web scraping project demonstrating three different data extraction methods in Python — from HTML tables to full article content.

## Techniques Covered

### 1. pandas `read_html` — Table Scraping
```python
df = pd.read_html('https://en.wikipedia.org/wiki/List_of_countries_and_dependencies_by_population')[0]
```
Scrapes the full country population table from Wikipedia in one line.

### 2. BeautifulSoup — Article Content Scraping
Scrapes all articles from a news column (48 articles), extracting:
- Article title
- Full article text
- Stores results in a pandas DataFrame

### 3. HTML Parsing Demo
- Local HTML page parsing
- CSS selector targeting (`h1.content-title`, `article.article-content`)

## Project Structure

```
web-scraping-beautifulsoup/
├── Web_Scraping.ipynb      # Main scraping notebook
├── index.html              # Sample local HTML page for parsing demo
└── requirements.txt
```

## Sample Output

```
                           Title                          Article
0  Engellilerin umudu yapay zeka  Yapay zeka her alanda büyük...
1             Kuantum yapay zeka  Teknolojik gelişmeler baş...
...
Total: 48 articles scraped
```

## Installation

```bash
pip install -r requirements.txt
jupyter notebook Web_Scraping.ipynb
```

## Important Notes

- Always check a website's `robots.txt` and Terms of Service before scraping
- Add delays between requests (`time.sleep()`) to avoid rate limiting
- Some websites block automated requests — use proper User-Agent headers

## Tech Stack

- Python 3.x
- requests
- BeautifulSoup4
- pandas (`read_html`)
- lxml

---

## Türkçe Açıklama

### Python ile Web Kazıma — BeautifulSoup & Requests

Üç farklı veri çekme yöntemini uygulamalı olarak gösteren bir web scraping projesi.

### Kapsanan Teknikler

#### 1. pandas `read_html` — Tablo Kazıma
Wikipedia'dan ülke nüfus tablosunu tek satırda çeker.

#### 2. BeautifulSoup — Makale İçeriği Kazıma
Bir haber köşesindeki tüm makaleleri (48 makale) otomatik toplar:
- Makale başlığı
- Tam makale metni
- pandas DataFrame'e kaydetme

#### 3. HTML Ayrıştırma Demosu
- Yerel HTML sayfası ayrıştırma
- CSS seçici hedefleme

### Örnek Çıktı

```
Kazınan 48 makale:
  Başlık: "Engellilerin umudu yapay zeka"
  Başlık: "Kuantum yapay zeka"
  ...
```

### Kurulum

```bash
pip install -r requirements.txt
jupyter notebook Web_Scraping.ipynb
```

### Önemli Notlar

- Kazıma yapmadan önce sitenin `robots.txt` ve Kullanım Şartlarını kontrol edin
- İstekler arasına `time.sleep()` ekleyerek hız sınırlamasından kaçının
- Bazı siteler otomatik istekleri engeller — uygun User-Agent başlıkları kullanın

## Lisans

MIT License — Ayrıntılar için [LICENSE](LICENSE) dosyasına bakın.
