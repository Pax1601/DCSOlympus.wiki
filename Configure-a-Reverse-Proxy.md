> Big thanks to _@ozdeadmeat_ for putting this together.

## Configure the reverse proxy

Hi everyone, this is how you configure olympus to work through a DNS aggregator service like cloudflare and a reverse proxy. This guide assumes that you have correctly configured an internet addressable domain with cloudflare and have a working reverse proxy. Here is an Overview of what we will be trying to achieve here with this guide.

![image](https://github.com/Pax1601/DCSOlympus/assets/66554898/cbbbc142-0bfa-42bd-b4c3-f97373d09081)

Firstly we will create a new Proxy Host for the external domain name we want to use. For my example I will be using olympus.ozdeadmeat.com. we then point it to the internal IP address of our Olympus/DCS server.

![image](https://github.com/Pax1601/DCSOlympus/assets/66554898/d9957009-95b3-4c52-ad2c-9b963439bb98)

Then move to custom locations and enter the following

![image](https://github.com/Pax1601/DCSOlympus/assets/66554898/8aedb9ad-265e-41f4-8a5e-9708a99a1c2d)

Then go to SSL and select your SSL that you want to use for your website. and then enable the Force SSL, HTTP/2, HSTS Enabled, HSTS subdomains. then hit save.

You should now be able to browse to your external domain name and have it encrypt traffic.

## Edit bundle.js

You will need to modify the setAddress() function in the <DCS.profile>\Mods\services\Olympus\client\pulbic\javascripts\bundle.js

as of `1.0.3` it is on line 26377

Check the setAddress function to the following code:

```
setAddress(address, port) {
  __classPrivateFieldSet(this, _ServerManager_REST_ADDRESS, `https://${address}/olympus`, "f");
  console.log(`Setting REST address to ${__classPrivateFieldGet(this, _ServerManager_REST_ADDRESS, "f")}`);
}
```
## Apache2 reverse proxy configuration (if required)

> Thanks to _@deuxyeux_ for this solution

```
<VirtualHost *:80>
        ServerName olympus.squad.tld
        ServerAdmin info@squad.tld
        ProxyPreserveHost   On
        RewriteEngine       On

        RewriteRule         ^/olympus/(.*) http://192.168.0.1:3001/olympus/$1 [P,L]
        ProxyPassReverse    /olympus/      http://192.168.0.1:3001/olympus
        RewriteRule         ^/(.*)      http://192.168.0.1:3000/$1 [P,L]
        ProxyPassReverse    /           http://192.168.0.1:3000
</VirtualHost>
```
