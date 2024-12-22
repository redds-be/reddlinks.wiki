This page explains how to use the REST API of an instance.

First, you need to use an HTTP client capable of using posting JSON.

We are going to use `curl` as the example HTTP client example and `ls.redds.be` as the target instance.

Here is the least you have to do to get a link shortened:

```console
$ curl -X POST https://ls.redds.be -H 'Content-Type: application/json' -d '{"url":"http://example.com"}'
```

The output is going to look like that:

```json
{"shortenedLink":"ls.redds.be/c6MlDU","expireAt":"19 Jun 24 12:49 UTC","url":"http://example.com"}
```

>Note: The protocol is omitted in the shortened link to make it look shorter

Let's test all of the capabilities :

First, we are going to customize the length of the auto-generated shortened link:

```console
$ curl -X POST https://ls.redds.be -H 'Content-Type: application/json' -d '{"url":"http://example.com","length":12}'
```

The output is going to look like that:

```json
{"shortenedLink":"ls.redds.be/hj54SX-pWnA_","expireAt":"19 Jun 24 12:50 UTC","url":"http://example.com"}
```

We can also customize the shortened link directly:

```console
$ curl -X POST https://ls.redds.be -H 'Content-Type: application/json' -d '{"url":"http://example.com","customPath":"customized"}'
```

The output is going to look like that:

```json
{"shortenedLink":"ls.redds.be/customized","expireAt":"19 Jun 24 12:51 UTC","url":"http://example.com"}
```

You can see that in all of those examples, there is an expiration date and time after which the link will be deleted. What if you want to keep the link for a longer or shorter period of time?

You can set a number of days, hours, minutes and seconds after which the link will expire:

```console
$ curl -X POST https://ls.redds.be -H 'Content-Type: application/json' -d '{"url":"http://example.com","expireAfter":"1d"}'
```

The output is going to look like that:

```json
{"shortenedLink":"ls.redds.be/c6MlDU","expireAt":"18 Jun 24 12:52 UTC","url":"http://example.com"}
```

You can see that the expiration time and date has been set for a day from the exact time at which the request was made (UTC), in this case on 2024-06-17. The format for this parameter goes like this: "3d5h34m54s" = 3 days, 5 hours, 34 minutes and 54 seconds from now.

If you want to keep a shortened link private, you can protect if with a password like this:

```console
$ curl -X POST https://ls.redds.be -H 'Content-Type: application/json' -d '{"url":"http://example.com","password":"secret"}'
```

The output is going to look like that:

```json
{"shortenedLink":"ls.redds.be/ag4vb~","password":"secret","expireAt":"19 Jun 24 12:53 UTC","url":"http://example.com"}
```

Now, if we try to access it without giving a password, we are going to be denied access with a page asking for the password. You can provide the password along with request to access the protect link:

```console
$ curl -X GET https://ls.redds.be/ag4vb~ -H 'Content-Type: application/json' -d '{"password":"secret"}'
```

The Available parameters for link shortening are:

- "url": "URL". A valid URL
- "length": "Number". A number for an auto-generated short path, defaults to a pre-configure length. **Optional**
- "customPath": "Path". A custom path to access the shortened link instead of an auto-generated one **Optional**
- "expireAfter": "1d1h1m1s". 1d = 1 day; 1h = 1 hour; 1m = 1 minute; 1s = 1 second; the format should be entered from greater (1d) to lesser (1s). Defaults to a pre-configured time. Example : "3d5h34m54s" = 3 days, 5 hours, 34 minutes and 54 seconds from now. **Optional**
- "password": "Password". A password to protect the shortened link with. **Optional**
