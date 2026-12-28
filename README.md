# Masal Kilimi

Anadolu'nun köylerinden derlenmiş sekiz halk masalını bir araya getiren okuma sitesi. Final projesinde siteye metin analizi ve sözlük API'si eklendi.

## Dosyalar
| Dosya | İçerik |
|---|---|
| `index.html` | Sitenin tamamı. Tarayıcıda doğrudan açılır. |
| `masal_kilimi_analiz.ipynb` | Google Colab'da çalışan metin analizi notebook'u |
| `analiz.json` | Notebook'un siteye aktardığı sonuçlar |

## Neler eklendi?
- **Her masalın kendi kilimi:** kişiler motif olur, kilim masalın başından sonuna 12 sırada dokunur
- **Masalların hayvanları ve duyguların yünleri:** hayvan motifleri ve yün çileleri, geçiş sayısına göre büyür
- **Kelime Oyunu:** az duyulan kelimelerden beş soru, anlamlar API'den
- **Kelime Dokuması sayfası:** kilim göbeği biçiminde kelime bulutu, en çok geçen kelimeler, masal sayıları ve benzerlik kilimi
- **Altı çizili kelimeler:** masallardaki eski ve az duyulan kelimeler, dokununca anlamıyla açılır
- **Benzeyen masal önerisi:** kelimeleri en yakın masal
- **Bugünün kelimesi:** günün masalından bir kelime ve anlamı

## Metin analizi
Masallar `index.html` içinden okunur, kelimeler köklerine indirilir. Ayırt edici kelimeler TF-IDF, masal benzerliği kosinüs benzerliği ile bulunur. Az duyulan kelimeler, günlük Türkçedeki sıklıklarına (Zipf puanı) bakılarak seçilir. Kişilerin masal boyunca dağılımı 12 bölümde sayılır ve kilim olarak dokunur. Kullanılan kütüphaneler: BeautifulSoup, NLTK, simplemma, wordfreq, Pandas, scikit-learn, Matplotlib, Seaborn, WordCloud, Plotly.

## API
[Vikisözlük (MediaWiki API)](https://tr.wiktionary.org/w/api.php) kullanılır. Ücretsizdir ve anahtar gerektirmez.
1. `action=query` ile kelimenin olası köklerinden hangisinin sözlükte olduğu sorulur.
2. `action=parse` ile o sayfa alınır, Türkçe anlamları ve kökeni ayıklanır.

İstek başarısız olursa altı çizili kelimeler için sitede saklanan Vikisözlük anlamları gösterilir ve bu kartta belirtilir.

Sözlük içeriği CC BY-SA lisanslıdır, her kartta kaynağı gösterilir.

## Kaynaklar
Masalların derleyen ve anlatıcı bilgileri her masalın sonunda yazılıdır. Masal görselleri yapay zekâ ile üretilmiştir.
