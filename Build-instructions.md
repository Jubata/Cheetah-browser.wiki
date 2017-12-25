Used [[Chromium build|https://chromium.googlesource.com/chromium/src/+/master/docs/android_build_instructions.md]] as a reference

### Install depot_tools
```
git clone https://chromium.googlesource.com/chromium/tools/depot_tools.git
export PATH="$PATH:/path/to/depot_tools"
```
### Get the code
1. Make directory for the project  
`mkdir cheetah-browser && cd cheetah-browser`  
2. Generate .gclient file  
`gclient config --name src https://github.com/Jubata/Cheetah-browser.git`  
3. Tell gclient we want android dependecies  
`echo target_os = [\'android\'] >> .gclient`  
4. Run gclient sync to fetch Cheetah-browser source code and dependencies  
```
gclient sync
cd src
```
### Install additional build dependencies  
`build/install-build-deps-android.sh`  
### Run the hooks  
`gclient runhooks`  
### Setting up the build  
```
mkdir out/Release
touch out/Release/args.gn  
cat << EOF > out/Release/args.gn
target_os = "android"
target_cpu = "arm" # (default)
s_debug = false
is_component_build = false
is_clang = true
symbol_level = 1
proprietary_codecs = true
ffmpeg_branding = "Chrome"
is_java_debug = false
is_official_build = true
use_jumbo_build = true
EOF
```
### Build Cheetah-browser
```
gn gen out/Release
ninja -C out/Release chrome_public_apk
```