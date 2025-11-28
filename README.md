📰 Web Scraping Berita Otomatis dengan Selenium & BeautifulSoup

Proyek ini digunakan untuk melakukan **web scraping berita secara otomatis**, khususnya berita yang berkaitan dengan **MBG (Makanan Bergizi Gratis)**. Sistem akan menelusuri berita dari internet berdasarkan kata kunci tertentu, kemudian menyimpan data hasil scraping ke dalam file CSV.

Notebook ini memanfaatkan:
* **Selenium (Headless Chrome)** untuk membuka halaman berita secara otomatis
* **BeautifulSoup** untuk mengambil elemen-elemen penting dari setiap berita
* **pandas** untuk menyusun dan menyimpan data
* **time & datetime** untuk pengaturan jeda dan pencatatan waktu

## ✨ Fitur Utama

* 🔍 Scraping otomatis berita **MBG – Makanan Bergizi Gratis**

  * Contoh kata kunci: *"program makanan bergizi gratis"*, *"MBG sekolah"*, *"makanan bergizi gratis pemerintah"*.
* 📰 Mengambil data berita berupa:
  * Judul
  * Tanggal publikasi
  * Ringkasan isi
  * Link berita
* 💾 Menyimpan semua hasil ke dalam **CSV lengkap**
* ⚡ Berjalan secara otomatis menggunakan **Headless Browser**

## 📌 Tentang Program MBG (Makanan Bergizi Gratis)

**MBG (Makanan Bergizi Gratis)** adalah program pemerintah yang bertujuan untuk:
* Memberikan makanan bergizi secara gratis kepada pelajar atau masyarakat tertentu
* Meningkatkan kesehatan, gizi, dan konsentrasi belajar siswa
* Mengurangi angka stunting dan malnutrisi
* Memastikan pemerataan akses gizi bagi seluruh daerah

Scraper ini membantu mengumpulkan berita terbaru terkait MBG dari berbagai portal media untuk:
* Dokumentasi dan monitoring perkembangan program
* Analisis tren pemberitaan
* Penelitian akademis
* Penyusunan laporan atau kajian kebijakan

Kata kunci dapat diubah sesuai kebutuhan, misalnya:
**"makanan bergizi gratis", "program MBG pemerintah", "menu MBG sekolah", dll.**

## 🛠️ Teknologi yang Digunakan
* Python 3
* Selenium
* BeautifulSoup (bs4)
* pandas
* Chrome Headless
* Jupyter Notebook
