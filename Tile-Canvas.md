Tile Canvas adalah library yang dapat membantu dalam menggambar tile pada game berbasiskan tile di Unity.

![](https://lh6.googleusercontent.com/b6MuQcBRXb2hAd3pgxuIbqkam8TL44UxK75j_OASZDRV2CgBSLN578XEiZBv3kipfzYclPUSfFgQM6Y=w1920-h925)

Package dapat diunduh disini : [TileCanvas.unitypackage](https://drive.google.com/open?id=0B2uyAz-l6rsNUW8yZGFXRGNmUDg)

Berikut penjelasan penggunaannya : 

# Membuat Tile Canvas
1. Pada **Hierarchy Window** klik “Create > 2D Object > Tile Canvas”.  
![](https://lh5.googleusercontent.com/hOqgbJ9zvGWGkmKVWh4lX0FPZXo3tkVFV2wkBtG2E__ZpiEdJAUHd5cDIWqMy4pNmUoNv5nKdbhteNo=w1920-h925)  
2. Rename **Game Object** “Tile Canvas” jika perlu.  
![](https://lh6.googleusercontent.com/XE8oCNbDMnxHO29p0tbqcx1jx6_YzmmOGC86t1Z9F9TraMkzyQPpj6ZLokzfsrILuVDd4P2xgBJr7ig=w1920-h925)  
3. Definisikan jumlah baris dan kolom “Tile Canvas” pada field “Row” dan “Column” berturut-turut.  
![](https://lh5.googleusercontent.com/8Ocezj2Z43wrCKnKj2blqcRLCY8NjxqiLxeDDXJwEOx_RL1FZLFRjD5zfzbkMfepF7NOymQ5nZQpcMw=w1920-h925) 
4. Klik “Apply Changed”.  
![](https://lh3.googleusercontent.com/OGwQmG7K-qJKsXXYUtNnk-ep0q7bjkEvD4u4GM9JDoHB_-aEMx7qpG3wSSIGfUqph9-9YU3vU7yjXFc=w1920-h925)  
5. Lihat cell yang terbentuk di Scene Window.  
![](https://lh4.googleusercontent.com/t5sLzZM9pNEgTDgHUth-sbXMqIwAXuiyEqawuRZ90uz2l_YLeQKNDs1P9veathY--Pfex2hDeR5i0os=w1920-h925)  

# Konfigurasi Sprite
1. Asset sprite yang bisa digunakan harus memiliki lebar dan tinggi yang sama.  
![](https://lh6.googleusercontent.com/7Qbsn1ZcI-eCxLjLC7aYEoAOtem5gDOkYCCV0Zh67EhBPQtmXBV-flib2cYllJyoRlfbEioEiVl3cZI=w1920-h925)  
2. Klik Asset sprite yang ada digunakan untuk digambar di “Tile Canvas”.
3. Lihat **Inspector Window**, ubah value field “Pixel Per Unit” sesuai dengan lebar/tinggi asset sprite. Contoh pada gambar lebar/tinggi sprite = 16.  
![](https://lh3.googleusercontent.com/F-O7iGEmaUb9kllA7sXTppGKrwop_NMXcjPh9x5-GT-8RVKOlhJDcJmocIVCthXOuwmXqBlCMeIWdcw=w1920-h925)  
4. Klik Apply.  

# Menggambar Tile
1. Buat “Tile Canvas”.  
2. Konfigurasi Sprite yang akan digambar pada “Tile Canvas”.  
3. Set sprite yang sudah dikonfigurasi pada field “Selected Sprite”.  
![](https://lh6.googleusercontent.com/wRlNXDCxHBjDMucjsma0Y5uWP5a_DaAIF0kmXE0n21JDb852Lzb4X6P_69_N1S5Ik-Rk983p82zIsuw=w1920-h925)  
4. Set Draw Mode “Draw”.  
![](https://lh5.googleusercontent.com/tCdQS5h77ahMe8r7c56tbmi15hgHmAjZpVsQlNp2yrst4kUxLFFsx_02AYyQDhYolbwx4ohPcBrTKQg=w1920-h925)  
5. Klik **Game Object** “Tile Canvas”.  
6. Lihat **Scene Window**.  
7. Klik kiri pada cell yang mau digambari tile pada “Tile Canvas”.  
![](https://lh6.googleusercontent.com/dzcZtwLVYwehDLAjfA6Uz3EimjYaLOuGJAucjfIIjhSHF0Zk5VU-24-4G3dPu3Ey--ox6jvAUBNwPAw=w1920-h925)  
![](https://lh6.googleusercontent.com/yqDZ1OFplZrOZY4f5KBYb0m1QX2qPYVE_RkgxeO3I2-55kyqVBifK4NvX3yAvKQwyUMZ_dWtUIwn7dQ=w1920-h925)  

# Menghapus Tile
1. Klik **Game Object** “Tile Canvas”.  
2. Klik Draw Mode “Erase”.  
![](https://lh5.googleusercontent.com/hDaOYNS2Z3ykR01TPkgJS0G5Wws11p5QijL0pJqpf8Rhn8sVcO5DjmymuzqyBV_4Mya8aBflhOrYO_c=w1920-h925)  
3. Lihat **Scene Window**.  
![](https://lh6.googleusercontent.com/cwmhjunOM-WoREzrxXERLC1C_Fd7bDSX0dhYk5jBlCHGX8hkZRcncqivGrFc28jGayqGc6_aIR89ujo=w1920-h925)  
4. Klik kiri pada cell yang ingin dihapus tile-nya pada “Tile Canvas”.  
![](https://lh4.googleusercontent.com/-Ad8mh9L49I6OsmZVnVJnUeobG_WaiPNF5OdhpIqD0sdVcnErauN9h3GpUGv9iz2peEXwp3WH8B0RSA=w1920-h925)

