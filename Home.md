# Integration of VeraLuupNet with a custom project

Integrate VeraLuupNet to your project using the following steps

- Add a reference to VeraLuupNet.Framework Project

- Create a local vera instance of VeraMasterClass providing the following parameters
  - a SessionHolder object implementation 
  - a Callback for all messages 

`var Vera = new VeraMasterClass(new SessionHolder(), this.VeraMessagesCallBack);`

- Initialize the vera instance (create session in vera Servers) by using the Initialize method providing the following parameters
  - username
  - sha1password (you need to hash the original password) 

`vera.Initialize(username, sha1password);`

- Call any luup request by using the LuupRequest method of your vera instance. 

`vera.LuupRequest("status");`
