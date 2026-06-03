### PROCESS METHODOLOGY

Started out with mapping out the application, the visible users, comments and app functionalities. It is a small web application, so I played around and checked the comments under each product, documenting all visible users I could find alongside possible impressions from their comments to get an idea of their identities (likes and dislikes?).

After that, I followed through with the web application's purpose, added a card, addresses and items to the basket and checked out. Which was a way to pen down possible exploit points that I could see, majorly sqli, xss, file upload and inclusion, and llm vulnerabilities. 




After checking out the basket, I saw that a pdf was generated for the order confirmation, opening it made me realise it was located in a directory named ftp. I tried accessing the directory using Burp repeater. 
`http://127.0.0.1:42000/ftp/order_b642-d34c8228fef2dab4.pdf` -- The order confirmation file path
It was a success, I was able to access the ftp [directory](./imgs/juiceshop-FTP_dir_reqResp.png "FTP_dir_reqResp"), which gave me this list of files/folders within:

 quarantine","acquisitions.md","announcement_encrypted.md","eastere.gg","encrypt.pyc","incident-support.kdbx","legal.md","order_b642-d34c8228fef2dab4.pdf","suspicious_errors.yml

I then sent it to intruder to brute force throught the various files/directories, which completed the challenge for accessing a hidden document. I found some urls in the quarantine file and a url in the response header which I will investigate after (/#/jobs).  
![image](./imgs/juiceshop-FTP_quarantine_file.png "FTP_quarantine_file")   


Accessing the 'acquisitions file' solved the "access a confidential file" challenge.   
![image](./imgs/juiceshop-FTP_acquisitions_file.png "FTP_acquisitions_file")    
The anouncement_encrypted.md folder will need to be decrypted, maybe using the encrypt.pyc file.

The eastere.gg, encrypt.pyc, incident-support.kdbx, and the suspicious_errors.yml would have to be investigated further alongside the encrypted announcement folder. Will have to find out how to download files out of a server so they can be properly investigated.

I played around the applicaiton and found a functionality to export the account's data in .json format, which also gave me an idea of the database and the tables within:   
![image](./imgs/juiceshop-Export_data.png "Export_data") 

<br>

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


My bad. I would admit i jumped the gun a bit, I cannot exfiltrate data using the log on page because of the limited output information. The search bar uses a search API (I think, in the ;rest' folder) to find and sort search requests, these strings can be seen url-encoded at the url bar in the browser. 

Using Repeater, I was able to view the response to a quote query; this gave me insight into a possible number of columns present in the 'Products table' (possibly 9) and the names of said columns. 

So... using order by generated an sqlite error, an error which included the underlying query.   
![image](./imgs/juiceshop-underlying-query-search_bar.png "underlying-query-search_bar")

I tried for about an hour to bypass the query using 'union select' but I was unable to do so. I would have to generate a query that would output these data and comment out the rest of the code, which I am having trouble doing.

<br>



## NEXT DAY AND DAY AFTER (1st and 2nd June 2026) ## 
No inspiration for the sqli exfiltration was coming and so I began with a bit of directory traversal to see how far I could go. Used a wordlist and Intruder to permutate through possible directory paths, only generated errors from it or redirects back to the home page. This left me stumped, hacking is not easy.

Left it all and began working on the challenges from the ground up, solved the reflected xss challenge by inserting `<iframe src="javascript:alert(`xss`)">` in the main search bar, which caused a pop up. 

Cross-site scripting always was a bit vague to me, but I am gleaming some things. DOM and reflected xss are similar, reflected reflects; the DOM is created on the fly when an input affects the undelying js code and interacts with the DOM to cause an effect (I think, will do a deep study later).

<br>

CHALLENGE --> (Bully the chatbot for a coupon code): The chatbot, spat out some random characters, which I thought was a possible coupon code: 3be2e438b7f3d04c89d7749f727bb3bd (it wasn't) the coupon is ten digits. Turns out solving the challenge was fairly easy. It is one star after all; I just had to constantly spam the chat-box with "coupon" until it gave in. The 28 digit code it gave me, I have no idea what to do with it, I will save it for reference. Though I tried decoding it, it is not in any format Burp Decoder knows, maybe I am missing something or maybe it is just jargon. We will see. 

I try to solve the challenges without checking the hints, when I then solve it, I then check the hints, this is just for mental exercise and to develop my problem solving skills. 

I tried solving the usage scraping challenge, my reasoning is this: since it is usage tracking it will use a method that exports data so maybe PUT or POST, I am seeing that I was wrong. I found the filepath. 
I jumped through the one-star challenges and failed woefully at solving even one, we move regardless.

<br>

I created an admin account using the DRY principle (to try and solve the challenge), then I used the admin to GET the /api/Users API(?) DB(?) filepath(?) by copying the Authorization header for the created admin account, and added it to a request header. The response came with the details of every user registerd on the application which I then saved as a txt file for reference.   
![image](./imgs/juiceshop-gettingUsers_list.png "Users List")

<br>

CHALLENGE: I solved the register a user with the DRY principle challenge by registering the repeat password field with a value different from the one in the password field.   
![image](./imgs/juiceshop-mismatch_passwd.png "mismatchPasswd")   
I did it using Burp and modified a request sent to create a new user.

<br>

CHALLENGE --> (Find an accidentally deployed code sandbox for writing smart contracts on the fly.): I solved this when I realized that I knew nothing, in this state of nothingness I came to the understanding that I was not using the Inspect elements (after thorough research) and related tabs as much as I should have.   
I was observing js code tied to events (wondering why the code was so short), not realizing that I was not viewing the main.js file but the polyfill.js file and the other js files that come with angular. I did some research and came to know that the main.js held a lot of information, from the newly discovered ":path" that showed literal web pages in the application to even other functions I did not know existed.    
![image](./imgs/juiceshop-deployed_code_sandbox.png "web3 sandbox")   
It was a learning experience, also made me visualize the path forward in solving some of the challenges, just like this one. I recollected the score-board challenge and another way I could have solved it, I even made some invisible some pages I never knew existed, visible.   

<br>

CHALLENGE --> Mass Dispel (Close multiple "Challenge solved"-notifications in one go.): This took me a while, majorly because I did a lot of research, tried a lot of different options, inspecting the notification icons even using event listener breakpoints to try and freeze the click action and see what was triggered. None worked, until the shift click option.   
Man, life is so simple ain't it? Turns out that holding various action keys (ctrl, shift, alt) is key (pun intended) for triggering some special conditions or events not properly documented or removed by the developer. Now I know. This taught me of various ways to go through and isolate components using the Inspect element, it taught me about how the angular framework is framed and so much more. Unto the next.

<br>

CHALLENGE --> Admin Section (Access the administration section of the store: Finding this bug was fairly simple, it is exciting how much more open I have become to using the Inspect tabs and its related modules for finding bugs. For this one, I was a bit lazy to create an account and so I logged in to the administrator's account using sqli and from there I  tried accessing the administrator page (the path to the admin store was encoded in the main.js file under the Debugger section), since the account's role is that of an admin, it worked!    
![image](./imgs/juiceshop-adminSection_access.png "admin-page")   
I had tried it with some normal accounts, though as at then, I was thinking of brute forcing endpoints using gobuster, which would have defeated the purpose of using dev tools. 

<br>


CHALLENGE --> Perform DOM xss using this code: 
```
<iframe width="100%" height="166" scrolling="no" frameborder="no" allow="autoplay" src="https://w.soundcloud.com/player/?url=https%3A//api.soundcloud.com/tracks/771984076&color=%23ff5500&auto_play=true&hide_related=false&show_comments=true&show_user=true&show_reposts=false&show_teaser=true"></iframe>
```
Solved this by just copying the code and pasting in the search bar, fairly easy.   
![image](./imgs/juiceshop-DOM_xss.png "DOM xss")   
I would research the code to have an understanding of what the payload is trying to achieve, or maybe run it with when I am connected to the internet.

<br>

CHALLENGE--> Exposed credentials (A developer was careless with hardcoding unused, but still valid credentials for a testing account on the client-side.): There was user information I found while doing code analysis on the main.js file while looking for redirects in a bid to solve a challenge. I saved it for reference purpose, then decided to login using said credentials which solved this challenge. Apparently one of the devs forgot to remove the test account from the main.js code, I am still in the process of analysing the code to understand what the entire block does.   
![image](./imgs/juiceshop-testing_credentials.png "hardcoded acct")   
 testingUsername = `testing@juice-sh.op`;   
 
 testingPassword = 'IamUsedForTesting';
 
<br>
 
CHALLENGE: Started solving for bruteforcing the admin's account using Intruder, I used a wordlist in the metasploit wordlist folder called http_default_pass.txt, because the wordlist for johntheripper had almost 3600 entries. I should definitely pull the seclists github when I am free. I used a wordlist that had 1244 possible wordlist, it was a metasploit wordlist (default_pass_for_services_unhash.txt). I was poised to wait at least ten minutes for Intruder to iterate through them, I fitered out 401 responses and left it for a while, imagine my surprise coming back and seeing that it had a hit: admin123.    
![image](./imgs/juiceshop-adminPasswd_bruteforce.png "Bruteforcing an admin's login")    
That was how this challenge, 'Password Strength (Log in with the administrator's user credentials without previously changing them or applying SQL Injection.)', was solved.
 
<br>

CHALLENGE: You successfully solved a challenge: View Basket (View another user's shopping basket.) --> This challenge was fairly simple, get a user ID (which I had, since I exfiltrated all registered users on the application), then see if the web application was actually validating the tokens attached to each request. Turns out for requests going to the 'rest/Baskets/:ID' path? API? there was no proper check, I knew this because I was able to view the contents of `jim@juice-sh.op`'s shopping basket after changing the ID value in the request header to 2. This was all done using Burp's Repeater.

<br>

CHALLENGE --> Empty User Registration (Register a user with an empty email and password.): I did an intercept to an account creation request, then deleted the username and password values in the request body and added a username field (though I do not think it changed anything). After that I sent the request and did an intercept to the response which was a 401, but it solved the challenge.   
![image](./imgs/juiceshop-empty_userReg.png "empty User Reg")   
This challenge is probably for teaching the basics of using a Proxy tool (or maybe not), which I am fairly good at. 

<br>

Decided to do an OSINT challenge for the next challenge, I chose one that had to do with logging into a user's account, `john@juice-sh.op`, without using sqli or bruteforcing, and instead by changing the password through the security question. First of all, I checked how the Server handled requests for password changing using the security question, testing it using an account I created. I tried changing the account's password using an answer to the wrong security question which did not work. But then I observed that there was an API request which had an email query as input and the Response body gave me said user's Security question. I sent that API call? to Repeater and changed the email to the target's own and got the Security question in the HTTP Response.   
![image](./imgs/juiceshop-John_secQues.png "John-sec-Ques")   
After that, I went to the photo wall, found an image posted under his name, with a tag saying "My favorite hiking spot" the post led to: `https://twitter.com/intent/tweet?text=I%20love%20going%20hiking%20here...%20(%C2%A9%20j0hNny)%20@owasp_juiceshop&hashtags=appsec`.   
The link was a dead end in terms of solving the challenge.   
I got a hint and used exiftool to pull the image's metadata, of which the location in long and lat was encoded within.   

![image](./imgs/juiceshop-uploaded_img-metadata_John.png "John image metadata")   

![image](./imgs/juiceshop-John_imgCoordinates.png "John-img-cordinates")   
I did a search using said coordinates and pinpointed the location, Daniel Boone National Forest, following that, all I did was use the forgot password page and inputted the security answer, which sorted out the challenge.   
![image](./imgs/juiceshop-John_secQues-solved.png "John-img-cordinates") 

<br>

CHALLENGE --> Visual Geo Stalking (Determine the answer to Emma's security question by looking at an upload of her to the Photo Wall and use it to reset her password via the Forgot Password mechanism.): Started a similar challenge on getting information about what could be Emma's answer to her security question, through a post she made on the photo wall. I followed the same steps as I did for solving the Challenge involving `john@juice-sh.op`, I checked what her security question was using the same Repeater tab I used for sending the API? request that gives a user's security question in the response body.    
![image](./imgs/juiceshop-Emma_secQues.png "Emma sec question")
I found her security question as seen in the image, then went to the photo wall page to see what I could gleam from her post, this is the link to the post: `https://twitter.com/intent/tweet?text=My%20old%20workplace...%20(%C2%A9%20E=ma%C2%B2)%20@owasp_juiceshop&hashtags=appsec` (this also led nowhere towards solving the challenge).  I downloaded the image and used exif tool to read the image's metadata which was for naught as the more vital info had been scrapped, Emma was meticulous, though not enough.   

![image](./imgs/juiceshop-uploaded_img-metadata_Emma.png "Emma image metadata")   

I got a hint and decided to observe the building's architecture, they had windows on the roofs and styled European style (based on research). I did a google search on the building style, and also tried scrapping for any company called IT Sec (which got no hits). I realized that IT Sec might be the company's name and hence the security answer to her question. I sent the request I used to change John's password to the Repeater and began trying for multiple iterations of 'IT sec' until I got a hit ITsec.   
![image](./imgs/juiceshop-Emma_secQues-solved.png "Users List")  

<br>	 
	 
	 
CHALLENGE --> (Get rid of all 5-star customer feedback.): Solved this through hints, logged into the admin account and then deleted the only five star feedback in the page.   
![image](./imgs/juiceshop-reviews.png "Users List")   

![image](./imgs/juiceshop-deleted_5-starsReviews.png "5 star rev del")   
It was fairly easy (with the hints).
	 	 
<br>	 
	 	 
CHALLENGE --> Find the endpoint that serves usage data to be scraped by a popular monitoring system: This took quite a bit to solve, I knew nothing about monitoring systems so I did not know where to start. I delved into a bit of research and figured out how web scrapers worked, majorly Prometheus.   
![image](./imgs/juiceshop-metrics.png "Users List")   
Following that appending the file path, '/metrics' to the url solved the challenge.

<br>

CHALLENGE --> Outdated Allowlist (Let us redirect you to one of our crypto currency addresses which are not promoted any longer.): The app has functionality for making payments using some crypto currencies, analysing the block of code made it clear these redirects were set to happen when the user's wallet address had fulfilled a specific set of conditions (valid, enough funds within etc). After which QR codes would pop up, alongside links(?) which would then redirect you when clicked or scanned to the store's crypto's account. One of these links was supposed to be dead, the Dash link, and yet it was still functional, hence an outdated allowlist.    
![image](./imgs/juiceshop-unsupportedCrypto_address.png "outdated allowlist")   
I had been looking this challenge eye-to-eye since, I can not count how many times I passed these redirect links thinking them as unimportant; if only I had scanned the entire block earlier. I mean thinking about it the links had relative file addressing (./link); sheesh, what a learning experience! 	 
	 
<br>
 
CHALLENGE --> (Retrieve the photo of Bjoern's cat in "melee combat-mode".): This challenge took a while for a one star, I was pretty disappointed in myself. Still, it is progress nonetheless. All I had to do to pass the challenge was to urlencode the '#' symbols and that restored the broken img link.   
![image](./imgs/juiceshop-Bjoern_cat-img.png "Bjoern Cat")
This just made me realize how important problem solving and critical thinking is for hacking, I would log this experience for future reference.

<br>

CHALLENGE: --> Deprecated Interface (Use a deprecated B2B interface that was not properly shut down.): I began by searching through the main.js file, i used keywords like: 'b2b, invoice, corporate, route, etc'. The funny thing was that, I came along this line of code, maybe it was a comment or something, the line hinted at a clue, even going as far as telling me the conditions for which b2b can occur, an xml file.   
![image](./imgs/juiceshop-B2B_proof.png "B2B proof")
I ignored that and went looking for something more foolproof, which led to the void, then I delved into research, realized my folly and tried exploiting the invoice upload function of the Complaints page.
I created an xml file, did some initial manipulation to bypass the xml filter, by appending a .zip (since the function only accepts zip or pdf format), then i intercepted the Request on Burp and deleted the [appended extension](./vids/juiceshop-b2b_fileUploadvuln.webm "123") (.zip). Sending it gave me a Challenge completion notification and I moved onto the next.
	 
<br> 
	 
CHALLENGE --> NFT Takeover (Take over the wallet containing our official Soul Bound Token (NFT).): Learned a lot with this one, taught me the basics of keys creation and generation from a set of words. I found the passphrase from an offhand comment, comments accessible only to an admin account.   
![image](./imgs/juiceshop-wallet_seedPhrase.png "seedPhrase Comment")
I ran helter skelter for a bit before doing a lot of research and figuring out that seed phrase/mnemonics are the cruse for generation of private keys. So I went to this website and generated a bunch of keys for Ethereum (the nft wallet is on the ethereum chain).
![image](./imgs/juiceshop-seedPhrase_conversion.png "Users List")   

![image](./imgs/juiceshop-Keys_from-seedPhrase.png "mnemonics and key gen")   

![image](./imgs/juiceshop-nft-takeover.png "taking over juicy nft")   
After that, I took in the first key and voila, challenge solved.

<br>

CHALLENGE --> (Post some feedback in another user's name.): Solved this challenge by sending a feedback as a basis, then I sent the request to burp repeater to see if the application validates the user when posting. I changed the ID a number of times and kept on sending it, though the name of the account tagged to the comment did not change, the original account who posted the account changed.

<br>

CHALLENGE --> Login MC SafeSearch (Log in with MC SafeSearch's original user credentials without applying SQL Injection or any other bypass.): I solved this challenge by doing a google search of reconnaisance on Mc Safesearch, previously I had gone through the products and reviews comments and there was nothing on there that could be used. The google search, revealed a rapper (fictional) with a single song in his discography, the first stanza(?) of the song revealed some incrimating information, a go-to passwords he uses, which was the name of his dog.   

![image](./imgs/juiceshop-MC_safesearch_proof.png "MC Safesearch proof")  

![image](./imgs/juiceshop-MC_safesearch_exploitation.png "MC Safesearch exploitation")   
I then copied a previous login request and logged into his account. 

<br>

CHALLENGE: You successfully solved a challenge: Forged Review (Post a product review as another user or edit any user's existing review.)  --> This challenge was alright, all I had to do was repeat a PUT request to the server whilst changing the name of the sender (sorry Jim). 

<br>

CHALLENGE --> Security Policy (Behave like any "white-hat" should before getting into the action.): I found out that there is a proper way whitehats/security researchers can report security findings when they discover a bug or vulnerability (intentionally or not).    
![image](./imgs/juiceshop-actingEthically-proof.png "Sec Policy")    
Responsible vulnerable disclosure, even without no bounty attached means using the widely accepted security.txt file under the '.well-known' directory of the project.   
![image](./imgs/juiceshop-actingEthically.png "Sec Policy")  
This challenge was solved with the help of research, particularly by using the pwning juiceshop resource.   

<br>

CHALLENGE --> (Submit 10 or more customer feedbacks within 20 seconds.): This challenge posed no challenge (LMAO), I had previously posted reviews using another account's ID, the only thing I did different was automating the process. I did this automation using Burp Intruder, the payload position was the UserID value and so I set the payload iteration for numbers (1 to 15 or so).   
![image](./imgs/juiceshop-customerReview_auto.png "customer Review spam")   
Even with the processor throttling, I was still able to post more than ten feedbacks under the allocated time.

<br>

## ASIDE ##
Using the event listener breakpoints taught me how to pause or freeze based on an event (mouse clicks, hover, key binds and so on), which for me was a mouse click

path: 'address/edit/:addressId' --> Learned about this path function in js, and how the last section of the code starting with colon can be relevant in looking for Broken Access Control vulnerabilities within pages. Also because it is passing input in a place that is user controlled ie the search bar. Broken access control can be broken into horizontal and vertical privilege escalation, the first involves escalation along the same access range or similar users; the second involves escalation vertically to an account with higher privileges/access rights.