Now that the 42 connection works well, we are heading into 2FA Authentication. 
We gonna look for the basic verification using Authenticator mobile app, Qr code generation and 30sec temporary code.
 
## How to do it step by step?
1. First install the app
2. In your frontend service, create a switch button that has 2 states: true or false. Connect it to your database, and ensure that your variable is getting updated properly.
It means that if you activate the 2fa, and then logout, you should be able to login and get the switch updated automatically to true.
3. If the switch is true, call the function to generate the Qr code (could be a button for example).

## How to generate the QR Code?
1. Install authenticator library
1. Generate the secret using the authe