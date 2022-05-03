TODO

# Mosaic Installation and maintenance

## ofxAddons
Mosaic relies on quite a lot OpenFrameworks extensions which are called ofxAddons. To ensure compatibility, you can (optionally) use ofxAddonTool, which quickly provides an oversight of your local `addons` folder compared to the ones required for Mosaic. This tool can be useful to debug out-dated Mosaic installations or if you have Mosaic installed amongst other OpenFrameworks projects.

**Screenshot**
![ofxAddonTool screenshot](https://user-images.githubusercontent.com/1329784/166472441-378dc44a-66e6-400c-ad26-d9db91bf3668.png)

1. Go to the ofxAddonTool folder with your favourite terminal app:  
  `cd /path_to_openframeworks/apps/mosaicApps/Mosaic/scripts/ofxAddonTool ` (change this to match your setup)
2. Run the tool and follow instructions on screen :  
  `./ofxAddonTool.sh`  
3. Locate addon mismatches and proceed manually to their respective fixes.