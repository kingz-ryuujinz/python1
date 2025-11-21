
print("=====================================")
print("        MONEY TO MONEY APP")
print("=====================================")

# Daftar 20 mata uang (ASEAN di prioritaskan)
rates = {
    "IDR": 1,
    "MYR": 3500,
    "SGD": 12000,
    "THB": 450,
    "PHP": 280,
    "VND": 0.65,
    "KHR": 3.7,
    "LAK": 0.72,
    "MMK": 7,
    "BND": 12000,

    "USD": 16000,
    "EUR": 17000,
    "GBP": 19500,
    "JPY": 110,
    "CNY": 2300,
    "KRW": 12,
    "INR": 190,
    "AUD": 10500,
    "CAD": 11800,
    "SAR": 4200
}


# -----------------------------
# Fungsi Validasi Mata Uang
# -----------------------------
def get_currency(prompt):
    while True:
        currency = input(prompt).upper()

        if currency.strip() == "":
            print("⚠ Mata uang tidak boleh kosong!")
            continue

        if currency not in rates:
            print("⚠ Mata uang tidak ditemukan! Coba lagi.")
            continue

        return currency


# -----------------------------
# Fungsi Validasi Jumlah Uang
# -----------------------------
def get_amount(prompt):
    while True:
        amount = input(prompt)

        if amount.strip() == "":
            print("⚠ Jumlah uang tidak boleh kosong!")
            continue

        if amount.replace('.', '', 1).isdigit() == False:
            print("⚠ Jumlah harus berupa angka!")
            continue

        return float(amount)


# =============================
#   PROGRAM UTAMA (LOOP)
# =============================
while True:

    print("\n=====================================")
    print("Daftar Mata Uang Tersedia:")
    for code in rates:
        print("-", code)
    print("=====================================\n")

    # Input
    from_currency = get_currency("Masukkan mata uang asal : ")
    to_currency = get_currency("Masukkan mata uang tujuan : ")
    amount = get_amount("Masukkan jumlah uang        : ")

    # Konversi
    idr_amount = amount * rates[from_currency]
    result = idr_amount / rates[to_currency]

    # Output
    print("\n=====================================")
    print("              HASIL KONVERSI")
    print("=====================================")
    print(f"{amount} {from_currency} = {result:.2f} {to_currency}")
    print("=====================================\n")

    # Tanya apakah ingin mengulang
    ulang = input("Ingin konversi lagi? (y/n): ").lower()

    if ulang != "y":
        print("\nTerima kasih telah menggunakan Money To Money!")
        print("Program selesai.\n")
        break
