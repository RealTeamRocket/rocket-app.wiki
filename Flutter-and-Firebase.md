## Install Firebase CLI
```bash
npm install -g firebase-tools
```
after installation run:
```bash
firebase login
```
This will prompt you to login to firebase.

## Setup Mobil App
first you need to install the flutterfire cli
```bash 
dart pub global activate flutterfire_cli
```
This will install the flutterfile_cli. Follow the steps the cli gives you.

After installing flutterfie cli you can run in the mobile_app directory:
```bash
flutterfire configure
```
In your mobile_app directory, FlutterFire CLI detects existing files related to Firebase configuration. Build your new config based on the existing files.