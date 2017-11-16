Auto translate your messages with grit auto_translate command. It will add necessary translations to xtb files. Make sure your messages in grd file has `fallback_to_english="false"` attribute. 
```
    <messages fallback_to_english="false">
      <message...
    </messages>
```

Please also define GOOGLE_TRANSLATION_API environment variable with Google Cloud Translation API key (or use -E command line option).

### Usage example:  
`tools/grit/grit.py -i chrome/android/java/strings/android_chrome_strings.grd auto_translate -E GOOGLE_TRANSLATION_API=<GOOGLE_TRANSLATION_API_KEY>`