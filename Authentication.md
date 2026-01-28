# Authentication

MVNFOManager has built-in support for two streaming services - YouTube Music and Apple Music. It also supports authentication for both services, however it's important to note that it is **not** required to authenticate YouTube Music requests.

## Apple Music
Authentication is **required** to use Apple Music with the application

### Media User Token
You'll be prompted to provide an Apple Music token when you start the app

<img width="300" alt="Apple Music Token Prompt" src="https://github.com/user-attachments/assets/540aacbb-10aa-4c06-97b9-b4bb90a5e404"/>

Go to your web browser and login to Apple Music. Once on the main page, open your DevTools by pressing F12

This will differ from browser to browser, but you'll see a 'Storage' tab that stores cookies and other locally stored data. Select this tab

<img width="800" alt="Firefox Devtools Window" src="https://github.com/user-attachments/assets/5635020a-5397-43e3-9601-22e703e7eddb" />

There will be a filter box - search for the keyword 'token' and you will see a 'media-user-token' attribute. Copy the _value_ of this item.
<img width="628" height="72" alt="image" src="https://github.com/user-attachments/assets/8c5d7d93-4040-4912-b302-5a6bfce2b24b" />

This is the token that you provide to MVNFOManager - simply paste it into the initial box and Submit.


### Widevine Device Files
Given that Apple Music is protected by Widevine L3, it is necessary to provide valid device files so that MVNFOEditor can decrypt the downloaded files.
The required files are
- device_client_id_blob (otherwise known as client_id.bin)
- device_private_key (otherwise known as private_key.pem)

I cannot provide a guide on how to obtain these files, however if you have an Android Device you can use a tool like [wvdumper](https://github.com/wvdumper/dumper) to pull them from your local device. Theoretically, you could probably also use this on an Android Emulator via Android Studio too... but who knows!
