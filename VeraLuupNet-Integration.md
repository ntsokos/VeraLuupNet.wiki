# Integration of VeraLuupNet 

Integrate VeraLuupNet to your project using the following steps

- Add a reference to VeraLuupNet.Framework Project

- Create a local vera instance of VeraMasterClass providing the following parameters
  - a SessionHolder object implementation 
  - a Callback for all messages 

`var vera = new VeraMasterClass(new SessionHolder(), this.VeraMessagesCallBack);`

- Obtain the hashed password 
Vera authentication requires a specific format of the users password. In order to obtain this format call the FrameworkHelpers.GetHashedPassword static method providing both the username and password of your vera account. 

`var hashedPassword = FrameworkHelpers.GetHashedPassword(username, password);`

- Initialize the vera instance (create session in vera Servers) by using the Initialize method providing the following parameters
  - username
  - hashedPassword

`vera.Initialize(username, hashedPassword);`

- Call any luup request by using the LuupRequest method of your vera instance. 

`vera.LuupRequest("status");`