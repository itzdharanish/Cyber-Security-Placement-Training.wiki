                                                                        #   DAY 2

                                                              ##   Burpsuite Bruteforcing


 • Burp Suite is a tool used for capturing and manipulating the HTTP traffic between a
 browser and a web server .
 • This technique is used for performing brute force attack.
 Step: 1
   >Open the Burpsuite community edition tool in menu  
  
![WhatsApp Image 2024-07-17 at 14 08 52_19fe2358](https://github.com/user-attachments/assets/d08ccac2-3322-4e37-b509-529e40b1076a)


 Step: 2
   >Then Go to proxy tab and click “open browser”
   > Off the intercept and search Testfire.net

![WhatsApp Image 2024-07-17 at 14 08 51_df7e419a](https://github.com/user-attachments/assets/b9004860-c6b8-41f5-955d-a9fb91233254) 


 Step: 3
 Open the signup tab and Enter “TEST” as username but, we don't know
 the password so, enter any random password.
 Now we perform Brutefoce attack to get the password.

   
![WhatsApp Image 2024-07-17 at 14 08 52_a4202e86](https://github.com/user-attachments/assets/1d37a004-97fe-4303-a70d-b902ee7a79cb)


 Step: 4
 Before clicking the login, open proxy tab, on the intercept and capture the http request.
 
![WhatsApp Image 2024-07-17 at 14 08 55_98ba7cc8](https://github.com/user-attachments/assets/52b014ad-682c-41e0-b4be-419ad165ca20)


Step: 5
 Rigth click, select send to intruder and move to the intruder tab

![WhatsApp Image 2024-07-17 at 14 08 55_66a25971](https://github.com/user-attachments/assets/57b4d349-2b19-434d-83ff-b6bb1c5b64f0)


  Step: 6
            Select the password and click the add button, Before Adding the payloads you should download the xss payload in github 

![WhatsApp Image 2024-07-17 at 14 08 56_2fe190c2](https://github.com/user-attachments/assets/b55539f2-78b8-424e-8300-9634d4e8be59)
![WhatsApp Image 2024-07-17 at 14 08 53_2434d010](https://github.com/user-attachments/assets/893e5673-78d8-4170-9360-6089154145df)

 Step: 7
           Add the payloads  
![WhatsApp Image 2024-07-17 at 14 08 56_7cff87a4](https://github.com/user-attachments/assets/c5ef5c59-7694-409c-a143-e21c63be179d)

 Step:8
                     Start the attact by clicking “Start Attack”
                     The correct password shows  status code when changes
![WhatsApp Image 2024-07-17 at 14 08 55_97fd803d](https://github.com/user-attachments/assets/8c20d5fc-51eb-4bc5-be9f-b0978fabfa36)







