Tile Canvas adalah library yang dapat membantu dalam menggambar tile pada game berbasiskan tile di Unity.

![](https://s19.postimg.org/a75cwe7xf/cov.png)

Package dapat diunduh disini : [TileCanvas.unitypackage](https://drive.google.com/open?id=0B2uyAz-l6rsNUW8yZGFXRGNmUDg)

Berikut penjelasan penggunaannya : 

# Membuat Tile Canvas
1. Pada **Hierarchy Window** klik “Create > 2D Object > Tile Canvas”.  
![](https://s19.postimg.org/3mxzcb4in/1_1.png)  
2. Rename **Game Object** “Tile Canvas” jika perlu.  
![](https://s19.postimg.org/wf4qvsc67/1_2.png)  
3. Definisikan jumlah baris dan kolom “Tile Canvas” pada field “Row” dan “Column” berturut-turut.  
![](https://s19.postimg.org/tjrnox867/1_2_2.png)  
4. Klik “Apply Changed”.  
![](https://s19.postimg.org/3qrssk9zz/1_3.png)  
5. Lihat cell yang terbentuk di Scene Window.  
![](https://s19.postimg.org/fh5q9y2sf/1_5.png)  

# Konfigurasi Sprite
1. Asset sprite yang bisa digunakan harus memiliki lebar dan tinggi yang sama.  
![](https://s19.postimg.org/p2zaq8ty7/2_1.png)  
2. Klik Asset sprite yang ada digunakan untuk digambar di “Tile Canvas”.
3. Lihat **Inspector Window**, ubah value field “Pixel Per Unit” sesuai dengan lebar/tinggi asset sprite. Contoh pada gambar lebar/tinggi sprite = 16.  
![](https://s19.postimg.org/zebniwlnj/2_2.png)  
4. Klik Apply.  

# Menggambar Tile
1. Buat “Tile Canvas”.  
2. Konfigurasi Sprite yang akan digambar pada “Tile Canvas”.  
3. Set sprite yang sudah dikonfigurasi pada field “Selected Sprite”.  
![](https://s19.postimg.org/wlifyvlb3/3_3.png)  
4. Set Draw Mode “Draw”.  
![](https://s19.postimg.org/4zk9rxrbz/3_4.png)  
5. Klik **Game Object** “Tile Canvas”.  
6. Lihat **Scene Window**.  
7. Klik kiri pada cell yang mau digambari tile pada “Tile Canvas”.  
![](https://s19.postimg.org/v95caqd9b/3_7_1.png)  
![](https://s19.postimg.org/3n2kq1twf/3_7_2.png)  

# Menghapus Tile
1. Klik **Game Object** “Tile Canvas”.  
2. Klik Draw Mode “Erase”.  
![](https://s19.postimg.org/yvb5ndjmn/4_2.png)  
3. Lihat **Scene Window**.  
![](https://s19.postimg.org/42duj2ftr/4_3.png)
4. Klik kiri pada cell yang ingin dihapus tile-nya pada “Tile Canvas”.  
![](https://s19.postimg.org/izmbk2t27/4_4.png)  

