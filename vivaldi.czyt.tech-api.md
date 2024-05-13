I provide an api endpoint to get vivaldi versions in api:

## Get download urls
### Get all platforms
```
GET https://vivaldi.czyt.tech/api/dist_urls
```
response
```json
[{"platform":"win32","url":"https://downloads.vivaldi.com/stable/Vivaldi.6.7.3329.27.exe","url_mirror":"https://hole.czyt.tech/magic/https/downloads.vivaldi.com/stable/Vivaldi.6.7.3329.27.exe"},{"platform":"win64","url":"https://downloads.vivaldi.com/stable/Vivaldi.6.7.3329.27.x64.exe","url_mirror":"https://hole.czyt.tech/magic/https/downloads.vivaldi.com/stable/Vivaldi.6.7.3329.27.x64.exe"},{"platform":"mac","url":"https://downloads.vivaldi.com/stable/Vivaldi.6.7.3329.27.universal.dmg","url_mirror":"https://hole.czyt.tech/magic/https/downloads.vivaldi.com/stable/Vivaldi.6.7.3329.27.universal.dmg"},{"platform":"deb64","url":"https://downloads.vivaldi.com/stable/vivaldi-stable_6.7.3329.27-1_amd64.deb","url_mirror":"https://hole.czyt.tech/magic/https/downloads.vivaldi.com/stable/vivaldi-stable_6.7.3329.27-1_amd64.deb"},{"platform":"rpm64","url":"https://downloads.vivaldi.com/stable/vivaldi-stable-6.7.3329.27-1.x86_64.rpm","url_mirror":"https://hole.czyt.tech/magic/https/downloads.vivaldi.com/stable/vivaldi-stable-6.7.3329.27-1.x86_64.rpm"},{"platform":"arm32","url":"https://downloads.vivaldi.com/stable/vivaldi-stable_6.7.3329.27-1_armhf.deb","url_mirror":"https://hole.czyt.tech/magic/https/downloads.vivaldi.com/stable/vivaldi-stable_6.7.3329.27-1_armhf.deb"},{"platform":"arm64","url":"https://downloads.vivaldi.com/stable/vivaldi-stable_6.7.3329.27-1_arm64.deb","url_mirror":"https://hole.czyt.tech/magic/https/downloads.vivaldi.com/stable/vivaldi-stable_6.7.3329.27-1_arm64.deb"},{"platform":"arm32_rpm","url":"https://downloads.vivaldi.com/stable/vivaldi-stable-6.7.3329.27-1.armv7hl.rpm","url_mirror":"https://hole.czyt.tech/magic/https/downloads.vivaldi.com/stable/vivaldi-stable-6.7.3329.27-1.armv7hl.rpm"},{"platform":"arm64_rpm","url":"https://downloads.vivaldi.com/stable/vivaldi-stable-6.7.3329.27-1.aarch64.rpm","url_mirror":"https://hole.czyt.tech/magic/https/downloads.vivaldi.com/stable/vivaldi-stable-6.7.3329.27-1.aarch64.rpm"},{"platform":"android","url":"https://downloads.vivaldi.com/stable/Vivaldi.6.7.3335.68_armeabi-v7a.apk","url_mirror":"https://hole.czyt.tech/magic/https/downloads.vivaldi.com/stable/Vivaldi.6.7.3335.68_armeabi-v7a.apk"},{"platform":"android_arm64","url":"https://downloads.vivaldi.com/stable/Vivaldi.6.7.3335.68_arm64-v8a.apk","url_mirror":"https://hole.czyt.tech/magic/https/downloads.vivaldi.com/stable/Vivaldi.6.7.3335.68_arm64-v8a.apk"},{"platform":"android_intel64","url":"https://downloads.vivaldi.com/stable/Vivaldi.6.7.3335.68_x86-64.apk","url_mirror":"https://hole.czyt.tech/magic/https/downloads.vivaldi.com/stable/Vivaldi.6.7.3335.68_x86-64.apk"}]
```
### Get specify platforms
you can also pass `platforms`query string to get specify platforms dist urls,muti platform should join by `,`.such as 
 ```
 https://vivaldi.czyt.tech/api/dist_urls?platforms=win32,win64
```
response
```
[{"platform":"win32","url":"https://downloads.vivaldi.com/stable/Vivaldi.6.7.3329.27.exe","url_mirror":"https://hole.czyt.tech/magic/https/downloads.vivaldi.com/stable/Vivaldi.6.7.3329.27.exe"},{"platform":"win64","url":"https://downloads.vivaldi.com/stable/Vivaldi.6.7.3329.27.x64.exe","url_mirror":"https://hole.czyt.tech/magic/https/downloads.vivaldi.com/stable/Vivaldi.6.7.3329.27.x64.exe"}]
```
## All supported platforms
```
GET https://vivaldi.czyt.tech/api/dist_platforms
```
response
```json
["win32","win64","mac","deb64","rpm64","arm32","arm64","arm32_rpm","arm64_rpm","android","android_arm64","android_intel64"]
```
## Get All version info
```
GET https://vivaldi.czyt.tech/api/vivaldi_versions
```
response
``` json
{"vivaldi_version_number":"6.7.3329.27","vivaldi_version_number_android":"6.7.3335.68","vivaldi_version_number_ios":"6.7.3335.57"}
```