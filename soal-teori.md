1. fungsi localStorage
localStorage berfungsi untuk menyimpan data secara permanen di browser. Data akan tetap ada meskipun halaman direfresh atau browser ditutup.

2. perbedaan localStorage dan sessionStorage

localStorage: Data tidak akan hilang meskipun browser ditutup.

sessionStorage: Data hilang saat tab atau browser ditutup.

3. cara menyimpan data string ke localStorage:

localStorage.setItem("nama", "tsaqif");


4. cara mengambil data dari localStorage:

const nama = localStorage.getItem("nama");
console.log(nama);


5. cara menghapus data tertentu dari localStorage:

localStorage.removeItem("nama");
