# owasp-juice-shop-sqli-enumeration

Evaluasi keamanan aplikasi web dan REST API pada lingkungan lab lokal OWASP Juice Shop menggunakan Burp Suite Professional dan sqlmap, berfokus pada intersepsi trafik HTTP, verifikasi perilaku endpoint tanpa autentikasi, serta pengujian kerentanan Boolean-Based Blind SQL Injection pada header Referer dan enumerasi tabel basis data MySQL.

Ringkasan Temuan

* Jenis Kerentanan: SQL Injection (Boolean-Based Blind SQL Injection pada header HTTP Referer)
* Target Lingkungan Lab: OWASP Juice Shop ([http://192.168.1.21:3000](https://www.google.com/search?q=http://192.168.1.21:3000) dan [http://172.17.0.1:3000](http://172.17.0.1:3000))
* Endpoint dan Permintaan yang Dianalisis: Pengujian rute aplikasi serta endpoint GET /rest/user/whoami?fields=email pada sesi tanpa autentikasi
* Back-End DBMS Terdeteksi: MySQL 8 (Drizzle fork)
* Hasil Enumerasi Database: Database mastar dengan total 2.939 entri tabel yang terdeteksi melalui daftar common-tables (termasuk users, customer, employee, project, config, department, messages, comments, sessions, api_keys, dan api_tokens)

Catatan Teknis dan Rekognisi

* Konfigurasi Lingkungan Pengujian: Pengujian dilakukan pada lingkungan lab lokal mandiri menggunakan peramban Firefox, Burp Suite Professional v2022.8.2, dan sqlmap v1.10.8.
* Analisis Perilaku Endpoint REST API: Pengujian permintaan GET /rest/user/whoami?fields=email tanpa menyertakan token autentikasi atau sesi aktif menghasilkan respons HTTP/1.1 200 OK dengan muatan JSON berupa objek user kosong.
* Deteksi Titik Injeksi SQL: Eksekusi sqlmap dengan tingkat pengujian --level=3 dan --risk=3 mengonfirmasi adanya kerentanan boolean-based blind SQL injection pada parameter header HTTP Referer menggunakan pola kondisi logika AND pada klausa WHERE atau HAVING.
* Teknik Pengujian dan Tamper: Pengujian dijalankan dengan teknik boolean-based (--technique=B), 10 thread, serta kombinasi skrip tamper (apostrophemask, apostrophenullencode, base64encode, between, percentage) untuk menguji ketahanan pemrosesan input header.
* Enumerasi Skema Basis Data: Proses enumerasi menggunakan wordlist common-tables pada database mastar berhasil memetakan 2.939 entri tabel serta menyimpan log hasil keluaran di direktori lokal pengujian.
* Catatan Etika dan Keamanan: Seluruh tahapan eksplorasi dan enumerasi dilaksanakan secara terisolasi pada lingkungan lab lokal milik sendiri tanpa menyertakan data sensitif atau kredensial pribadi.


Log Bukti

* Screenshot_2026-11-30_12_20_59_3.png: Tampilan antarmuka katalog aplikasi OWASP Juice Shop di peramban Firefox pada alamat lab lokal.
* Screenshot_2026-11-30_12_23_35_2.png: Tangkapan layar tab Logger pada Burp Suite Professional yang merekam lalu lintas permintaan GET /rest/user/whoami?fields=email dengan status 200 OK.
* Screenshot_2026-11-30_12_23_47_2.png: Pengujian ulang permintaan GET /rest/user/whoami?fields=email pada tab Repeater Burp Suite Professional tanpa token sesi yang mengembalikan respons JSON objek user kosong.
* Screenshot_2026-11-30_12_33_47.png dan Screenshot_2026-11-30_12_33_57.png: Inisialisasi perintah sqlmap, pemuatan modul tamper, deteksi back-end DBMS MySQL 8, serta konfirmasi titik injeksi boolean-based blind pada parameter header Referer.
* Screenshot_2026-11-30_12_34_07.png dan Screenshot_2026-11-30_12_36_50.png: Proses penarikan nama-nama tabel dari database mastar menggunakan wordlist default common-tables.txt hingga menampilkan ringkasan total 2.939 tabel.
* Screenshot_2026-11-30_12_36_56.png, Screenshot_2026-11-30_12_37_00.png, dan Screenshot_2026-11-30_12_37_04.png: Daftar tabel hasil enumerasi pada database mastar serta log penyelesaian eksekusi sqlmap yang tersimpan di direktori output lokal.



Referensi

* Status CVE: Tidak Berlaku (Tidak ada ID CVE yang ditetapkan karena OWASP Juice Shop merupakan aplikasi simulasi yang sengaja dirancang rentan untuk tujuan pelatihan dan pengujian keamanan, sehingga temuan dipetakan ke klasifikasi kerentanan standar)
* OWASP Top 10:2021 - A03:2021 Injection ([https://owasp.org/Top10/A03_2021-Injection/](https://owasp.org/Top10/A03_2021-Injection/))
* CWE-89: Improper Neutralization of Special Elements used in an SQL Command (SQL Injection)
* Dokumentasi Resmi OWASP Juice Shop: [https://pwning.owasp-juice.shop/](https://pwning.owasp-juice.shop/)

