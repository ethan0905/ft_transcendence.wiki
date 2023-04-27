Now that the 42 connection works well, we are heading into 2FA Authentication. 
We gonna look for the basic verification using Authenticator mobile app, Qr code generation and 30sec temporary code.
 
## How to do it step by step?
1. First install the Authenticator app + authenticator packages in your backend:
````javascript
npm install authenticator --save
````
2. In your frontend service, create a switch button that has 2 states: `true` or `false`. Connect it to your database, and ensure that your variable is getting updated properly.
It means that if you activate the 2fa, and then logout, you should be able to login and get the switch updated automatically to true.
3. If the switch is `true`, call the function to generate the Qr code (could be a button for example).
4. Scan the code with you Authenticator app, a new `temporary code` should be displayable.
5. To do the verification stuff, create a new request called `verify2FA()`, which gonna get the code the user entered + the user's `two factor secret` that you generated previously. The `verify()` function gonna compare the datas, and return `true` or `false`, depending on if the code was valid or not.
````javascript
return authenticator.verify({
  token: twoFACode, // the code the user enters
  secret: twoFactorSecret,
});
````
6. Finish cleaning up your routes, creation the proper redirection, and here you go, your 2FA is working!

## How to generate the QR Code?
1. Generate the `secret` using the `generateSecret()` function:
````javascript
const secret = authenticator.generateSecret();
````
2. Generate the `otpAuthUrl` using the `keyuri()`
````javascript
const otpAuthUrl = authenticator.keyuri(user.email, 'Konoha Pong', secret);
````
3. Generate the `QRCode url` using `toDataUrl()` function
````javascript
return toDataURL(otpAuthUrl);
````
4. Copy the url, and past it to your navigator. Here you generated your first QR code, congrats!

## I want the verification to happens only on the first connection. How to do it?
1. After the 2fa has been enabled + verified, when the user logout, you gonna redirect him to /2fa/verify page where you gonna ask for his code.
2. After the verification succeeded, you gonna create a temporary cookie that you gonna store on the user browser, valid for 15min, that gonna allow him to reconnect without having to enter the code again.
3. Verify if the cookie exist and is valid on each connection.