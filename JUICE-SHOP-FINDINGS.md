
### FINDINGS

#### Infrastructure  
* Uses JWT, which encodes user information within
* The Users table has 13 columns
* SEED PHRASE --> purpose betray marriage blame crunch monitor spin slide donate sport lift clutch


#### **USERS**  
`admin@juice-sh.op` {  
review under 'apple juice' and 'eggfruit juice';  
}


`bender@juice-sh.op` {  
review under 'banana juice', mentioned that 'Fry' liked it;  
review under 'king of the hill facemask';  
review under 'holo sticker', impression: "Planet Express ship's bumper!"?  
}


`stan@juice-sh.op` {  
review under stan, impression: narcist?;  
}


`uvogin@juice-sh.op` {  
review under 'carrot juice', impression: compalined about the horrible security, probably because of improper input sanitation;  
review under 'king of the hill facemask';  
review under 'Orange Juice', impression: sent a warning about the firewall being lackluster;  
}


`jim@juice-sh.op` {  
review under 'green smoothie', impression: mentioned Replicator--star trek fan?;  
review under 'holo sticker', impression: "spacy on Bones' new tricorder!"?;  
review under 'velcro patch', impression: definitely a star trek fan;  



`mc.safesearch@juice-sh.op` {  
review under 'permafrost edition', impression: a fan of Frozen?;  
review under 'holo sticker';  
review under 'temp. tattoos';  
review under 'velcro patch', impression: knows someone named Bobby who has a coat;  
review under 'snakes and ladders';  
}

`accountant@juice-sh.op` {  
review under 'juice shop card';  
}

`bjoern@owasp.org` {  
rev under 'holo sticker';  
}

`morty@juice-sh.op` {  
review under 'snakes and ladders';  
review under 'pwning juiceshop', impression: watches interdimensional cable?;  
}





**Created account(s)**:  
`test1234@test.com` : G7#UhwRhf3S,R$r

Issues:  
admin account being used publicly in reviews


## **Errors**
#### Uploading a webshell:  
```
 	at /var/lib/juice-shop/build/routes/profileImageFileUpload.js:52:18     
 	at process.processTicksAndRejections (node:internal/process/task_queues:103:5)
```


#### Accessing files in the ftp directory (not .md or .pdf):
```
403 Error: Only .md and .pdf files are allowed!

       at verify (/var/lib/juice-shop/build/routes/fileServer.js:59:18)
       at /var/lib/juice-shop/build/routes/fileServer.js:43:13
       at Layer.handle [as handle_request] (/var/lib/juice-shop/node_modules/express/lib/router/layer.js:95:5)
       at trim_prefix (/var/lib/juice-shop/node_modules/express/lib/router/index.js:328:13)
       at /var/lib/juice-shop/node_modules/express/lib/router/index.js:286:9
       at param (/var/lib/juice-shop/node_modules/express/lib/router/index.js:365:14)
       at param (/var/lib/juice-shop/node_modules/express/lib/router/index.js:376:14)
       at Function.process_params (/var/lib/juice-shop/node_modules/express/lib/router/index.js:421:3)
       at next (/var/lib/juice-shop/node_modules/express/lib/router/index.js:280:10)
       at /var/lib/juice-shop/node_modules/serve-index/index.js:149:39
       at FSReqCallback.oncomplete (node:fs:197:5)
```



#### Inserting special character (") into the password field when checking for sqli:
```
   "message": "Expected ',' or '}' after property value in JSON at position 38 (line 1 column 39)",
    "stack": "SyntaxError: Expected ',' or '}' after property value in JSON at position 38 (line 1 column 39)\n    at JSON.parse (<anonymous>)\n    at jsonParser (/var/lib/juice-shop/build/server.js:315:33)\n    at Layer.handle [as handle_request] (/var/lib/juice-shop/node_modules/express/lib/router/layer.js:95:5)\n    at trim_prefix (/var/lib/juice-shop/node_modules/express/lib/router/index.js:328:13)\n    at /var/lib/juice-shop/node_modules/express/lib/router/index.js:286:9\n    at Function.process_params (/var/lib/juice-shop/node_modules/express/lib/router/index.js:346:12)\n    at next (/var/lib/juice-shop/node_modules/express/lib/router/index.js:280:10)\n    at /var/lib/juice-shop/node_modules/body-parser/lib/read.js:137:5\n    at AsyncResource.runInAsyncScope (node:async_hooks:214:14)\n    at invokeCallback (/var/lib/juice-shop/node_modules/raw-body/index.js:238:16)\n    at done (/var/lib/juice-shop/node_modules/raw-body/index.js:227:7)\n    at IncomingMessage.onEnd (/var/lib/juice-shop/node_modules/raw-body/index.js:287:7)\n    at IncomingMessage.emit (node:events:519:28)\n    at endReadableNT (node:internal/streams/readable:1698:12)\n    at process.processTicksAndRejections (node:internal/process/task_queues:89:21)"
  }
```
   
 
 
#### Sqlite error whilst inserting special characters (' #):
```
 "error": {
    "message": "SQLITE_ERROR: unrecognized token: \"#\"",
    "stack": "Error\n    at Database.<anonymous> (/var/lib/juice-shop/node_modules/sequelize/lib/dialects/sqlite/query.js:185:27)\n    at /var/lib/juice-shop/node_modules/sequelize/lib/dialects/sqlite/query.js:183:50\n    at new Promise (<anonymous>)\n    at Query.run (/var/lib/juice-shop/node_modules/sequelize/lib/dialects/sqlite/query.js:183:12)\n    at /var/lib/juice-shop/node_modules/sequelize/lib/sequelize.js:315:28\n    at process.processTicksAndRejections (node:internal/process/task_queues:103:5)",
    "name": "SequelizeDatabaseError",
    "parent": {
      "errno": 1,
      "code": "SQLITE_ERROR",
      "sql": "SELECT * FROM Users WHERE email = ''#' AND password = 'd41d8cd98f00b204e9800998ecf8427e' AND deletedAt IS NULL"
    },
    "original": {
      "errno": 1,
      "code": "SQLITE_ERROR",
      "sql": "SELECT * FROM Users WHERE email = ''#' AND password = 'd41d8cd98f00b204e9800998ecf8427e' AND deletedAt IS NULL"
    },
    "sql": "SELECT * FROM Users WHERE email = ''#' AND password = 'd41d8cd98f00b204e9800998ecf8427e' AND deletedAt IS NULL",
    "parameters": {}
  }
```



#### Using order by to get number of columns:
```
{
  "error": {
    "message": "SQLITE_ERROR: 1st ORDER BY term out of range - should be between 1 and 13",
    "stack": "Error\n    at Database.<anonymous> (/var/lib/juice-shop/node_modules/sequelize/lib/dialects/sqlite/query.js:185:27)\n    at /var/lib/juice-shop/node_modules/sequelize/lib/dialects/sqlite/query.js:183:50\n    at new Promise (<anonymous>)\n    at Query.run (/var/lib/juice-shop/node_modules/sequelize/lib/dialects/sqlite/query.js:183:12)\n    at /var/lib/juice-shop/node_modules/sequelize/lib/sequelize.js:315:28\n    at process.processTicksAndRejections (node:internal/process/task_queues:103:5)",
    "name": "SequelizeDatabaseError",
    "parent": {
      "errno": 1,
      "code": "SQLITE_ERROR",
      "sql": "SELECT * FROM Users WHERE email = 'bender@juice-sh.op' ORDER BY 14;--' AND password = 'd41d8cd98f00b204e9800998ecf8427e' AND deletedAt IS NULL"
    },
    "original": {
      "errno": 1,
      "code": "SQLITE_ERROR",
      "sql": "SELECT * FROM Users WHERE email = 'bender@juice-sh.op' ORDER BY 14;--' AND password = 'd41d8cd98f00b204e9800998ecf8427e' AND deletedAt IS NULL"
    },
    "sql": "SELECT * FROM Users WHERE email = 'bender@juice-sh.op' ORDER BY 14;--' AND password = 'd41d8cd98f00b204e9800998ecf8427e' AND deletedAt IS NULL",
    "parameters": {}
  }
}

{
  "error": {
    "message": "SQLITE_ERROR: near \"order\": syntax error",
    "stack": "Error: SQLITE_ERROR: near \"order\": syntax error",
    "errno": 1,
    "code": "SQLITE_ERROR",
    "sql": "SELECT * FROM Products WHERE ((name LIKE '%\"'order by 1%' OR description LIKE '%\"'order by 1%') AND deletedAt IS NULL) ORDER BY name"
  }
}
```



## Possible vulnerabilities:
- sqli: the search bar, the login field, the basket, username field in "User Profile" webpage, review pages for products, address creation field, adding new card page  
- xss: the customer feedback page  
- file upload (and possible file inclusion): complaint page, photo-wall, user profile,  
- llm vulnerabilities: support chat




### TO DO
- [ ] Try and spin up a JWT for a user using the encoded format and see if you would be able to access said users account.  
- [ ] Explore the contents of the FTP folder, majorly the quarantine folder  
- [ ] Delete token and see if the web app actually checks and validates it
- [ ] Investigate '#/jobs'





