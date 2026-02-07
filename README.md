What GoPhish Is
GoPhish is an open-source phishing simulation framework

Downloading & Running GoPhish
  gophish-v0.12.1-windows-64bit.zip

  1. gophish.exe → Main server
  2. config.json → Configuration
  3. static/ → templates, images
  4. templates/ → HTML email templates
  5. landing pages/ → HTML phishing pages

cmd:
    gophish.exe

admin server @https://127.0.0.1:3333
phish server @http://0.0.0.0:80

please login with:
  Username: admin
  Password: <random-generated>

config:
  "admin_server": {
    "listen_url": "127.0.0.1:3333", 
    "use_tls": true
 },
 "phish_server": {
   "listen_url": "0.0.0.0:80"
   "use_tls": false
}

    admin server requires TLS(HTTPS)
    admin server requires NO TLS

