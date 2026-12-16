# Website Pemetaan Hutan dan Tutupan Lahan Tarakan

## Struktur
- `index.html`: website satu halaman (HTML, CSS, JavaScript tertanam).
- `data/pemetaan_hutan_tarakan.geojson`: satu sumber data peta GeoJSON.

## Jalankan lokal
Buka folder menggunakan server lokal (misalnya VS Code Live Server). `fetch()` tidak selalu bekerja jika `index.html` dibuka langsung melalui `file://`.

## Deploy ke GitHub dan Vercel
1. Buat repository GitHub baru.
2. Upload seluruh isi folder ini (index.html dan folder data).
3. Di Vercel pilih Add New -> Project, impor repository tersebut.
4. Framework Preset: Other; Build Command kosong; Output Directory `.`.
5. Deploy.

## STATUS DATA PENTING
GeoJSON saat ini adalah FeatureCollection kosong sebagai placeholder. Ini sengaja agar website bisa di-deploy tanpa mengarang fitur atau geometri. Data shapefile yang tersedia pada unggahan sebelumnya tidak disertai berkas pendamping SHX/DBF/PRJ sehingga belum dapat dikonversi dengan aman. Ganti file `data/pemetaan_hutan_tarakan.geojson` dengan GeoJSON final berisi data sebenarnya setelah semua komponen sumber lengkap.

Peta dasar OpenStreetMap memerlukan koneksi internet. Pastikan atribusi OpenStreetMap tetap tampil.
