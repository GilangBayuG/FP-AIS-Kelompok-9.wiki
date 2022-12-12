# Daftar isi : 
- [Registrasi](#registrasi)
- [Login](#login)
- [Top-Up](#Top-up)
- [Payment](#payment)

# Registrasi Akun GoPay 

Endpoint : `POST {{Gopay}}/api/auth/register` <br>
Body Request : username, email, password<br>
Authorization : -

Contoh payload: 
```json
{
    "username":"Gilang",
    "email":"gilangganteng@gmail.com",
    "password":"gilang123"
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
Authorization : -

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

Endpoint : `POST {{GoPay}}/api/auth/`
<br>
Body Request : ""
<br>
Authorization : -

Contoh payload:
```json 

```

Respon: 
```json

```

# Payment
Endpoint : `POST {{GoPay}}/api/auth/
<br>
Body Request : ""
<br>
Authorization : -

Contoh payload : 
```json

```

Respon :
```json
{

}
```