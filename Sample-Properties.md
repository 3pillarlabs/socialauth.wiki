oauth_consumer.properties
==========================
Please place this file in your classpath after configuring the keys and secrets 

```
#google
www.google.com.consumer_key = opensource.brickred.com
www.google.com.consumer_secret = YC06FqhmCLWvtBg/O4W/aJfj

#you can set custom permission by using custom_permissions with provider prefix.
#www.google.com.custom_permissions = http://www.google.com/m8/feeds/,http://picasaweb.google.com/data/

#you can set OAuth endpoint (RequestToken URL, Authorization URL and AccessToken URL) if required or need
#to pass extra parameter
#www.google.com.request_token_url
#www.google.com.authentication_url
#www.google.com.access_token_url

#New registration on google will always provide OAuth2 keys which is supported by GooglePlus provider
#google plus
googleapis.com.consumer_key = XXXXXXX
googleapis.com.consumer_secret = XXXXXXXX


#yahoo 
api.login.yahoo.com.consumer_key = dj0yJmk9VTdaSUVTU3RrWlRzJmQ9WVdrOWNtSjZNMFpITm1VbWNHbzlNQS0tJnM9Y29uc3VtZXJzZWNyZXQmeD1iMA--
api.login.yahoo.com.consumer_secret = 1db3d0b897dac60e151aa9e2499fcb2a6b474546

#twitter
twitter.com.consumer_key = E3hm7J9IQbWLijpiQG7W8Q
twitter.com.consumer_secret = SGKNuXyybt0iDdgsuzVbFHOaemV7V6pr0wKwbaT2MH0

#facebook
graph.facebook.com.consumer_key =       152190004803645
graph.facebook.com.consumer_secret = 64c94bd02180b0ade85889b44b2ba7c4
#you can set custom permission by using custom_permissions with provider prefix.
#graph.facebook.com.custom_permissions = publish_stream,email,user_birthday,user_location,offline_access

#hotmail
consent.live.com.consumer_key = 000000004403D60E
consent.live.com.consumer_secret = cYqlii67pTvgPD4pdB7NUVC7L4MIHCcs

#Same keys will work for Linkedin OAuth2 provider
#LinkedIn
api.linkedin.com.consumer_key = 9-mmqg28fpMocVuAg87exH-RXKs70yms52GSFIqkZN25S3m96kdPGBbuSxdSBIyL
api.linkedin.com.consumer_secret = e6NBqhDYE1fX17RwYGW5vMp25Cvh7Sbw9t-zMYTIW_T5LytY5OwJ12snh_YftgE4

#MySpace
api.myspace.com.consumer_key = 29db395f5ee8426bb90b1db65c91c956
api.myspace.com.consumer_secret = 0fdccc829c474e42867e16b68cda37a4c4b7b08eda574fe6a959943e3e9be709

#FourSquare
foursquare.com.consumer_key = JQKEM1PHWFW4YF2YPEQBRRESXE3SBGNCYJWWDTZKF3IZNJ3V
foursquare.com.consumer_secret = 4IILLDFDVPP2LC554S4KXKETQNTDKPDSEVCKVHA2QEHKYBEQ

#Yammer
www.yammer.com.consumer_key=5zyIkp12TrkulSRbSegQ
www.yammer.com.consumer_secret=zUcCB9kqWhI1IiTAJbl9QdG2AWcUJMDWp3Qyv5VJJw

#Please use your own keys for mendeley
#Mendeley
#api.mendeley.com.consumer_key=
#api.mendeley.com.consumer_secret=

#Salesforce
login.salesforce.com.consumer_key = 3MVG9Y6d_Btp4xp4yFMR0tPSndkAVu4OBejuYcL2iGFC68tA49PknWKX20XdPl5s1iwWldyuAbSINWHbB2Jcu
login.salesforce.com.consumer_secret = 1993703471433041656

#Instagram
api.instagram.com.consumer_key=f1e23002a9da49f696d439368624c9fc
api.instagram.com.consumer_secret=f274614621f64d498cb3458b3736827a

#Flickr
www.flickr.com.consumer_key=942a1a394b866a30dc9b4ad8db5cb8f8
www.flickr.com.consumer_secret=f90c5bee8a8de964

#GITHub
api.github.com.consumer_key=4ffc69764a59dd3ce347
api.github.com.consumer_secret=dc62937c1d7bb9ce30cb654a26d4a575858f5e1f

#Implementations
#you can provide your custom provider here e.g 'myprovider' is your provider id 
#and 'org.brickred.socialauth.provider.GoogleImpl' is your provider implementation. 
#provider id should be prefixed here with 'socialauth.'
#socialauth.myprovider = org.brickred.socialauth.provider.GoogleImpl

#If you want to set proxy for internal http calls, so you can set in following way
#proxy.host=YOUR HOST NAME(e.g. 127.0.0.1)
#proxy.port=PORT(e.g.8888)

#If you want to set connection timeout, you can set in following way
#http.connectionTimeOut = TIMEOUT(e.g. 5000)
```