## Solving ``pkgDownload Error 8``
### Option 1: Downlaod ``InstallAssistant.pkg`` using terminal
```shell
# Step 1: Navigate to the root of your disk
cd /Volumes/Macintosh HD

# Step 2: Create a folder to download installation files
mkdir private/tmp

# Step 3: Copy installation package to the directory that just created
cp -R /Install/macOS monterey.app private/tmp

# Step 4: Navigate to the directory and create SharedSupport folder
cd private/tmp
mkdir Contents/SharedSupport

# Step 5: Download macOS install suite (Here we have Ventura for example)
curl -L -o Contents/SharedSupport/SharedSupport.dmg https://swcdn.apple.com/content/downloads/26/15/032-48342-A_OG2YEE7OSX/8sd3qpy79cimb7cjiy47cytps0gm7m0z5l/InstallAssistant.pkg

# Step 6: Navigate back to installation path
cd /Volumes/Macintosh HD/private/tmp

# Step 7: Run macOS installer
./Contents/MacOS/InstallAssistant_springboard
```

### Option 2 Make sure your date is set correctly
```shell
date [Month][DD][HH][Minute][YY]
```

### Option 3 Check if RAM is borken
Use [memtest86+](https://www.memtest86.com/) to make sure RAM is fine