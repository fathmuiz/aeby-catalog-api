# Aeby Catalog API

Aplikasi katalog produk sederhana dengan backend REST API menggunakan Spring Boot dan frontend web untuk melihat, menambah, mengubah, serta menghapus produk. Data produk disimpan di MySQL.

Repository: <https://github.com/fathmuiz/aeby-catalog-api>

> **Project lanjutan:** Repository ini merupakan pengembangan dari [catalog-product](https://github.com/fathmuiz/catalog-product), aplikasi katalog produk yang sebelumnya dibuat menggunakan Jakarta Servlet dan embedded Apache Tomcat. Pada project ini, backend dikembangkan menjadi REST API dengan Spring Boot, serta ditambahkan penyimpanan MySQL dan fitur CRUD produk.

## Fitur

- Melihat seluruh produk dan detail produk berdasarkan ID.
- Menambah, mengubah, dan menghapus produk.
- Validasi nama, ID, dan harga produk.
- Menyimpan data menggunakan Spring Data JPA dan MySQL.
- Menampilkan katalog melalui frontend HTML, CSS, dan JavaScript.
- Endpoint login sederhana yang menghasilkan JWT untuk kebutuhan pembelajaran.

> **Catatan keamanan:** Login saat ini menggunakan akun contoh `admin` / `password123`. Endpoint produk masih diizinkan tanpa JWT (`permitAll`), jadi token login belum digunakan untuk membatasi akses. Jangan gunakan konfigurasi dan kredensial contoh ini untuk aplikasi produksi.

## Tech Stack

![Java 21](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot 4.2.0](https://img.shields.io/badge/Spring%20Boot-4.2.0-6DB33F?logo=springboot&logoColor=white)
![Spring Data JPA](https://img.shields.io/badge/Spring%20Data-JPA-6DB33F?logo=spring&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?logo=mysql&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-Frontend-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-Frontend-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Frontend-F7DF1E?logo=javascript&logoColor=black)
![Maven Wrapper](https://img.shields.io/badge/Maven-Wrapper-C71A36?logo=apachemaven&logoColor=white)

- **Backend:** Spring Web, Spring Data JPA, Spring Security, Jakarta Validation, dan JJWT.
- **Database:** MySQL.
- **Frontend:** HTML, CSS, dan JavaScript tanpa framework tambahan.
- **Build tool:** Maven Wrapper.

## Diagram Arsitektur

```mermaid
flowchart LR
    User[Pengguna] --> Frontend[Frontend HTML CSS JavaScript]
    Frontend -->|HTTP REST API| API[Spring Boot API]
    API -->|Spring Data JPA| Database[(MySQL)]
```

## Persiapan

Pastikan sudah tersedia:

- JDK 21
- MySQL yang sedang berjalan
- Git

## Menjalankan backend

1. Clone repository dan masuk ke folder project:

   ```bash
   git clone https://github.com/fathmuiz/aeby-catalog-api.git
   cd aeby-catalog-api
   ```

2. Periksa konfigurasi database di `src/main/resources/application.properties`:

   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/catalog_db?createDatabaseIfNotExist=true
   spring.datasource.username=root
   spring.datasource.password=
   ```

   Sesuaikan `username` dan `password` dengan akun MySQL di komputer Anda. URL tersebut meminta MySQL membuat database `catalog_db` jika database belum ada. MySQL harus berjalan dan akun yang dipakai harus memiliki izin yang diperlukan.

3. Jalankan aplikasi dari folder project:

   ```bash
   ./mvnw spring-boot:run
   ```

   Di Windows, gunakan:

   ```bat
   mvnw.cmd spring-boot:run
   ```

Backend berjalan di `http://localhost:8081`.

## Menjalankan frontend

Jalankan perintah ini dari folder utama project di terminal terpisah:

```bash
python -m http.server 5500 --directory frontend
```

Kemudian buka <http://localhost:5500>. Frontend memakai API di `http://localhost:8081/api/products`, jadi backend dan MySQL harus tetap berjalan.

## Endpoint API

Semua endpoint menggunakan base URL `http://localhost:8081`.

| Method | Endpoint | Kegunaan |
| --- | --- | --- |
| `POST` | `/api/auth/login` | Membuat JWT dengan akun contoh |
| `GET` | `/api/products` | Mengambil semua produk |
| `GET` | `/api/products/{id}` | Mengambil satu produk berdasarkan ID |
| `POST` | `/api/products` | Membuat produk |
| `PUT` | `/api/products/{id}` | Mengubah nama dan harga produk |
| `DELETE` | `/api/products/{id}` | Menghapus produk |

### Login

Request:

```http
POST /api/auth/login
Content-Type: application/json
```

```json
{
  "username": "admin",
  "password": "password123"
}
```

Jika berhasil, API mengembalikan `token` dan `tokenType` (`Bearer`). Kredensial ini hanya untuk contoh pembelajaran.

### Membuat produk

```http
POST /api/products
Content-Type: application/json
```

```json
{
  "id": "PROD001",
  "name": "Laptop",
  "price": 15000000
}
```

ID dan nama tidak boleh kosong, dan harga minimal Rp1.000.

### Mengubah produk

ID produk ditentukan di URL. Body hanya berisi nama dan harga:

```http
PUT /api/products/PROD001
Content-Type: application/json
```

```json
{
  "name": "Laptop Baru",
  "price": 16000000
}
```

### Respons error

- `400 Bad Request`: data produk tidak lolos validasi.
- `404 Not Found`: produk dengan ID tersebut tidak ditemukan.
- `401 Unauthorized`: username atau password login tidak sesuai.

## Struktur utama

```text
.
├── frontend/                 # Halaman katalog dan JavaScript frontend
├── src/main/java/            # Backend Spring Boot
├── src/main/resources/       # Konfigurasi aplikasi
├── src/test/                 # Pengujian
├── pom.xml                   # Konfigurasi Maven dan dependency
├── LAB_GUIDE.md              # Panduan praktikum
├── LAB_GUIDE_WEEK11.md       # Panduan Week 11
├── LAB_GUIDE_WEEK12.md       # Panduan Week 12
└── HELP.md                   # Bantuan dan troubleshooting
```

## Panduan lainnya

- [HELP.md](./HELP.md)
- [LAB_GUIDE.md](./LAB_GUIDE.md)
- [LAB_GUIDE_WEEK11.md](./LAB_GUIDE_WEEK11.md)
- [LAB_GUIDE_WEEK12.md](./LAB_GUIDE_WEEK12.md)
