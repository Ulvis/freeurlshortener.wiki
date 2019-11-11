[Free URL Shortener API](http://ulvis.net)
Shortener at [ulvis.net](http://ulvis.net) is a service that takes long URLs and squeezes them into fewer characters to make a link that is easier to share, tweet, or email to friends. Users can create these short links through the web interface at [ulvis.net](http://ulvis.net) , or they can programatically create them through the URL Shortener API. 
Simple API
GET requests: [http://ulvis.net/api.php?url=YOUR-LONG-URL&custom=YOUR-CUSTOM-NAME](http://ulvis.net/api.php?url=YOUR-LONG-URL&custom=YOUR-CUSTOM-NAME)
[http://ulvis.net/P](http://ulvis.net/P)        


Write API Endpoints:
GET requests: [http://ulvis.net/API/write/get](http://ulvis.net/API/write/get)
POST requets: [http://ulvis.net/api/write/post](http://ulvis.net/api/write/post)

Variables:

You can pass up to 8 variables to control the response or your application.
url: The url you want to shrink. required.
custom: Custom name. optional.
type: Response type (json|xml). optional, default: json.
private: Set url to private (not listed). optional
password: Set url password. optional (max 10 chars)
uses: Number of uses for the url. optional
expire: date in format MM/DD/YYYY to expire url. optional
via: Adds a signature to track your application. optional
Example:

[http://ulvis.net/API/write/get?url=http://youtube.com&custom=mycustomname&type=xml](http://ulvis.net/API/write/get?url=http://youtube.com&custom=mycustomname&type=xml)
XML Response example:

    <response>
        <success>1</success>
            <data>
                <id>mycustomname</id>
                <url>[http://ulvis.net/mycustomname](http://ulvis.net/mycustomname)</url>
                <full>http://youtube.com</full>
                <hits>0</hits>
                <status>custom_new</status>
                <via>api</via>
                <date>1330715001</date>
                <last>1330719941</last>
            </data>
    </response>
        


Read API Endpoints:
GET requests: [http://ulvis.net/API/read/get](http://ulvis.net/API/read/get)
POST requets: [http://ulvis.net/api/read/post](http://ulvis.net/api/read/post)
Variables:

You can pass up to three variables to control the response or your application.
id: ID of the url you want to access. required.
password: password for url (if protected). optional.
type: Response type (json|xml). optional, 
default: json.
Example:
[http://ulvis.net/API/read/get?id=P&password=0000&type=json](http://ulvis.net/API/read/get?id=P&password=0000&type=json)
json Response :
`{"success":true,"data":{"id":"P","uses":"","hits":"54","ads":"1","url":"http:\/\/ulvis.net\/P","full":"https:\/\/storage.kanzaki.ru\/","created":1551005563,"expire":"","last":1573473205}}`

[http://ulvis.net/API/read/get?id=P&password=0000&type=xml](http://ulvis.net/API/read/get?id=P&password=0000&type=xml)
XML Response example:

    <response>
        <success>1</success>
            <data>
                <id>P</id>
                <hits>101</hits>
                <ads>1</ads>
                <hits>0</hits>
                <full>http://google.com</full>
                <created>1334239095</created>
                <last>1334241124</last>
            </data>
    </response>
        
Tags:
success: (true|false) for request success.
data:
id: Unique identifier of url.
url: Shortened url.
full: Full url before shortened.
uses: Clicks left to inactivate url.
hits: Number of hits to the link.
ads: Indicate if url use ads.
date: Timestamp where the url was make.
last: Timestamp for the las click.
last: Timestamp to inactivate link.


XML Error example:

    <response>
        <success>0</success>
            <error>
                <code>0</code>
                <msg>domain not allowed</msg>
            </error>
    </response>
        


Tags:
success: (true|false) for request success.
error:
code: Error code: 0, 1 and 2.
url: Error msg.
[Shrinky - Free URL Shortener Script - Open Source](https://google.com/search?q=Shrinky+Free+URL+Shortener+Script)