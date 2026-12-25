# The Internet vs The World Wide Web — Notes

The internet and the World Wide Web are not interchangeable. Despite often being used
that way, the **internet** is the infrastructure, the backbone of various network services
and protocols, while the **web** is just one of the services running on the internet.

The web is the combination of three technologies: **URLs, HTML, and HTTP.**

The internet operates on a **client-server model**: the client makes a request to the
server, the server processes it and returns a response. It's important to remember that
the information the server sends to the client is a **copy** of the information.

## How does this work?

To locate resources on the net, we use the **Domain Name System (DNS)**. It converts
user-friendly website names into the IP addresses that devices use to locate each other
on the internet.

A domain is broken into parts, and the highest-level, final portion (the **top-level
domain**) carries a lot of information, it can indicate the type of website, a
geographical location, or the industry it targets.

When resolving a domain name, the query first goes to a **recursive resolver**. It checks
its cache, and if the answer isn't there, it works down the hierarchy:
1. It asks a **root name server**, which points it to the right TLD server.
2. It asks the **TLD name server** (e.g. the `.com` server), which points it to the domain's authoritative server.
3. It asks the **authoritative name server**, which holds the actual IP address.

## HTTP and HTTPS

HTTP served the internet for a long time, and once paired with TLS (formerly SSL), it
became **HTTPS**. It's important to remember that **SSL has been retired and TLS is the
active industry standard**, though some people still use the names interchangeably.

What makes TLS better is that it uses modern **AEAD ciphers** and runs faster.

## HTTP methods

An HTTP request is made up of the **URL, method, headers, and request body.** HTTP methods
tell the server what task the user wants performed. The most common are **GET** and
**POST**, but there are others. Some methods also give the server more information on how
to process the request.

The server then sends back an **HTTP response** containing the status of the requested
resource, information about the server, and optionally, the requested resource itself.
