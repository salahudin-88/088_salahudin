#include <iostream>
#include <vector>
#include <algorithm>
#include <map>
using namespace std;

// Fungsi menghitung Mean
double mean(const vector<double>& data) {
    double sum = 0;
    for (double val : data) sum += val;
    return sum / data.size();
}

// Fungsi menghitung Median
double median(vector<double> data) {
    sort(data.begin(), data.end());
    int n = data.size();
    if (n % 2 == 0)
        return (data[n/2 - 1] + data[n/2]) / 2.0;
    else
        return data[n/2];
}

// Fungsi menghitung Modus
vector<double> modus(const vector<double>& data) {
    map<double,int> freq;
    for (double val : data) freq[val]++;

    int maxFreq = 0;
    for (auto& p : freq) 
        if (p.second > maxFreq) maxFreq = p.second;

    vector<double> hasil;
    for (auto& p : freq) 
        if (p.second == maxFreq) hasil.push_back(p.first);

    return hasil;
}

// Fungsi menghitung Kuartil
double kuartil(vector<double> data, int k) {
    sort(data.begin(), data.end());
    int n = data.size();
    double pos = k * (n + 1) / 4.0; // posisi kuartil
    int idx = (int)pos;

    if (pos == idx) return data[idx - 1]; 
    else return data[idx - 1] + (pos - idx) * (data[idx] - data[idx - 1]); 
}

int main() {
    int n;
    cout << "Masukkan jumlah data: ";
    cin >> n;

    vector<double> data(n);
    cout << "Masukkan data: ";
    for (int i = 0; i < n; i++) cin >> data[i];

    cout << "\n=== Hasil Perhitungan ===\n";
    cout << "Mean    = " << mean(data) << endl;
    cout << "Median  = " << median(data) << endl;

    vector<double> m = modus(data);
    cout << "Modus   = ";
    if (m.size() == data.size()) cout << "Tidak ada (semua frekuensi sama)";
    else {
        for (double val : m) cout << val << " ";
    }
    cout << endl;

    cout << "Kuartil 1 (Q1) = " << kuartil(data,1) << endl;
    cout << "Kuartil 2 (Q2) = " << kuartil(data,2) << " (Median)" << endl;
    cout << "Kuartil 3 (Q3) = " << kuartil(data,3) << endl;

    return 0;
}
