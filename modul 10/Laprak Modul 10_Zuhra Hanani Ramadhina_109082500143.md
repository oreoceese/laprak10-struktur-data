# <h1 align="center">Laporan Praktikum Modul 10 - TREE</h1>
<p align="center">Zuhra Hanani Ramadhina - 109082500143</p>

## Dasar Teori

Tree (pohon) adalah struktur data non-linear yang menyusun data secara hierarkis dalam bentuk node-node yang saling terhubung. Berbeda dengan array atau linked list yang menyimpan data secara berurutan, tree menyimpan data bercabang dari satu node utama yang disebut root. Struktur ini banyak dipakai untuk merepresentasikan data berjenjang dan mempercepat pencarian data [1]. Salah satu bentuk tree yang paling sering dipelajari adalah Binary Search Tree (BST), yaitu pohon biner yang node-nya disusun berdasarkan aturan urutan nilai tertentu [2]. Pada modul ini, BST diimplementasikan menggunakan linked list dan dioperasikan secara rekursif dengan bahasa C++.

### A. Binary Search Tree (BST)

#### 1. Pengertian dan Aturan BST
Binary Search Tree adalah pohon biner di mana setiap node memiliki paling banyak dua anak, yaitu anak kiri (left) dan anak kanan (right). Nilai pada subtree kiri selalu lebih kecil dari nilai node, sedangkan nilai pada subtree kanan selalu lebih besar [2]. Aturan inilah yang membuat pencarian data dapat dilakukan dengan cepat karena tiap perbandingan membuang separuh cabang yang tidak perlu dikunjungi [1].

#### 2. Operasi Dasar pada BST
Operasi dasar BST meliputi insert, search, dan delete. Insert menambahkan node baru pada posisi yang sesuai dengan aturan urutan, sedangkan search menelusuri tree dari root ke kiri atau kanan sampai data ditemukan. Penghapusan node (delete) memiliki tiga kasus, yaitu node daun (tanpa anak), node dengan satu anak, dan node dengan dua anak. Pada kasus dua anak, node yang dihapus digantikan oleh successor, yaitu node paling kiri dari subtree kanan, atau predecessor, yaitu node paling kanan dari subtree kiri [1][3].

#### 3. Istilah pada Tree
Beberapa istilah penting pada tree adalah root (node paling atas), parent

## Guided 1

### 1. rekursif.h

```C++
#ifndef REKURSIF_H
#define REKURSIF_H

//Deklarasi fungsi rekursi pangkat 2
int pangkat_2(int x);

#endif
```
File `rekursif.h` berisi deklarasi fungsi `pangkat_2` yang menerima satu parameter integer `x` dan mengembalikan nilai integer. Direktif `#ifndef`, `#define`, dan `#endif` dipakai sebagai header guard supaya file tidak terbaca dua kali saat proses kompilasi.

### 2. rekursif.cpp

```C++
#include "rekursif.h"

// Implementasi fungsi rekursif pangkat 2.
int pangkat_2(int x) {
    // Kondisi khusus (base case).
    if (x == 0) {
        return 1;
    }
    // Pemanggilan fungsi itu sendiri (recursive case).
    else {
        return 2 * pangkat_2(x - 1);
    }
}
```
File `rekursif.cpp` berisi implementasi fungsi `pangkat_2` yang menghitung 2 pangkat x secara rekursif. Base case-nya adalah `x == 0` yang mengembalikan 1. Selain itu, fungsi menjalankan recursive case, yaitu mengembalikan `2 * pangkat_2(x - 1)`, sehingga pangkat terus dikurangi satu sampai mencapai 0.

### 3. main.cpp

```C++
#include <iostream>
#include "rekursif.h"

using namespace std;

int main() {
    int x;

    cout << "Menghitung pangkat 2 secara rekursif" << endl;
    cout << "Masukkan nilai x: ";
    cin >> x;

    if (x < 0) {
        cout << "Nilai x harus lebih besar atau sama dengan 0" << endl;
    } else {
        cout << "2^" << x << " = " << pangkat_2(x) << endl;
    }

    return 0;
}
```
Pada `main.cpp`, program meminta pengguna memasukkan nilai `x`. Jika `x` kurang dari 0, program menampilkan pesan bahwa nilai harus lebih besar atau sama dengan 0. Jika valid, program memanggil `pangkat_2(x)` dan menampilkan hasilnya.

## Guided 2

### 1. bst.h

```C++
#ifndef BST_H
#define BST_H
#define Nil NULL

#include <iostream>
using namespace std;

typedef struct BST *node;

struct BST
{
    int angka;
    node left, right;
};

typedef node BinTree;

bool isEmpty(BinTree tree);
void createTree(BinTree &tree);
node alokasi(int angka);
void dealokasi(node nodeHapus);

void insertNode(BinTree &tree, node nodeBaru);
void searchByData(BinTree tree, int angka);
void preOrder(BinTree tree);
void inOrder(BinTree tree);
void postOrder(BinTree tree);

bool deleteNode(BinTree &tree, int angka);
node mostRight(BinTree tree);
node mostLeft(BinTree tree);
void deleteTree(BinTree &tree);
int size(BinTree tree);
int height(BinTree tree);
#endif
```File `bst.h` mendefinisikan struct `BST` yang berisi data `angka` serta pointer `left` dan `right`. Tipe `node` adalah pointer ke struct tersebut, dan `BinTree` adalah alias dari `node` sebagai penanda root tree. File ini juga mendeklarasikan seluruh operasi BST, mulai dari pembuatan dan pengecekan tree, insert, search, traversal, delete, sampai penghitungan size dan height.

### 2. bst.cpp

```C++
#include "bst.h"
#include <iostream>

using namespace std;
// NOTE : parameter tree disini maksudnya merujuk ke node; baik itu node root atau node lain dari tree

bool isEmpty(BinTree tree)
{
    if (tree == Nil)
    {
        return true;
    }
    else
    {
        return false;
    }
}

void createTree(BinTree &tree)
{
    tree = Nil;
}

node alokasi(int angkaInput)
{
    node nodeBaru = new BST;
    nodeBaru->angka = angkaInput;
    nodeBaru->left = Nil;
    nodeBaru->right = Nil;
    return nodeBaru;
}

void dealokasi(node nodeHapus)
{
    delete nodeHapus;
}

void insertNode(BinTree &tree, node nodeBaru)
{
    if (tree == Nil)
    {
        tree = nodeBaru;
        cout << "Node " << nodeBaru->angka << " berhasil ditambahkan ke dalam tree!" << endl;
        return;
    }
    else if (nodeBaru->angka < tree->angka)
    {
        insertNode(tree->left, nodeBaru);
    }
    else if (nodeBaru->angka > tree->angka)
    {
        insertNode(tree->right, nodeBaru);
    }
}

void searchByData(BinTree tree, int angkaCari)
{
    if (isEmpty(tree) == true)
    {
        cout << "Tree kosong!" << endl;
    }
    else
    {
        node nodeBantu = tree;
        node parent = Nil;
        bool ketemu = false;
        while (nodeBantu != Nil)
        {
            if (angkaCari < nodeBantu->angka)
            {
                parent = nodeBantu;
                nodeBantu = nodeBantu->left;
            }
            else if (angkaCari > nodeBantu->angka)
            {
                parent = nodeBantu;
                nodeBantu = nodeBantu->right;
            }
            else if (angkaCari == nodeBantu->angka)
            {
                ketemu = true;
                break;
            }
        }
        if (ketemu == false)
        {
            cout << "Data tidak ditemukan" << endl;
        }
        else if (ketemu == true)
        {
            cout << "Data ditemukan didalam tree!" << endl;
            cout << "Data Angka : " << nodeBantu->angka << endl;

            // menampilkan parentnya & pengecekan sibling
            node sibling = Nil;
            if (parent != Nil)
            {
                cout << "Parent : " << parent->angka << endl;
                if (parent->left == nodeBantu)
                {
                    sibling = parent->right;
                }
                else if (parent->right == nodeBantu)
                {
                    sibling = parent->left;
                }
            }
            else
            {
                cout << "Parent : - (node root)" << endl;
            }

            // menampilkan siblingnya
            if (sibling != Nil)
            {
                cout << "Sibling : " << sibling->angka << endl;
            }
            else
            {
                cout << "Sibling : - " << endl;
            }

            // menampilkan childnya
            if (nodeBantu->left != Nil)
            {
                cout << "Child kiri : " << nodeBantu->left->angka << endl;
            }
            else if (nodeBantu->left == Nil)
            {
                cout << "Child kiri : -" << endl;
            }
            if (nodeBantu->right != Nil)
            {
                cout << "Child kanan : " << nodeBantu->right->angka << endl;
            }
            else if (nodeBantu->right == Nil)
            {
                cout << "Child kanan : -" << endl;
            }
        }
    }
}

void preOrder(BinTree tree)
{ // tengah - kiri - kanan atau root - child kiri - child kanan
    if (tree == Nil)
    {
        return;
    }
    cout << tree->angka << " - ";
    preOrder(tree->left);
    preOrder(tree->right);
}

void inOrder(BinTree tree)
{ // kiri - tengah - kanan atau child kiri - root - child kanan
    if (tree == Nil)
    {
        return;
    }
    inOrder(tree->left);
    cout << tree->angka << " - ";
    inOrder(tree->right);
}

void postOrder(BinTree tree)
{ // kiri - kanan - tengah atau child kiri - child kanan - root
    if (tree == Nil)
    {
        return;
    }
    postOrder(tree->left);
    postOrder(tree->right);
    cout << tree->angka << " - ";
}

bool deleteNode(BinTree &tree, int angka)
{
    if (tree == Nil)
    {
        return false; // data tidak ditemukan di subtree ini
    }
    else
    {
        if (angka < tree->angka)
        {
            return deleteNode(tree->left, angka);
        }
        else if (angka > tree->angka)
        {
            return deleteNode(tree->right, angka);
        }
        else
        {
            // jika node yang mau dihapus ditemukan
            // Case 1 : node yang mau dihapus adalah leaf
            if (tree->left == Nil && tree->right == Nil)
            {
                node tmp = tree;
                tree = Nil;
                dealokasi(tmp);
            }
            // Case 2 : node yang mau dihapus hanya punya right child
            else if (tree->left == Nil)
            {
                node tmp = tree;
                tree = tree->right;
                dealokasi(tmp);
            }
            // Case 3 : node yang mau dihapus hanya punya left child
            else if (tree->right == Nil)
            {
                node tmp = tree;
                tree = tree->left;
                dealokasi(tmp);
            }
            // Case 4 : jika node yang mau dihapus punya dua child, maka ambil mostleft dari subtree kanan untuk menggantikan node yang mau dihapus
            else
            {
                // mostleft dari subtree kanan = node successor (node penerus)
                node successor = mostLeft(tree->right);
                // salin data successor ke node saat ini
                tree->angka = successor->angka;
                // hapus successor pada subtree kanan
                return deleteNode(tree->right, successor->angka);
            }
            return true; // berhasil dihapus
        }
    }
}

node mostRight(BinTree tree)
{
    while (tree->right != Nil)
    {
        tree = tree->right;
    }
    return tree;
}

node mostLeft(BinTree tree)
{
    while (tree->left != Nil)
    {
        tree = tree->left;
    }
    return tree;
}

void deleteTree(BinTree &tree)
{
    if (tree == Nil)
    {
        return;
    }
    else
    {
        deleteTree(tree->left);
        deleteTree(tree->right);
        dealokasi(tree);
        tree = Nil;
    }
}

int size(BinTree tree)
{ // mengembalikan jumlah semua node
    if (isEmpty(tree) == true)
    {
        return 0;
    }
    else
    {
        return 1 + size(tree->left) + size(tree->right);
    }
    cout << endl;
}

int height(BinTree tree)
{ // mengembalikan jumlah level tree
    if (isEmpty(tree) == true)
    {
        return -1; // tree kosong jika height = -1
    }
    else
    {
        int hl = height(tree->left);
        int hr = height(tree->right);
        int maxHeight;
        if (hl > hr)
        {
            maxHeight = hl;
        }
        else
        {
            maxHeight = hr;
        }
        return 1 + maxHeight;
    }
    cout << endl;
}
```
Fungsi `isEmpty` mengecek apakah tree kosong, `createTree` mengosongkan tree, `alokasi` membuat node baru, dan `dealokasi` menghapus node dari memori. Fungsi `insertNode` memasukkan node secara rekursif ke kiri jika nilainya lebih kecil dan ke kanan jika lebih besar, sedangkan nilai yang sama diabaikan.

Fungsi `searchByData` menelusuri tree secara iteratif. Jika data ditemukan, fungsi menampilkan parent, sibling, dan child kiri serta kanan dari node tersebut. Fungsi `preOrder`, `inOrder`, dan `postOrder` menelusuri tree secara rekursif dengan urutan kunjungan yang berbeda.

Fungsi `deleteNode` menangani empat kondisi: node daun, node dengan hanya anak kanan, node dengan hanya anak kiri, dan node dengan dua anak. Pada kondisi terakhir, data node digantikan oleh successor (node paling kiri dari subtree kanan, dicari dengan `mostLeft`), lalu successor tersebut dihapus. Fungsi `mostRight` dan `mostLeft` mencari node dengan nilai terbesar dan terkecil. Fungsi `deleteTree` menghapus seluruh node secara rekursif, `size` menghitung jumlah node, dan `height` menghitung tinggi tree (tree kosong bernilai -1).

### 3. main.cpp
```C++
#include <iostream>
#include "bst.h"

using namespace std;

int main()
{
    BinTree tree;
    createTree(tree);

    int pilih, angka;

    do
    {
        cout << "========= MENU BST =========" << endl;
        cout << "1. Insert Node" << endl;
        cout << "2. Delete Node" << endl;
        cout << "3. Search Data" << endl;
        cout << "4. Tampilkan PreOrder" << endl;
        cout << "5. Tampilkan InOrder" << endl;
        cout << "6. Tampilkan PostOrder" << endl;
        cout << "7. Size Tree (jumlah node)" << endl;
        cout << "8. Height Tree (tinggi level)" << endl;
        cout << "9. Tampilkan mostright" << endl;
        cout << "10. Tampilkan mostleft" << endl;
        cout << "11. Delete Seluruh Tree" << endl;
        cout << "0. Keluar" << endl;
        cout << "pilihan anda : ";
        cin >> pilih;
        cout << endl;

        switch (pilih)
        {
        case 1:
            cout << "Masukkan angka: ";
            cin >> angka;
            insertNode(tree, alokasi(angka));
            cout << endl;
            break;

        case 2:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "Masukkan angka yang ingin dihapus: ";
                cin >> angka;
                if (deleteNode(tree, angka))
                {
                    cout << "Data " << angka << " berhasil dihapus!" << endl;
                }
                else
                {
                    cout << "Data " << angka << " tidak ditemukan!" << endl;
                }
            }
            cout << endl;
            break;

        case 3:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "Masukkan angka yang ingin dicari: ";
                cin >> angka;
                searchByData(tree, angka);
            }
            cout << endl;
            break;

        case 4:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "PreOrder : ";
                preOrder(tree);
                cout << endl;
            }
            cout << endl;
            break;

        case 5:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "InOrder : ";
                inOrder(tree);
                cout << endl;
            }
            cout << endl;
            break;

        case 6:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "PostOrder : ";
                postOrder(tree);
                cout << endl;
            }
            cout << endl;
            break;

        case 7:
            cout << "Size Tree = " << size(tree) << endl;
            cout << endl;
            break;

        case 8:
            cout << "Height Tree = " << height(tree) << endl;
            cout << endl;
            break;

        case 9:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
                cout << endl;
            }
            else
            {
                cout << "Mostright : " << mostRight(tree)->angka << endl;
                cout << endl;
            }
            break;

        case 10:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
                cout << endl;
            }
            else
            {
                cout << "Mostleft : " << mostLeft(tree)->angka << endl;
                cout << endl;
            }
            break;

        case 11:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                deleteTree(tree);
                cout << "Seluruh tree berhasil dihapus!" << endl;
            }
            cout << endl;
            break;

        case 0:
            cout << "Keluar dari program..." << endl;
            break;

        default:
            cout << "Pilihan tidak valid!" << endl;
            break;
        }

    } while (pilih != 0);

    return 0;
}
```
Pada `main.cpp`, program membuat tree kosong dengan `createTree`, lalu menampilkan menu berulang menggunakan `do-while` dan `switch-case`. Pengguna bisa memilih operasi insert, delete, search, tiga jenis traversal, size, height, mostright, mostleft, dan delete seluruh tree. Program berhenti saat pengguna memilih 0.

## Unguided 

### 1. 

#### Source Code bstree.h
```C++
#ifndef BSTREE_H
#define BSTREE_H

#include <iostream>
#define Nil NULL
using namespace std;

typedef int infotype;
typedef struct Node *address;

struct Node {
    infotype info;
    address left, right;
};

address alokasi(infotype x);
void insertNode(address &root, infotype x);
address findNode(infotype x, address root);
void printInorder(address root);

//soal 2
int hitungJumlahNode(address root);
int hitungTotalInfo(address root, int start);
int hitungKedalaman(address root, int start);

//soal 3
void printPreorder(address root);
void printPostorder(address root);

#endif
```
File `bstree.h` mendefinisikan `infotype` sebagai integer, `address` sebagai pointer ke `Node`, dan struct `Node` yang berisi `info`, `left`, dan `right`. File ini juga mendeklarasikan fungsi `alokasi`, `insertNode`, `findNode`, dan `printInorder`.

#### Source Code bstree.cpp
```C++
#include "bstree.h"

// ===== Soal 1 =====
address alokasi(infotype x) {
    address p = new Node;
    p->info = x;
    p->left = Nil;
    p->right = Nil;
    return p;
}

void insertNode(address &root, infotype x) {
    if (root == Nil) {
        root = alokasi(x);
    } else if (x < root->info) {
        insertNode(root->left, x);
    } else if (x > root->info) {
        insertNode(root->right, x);
    }
    // x == root->info: duplikat, diabaikan
}

address findNode(infotype x, address root) {
    if (root == Nil || root->info == x) {
        return root;
    } else if (x < root->info) {
        return findNode(x, root->left);
    } else {
        return findNode(x, root->right);
    }
}

void printInorder(address root) {
    if (root != Nil) {
        printInorder(root->left);
        cout << root->info << " - ";
        printInorder(root->right);
    }
}

//soal 2
int hitungJumlahNode(address root) {
    if (root == Nil) {
        return 0;
    }
    return 1 + hitungJumlahNode(root->left) + hitungJumlahNode(root->right);
}

int hitungTotalInfo(address root, int start) {
    if (root == Nil) {
        return start;
    }
    start += root->info;
    start = hitungTotalInfo(root->left, start);
    start = hitungTotalInfo(root->right, start);
    return start;
}

int hitungKedalaman(address root, int start) {
    if (root == Nil) {
        return start;
    }
    int kiri = hitungKedalaman(root->left, start + 1);
    int kanan = hitungKedalaman(root->right, start + 1);
    return (kiri > kanan) ? kiri : kanan;
}

//soal 3
void printPreorder(address root) {
    if (root != Nil) {
        cout << root->info << " - ";
        printPreorder(root->left);
        printPreorder(root->right);
    }
}

void printPostorder(address root) {
    if (root != Nil) {
        printPostorder(root->left);
        printPostorder(root->right);
        cout << root->info << " - ";
    }
}
```
Fungsi `alokasi` membuat node baru dengan anak kiri dan kanan bernilai `Nil`. Fungsi `insertNode` memasukkan nilai secara rekursif ke kiri jika lebih kecil dan ke kanan jika lebih besar, sedangkan nilai duplikat diabaikan. Fungsi `findNode` mencari node dengan nilai tertentu secara rekursif dan mengembalikan alamat node tersebut atau `Nil` jika tidak ada. Fungsi `printInorder` mencetak isi tree dengan urutan kiri, root, lalu kanan.

#### Source Code main.cpp
```C++
#include <iostream>
#include "bstree.h"
using namespace std;

int main() {
    cout << "Hello World" << endl;
    address root = Nil;
    insertNode(root, 1);
    insertNode(root, 2);
    insertNode(root, 6);
    insertNode(root, 4);
    insertNode(root, 5);
    insertNode(root, 3);
    insertNode(root, 6);
    insertNode(root, 7);
    printInorder(root);
    cout << endl;
    return 0;
}
```
Pada `main.cpp`, delapan nilai dimasukkan ke tree dengan root 1. Karena `insertNode(root, 6)` dipanggil dua kali dan duplikat diabaikan, node 6 hanya terbentuk satu. Tree kemudian dicetak dengan `printInorder` dan hasilnya `1 - 2 - 3 - 4 - 5 - 6 - 7 -` karena in-order pada BST selalu menghasilkan data terurut.

### Output Unguided 1 :

##### Output 
![Screenshot Output Unguided 1](unguided1-10.png)

### 2.

#### Source Code main2.cpp
```C++
#include <iostream>
#include "bstree.h"
using namespace std;

int main() {
    cout << "Hello World" << endl;
    address root = Nil;
    insertNode(root, 1);
    insertNode(root, 2);
    insertNode(root, 6);
    insertNode(root, 4);
    insertNode(root, 5);
    insertNode(root, 3);
    insertNode(root, 6);
    insertNode(root, 7);
    printInorder(root);
    cout << "\n";
    cout << "kedalaman : " << hitungKedalaman(root, 0) << endl;
    cout << "jumlah node : " << hitungJumlahNode(root) << endl;
    cout << "total : " << hitungTotalInfo(root, 0) << endl;
    return 0;
}
```
Pada `main2.cpp`, tree dibuat dengan urutan insert yang sama seperti soal 1, lalu program menampilkan hasil in-order beserta kedalaman, jumlah node, dan total info. Hasilnya kedalaman 5, jumlah node 7, dan total 28 (1+2+3+4+5+6+7). Kedalaman bernilai 5 karena lintasan terpanjang (1, 2, 6, 4, 5) melewati lima node dan dihitung mulai dari `start = 0`.

##### Output 
![Screenshot Output Unguided 2](unguided2-10.png)

### 3.

#### Source Code main3.cpp
```C++
#include <iostream>
#include "bstree.h"
using namespace std;

int main() {
    address root = Nil;
    insertNode(root, 6);
    insertNode(root, 4);
    insertNode(root, 7);
    insertNode(root, 2);
    insertNode(root, 5);
    insertNode(root, 1);
    insertNode(root, 3);

    cout << "Pre-order  : ";
    printPreorder(root);
    cout << endl;

    cout << "In-order   : ";
    printInorder(root);
    cout << endl;

    cout << "Post-order : ";
    printPostorder(root);
    cout << endl;
    return 0;
}
```
Pada `main3.cpp`, node dimasukkan dengan urutan 6, 4, 7, 2, 5, 1, 3 agar bentuk tree sama dengan Gambar 10-18 (root 6, anak kiri 4, anak kanan 7, dan seterusnya). Program lalu mencetak tree dengan tiga jenis traversal. Hasil pre-order adalah `6 - 4 - 2 - 1 - 3 - 5 - 7 -`, in-order adalah `1 - 2 - 3 - 4 - 5 - 6 - 7 -`, dan post-order adalah `1 - 3 - 2 - 5 - 4 - 7 - 6 -`.

##### Output 
![Screenshot Output Unguided 3](unguided3-10.png)

## Kesimpulan
Dari praktikum modul 10 dapat disimpulkan bahwa Binary Search Tree adalah struktur data yang menyimpan data secara hierarkis dengan aturan nilai kiri lebih kecil dan nilai kanan lebih besar dari node induknya, sehingga data tersimpan dalam keadaan terurut dan mudah dicari. Operasi pada BST seperti insert, search, delete, dan traversal dapat diimplementasikan dengan linked list dan secara rekursif, karena setiap subtree memiliki struktur yang sama dengan tree utamanya.

Selain itu, ketiga jenis traversal menghasilkan urutan yang berbeda: pre-order, in-order, dan post-order. Traversal in-order pada BST menghasilkan data terurut naik. Rekursi juga memudahkan perhitungan properti tree seperti jumlah node, total nilai, dan kedalaman karena hasilnya cukup diturunkan dari subtree kiri dan kanan.

## Referensi

[1] T. H. Cormen, C. E. Leiserson, R. L. Rivest, dan C. Stein, *Introduction to Algorithms*, edisi ke-3. Cambridge, MA: MIT Press, 2009.

[2] M. A. Weiss, *Data Structures and Algorithm Analysis in C++*, edisi ke-4. Pearson, 2014.

[3] R. Sedgewick dan K. Wayne, *Algorithms*, edisi ke-4. Addison-Wesley Professional, 2011.

[4] GeeksforGeeks, “Binary Search Tree (BST) - Search and Insertion,” [Online]. Available: https://www.geeksforgeeks.org/binary-search-tree-set-1-search-and-insertion/

[5] Program Studi Informatika, Telkom University, *Modul Praktikum Struktur Data: Tree*, Modul 10.

