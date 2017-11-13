Use grit auto_translate command. It will add necessary translations to xtb files. Make sure your messages in grd file has `fallback_to_english="false"` attribute
```
    <messages fallback_to_english="false">
      <message...
    </messages>
```

example:  
`tools/grit/grit.py -i chrome/android/java/strings/android_chrome_strings.grd auto_translate`