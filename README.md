--------------------------------------
pada proxy au1, au2, au3" dikarenakan portnya, bukan 443/80, maka di bagian path di exlave apk/ httpcustom apk, dll, harus di ganti seperti ini:

misal:

170.64.152.77	 port:7443,

152.67.101.72	port: 23010,

192.9.190.80	port:23862

--------------------------------------
harus di ganti di bagian path (jalur websocket), menjadi:

/vl?192.9.190.80=23862

atau seperti ini path:
/192.9.190.80=23862

--------------------------------------
sudah ada menu= Cek Manual Proxy (Maksimal 10 Proxy)

jadi anda bisa cek proxy dan port disitu, jika status aktif,

tinggal copy dan masukan pada bagian path, di apk exlave, v2rayNG, httpcustom, dark + apk, dll.

--------------------------------------
jika mengganti proxy dan port pada script _worker.js, terlalu lama, karena harus men_Deploy ulang di cloudflare.

lebih baik edit/ganti path pada config di apk vless nya saja.

--------------------------------------
untuk GRPC, harus dengan subdomain wildcard.

--------------------------------------
note: untuk config Clash, gunakan kentang clash apk atau clash apk

--------------------------------------
nanti jika deploy failed, dilihat pada log di cloudflare itu, wranglernya menunjukkan versi berapa.

jika versi 4.174.0, maka pada bagian package.json, harus di ganti jadi=
"wrangler": "^4.174.0"

--------------------------------------
jika memakai config buatan sendiri, masuk ke website worker anda,sdh tentu tidak bisa.

di cloudflare harus bikin 2 website worker, misal worker web-config dan web worker simple vless.

config dari web worker web-config untuk melihat web simple vless.

config dari web simple vless untuk melihat web worker web-config

begitu, harus di balik.

--------------------------------------
--------------------------------------
untuk menambahkan subdomain tonton video ini:
https://youtu.be/rosf4E452uY?si=epoDKa1FgjxHkxNn

--------------------------------------
Baca tutorial ini dulu:
cara daftar domain eu cc
https://drive.google.com/file/d/1r31iyJM825otwzU19NJS50YmMslsmsYE/view?usp=drivesdk

--------------------------------------
https://youtu.be/Dc_nEG8kpWc?si=Z221EXWtC6JO8WAw

--------------------------------------
