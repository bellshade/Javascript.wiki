<img width="120" src="https://upload.wikimedia.org/wikipedia/commons/9/99/Unofficial_JavaScript_logo_2.svg" />

# JavaScript

JavaScript adalah bahasa pemrograman tingkat tinggi dengan cara eksekusinya dibaca baris-perbaris (interpreted language). JavaScript saat ini sering digunakan di dalam browser web, tetapi bisa juga digunakan untuk menjalankan aplikasi server side ataupun mengembangkan sebuah aplikasi mobile. Bahasa ini bertanggung jawab atas interaktifnya sebuah website.

> JavaScript ini berbeda dengan bahasa pemrograman [Java](https://github.com/bellshade/Java).

## Sejarah

Awalnya, JavaScript ini bernama "LiveScript" pertama kali kemunculannya pada 4 Desember 1995, diciptakan oleh Brendan Eich. Versi pertama dari bahasa ini dikembangkan hanya dalam waktu 10 hari. Digunakan pertama kali di browser yang bernama [Netscape Navigator](https://en.wikipedia.org/wiki/Netscape_Navigator).

Pihak Netscape pada awalnya ingin memasukkan bahasa scripting (_scripting language_) ke dalam browser milik mereka. Saat itu mereka punya dua pilihan, berkolaborasi dengan Sun Microsystems untuk menanamkan Java atau menggunakan bahasa yang saat itu dikembangkan oleh Brendan Eich. Akhirnya bahasa yang dikembangkan oleh Brendan Eich yang dipilih karena sintaks yang digunakan mendekati bahasa Java.

## Kegunaan

Di Browser saat ini, JavaScript bisa menangani user interface dengan sebuah konsep bernama DOM (Document Object Model). Vanilla JavaScript (JavaScript murni, tanpa tambahan library atau Framework) atau dengan Framework. Framework JavaScript diantaranya adalah [Vue](https://vuejs.org/), [Angular](https://angular.io/), [Svelte](https://svelte.dev/), [React](https://reactjs.org/), dll.

Untuk membuat aplikasi native, yang bisa di install ke dalam perangkat Android atau IOS, bisa menggunakan [React Native](https://reactnative.dev/) ataupun [Vue Native](https://vue-native.io).

Dalam dunia server side, [Node JS](https://nodejs.org/) atau [Deno](https://deno.land/) bisa digunakan untuk membuat sebuah aplikasi yang berjalan di sisi server. Untuk saat ini Node JS masih sering digunakan. Node JS juga dapat digunakan untuk membuat aplikasi desktop dengan bantuan Framework [Electron](https://www.electronjs.org/).

## Kelebihan dan Kekurangannya

Kelebihan:

1. Cepat

Browser akan JavaScript dan mengeksekusinya langsung setelah selesai di download oleh browser. Fitur ini dinamakan [JIT](https://en.wikipedia.org/wiki/Just-in-time_compilation) (Just In Time) yang membuatnya tidak perlu di _compile_.

2. Simpel

Sintaks yang dimilikinya relatif lebih mudah dipelajari dari pada bahasa yang lain, bahasa ini juga terinspirasi dari bahasa Java yang dipermudah.

3. Populer

Bahasa ini digunakan diseluruh penjuru web di planet ini. Sumber belajar dan Project saat ini juga banyak yang terkait dengan JavaScript.

4. Mengurangi Beban Server

Biasanya server merender sebuah halaman html yang utuh untuk ditampilkan ke pengguna. Terkadang proses itu akan membuat beban server menjadi berat, JavaScript bisa menangani masalah ini dengan mengambil data ke server dan mengolah data tersebut untuk ditampilkan.

5. Pembaruan

Hingga saat ini JavaScript mendapatkan pembaruan yang progresif dari [ECMAScript](https://www.ecma-international.org/) (Pedoman yang diikuti oleh JavaScript) karenanya mendapatkan beberapa fitur yang dapat membantu mempermudah pengembang web dalam mengembangkan webnya.

Kekurangannya:

1. Celah Keamanan

Terkadang JavaScript juga bisa membahayakan perangkat seseorang karena celah keamanan yang dieksploitasi oleh oknum tidak bertanggung jawab. Karena alasan ini juga beberapa orang mematikan JavaScript di browsernya.

2. Dukungan Browser

Terkadang beberapa fitur JavaScript tidak bisa langsung digunakan, namun jangan khawatir, karena jikalau fitur dasar yang dimiliki oleh target browser yang umum digunakan. Jika ada beberapa fitur yang tidak ada bisa disesuaikan dengan melakukan pengkondisian atau [_polyfill_](https://developer.mozilla.org/en-US/docs/Glossary/Polyfill).
