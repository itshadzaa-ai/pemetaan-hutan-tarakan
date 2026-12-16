# Website Pemetaan Hutan dan Tutupan Lahan Tarakan

## Struktur
- `index.html`: website satu halaman (HTML, CSS, JavaScript tertanam).
- `data/pemetaan_hutan_tarakan.geojson`: gabungan geometri dari shapefile yang tersedia.

## Data yang berhasil dimasukkan
GeoJSON berisi 6.615 fitur dari 8 kategori: batas administrasi kecamatan, perkebunan, jalan, alang-alang, hutan basah, semak belukar, permukiman, dan sungai. Koordinat sumber dikonfirmasi EPSG:4326 dari CRS layer pada proyek QGIS.

## Keterbatasan data sumber
File SHP yang diunggah tidak disertai DBF, SHX, dan PRJ. Geometri dapat dibaca langsung dari SHP, tetapi atribut asli dari DBF (misalnya nama objek, kode, luas, atau keterangan) tidak tersedia. Karena itu properti GeoJSON saat ini berisi kategori, nama layer sumber, ID fitur sumber, dan sistem koordinat. Dua geometri semak belukar yang tidak valid telah diperbaiki secara topologis.

Layer `NONAGRIHUTANKERING_AR_50K` dan `RAWA_AR_50K` yang diterima berisi 0 fitur. Kategori tersebut belum muncul sebagai data pada peta. Data hasil clipping GPKG dari proyek QGIS juga belum disertakan.

## Deploy ke GitHub dan Vercel
1. Upload seluruh isi folder ini ke root repository GitHub.
2. Di Vercel pilih Add New -> Project, impor repository tersebut.
3. Framework Preset: Other; Build Command kosong; Output Directory `.`.
4. Deploy. Jika repository sudah terhubung, commit file GeoJSON baru ini ke GitHub dan Vercel akan melakukan deployment ulang otomatis.

## Jalankan lokal
Gunakan server lokal (misalnya VS Code Live Server), karena `fetch()` tidak selalu bekerja jika `index.html` dibuka langsung melalui `file://`.

Peta dasar OpenStreetMap memerlukan koneksi internet dan atribusinya harus tetap ditampilkan.
