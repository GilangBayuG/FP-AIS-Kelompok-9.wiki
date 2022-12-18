# Daftar isi : 
- [Registrasi](#registrasi)
- [Login](#login)
- [Order](#order)

# Registrasi Akun GoSend

Endpoint : `POST {{Gosend}}/api/auth/register` <br>
Body Request : username, email, password<br>

Contoh payload: 
```json
{
    "username":"Gilang",
    "email":"gilangganteng@gmail.com",
    "password":"gilang123"
}
```

Respon :
```
Status: 200 OK
```

# Login akun

Endpoint : `POST {{Gosend}}api/auth/login` <br>
Body Request : email, password <br>

Contoh payload :
```json
{
    "email":"gilangganteng@gmail.com",
    "password":"gilang123"
}
```
Respon : 
```
Status: 200 OK
```



# Order

Endpoint : `POST {{Gosend}}/api/auth/order<br>
Body Request : email, jumlah<br>
Auth : Session
Contoh payload:
```json 
{
    "nama_pengirim":"nama1",
    "nama_penerima":"nama2",
    "alamat":"alamat1",
    "nohp_penerima":"nohp1",
    "email":"test@mail.com"
}
```

Respon: 
```
Status: 200 OK
```

# Data Order
Endpoint : `POST {{Gosend}}/api/auth/dataorder<br>
Body Request : "email"<br>
auth : Session

Contoh payload : 
```json
{
    "email":"gilangganteng@gmail.com",
}
```

Respon :
```json
{
    "dataorder": [
        {
            "id": 2,
            "no_resi": "26e23543-ec74-4a8c-b975-5491fe7f2d87",
            "email": "test@mail.com",
            "nama_pengirim": "nama1",
            "nama_penerima": "nama2",
            "alamat": "alamat1",
            "nohp_penerima": "nohp1",
            "createdAt": "2022-12-18T09:17:33.000Z",
            "updatedAt": "2022-12-18T09:17:33.000Z"
        }
    ]
}
```