# Daftar isi : 
- [Registrasi](#registrasi)
- [Login](#login)
- [Top-Up](#Top-up)
- [Payment](#payment)

# Registrasi Akun GoPay 

Endpoint : `POST {{Gopay}}/api/auth/register` <br>
Body Request : username, email, password<br>

Contoh payload: 
```json
{
    "msg": "User Created !",
    "status": 200
}
```

Respon :
```json
{
    "id": 2,
    "username": "Gilang",
    "email": "gilangganteng@gmail.com",
    "password": "gilang123",
    "updatedAt": "2022-12-12T09:33:46.140Z",
    "createdAt": "2022-12-12T09:33:46.140Z"
}
```

# Login akun

Endpoint : `POST {{GoPay}}api/auth/login` <br>
Body Request : email, password <br>

Contoh payload :
```json
{
    "email":"gilangganteng@gmail.com",
    "password":"gilang123"
}
```
Respon : 
```json 
{
    "message": "Succes Login."
}
```



# Top-Up

Endpoint : `POST {{GoPay}}/api/auth/topup<br>
Body Request : email, jumlah<br>

Contoh payload:
```json 
{
    "email":"gilangganteng@gmail.com",
    "jumlah":"100000"
}
```

Respon: 
```json
{
    "message": "Top-up Success!"
}
```

# Payment
Endpoint : `POST {{GoPay}}/api/auth/payment<br>
Body Request : "email, password, jumlah"<br>

Contoh payload : 
```json
{
    "email":"gilangganteng@gmail.com",
    "password":"gilang123",
    "jumlah":"50000"
}
```

Respon :
```json
{
    "message": "Payment Success!"
}
```