###Configure Networking (VPC, Elastic IPs, Gateway, Routing)###

![image](https://user-images.githubusercontent.com/71196761/206934675-1483bb78-e23d-4c8a-aa9b-e0ef547da871.png)
![image](https://user-images.githubusercontent.com/71196761/206934699-edecb6e7-2405-4c59-b456-78334b509026.png)
![image](https://user-images.githubusercontent.com/71196761/206934723-6596060f-02aa-418b-83e9-0c2a2ae94f43.png)

###Create Instances###

EC2 MySQL (Private)

![image](https://user-images.githubusercontent.com/71196761/206935430-872c7ff2-7270-488c-bf2e-ca9b356b678a.png)
![image](https://user-images.githubusercontent.com/71196761/206935456-48076af8-dfef-4fa3-8d82-70a305c20b82.png)
![image](https://user-images.githubusercontent.com/71196761/206935495-7688bb13-e6e7-4ae9-b6bd-55cb62befeea.png)
![image](https://user-images.githubusercontent.com/71196761/206935510-ecc5d289-0366-4ac7-b822-e70d1321e516.png)
![image](https://user-images.githubusercontent.com/71196761/206935977-879d9210-d7a9-4518-aa13-27bda114156b.png)

EC2 Jumpbox (Public)

![image](https://user-images.githubusercontent.com/71196761/206935938-db325536-b3c8-4578-af9e-eddfad651aca.png)

EC2 Web (Public)

![image](https://user-images.githubusercontent.com/71196761/206936297-e6026023-4c74-4b71-b81f-5c838b7e81a3.png)

Security Groups

![image](https://user-images.githubusercontent.com/71196761/206937891-83eb3ef7-5c3c-43e4-a253-7daac026ade3.png)
![image](https://user-images.githubusercontent.com/71196761/206937953-295ee7db-5efe-4df5-a02a-c2472b45770e.png)
![image](https://user-images.githubusercontent.com/71196761/206938022-3522f0f8-6db7-4382-9583-fab0358a236b.png)
![image](https://user-images.githubusercontent.com/71196761/206938106-5a2d260f-350f-4249-8def-11a42528c535.png)
![image](https://user-images.githubusercontent.com/71196761/206938134-13e8c488-dbc7-4ead-8fa4-9d50e80a8ce1.png)

Deliverables:

Web Server (pub subnet) - successful netcat to Database Server on tcp/3306

![image](https://user-images.githubusercontent.com/71196761/206978153-38cca4b1-07e8-43a6-a48e-992c118d6dff.png)

Jump Box (pub subnet) - Unsuccessful netcat to Database server on tcp/3306
![image](https://user-images.githubusercontent.com/71196761/206978670-d9a22e03-d643-4f28-99f2-33478284a418.png)

Jump box to database server - successful ssh

![image](https://user-images.githubusercontent.com/71196761/206979211-71c786da-6cd1-4126-ae91-540bd0b701e6.png)

Web server to Database server - unsuccessful ssh

![image](https://user-images.githubusercontent.com/71196761/206979972-9f296afb-3c37-4d89-a073-a330b4021996.png)

(screenshots of security groups and or NACLs should show that the rules are correct)

Jumpbox to MySQL:

![image](https://user-images.githubusercontent.com/71196761/206980276-0291908a-59bd-42b5-b686-909697d350db.png)
![image](https://user-images.githubusercontent.com/71196761/206980498-3f1400a3-6c72-413c-b102-6f8d6b457ff1.png)

Jumpbox Security:

![image](https://user-images.githubusercontent.com/71196761/206980706-58ed72e8-74d1-4a0d-823e-2a2c617ffa15.png)
![image](https://user-images.githubusercontent.com/71196761/206980801-6ded9cfb-1755-401e-96b7-89f58b17f1d6.png)

Web Security

![image](https://user-images.githubusercontent.com/71196761/206980987-9f3034bb-2a5b-4dc7-9fe3-2e17ea50b17a.png)
![image](https://user-images.githubusercontent.com/71196761/206981124-3def6124-89b3-44e7-a136-4815f775c056.png)

Database Site:
![image](https://user-images.githubusercontent.com/71196761/206981805-dc7961a3-69c2-48a2-9298-5b7cc2144aa2.png)
