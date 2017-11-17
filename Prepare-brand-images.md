The following script creates application brand icons.  
Put the script into _chrome/android/java/res_cheetah/prepare_images.sh_  
Put _cheetah.png_, _cheetah_single_page.png_, _cheetah_shortcut.png_ into the same folder. _Cheetah.png_ must me rectangular with the size at least 520x520.
```
#!/bin/sh

convert cheetah.png -resize 21x21 -background none -extent 103x21 \
    -fill grey50 -pointsize 20 -annotate +23+16 "cheetah" ./drawable-mdpi/product_logo_name.png

convert cheetah.png -resize 63x63 -background none -extent 309x63 \
    -fill grey50 -pointsize 60 -annotate +69+48 "cheetah" ./drawable-xxhdpi/product_logo_name.png

convert cheetah.png -resize 42x42 -background none -extent 206x42 \
    -fill grey50 -pointsize 40 -annotate +46+32 "cheetah" ./drawable-xhdpi/product_logo_name.png

convert cheetah.png -resize 32x32 -background none -extent 155x32 \
    -fill grey50 -pointsize 30 -annotate +34+24 "cheetah" ./drawable-hdpi/product_logo_name.png

convert cheetah.png -resize 84x84 -background none -extent 412x84 \
    -fill grey50 -pointsize 80 -annotate +92+64 "cheetah" ./drawable-xxxhdpi/product_logo_name.png

convert cheetah_single_page.png -resize 96x96 ./mipmap-xhdpi/app_single_page_icon.png
convert cheetah_shortcut.png -resize 96x96 ./mipmap-xhdpi/app_shortcut_icon.png
convert cheetah.png -resize 96x96 ./mipmap-xhdpi/app_icon.png
convert cheetah.png -resize 130x130 ./drawable-mdpi/fre_product_logo.png
convert cheetah_single_page.png -resize 72x72 ./mipmap-hdpi/app_single_page_icon.png
convert cheetah_shortcut.png -resize 72x72 ./mipmap-hdpi/app_shortcut_icon.png
convert cheetah.png -resize 72x72 ./mipmap-hdpi/app_icon.png
convert cheetah.png -resize 390x390 ./drawable-xxhdpi/fre_product_logo.png
convert cheetah_single_page.png -resize 48x48 ./mipmap-mdpi/app_single_page_icon.png
convert cheetah_shortcut.png -resize 48x48 ./mipmap-mdpi/app_shortcut_icon.png
convert cheetah.png -resize 48x48 ./mipmap-mdpi/app_icon.png
convert cheetah.png -resize 260x260 ./drawable-xhdpi/fre_product_logo.png
convert cheetah.png -resize 195x195 ./drawable-hdpi/fre_product_logo.png
convert cheetah.png -resize 520x520 ./drawable-xxxhdpi/fre_product_logo.png
convert cheetah_single_page.png -resize 144x144 ./mipmap-xxhdpi/app_single_page_icon.png
convert cheetah_shortcut.png -resize 144x144 ./mipmap-xxhdpi/app_shortcut_icon.png
convert cheetah.png -resize 144x144 ./mipmap-xxhdpi/app_icon.png
convert cheetah_single_page.png -resize 192x192 ./mipmap-xxxhdpi/app_single_page_icon.png
convert cheetah_shortcut.png -resize 192x192 ./mipmap-xxxhdpi/app_shortcut_icon.png
convert cheetah.png -resize 192x192 ./mipmap-xxxhdpi/app_icon.png
```