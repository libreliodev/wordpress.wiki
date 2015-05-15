==Examples==
```
[librelio filename]

Id test

[librelio foldername]

[librelio folderdate="Ymd"]

[librelio foreach="document as item"]
[librelio id="item.FileName"]
[librelio id="foldername(item.FileName)"]
___________________________
[librelio endforeach]
```