#include<iostream>
using namespace std;

int main (){
	int a;
	int b;
	
	cout<<" masukkan jumlah baris sesuai mood :(  => ";
	cin>>a;
	cout<<" masukkan jumlah kolom sesuai mood :)  => ";
	cin>>b;
	cout<<endl;
	
	int RIA[a][b];
	int ATY[a][b];
	int hasil1[a][b];
	int hasil2[a][b];
	int hasil3[a][b]; 
	
	
//ini buat rumus matriksnya
	cout<<" ========== matrix buatan mariati  =========="<<endl;
	for (int i=0; i<a; i++){
		for (int j=0; j<b; j++){
			cout << "RIA[" << i << "][" << j << "] = ";
            cin >> RIA[i][j];
			
}
		cout<<endl;
}

	cout<<" ========== matrix buatan mariati Rotua =========="<<endl;
	for (int i=0; i<a; i++){
		for (int j=0; j<b; j++){
			cout << "ATY[" << i << "][" << j << "] = ";
            cin >> ATY[i][j];
			
}
		cout<<endl;
}


//rumus perhitungannya yahahha
	cout<<"~~~~~~~~~~~~~~~ PENJUMLAHAN MATRIKS ~~~~~~~~~~~~~~~"<<endl;
    for (int i = 0; i < a; i++) {
        for (int j = 0; j < b; j++) {
            hasil1[i][j] = RIA[i][j] + ATY[i][j];
            cout<<hasil1[i][j] <<endl;
        }
        	cout<<endl;
    }
	
	cout<<"~~~~~~~~~~~~~~~ PENGURANGAN MATRIKS ~~~~~~~~~~~~~~~"<<endl;
    for (int i = 0; i < a; i++) {
        for (int j = 0; j < b; j++) {
            hasil2[i][j] = RIA[i][j] - ATY[i][j];
            cout<<hasil2[i][j] <<endl;
        }
        	cout<<endl;
    }
    
    cout<<"~~~~~~~~~~~~~~~ PERKALIAN MATRIKS ~~~~~~~~~~~~~~~"<<endl;
    for (int i = 0; i < a; i++) {
        for (int j = 0; j < b; j++) {
            hasil3[i][j] = RIA[i][j] * ATY[i][j];
            cout<<hasil3[i][j] <<endl;
        }
        	cout<<endl;
    }
	
	
	
	cout<<" 1. 	BENTUK MATRIKSNYA :) "<<endl;
	cout << "=============== Matriks MARIATI ==============="<<endl;
    for (int i = 0; i < a; i++) {
        for (int j = 0; j < b; j++) {
            cout << RIA[i][j] << " ";
}
        cout << endl;
}

	cout << "=============== Matriks MARIATI Rotua ==============="<<endl;
    for (int i = 0; i < a; i++) {
        for (int j = 0; j < b; j++) {
            cout << ATY[i][j] << " ";
}
        cout << endl;
}



	cout<<" 2. 	HASIL OPERASI ARITMATIKANYA :) "<<endl;
    cout<<"____________________ HASIL PENJUMLAHAN ____________________"<<endl;
    for (int i = 0; i < a; i++) {
        for (int j = 0; j < b; j++) {
            cout << hasil1[i][j] << " ";
        }
        cout << endl;
    }
    
    
    cout<<"____________________ HASIL PENGURANGAN ____________________"<<endl;
    for (int i = 0; i < a; i++) {
        for (int j = 0; j < b; j++) {
            cout << hasil2[i][j] << " ";
        }
        cout << endl;
    }
    
    
    cout<<"____________________ HASIL PERKALIAN ____________________"<<endl;
    for (int i = 0; i < a; i++) {
        for (int j = 0; j < b; j++) {
            cout << hasil3[i][j] << " ";
        }
        cout << endl;
    }


	
}
