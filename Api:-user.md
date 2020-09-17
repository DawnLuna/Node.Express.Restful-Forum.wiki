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
payload: { username: string, email: string, password: string }
return: { success: boolean, message: string, token?: jwt(user._id, user.username, error? ) }
```

## path: '/user/login'
### .post(): user login
```
payload: { username, password } //username here can be the email
return: { success: boolean, message: string, token?: jwt(user._id, user.username), error? }
```

## path: '/user/password'
### .put(): change password
```
header: authorization (JSON Web Token)
payload: { oldPassword, newPassword }
return: { success: boolean, message: string }
```
### .post(): reset password
```
not Implemented yet
```

## path: '/user/:uid'
### .get():get information of the user by uid
```
return: 
  true: { _id: string, username: string, signature: string, threadCount: number, replyCount: number, banned: boolean, createdAt: Date }
  false: { success: boolean, message: string,  error? }
```