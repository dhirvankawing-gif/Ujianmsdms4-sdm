<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<title>Ujian Rekrutmen & Seleksi</title>

<style>
body {
    font-family: Arial, sans-serif;
    background: linear-gradient(to right, #1e3c72, #2a5298);
    color: #333;
    margin: 0;
}

.container {
    background: white;
    padding: 20px;
    max-width: 900px;
    margin: 30px auto;
    border-radius: 10px;
}

h2 {
    text-align: center;
}

.timer {
    text-align: center;
    font-size: 20px;
    color: red;
    font-weight: bold;
}

textarea {
    width: 100%;
    margin-top: 5px;
    margin-bottom: 15px;
}

input {
    width: 100%;
    padding: 8px;
    margin-bottom: 10px;
}

button {
    background: #2a5298;
    color: white;
    padding: 10px;
    border: none;
    width: 100%;
    font-size: 16px;
    cursor: pointer;
}

button:hover {
    background: #1e3c72;
}
</style>

</head>

<body>

<div class="container">

<h2>UJIAN REKRUTMEN & SELEKSI KARYAWAN</h2>

<label>Nama:</label>
<input type="text" id="nama">

<label>NIM:</label>
<input type="text" id="nim">

<div class="timer" id="timer">190:00</div>

<hr>

<form id="formUjian">

<!-- SOAL -->
<div id="soal"></div>

<button type="button" onclick="kirimJawaban()">KIRIM JAWABAN</button>

</form>

</div>

<script>

// TIMER
let waktu = 190 * 60;
function updateTimer() {
    let menit = Math.floor(waktu / 60);
    let detik = waktu % 60;
    document.getElementById("timer").innerHTML =
        menit + ":" + (detik < 10 ? "0" : "") + detik;

    waktu--;

    if (waktu < 0) {
        alert("Waktu habis!");
        kirimJawaban();
    }
}
setInterval(updateTimer, 1000);

// DATA SOAL
let soal = [
"Jelaskan perbedaan antara rekrutmen dan seleksi serta dampaknya terhadap kualitas SDM perusahaan.",
"Mengapa proses rekrutmen yang tidak tepat dapat merugikan perusahaan dalam jangka panjang? Jelaskan dengan contoh.",
"Analisis hubungan antara perencanaan SDM dengan strategi rekrutmen perusahaan.",
"Bagaimana perubahan teknologi mempengaruhi proses rekrutmen dan seleksi saat ini?",
"Jelaskan konsep employer branding dan pengaruhnya terhadap keberhasilan rekrutmen.",

"Bandingkan kelebihan dan kekurangan rekrutmen internal dan eksternal dalam suatu organisasi.",
"Bagaimana cara menentukan sumber rekrutmen yang paling efektif untuk suatu posisi tertentu?",
"Jelaskan peran media sosial dalam proses rekrutmen modern dan risikonya.",
"Analisis bagaimana budaya organisasi mempengaruhi strategi rekrutmen.",
"Jika Anda adalah HR, bagaimana cara menarik kandidat berkualitas di tengah persaingan ketat antar perusahaan?",

"Mengapa proses seleksi harus dilakukan secara objektif? Jelaskan dampaknya jika tidak.",
"Bandingkan metode seleksi wawancara, tes psikologi, dan assessment center.",
"Jelaskan pentingnya validitas dan reliabilitas dalam alat seleksi.",
"Bagaimana bias dalam proses seleksi dapat terjadi? Berikan contoh dan solusi.",
"Apakah wawancara tradisional masih relevan di era modern? Jelaskan pendapat Anda.",

"Sebuah perusahaan mengalami turnover tinggi setelah rekrutmen. Analisis penyebabnya dan berikan solusi.",
"Anda diminta merekrut posisi manajer. Strategi apa yang akan Anda gunakan? Jelaskan tahapannya.",
"Bagaimana cara mengatasi kandidat yang memalsukan data dalam proses seleksi?",
"Perusahaan startup ingin merekrut cepat tanpa mengurangi kualitas. Apa strategi terbaik?",
"Jika kandidat terbaik secara skill tetapi tidak sesuai budaya perusahaan, apa keputusan Anda? Jelaskan.",

"Bagaimana cara mengukur efektivitas proses rekrutmen dan seleksi?",
"Apakah biaya rekrutmen yang besar selalu menghasilkan kandidat terbaik? Jelaskan.",
"Jelaskan peran HR dalam memastikan keadilan dalam proses seleksi.",
"Bagaimana etika harus diterapkan dalam proses rekrutmen dan seleksi?",
"Jika terjadi kesalahan dalam memilih karyawan, siapa yang bertanggung jawab dan bagaimana solusinya?",

"Apakah penggunaan AI dalam rekrutmen lebih menguntungkan atau berisiko? Jelaskan secara kritis.",
"Bagaimana globalisasi mempengaruhi strategi rekrutmen perusahaan multinasional?",
"Apakah sistem seleksi berbasis nilai akademik masih relevan? Jelaskan dengan argumen.",
"Bagaimana cara menciptakan proses seleksi yang inklusif dan tidak diskriminatif?",
"Jika Anda menjadi HR Director, bagaimana Anda merancang sistem rekrutmen yang ideal untuk perusahaan?"
];

// TAMPILKAN SOAL
let container = document.getElementById("soal");
soal.forEach((s, i) => {
    container.innerHTML += `
        <p>${i+1}. ${s}</p>
        <textarea rows="4" id="jawaban${i}"></textarea>
    `;
});

// KIRIM EMAIL
function kirimJawaban() {

    let nama = document.getElementById("nama").value;
    let nim = document.getElementById("nim").value;

    if(nama === "" || nim === ""){
        alert("Isi Nama dan NIM dulu!");
        return;
    }

    let isi = `Nama: ${nama}\nNIM: ${nim}\n\n`;

    soal.forEach((s, i) => {
        let jwb = document.getElementById("jawaban"+i).value;
        isi += `${i+1}. ${s}\nJawaban: ${jwb}\n\n`;
    });

    let email = `mailto:?subject=Jawaban Ujian MSDM&body=${encodeURIComponent(isi)}`;

    window.location.href = email;
}

</script>

</body>
</html>
