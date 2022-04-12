# TupleCoin

This is a ```web``` challenge.

## TupleCoin Summary

Navigating to the webpages robots.txt file, the relative address to the backup of the websites server code is listed here. Using the apps/bkups address downloads the python code complete with api calls and objects for transactions. Each verified transaction comes with a SHA-256 hash of the to account, from account, and tuco coin amount concatenated together in that order. TuCo's account number is the first nine digits of pi. Using [Burp Suite](https://portswigger.net/burp/communitydownload)'s Proxy tool called Intercept to modify outgoing HTTP calls, create a call to move tuco from account number 31415926, to account number 5, and number of tuco to move as 11. Then a Post /api/transaction/commit request will attempt to be sent to the server, but we will change the from account to 314159265, to account to be 1, and the amount to be 1. The response will have the flag.

## TupleCoin Walkthrough 


When navigating through the web page to find clues, one was found in the Bug Bounty tab. This tab stated TuCo had a bug bounty for anyone who can use TuCo's account to send themselves money, the reward for completing this bug bounty is the flag. The clue lies on this page as well, where it is emphasized that TuCo _hates_ robots. In the webpage's robots.txt file, the relative address to the backup of the websites server code is listed here. 

Using the apps/bkups address downloads the python code complete with api calls and objects for transactions. Each verified transaction comes with a SHA-256 hash of the to account, from account, and tuco coin amount concatenated together in that order. Then a call to commit is performed and the hash is recalculated and compared to the hash stored in the transaction to check for HTTP tampering.

This is the exploit. If a string can be generated that is identical to the string that would be generated if the from account was TuCo's account number, then we would be able to spoof a verified transaction. 

Suppose we want to make an HTTP request from TuCo's account to ours, we would want our request to look like this: 

|Field | Value | Comment|
|-----------------------| -------------|------------------------|
|From account | 314159265 | TuCo's account |
|To account | 1 | Our account |
|Number of TuCo to send | 1 | |

With a string of: "31415926511"

The api call to certify only checks if the from account is equal to TuCo's account number of the first nine digits of pi. Thus the trick to obtain the correct hash is changing the bounad the desired numbers to the right one as follows:

|Field | Value | Comment|
|-----------------------| -------------|------------------------|
|From account | 31415926 | First 8 digits of pi|
|To account | 5 | 9th digit of pi|
|Number of TuCo to send | 11|


This would generate an identical hash as: 

From account = 314159265 (First 9 digits of pi)
To account = 1 (Our account number)
Number of TuCo to send = 1

The resulting string from both would be: "31415926511"

[Burp Suite](https://portswigger.net/burp/communitydownload)'s Proxy tool called Intercept is perfect for catching and modifying all outgoing HTTP Request, and is how we will deploy our exploit.

These steps in Burp Suite are as follows:

Call to obtain the correct hash

![](https://github.com/tcmullin/CTFWriteups/blob/main/images/TucoCoin%20Response.png)

Changed api/transaction/commit call 

![](https://github.com/tcmullin/CTFWriteups/blob/main/images/TucoCoin%20Response%20Changed.png)

The result will appear on the webpage as

![](https://github.com/tcmullin/CTFWriteups/blob/main/images/TucoDone.JPG)


