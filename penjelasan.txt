Penjelasan Konsep Kode di Atas
Elemen Dasar (Judul, Paragraf, Gambar)
Judul (<h1> & <h2>): Menggunakan utility ukuran teks (text-3xl, text-xl), ketebalan (font-bold, font-semibold), dan warna (text-slate-900).
Paragraf (<p>): Menggunakan text-slate-600 dan leading-relaxed agar jarak antarbaris nyaman dibaca.
Gambar (<img>): Menggunakan w-full h-48 object-cover agar gambar memenuhi lebar kartu dengan tinggi seragam tanpa terdistorsi (gepeng).
Penerapan Flexbox (<main>)
flex: Mengaktifkan mode Flexbox pada kontainer utama.
gap-6: Memberikan jarak yang konsisten antar kartu tanpa perlu mengatur margin pada masing-masing item.
Di dalam setiap <article>, flex flex-col dan flex-1 digunakan agar tinggi konten kartu tetap sejajar meskipun panjang teks paragraf berbeda.
Responsive Breakpoints (Mobile, Tablet, Desktop)
Tailwind CSS menerapkan pendekatan mobile-first (aturan tanpa prefix berlaku untuk layar terkecil terlebih dahulu):
Mobile (< 768px): Menggunakan flex-col dan w-full. Ketiga kartu disusun menumpuk 1 kolom dari atas ke bawah.
Tablet (md: / ≥ 768px): Menggunakan md:flex-row dan md:flex-wrap. Kartu pertama dan kedua berbagi lebar 50% (2 kolom) sejajar menyamping, sementara kartu ketiga otomatis turun ke baris berikutnya dengan lebar penuh (md:w-full).
Desktop (lg: / ≥ 1024px): Menggunakan lg:flex-nowrap dan lg:w-1/3. Ketiga kartu disejajarkan secara horizontal dalam 3 kolom dengan lebar yang sama rata.
