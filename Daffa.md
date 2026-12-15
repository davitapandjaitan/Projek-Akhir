#include <iostream>
#include <string>
#include <fstream>
using namespace std;

void menu(){
    cout << "|======================================|\n";
    cout << "|         SMART BUDGET TRACKER         |\n";
    cout << "|======================================|\n";
    cout << "|  1. Atur Anggaran Bulanan            |\n";
    cout << "|  2. Tambah Pemasukan                 |\n";
    cout << "|  3. Tambah Pengeluaran               |\n";
    cout << "|  4. Riwayat Transaksi                |\n";
    cout << "|  5. Ringkasan Keuangan               |\n";
    cout << "|  6. Cek Sisa Anggaran                |\n";
    cout << "|  0. Keluar                           |\n";
    cout << "|======================================|\n";
}

void aturAnggaran(){
    cout << "Masukkan Jenis Anggaran! ";
    string jenisAnggaran;
    getline (cin, jenisAnggaran);
    cout << "Masukkan Jumlah! ";
    int jumlah;
    cin >> jumlah;

    fstream openFile("anggaran.txt", ios::in | ios::app);
    if (!openFile.is_open()){
        cout << "Gagal Membuka File!";
    }
    else{
        openFile << jenisAnggaran << " " << jumlah;
        cout << "Rencana Anggaran Berhasil Disimpan\n\n";
        openFile.close();
    }

    return menu();
}

int main(){
    menu();
    cout << "Pilih nomor! ";
    int n;
    cin >> n;
    cin.ignore();
    switch(n){
        case 0:
        break;
        case 1: aturAnggaran();
        break;
        case 2:
        break;
        case 3:
        break;
        case 4:
        break;
        case 5:
        break;
        case 6:
        break;
    }
    
    return 0;
}
