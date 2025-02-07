Chạy servo abs. encoder thì disable batery Backup đi là hết báo lỗi:
![image](https://github.com/user-attachments/assets/01783629-200a-47b2-87e7-17ef3930d673)


I/O Cabble

![image](https://github.com/user-attachments/assets/c11c629f-7794-4e17-9bf6-1d83478a3f01)
![image](https://github.com/user-attachments/assets/250baf5b-fb8c-40fc-b5ad-31564a399661)

Origin:

Đỏ sọc  - 49 - Pulse+ 24V (**Thay bằng 13 Sign+ 5V**) đỏ

Đỏ - 25 - Sign+ 24V (**Thay bằng 11 Pulse + 5V**) vàng

Đen - 12 - Pulse- vàng sọc

Đen sọc - 14 - Sign- đỏ sọc

Nâu  - 1 - 24V or GND

Nâu sọc - 3 - INPUT1 (/SV-ON)

Vàng - 7 - INPUT5 (/A-RST)

Vàng sọc - 41 - OUTPUT1+ (P_COM+)

Lá - 45 - Faulse+

Lá sọc - 4,5,46,42, - INPUT2 (P-OT),INPUT3(N-OT),FAULT -,OUTPUT1- (P_COM-)

1. Chạy Thử

Sọc đỏ vào X Dir
Đỏ vào X Pulse

Chạy lần đầu chỉ chạy về 1 hướng. Khả năng là chế độ 2 xung, 

![image](https://github.com/user-attachments/assets/8721c677-5a80-4459-b267-dfbb571657c3)

![image](https://github.com/user-attachments/assets/e1a83df7-cc20-4fac-966d-1bc89b97b864)

FT3.00 đang ở 0010 chuyển thành 0012 (Step - Dir Positive mode) OK luôn

Gear Ratio: Chú ý có 2 nhóm gear ratio có thể được chọn qua chân /Gear

![image](https://github.com/user-attachments/assets/9c612347-5fca-475b-ab74-623297fae29b)

Ý nghĩa của Gear ratio: Numerator là bánh răng truyền động (Num càng lớn quay cang nhanh), Denominator là bánh răng thụ động (De càng lớn quay càng chậm)

Chế độ hiển thị monitor:

![image](https://github.com/user-attachments/assets/780ab8e2-f635-4813-b5d6-a3a218e300a3)
