Welcome to the WebBooks wiki!

You can find most information in the readme. If you want to use this plugin as API you've come to the right place!

Here's some API docs (no fancy stuff):

## WebBooks.java

`public static void loadUrl(String url, Player player, WebsiteReadyConsumer callback)`<br>
Start a async executor download the website from url, posting additional data for player to the web-server.<br>
When done parding the functional-callback is executed, containing the Website-object (see below)<br>
In case your callback manipulated the wolrd it should do so by reating a **sync** executor<br>
**param** *url* the url to download<br>
**param** *player* the player to collect data from for the web-server<br>
**param** *callback* functional callback to be executed on success

`public static Website parseHtml(String html, String baseURL, Player player)`<br>
Parse a html string as website with baseURL to complete links<br>
**param** *html* the html to parse<br>
**param** *baseURL* the base url to complete links with<br>
**param** *player* currently unused<br>
**return** the Website-object for this html

## Website.java
`public String getUrl()`<br>
Get the url this website was requested from<br>
**return** the request url

`public int getResponseCode()`<br>
Get the response code from the web-server, 200 usually means everything's ok<br>
**return** the response-code

`public Map<String, String> getResponseHeaders()`<br>
Get all response headers, in case your web-application sends additional headers or idk<br>
**return** a map containing the key-value mapping for the received headers

`public Text getTitle()`<br>
Gets the page title as returned in the &lt;head&gt;&lt;title&gt;-Tag<br>
**return** the page title

`public Collection<Text> getPages()`<br>
All declared pages on this website, where pages are children of the first &lt;ul&gt; element with class book.<br>
The JavaScript equivalent for selecting Pages would be `document.querySelector("ul.book").children();`
**return** A collection of Text, each representing a page. */

`public void displayBook(Player player)`<br>
Show this website to a player wrapped in a bookview.<br>
**param** *player* the player to show this website to

`public void displayChat(MessageReceiver receiver)`<br>
Show this website to a player presented by the chat paginator.<br>
**param** *receiver* who ever is supposed to read the website

`public ItemStack save()`<br>
Turns this website object into a signed book that can be opened over and over again, without<br>
any delay and no matter if the source website is available... how usefull :D<br>
**return** An ItemStack containing 1 Book with all pages
