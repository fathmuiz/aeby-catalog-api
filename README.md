# Spring Catalog API

REST API dan web katalog produk untuk melihat, menambah, mengubah, dan menghapus produk.

Proyek ini merupakan pengembangan dari [`catalog-product`](https://github.com/fathmuiz/catalog-product) yang menggunakan Jakarta Servlet. Versi ini memakai Spring Boot dan Spring Data JPA.

## Tech stack

![Java 21](https://img.shields.io/badge/Java-21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-4.2.0-6DB33F?style=for-the-badge&logo=springboot&logoColor=white) ![Spring Data JPA](https://img.shields.io/badge/Spring_Data_JPA-6DB33F?style=for-the-badge&logo=spring&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white) ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black) ![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)

```mermaid
flowchart TB
    User[Pengguna] --> Frontend[Frontend]
    Frontend --> API[Spring Boot REST API]
    API --> Database[(MySQL)]
```

## Menjalankan aplikasi

Persyaratan: JDK 21, database MySQL, dan Python 3.

1. Atur koneksi database di `src/main/resources/application.properties`:

   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/catalog_db?createDatabaseIfNotExist=true
   spring.datasource.username=root
   spring.datasource.password=
   ```

   Sesuaikan username dan password dengan konfigurasi database Anda.

2. Jalankan backend dari folder project:

   ```bash
   ./mvnw spring-boot:run
   ```

   API tersedia di `http://localhost:8081`. Biarkan terminal backend tetap berjalan.

3. Jalankan frontend di terminal lain:

   ```bash
   python3 -m http.server 5500 --directory frontend
   ```

   Buka `http://localhost:5500`.

> **MariaDB:** konfigurasi project saat ini memakai MySQL Connector/J dan URL `jdbc:mysql:`. Untuk menggunakan MariaDB secara native, ganti dependency ke `mariadb-java-client` dan URL ke `jdbc:mariadb:`.

## Endpoint

| Method | Endpoint | Fungsi |
| --- | --- | --- |
| `POST` | `/api/auth/login` | Membuat JWT demo |
| `GET` | `/api/products` | Daftar produk |
| `GET` | `/api/products/{id}` | Detail produk |
| `POST` | `/api/products` | Tambah produk |
| `PUT` | `/api/products/{id}` | Ubah produk |
| `DELETE` | `/api/products/{id}` | Hapus produk |

Login demo: `admin` / `password123`.

> JWT belum diwajibkan untuk endpoint produk. Kredensial dan konfigurasi ini hanya untuk pembelajaran, bukan produksi.

## Panduan

- [HELP.md](./HELP.md)
- [LAB_GUIDE.md](./LAB_GUIDE.md)
- [LAB_GUIDE_WEEK11.md](./LAB_GUIDE_WEEK11.md)
- [LAB_GUIDE_WEEK12.md](./LAB_GUIDE_WEEK12.md)
