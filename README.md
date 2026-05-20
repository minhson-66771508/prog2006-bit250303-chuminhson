// Bài 1: Kiểm tra số chẵn hay lẻ

#include <iostream>

using namespace std;

int main() {

    int n;
    
    cout << "Nhap so: ";
    
    cin >> n;

    if (n % 2 == 0)
    
        cout << "So chan";
        
    else
    
        cout << "So le";

    return 0;
}

<img width="922" height="455" alt="Ảnh chụp màn hình 2026-05-20 163251" src="https://github.com/user-attachments/assets/23c1af3b-705b-453d-af84-0ad88cef52df" />

// Bài 2: Tính diện tích hình chữ nhật

#include <iostream>

using namespace std;

int main() {

    float W, H;

    cout << "Nhap W: ";
    
    cin >> W;

    cout << "Nhap H: ";
    
    cin >> H;

    cout << "Dien tich = " << W * H;

    return 0;
}

<img width="941" height="464" alt="Ảnh chụp màn hình 2026-05-20 162312" src="https://github.com/user-attachments/assets/e65857d2-d136-466d-9c76-3b287e401818" />

// Bài 3: In từ n xuống 1 bằng for

#include <iostream>

using namespace std;

int main() {

    int n;

    cout << "Nhap n: ";
    
    cin >> n;

    for (int i = n; i >= 1; i--) {
    
        cout << i << " ";
    }

    return 0;
}

<img width="950" height="491" alt="Ảnh chụp màn hình 2026-05-20 162345" src="https://github.com/user-attachments/assets/99e11957-662b-458b-bb66-fcdd167b9e9d" />


// Bài 4: Giải phương trình bậc 1 ax + b = 0

#include <iostream>

using namespace std;

int main() {

    float a, b;

    cout << "Nhap a: ";
    
    cin >> a;

    cout << "Nhap b: ";
    
    cin >> b;

    if (a == 0) {
    
        if (b == 0)
        
            cout << "Phuong trinh vo so nghiem";
            
        else
        
            cout << "Phuong trinh vo nghiem";
            
    } else {
    
        cout << "Nghiem x = " << -b / a;
        
    }
    
    return 0;
}

<img width="901" height="475" alt="Ảnh chụp màn hình 2026-05-20 162435" src="https://github.com/user-attachments/assets/63cb5c47-501c-40a8-9105-4a4b9a0ce868" />


// Bài 5: Hàm tìm giá trị lớn nhất trong mảng

#include <iostream>

using namespace std;

int timMax(int a[], int n) {

    int max = a[0];

    for (int i = 1; i < n; i++) {
    
        if (a[i] > max) {
        
            max = a[i];
        }
    }

    return max;
}

int main() {

    int n;

    cout << "Nhap so phan tu: ";
    
    cin >> n;

    int a[n];

    for (int i = 0; i < n; i++) {
    
        cout << "a[" << i << "] = ";
        
        cin >> a[i];
    }

    cout << "Gia tri lon nhat = " << timMax(a, n);

    return 0;
}
<img width="959" height="480" alt="Ảnh chụp màn hình 2026-05-20 162728" src="https://github.com/user-attachments/assets/36f5b236-7421-49b0-bd46-c9383eea2e40" />


// Bài 6: In thứ trong tuần bằng switch-case
#include <iostream>

using namespace std;

int main() {

    int n;

    cout << "Nhap so tu 1-7: ";
    cin >> n;

    switch (n) {
        case 1:
            cout << "Chu Nhat";
            break;
        case 2:
            cout << "Thu Hai";
            break;
        case 3:
            cout << "Thu Ba";
            break;
        case 4:
            cout << "Thu Tu";
            break;
        case 5:
            cout << "Thu Nam";
            break;
        case 6:
            cout << "Thu Sau";
            break;
        case 7:
            cout << "Thu Bay";
            break;
        default:
            cout << "Khong hop le";
    }

    return 0;
}

<img width="898" height="470" alt="Ảnh chụp màn hình 2026-05-20 170111" src="https://github.com/user-attachments/assets/e865a691-68df-4d22-805f-287924ea197a" />

// Bài 7: Tính tổng S = 1 + 2 + ... + n

#include <iostream>

using namespace std;

int main() {

    int n, S = 0;

    cout << "Nhap n: ";
    
    cin >> n;

    for (int i = 1; i <= n; i++) {
    
        S += i;
        
    }

    cout << "Tong S = " << S;

    return 0;
    
}

<img width="929" height="477" alt="Ảnh chụp màn hình 2026-05-20 192058" src="https://github.com/user-attachments/assets/52475c02-09b3-4289-9b21-7dc0cc07afde" />



