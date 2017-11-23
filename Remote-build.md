Suggest you have remote build server. Here is the instructions to organize remote build and target apk sync.
1. Make the same repositories on client and server.
2. Customize the following scripts with your addresses and paths 
3. Copy client_build.sh to client src folder.
4. Copy server_build.sh to server src folder.

**client_build.sh**
```
set -o xtrace
set -e
SERVER=<addr>
SERVER_PORT=<port>
COMMIT=`git rev-parse HEAD`
git diff | gzip| ssh $SERVER -p $SERVER_PORT "~/work/chromium/src/server_build.sh ${COMMIT}"
#git diff | gzip| ssh $SERVER -p $SERVER_PORT "cd ~/work/chromium/src && git checkout . && git checkout ${COMMIT} && unzip >~/work/chromium/changes.diff && ~/work/chromium/server_build.sh"
echo ok
exit 0
scp -P $SERVER_PORT $SERVER:~/work/chromium/out/Release/ChromePublic.apk.delta ChromePublic.apk.delta
cp ChromePublic.apk ChromePublic.apk_
xdelta patch ChromePublic.apk_ ChromePublic.apk.delta ChromePublic.apk
```

**server_build.sh**
```
#!/bin/sh
gunzip > "$(dirname "$0")/changes.diff"

PATH=$PATH:~/depot_tools

set -o xtrace
set -e
cd "$(dirname "$0")"

git checkout .
git checkout $1
git apply changes.diff

TARGET_FILE=ChromePublic.apk
BUILD_DIR=out/Release/apks
cp $BUILD_DIR/$TARGET_FILE $BUILD_DIR/${TARGET_FILE}_
ninja -C out/Release chrome_public_apk
xdelta delta $BUILD_DIR/${TARGET_FILE}_ $BUILD_DIR/${TARGET_FILE} $BUILD_DIR/${TARGET_FILE}.delta
```