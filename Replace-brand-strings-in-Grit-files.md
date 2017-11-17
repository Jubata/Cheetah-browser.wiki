Since commit [[dda39252ccc|https://github.com/Jubata/Cheetah-browser/commit/dda39252ccc097cb84979978007f5b09204331b8]] brand names can be replaced in grit files. Translations text also will be replaced. Placeholders are not affected. Thank you [[Brave|https://github.com/brave]] browser team for good ideas and list of replaced strings [[rebrand_to_brave.py|https://github.com/brave/browser-android-tabs/blob/master/tools/grit/grit/extern/rebrand_to_brave.py]].  
The actual substitution happens during build stage, so grd and xtb files keep intact. The easiest way to turn on brand replacing is to define two shell environment variables and run ninja:  
```
export SUBSTITUTE_BRAND_PRODUCT=<Product>
export SUBSTITUTE_BRAND_COMPANY=<Company>
```
Also you may send environment variables directly to grit build:  
`./grit.py -i <input> build -E SUBSTITUTE_BRAND_PRODUCT=<Product> -E SUBSTITUTE_BRAND_COMPANY=<Company> ...`  
This could be useful when we like to move all branding control code inside gn.

### Algorithm details.
The replacer instance added to each _MessageNode_ object during grd parsing stage. At format stage we are passing replacer instance to _BaseMessage.GetRealContent_. Replacer is applied to each String part of the message. There is no need to attach replacer to translation nodes since every string to format goes through parent _MessageNode.Translate_.
