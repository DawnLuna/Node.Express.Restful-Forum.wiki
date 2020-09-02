## path: '/user'
### .put(): update profile(self)
```
not Implemented yet
```
### .delete(): user deactivation(self)
```
not Implemented yet
```

## path: '/user/register'
### .post(): user registerition
```
payload:{ username, email, password }
```

## path: '/user/login'
### .post(): user login
```
payload:{ username, password }
note: username here can be an email
```

## path: '/user/password'
### .put(): change password
```
header: authorization (JSON Web Token)
payload:{ oldPassword, newPassword }
```
### .post(): reset password
```
not Implemented yet
```

## path: '/user/:uid'
### .get():get information of the user by uid
```
-
```