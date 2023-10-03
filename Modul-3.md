1. Buatlah sebuah program yang dapat menampilkan angka dengan rentang yang didapat dari 2 input (angka awal dan angka akhir)

print('@@@@@@ @  @ @@   @@ @@@@@@ @')
print('@    @ @ @  @ @ @ @ @    @ @')
print('@@@@@@ @@   @  @  @ @@@@@@ @')
print('@    @ @ @  @  @  @ @    @ @')
print('@    @ @  @ @     @ @    @ @@@@@')

angka_awal = int(input("Masukkan angka awal: "))
angka_akhir = int(input("Masukkan angka akhir: "))

print(f"Urutan antara {angka_awal} dan {angka_akhir} adalah:")
while angka_awal <= angka_akhir:
    print(f"{angka_awal} | {angka_akhir}")
    angka_awal += 1
    angka_akhir -= 1

2. Buatlah sebuah program yang dapat menghitung kembalian dengan menerima 2 input, yaitu total harga belanjaan dan jumlah uang. Program juga harus dapat mengembalikan berapa banyak besaran uang lembar dari kembalian

print('@@@@@@ @  @ @@   @@ @@@@@@ @')
print('@    @ @ @  @ @ @ @ @    @ @')
print('@@@@@@ @@   @  @  @ @@@@@@ @')
print('@    @ @ @  @  @  @ @    @ @')
print('@    @ @  @ @     @ @    @ @@@@@')

total_harga = float(input("Masukkan total harga belanjaan: "))
jumlah_uang = float(input("Masukkan jumlah uang yang diberikan: "))

kembalian = jumlah_uang - total_harga

besaran_uang_lembar = {
    100000: "seratus ribu",
    50000: "lima puluh ribu",
    20000: "dua puluh ribu",
    10000: "sepuluh ribu",
    5000: "lima ribu",
    2000: "dua ribu",
    1000: "seribu",
}

print(f"Kembalian: {kembalian} Rupiah")

print("Besaran uang lembar yang diberikan:")
for nilai, nama in besaran_uang_lembar.items():
    jumlah_lembar = kembalian // nilai
    if jumlah_lembar > 0:
        print(f"{jumlah_lembar} lembar {nama}")
        kembalian -= jumlah_lembar * nilai

