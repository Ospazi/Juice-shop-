### PROCESS METHODOLOGY

Started out with mapping out the application, the visible users, comments and app functionalities. It is a small web application, so I played around and checked the comments under each product, documenting all visible users I could find alongside possible impressions from their comments to get an idea of their identities (likes and dislikes?).

After that, I followed through with the web application's purpose, added a card, addresses and items to the basket and checked out. Which was a way to pen down possible exploit points that I could see, majorly sqli, xss, file upload and inclusion, and llm vulnerabilities. 




After checking out the basket, I saw that a pdf was generated for the order confirmation, opening it made me realise it was located in a directory named ftp. I tried accessing the directory using Burp repeater. 
`http://127.0.0.1:42000/ftp/order_b642-d34c8228fef2dab4.pdf` -- The order confirmation file path
It was a success, I was able to access the ftp [directory](./imgs/juiceshop-FTP_dir_reqResp.png "FTP_dir_reqResp"), which gave me this list of files/folders within:

 quarantine","acquisitions.md","announcement_encrypted.md","eastere.gg","encrypt.pyc","incident-support.kdbx","legal.md","order_b642-d34c8228fef2dab4.pdf","suspicious_errors.yml

I then sent it to intruder to brute force throught the various files/directories, which completed the challenge for accessing a hidden document. I found some urls in the quarantine file and a url in the response header which I will investigate after (/#/jobs).  
![image](./imgs/juiceshop-FTP_quarantine_file.png "FTP_quarantine_file")

Accessing the 'acquisitions file' solved the "access a confidential file" challenge.![image](./imgs/juiceshop-FTP_acquisitions_file.png "FTP_acquisitions_file") 
The anouncement_encrypted.md folder will need to be decrypted, maybe using the encrypt.pyc file.

The eastere.gg, encrypt.pyc, incident-support.kdbx, and the suspicious_errors.yml would have to be investigated further alongside the encrypted announcement folder. Will have to find out how to download files out of a server so they can be properly investigated.

i played around the applicaiton and found a functionality to export the account's data in .json format, which also gave me an idea of the database and the tables within:![image](./imgs/juiceshop-Export_data.png "Export_data") 


I began testing possible sqli endpoints, starating with the login form. While editing the request in Burp, I kept on messing up the json format of the request body time and again, causing errors because of the mandatory double quotes that served as the input container (which is not fed to the interpreter). 
I was testing only against the password field for a while, after which I hopped on the username field for a quick test and triggered an sqlite error.

I was able to execute an sqli attack using the payload format:"email'--" without the double quotes (which required you know the email of the acct you are trying to access). 
After, I used Burp Intruder Sniper attack to access each account individually, just for the score-board record (It is probably not a good idea in a real pentest, since it would generate noise on the network). 
Initially, the url-encode option was turned on for the payload, which was causing sqlite errors (the field requires cleartext). 

Since the sqlite error had given me the underlying logon query, I decided to use the UNION SELECT to exfiltrate the entirety of the DBMS. Before that however, I could not help but see similarities in the user token assigned by the server to users during login, they looked really similar. I took two sets from different accounts to Burp Comparer and confirm what I thought, [similarities](./imgs/juiceshop-jwt_Comparer.png "FTP_dir_reqResp"), the byte compare:
![image](./imgs/juiceshop-jwt_Comparer-byte.png "jwt_Comparer-byte")


I then used Burp Decoder (because I wanted to work offline using just my notes and knowledge as a challenge of sorts) to decode the contents of the token, I already suspected they were JWTs, but i just wanted to be sure, it took a bit of clicking, and finally I decoded a portion using base64:
![image](./imgs/juiceshop-jwt_Decoder.png "jwt_Comparer-byte")

I mentally shoved that somewhere and got to exfiltrating the tables of the DBMS.
I began by using 'order by...' to try and get the number of columns (I felt it unrealistic that a table would have so many columns), which did not work. 
Scratch that, it did work I used Intruder (which is becoming my new fav tool, save for the throttling) to iterate through numbers 1 to 50 and got an sqlite error message for payloads 14 and higher.
![image](./imgs/juiceshop-SQLite_er_order_by_test.png "SQLite_er_order_by_test")


My bad, I would admit i jumped the gun a bit, I cannot exfiltrate data using the log on page because of the limited output information. The search bar uses a search API (I think, in the ;rest' folder) to find and sort search requests, these strings can be seen url-encoded at the url bar in the browser. 

Using Repeater, I was able to view the response to a quote query; this gave me insight into a possible number of columns present in the 'Products table' (possibly 9) and the names of said columns. 

So... using order by generated an sqlite error, an error which included the underlying query. 
![image](./imgs/juiceshop-underlying-query-search_bar.png "underlying-query-search_bar")

I tried for about an hour to bypass the query using 'union select' but I was unable to do so. I would have to generate a query that would output these data and comment out the rest of the code, which I am having trouble doing.